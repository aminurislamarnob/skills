# Troubleshooting & Common Issues

## 1. Domain Returns 502 Bad Gateway

- **Cause**: The PHP-FPM socket configured for the site is stopped or mismatched.
- **Fix**: Check `herd status` and ensure PHP-FPM is running:
  ```bash
  herd restart
  ```
  Check the site's PHP version with `wp-worktree status` and ensure it matches an installed Herd PHP version.

## 2. Curl or Fetch Fails with SSL Certificate Error

- **Cause**: Command-line tools (curl, Node.js, Python) may not automatically trust macOS Keychain root certificates used by Laravel Herd.
- **Fix**:
  - In `curl`: Pass `-k` or `--insecure`:
    ```bash
    curl -k -IL https://site--feature.test
    ```
  - In Node / Playwright:
    ```bash
    NODE_TLS_REJECT_UNAUTHORIZED=0 npx playwright test
    ```

## 3. Database Connection Error (Error establishing a database connection)

- **Cause**: MySQL service is down or root password in parent `wp-config.php` differs.
- **Fix**:
  - Test MySQL connectivity directly:
    ```bash
    mysql -u root -proot -e "SHOW DATABASES;"
    ```
  - If Herd Pro services are used, ensure MySQL service is running via `herd services:list`.

## 4. `DB isolation check FAILED` (or the worktree domain shows the parent's data)

- **Cause**: Web requests to the worktree domain are not using the worktree's `wp-config.php`. Usually the site folder was built by an older `wp-worktree` that symlinked `wp-load.php`, the other root PHP files and `wp-admin`; PHP resolves symlinks in `__DIR__`, so those requests loaded the parent's `wp-config.php` and wrote logins, sessions and test data into the parent database. Other causes: the probe request did not return HTTP 200 (Herd down, PHP fatal), or WP-CLI could not write the probe token.
- **Fix**: Stop using the domain. Re-run `wp-worktree setup` in the worktree to rebuild the site folder with copied loader files (with `--db=clone` this also re-clones the database), or `wp-worktree remove <name>` and create it again. Confirm with `wp-worktree status`. See [Database Isolation](architecture.md#database-isolation).

### After updating WordPress core on the parent site

The worktree's root PHP files and `wp-admin` are copies, while `wp-includes` is shared. After a core update on the parent, the copies are one version behind the shared `wp-includes` (expect admin errors or a "database update required" screen). Refresh just those files; the worktree database is left as it is:

```bash
PARENT=/path/to/parent/wordpress   # the parent install's root
SITE=$(php -r 'echo json_decode(file_get_contents(".worktree-meta.json"), true)["site_path"];')   # run inside the worktree
for f in "$PARENT"/*.php; do [ "$(basename "$f")" = wp-config.php ] || cp "$f" "$SITE/"; done
rm -rf "$SITE/wp-admin" && cp -R "$PARENT/wp-admin" "$SITE/wp-admin"
wp core update-db && wp-worktree status
```

## 5. Fatal Error: `vendor/autoload.php` (or built assets) missing on the worktree domain

- **Cause**: The domain runs the worktree's own checkout, and a fresh worktree has none of the files the repo gitignores (Composer `vendor/`, `node_modules/`, built JS/CSS).
- **Fix**: Install them inside the worktree, e.g. `composer install` and `npm install && npm run build`.

## 6. "Cannot create worktree: branch already exists"

- **Cause**: A branch with the same name was created previously.
- **Fix**: Either choose a new name or delete the stale branch:
  ```bash
  git branch -D <branch-name>
  wp-worktree create <branch-name>
  ```

## 7. Cleaning Stale Worktrees

If an ephemeral directory or worktree checkout was manually deleted:
```bash
# Clean up git worktree pruning
git worktree prune

# Remove orphaned entry from registry
wp-worktree remove <worktree-name> --force
```
