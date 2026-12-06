# Worktree Architecture & Herd Mechanics

This document explains the internal design of `wp-worktree` and how it coordinates WordPress, Git Worktrees, and Laravel Herd.

## Overview

When developing with AI agents in parallel, each agent needs:
1. An isolated checkout of the code (provided by git worktrees).
2. A distinct web URL to test changes in a real browser or HTTP client.
3. An isolated database to run schema changes or store test data without corrupting other agent sessions.

## Directory Topology

### Plugin / Theme Repositories (Nested inside WordPress)

In typical WordPress setups (e.g. `~/Herd/woocommerce/wp-content/plugins/my-plugin`):
```
~/Herd/woocommerce/                            <-- Main WordPress Installation
├── wp-content/
│   ├── plugins/
│   │   ├── my-plugin/                        <-- Main Git Repo
│   │   │   └── .claude/worktrees/agent-1     <-- Git Worktree 1
│   │   └── my-plugin--feat-cart/             <-- Git Worktree 2

~/.herd-worktrees/
├── woocommerce--agent-1/                     <-- Ephemeral Herd Site 1
│   ├── index.php, wp-load.php, wp-login.php,  <-- COPIES of the root PHP files
│   │   wp-settings.php, wp-cron.php, ...
│   ├── wp-admin/                             <-- COPY of ~/Herd/woocommerce/wp-admin
│   ├── wp-includes/ -> ~/Herd/woocommerce/wp-includes
│   ├── wp-content/
│   │   ├── themes/ -> ~/Herd/woocommerce/wp-content/themes
│   │   ├── uploads/ -> ~/Herd/woocommerce/wp-content/uploads
│   │   └── plugins/
│   │       ├── other-plugins -> ~/Herd/woocommerce/wp-content/plugins/*
│   │       └── my-plugin -> .../my-plugin/.claude/worktrees/agent-1
│   └── wp-config.php (Isolated DB & dynamic domain)
```

Only the files that locate `wp-config.php` are copied; see [Database Isolation](#database-isolation) for why. `mu-plugins` and `wp-content` drop-ins (`object-cache.php`, `db.php`, ...) are not mapped, so a shared object cache cannot serve the parent's cached options to the worktree.

### Full WordPress Site Repositories

When the entire WordPress root is the git repository:
```
~/Herd/my-wp-site/                            <-- Main Repo & Main Site
~/.herd-worktrees/my-wp-site--feat-x/         <-- Git Worktree Checkout & Herd Site
```
The checkout itself contains all WordPress files, so `wp-worktree` directly links and configures it.

## Herd Dynamic Routing & Valet Integration

Laravel Herd uses Nginx and dnsmasq:
1. `herd link <name>` creates a symlink in `~/Library/Application Support/Herd/config/valet/Sites/<name>` pointing to the ephemeral site folder.
2. Herd automatically resolves `http://<name>.test` to `127.0.0.1`.
3. `herd secure <name>` signs a local SSL certificate using Herd's root CA and provisions an isolated Nginx server block for `https://<name>.test`.
4. `herd isolate <php-version>` links the site to the matching PHP-FPM socket (`herd83.sock`, etc.).

## Dynamic WordPress URLs

WordPress stores `siteurl` and `home` options in the database. When an ephemeral site is booted on `https://site--worktree.test`, WordPress would normally redirect to the parent domain.

To prevent this, `wp-worktree` generates a custom `wp-config.php` injecting dynamic URL definitions before `wp-settings.php`:

```php
$worktree_domain = 'site--worktree.test';
if ( defined( 'WP_CLI' ) && WP_CLI ) {
    define( 'WP_HOME', 'https://' . $worktree_domain );
    define( 'WP_SITEURL', 'https://' . $worktree_domain );
} else {
    $http_host = $_SERVER['HTTP_HOST'] ?? $worktree_domain;
    $scheme = ( ! empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off' ) ? 'https' : 'http';
    define( 'WP_HOME', $scheme . '://' . $http_host );
    define( 'WP_SITEURL', $scheme . '://' . $http_host );
    define( 'COOKIE_DOMAIN', $http_host );
}
```

This guarantees:
- Browser requests keep the user on the worktree domain.
- WP-CLI executions correctly set the internal site URL constants.
- Cookies and session storage remain isolated between domains.

## Database Isolation

**Guarantee:** web requests to `https://<site>--<worktree>.test` (front end, `wp-login.php`, `wp-admin/*`, `admin-ajax.php`, `wp-json` REST, `wp-cron.php`) and WP-CLI in the worktree all load the site folder's own `wp-config.php`, so they read and write the worktree database and run the worktree's `wp-content`.

**Why the loader files are copies.** PHP resolves symlinks in `__FILE__`/`__DIR__`. WordPress locates its config from those:
- `wp-load.php` defines `ABSPATH` as `__DIR__ . '/'` and loads `ABSPATH . 'wp-config.php'` (or the one in `dirname( ABSPATH )`).
- `index.php`, `wp-login.php`, `wp-cron.php`, `xmlrpc.php` & co. load `__DIR__ . '/wp-load.php'`.
- `wp-admin` entry points (`admin.php`, `admin-ajax.php`, `admin-post.php`, ...) load `dirname( __DIR__ ) . '/wp-load.php'`.

Were any of these symlinks, `__DIR__` would be the parent install, `ABSPATH` would point there, and the request would load the parent's `wp-config.php`: the parent database and the parent's `wp-content` (not the worktree's plugin). WP-CLI was never affected, because it sets `ABSPATH` from the `path` in `wp-cli.local.yml`. So the root `*.php` files and `wp-admin` are real copies. `wp-includes` stays a shared symlink: it is always loaded through `ABSPATH` and never locates `wp-config.php` (the one exception, `ms-files.php`, serves legacy multisite `/files/` uploads only).

**Health check.** `setup`/`create` (after provisioning) and `status` run `verify_db_isolation`:
1. Fail if `wp-load.php`, `wp-admin` or `wp-admin/admin.php` in the site folder is a symlink (an old layout).
2. Write a unique token to the `_wp_worktree_probe` option in the worktree database with WP-CLI (skipped for `--db=shared`, whose database is the parent's, and when an `--db=empty` site is not installed yet).
3. Drop a randomly named `SHORTINIT` probe into the site folder and fetch it with `curl -k` over HTTPS. It loads `__DIR__ . '/wp-load.php'`, the same path `index.php` takes, and reports `ABSPATH`, `SELECT DATABASE()` and the token it reads.
4. Delete the probe file and the token, then fail loudly unless `ABSPATH` is the site folder, the database is the worktree's, and the token matches.

`setup` exits non-zero on failure (the registry entry stays, so `wp-worktree remove` still cleans up). `status` checks isolation before it sends a full WordPress request, since a mis-wired domain would run that request against another database.

**Caveat:** the copies are a snapshot of the parent's core. After updating WordPress core in the parent, re-create the worktree site so its loader and `wp-admin` match the shared `wp-includes`.
