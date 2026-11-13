[Leia em português](CLI-independente)

For a site that no longer loads, or a host without WP-CLI, run the same scanners straight from the plugin folder. Options are `key=value` arguments:

Keep Facheiro in a folder of its own: the plugin folder, or any folder that holds only its `bin/` and `includes/`. Its own folder is never scanned (the signatures in its source would match themselves), so a scan directory that is that folder or sits inside it is refused with an error instead of being reported clean. Uploading `bin/` and `includes/` straight into the home folder above `public_html` is the usual way to run into this.

```
php bin/facheiro.php scanall=1 scandirectory=/path/to/wp-root         # every scanner, report-only
php bin/facheiro.php scanall=1 scanlog=/var/log/apache2 scandirectory=/path/to/wp-root  # ... incl. logs
php bin/facheiro.php scanall=1 format=json scandirectory=/path/to/wp-root               # machine-readable
```

`scanall=1` runs the quick checks, integrity, timestamp, crontab, database and (with `scanlog=`) access log scanners, then the malware signature scan, and **changes nothing**. In text mode the findings are collected and printed once at the end, sorted worst-first; with `format=json` they stream as each scanner produces them. Only one scan mode is accepted per invocation.

Fixing what was found:

```
php bin/facheiro.php dryrun=1 scandirectory=/path/to/site   # preview the signature cleanup, write nothing
php bin/facheiro.php scandirectory=/path/to/site            # remove known malware from infected files
php bin/facheiro.php allfiles=1 scandirectory=/path/to/site # ... scanning every file, not just risky extensions
php bin/facheiro.php scanintegrity=1 restore=1 dryrun=1 scandirectory=/path/to/wp-root  # preview restore
php bin/facheiro.php scanintegrity=1 restore=1 quarantinedir=/safe/place scandirectory=/path/to/wp-root
```

The signature cleanup is the default mode, so with no mode option the script modifies files; `dryrun=1` is the switch that makes it report-only. (`allfiles=1` was called `scan_all=1` in earlier versions; the old name now stops with an error because it was too easy to confuse with `scanall=1`.)

Running one scanner at a time:

```
php bin/facheiro.php scancron=1               # check the current user's crontab for malware
php bin/facheiro.php scanlog=/var/log/apache2/access.log   # scan one access log for IoCs
php bin/facheiro.php scanlog=/var/log/apache2 # scan every access log in a directory (.gz included)
php bin/facheiro.php scanlog=/var/log/apache2 correlate=1 scandirectory=/path/to/wp-root  # link traffic to files
php bin/facheiro.php scanintegrity=1 scandirectory=/path/to/wp-root   # verify core, plugins and themes
php bin/facheiro.php scanintegrity=1 checksumdir=/path/to/manifests   # ... without network access
php bin/facheiro.php scanintegrity=1 locale=pt_BR scandirectory=/path/to/wp-root  # non-English core
php bin/facheiro.php scantimes=1 scandirectory=/path/to/wp-root       # timestamp anomaly report
php bin/facheiro.php scandb=1 scandirectory=/path/to/wp-root          # scan the database (read-only)
php bin/facheiro.php quickscan=1 scandirectory=/path/to/wp-root       # uploads PHP, prepend hooks, mu-plugins
php bin/facheiro.php help=1                   # show usage
```

**Moved content folder.** Plugins, themes, uploads and mu-plugins are looked for where WordPress loads them, not only in `<root>/wp-content`. Inside WordPress (admin page, WP-CLI, assistants) the plugin passes `WP_CONTENT_DIR` and `WP_PLUGIN_DIR`, and the recovery page passes the plugin folder it runs from. The standalone CLI reads `WP_CONTENT_DIR` and `WP_PLUGIN_DIR` out of `wp-config.php` when they are a plain string or `__DIR__`, `dirname(__FILE__)` or `ABSPATH` followed by a string; anything else (Bedrock's `Config::define()`, variables, `getenv()`) needs `contentdir=/path` (and `plugindir=/path` when plugins live elsewhere). A folder outside the root is walked by every scanner, and `<root>/wp-content` is scanned too whenever it exists. A relocated folder that was found reports `CONTENT_DIR` (INFO), so the report says where it looked. One that can't be found, a define that can't be evaluated, or a define pointing at `/`, the root or one of its parents (a tampered `wp-config.php` can point anywhere) reports `CONTENT_DIR_UNKNOWN` (ERROR). A cleanup or restore run never follows a `wp-config.php` define out of the root (the file is attacker-writable and the operator may run with more privileges than the web user): it reports `CONTENT_DIR_UNKNOWN` until `contentdir=` confirms the folder, or `dryrun=1` makes the run report-only.

`scandirectory=` defaults to the current directory. The signature scan and `correlate=1` accept any directory; `scanintegrity`, `scantimes`, `quickscan`, `scandb` and `scanall` need the WordPress root (the directory holding `wp-includes/`) and stop with an error otherwise. Arguments are parsed like a URL query string, so quote paths that contain spaces or `&`, and write `+` as `%2B` and `%` as `%25` (a literal `+` would be read as a space). The database scan reads the credentials out of `wp-config.php` with regular expressions and never executes it.

**Always take a backup before cleaning.** `dryrun=1` is the safe way to see what would change first.
