---
name: local-flywheel-wp-testing
description: Seed, read, and verify WordPress data against a Local by Flywheel ("Local") site from an external shell when wp-cli cannot connect to the database. Use when external wp-cli returns "Error establishing a database connection" against a Local site, when PHP deprecation noise corrupts wp-cli output, or when you need to insert/read options or post meta to verify plugin behaviour on a Local-hosted WordPress site.
---

# Testing WordPress on Local by Flywheel from an external shell

Local by Flywheel ("Local") runs each site's MySQL on a **per-site Unix socket**
wired only into Local's own bundled PHP environment. A site serves fine over HTTP
(`curl http://yoursite.local/` → 200), but `wp-cli` run from your normal shell
often fails because:

1. `DB_HOST` in `wp-config.php` is `localhost`, which makes PHP's mysqli use the
   **default** socket — not Local's per-site socket — so you get
   `Error establishing a database connection`.
2. A system `wp-cli` running under a newer PHP (e.g. 8.4) frequently prints
   `Deprecated:` notices to stdout that **corrupt** captured output and break
   parsing.

This skill is the reliable workaround: drive Local's **bundled `mysql` client**
over the site's socket directly.

## 1. Find the pieces

```bash
SITE="$HOME/Local Sites/<your-site>/app/public"   # the WP root

# Bundled mysql client (version dir varies):
find "/Applications/Local.app" -name mysql -type f 2>/dev/null | grep darwin
# e.g. /Applications/Local.app/Contents/Resources/extraResources/lightning-services/mysql-8.4.0/bin/darwin-arm64/bin/mysql

# Per-site socket (the run-id changes whenever Local restarts the site):
find "$HOME/Library/Application Support/Local/run" -name '*.sock' 2>/dev/null
# e.g. .../Local/run/<RUN_ID>/mysql/mysqld.sock

# DB password from wp-config (DB_NAME is usually 'local', DB_USER 'root'):
php -r '$s=file_get_contents("'"$SITE"'/wp-config.php");
        preg_match("/DB_PASSWORD.,\s*.([^\x27]*)\x27/",$s,$m); echo $m[1];'
```

## 2. Run queries

```bash
MYSQL="/Applications/Local.app/.../mysql-8.4.0/bin/darwin-arm64/bin/mysql"
SOCK="$HOME/Library/Application Support/Local/run/<RUN_ID>/mysql/mysqld.sock"
PW="<password>"

runsql(){ "$MYSQL" -uroot -p"$PW" -S "$SOCK" local --batch --skip-column-names -e "$1" 2>/dev/null; }

runsql "SELECT 1 AS db_ok;"                       # connectivity check
runsql "SELECT ID, post_title FROM wp_posts WHERE post_status='publish' LIMIT 5;"
```

`--batch --skip-column-names` keeps output clean for scripting. The default table
prefix is `wp_` (confirm via `table_prefix` in `wp-config.php`).

## 3. Seed test data, then verify over HTTP

```bash
# Options: plain string values are stored as-is.
runsql "INSERT INTO wp_options (option_name,option_value,autoload)
        VALUES ('my_option','test-value','no')
        ON DUPLICATE KEY UPDATE option_value='test-value';"

# Post meta on post id 42:
runsql "INSERT INTO wp_postmeta (post_id,meta_key,meta_value) VALUES (42,'my_key','hi');"

# Then assert against the rendered page (see gotchas for -L):
curl -sL "http://yoursite.local/?page_id=42" | grep -o 'hi'
```

## Gotchas

- **Serialized values.** `update_option()`/`update_post_meta()` PHP-*serialize*
  arrays. If you must seed an array value via SQL, write the serialized string,
  e.g. one include condition:
  `a:1:{i:0;a:2:{s:8:"relation";s:7:"include";s:4:"rule";s:11:"entire_site";}}`.
  Plain scalar strings (including JSON strings a plugin stores itself) are saved
  verbatim — no serialization.
- **`?page_id=N` 301-redirects** to the pretty permalink. Use `curl -L` or the
  body will be the redirect stub with an empty `<head>`.
- **The run-id changes** when Local restarts a site — re-discover the socket each
  session; don't hard-code it.
- **Always clean up** seeded rows after verifying:
  `runsql "DELETE FROM wp_postmeta WHERE post_id=42 AND meta_key='my_key';"`
- **Prefer HTTP for assertions.** Seed via SQL, but verify behaviour by curling
  the front end — that exercises the real plugin code path, not just the DB.
- The site must be **running** in the Local app (nothing listens on 80/443 when
  it's stopped). Starting/stopping the site is done in the Local UI, not the CLI.
