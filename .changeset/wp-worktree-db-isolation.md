---
"aiarnob-skills": patch
---

Fix **`wp-worktree`** sending web traffic to the parent database. The worktree site symlinked WordPress's root PHP files and `wp-admin`, and PHP resolves symlinks in `__DIR__`, so browser requests to `https://<site>--<worktree>.test` (front end, login, wp-admin, REST) loaded the parent's `wp-config.php`: logins, sessions and test data landed in the main site's database, and the parent's plugin code ran instead of the worktree's. Those files are now copied into the site folder (`wp-includes` stays shared), and `setup`/`create` and `status` prove isolation over HTTPS: they write a unique token to the worktree database with WP-CLI and fail loudly unless a throwaway probe reads it back from that database. Worktree sites made by an older version fail the check; re-run `wp-worktree setup` in the worktree to rebuild them. Cloning also works again on MySQL servers with GTIDs enabled.
