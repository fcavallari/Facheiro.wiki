[Leia em português](Plugin-e-WP-CLI)

Facheiro is not on WordPress.org yet. Install it from this repository; the folder must be named `facheiro`:

```
cd wp-content/plugins
git clone https://github.com/fcavallari/Facheiro.git facheiro
wp plugin activate facheiro
```

(or download the repository as a zip, unpack it as `wp-content/plugins/facheiro/`, and activate it on the Plugins screen). Activation creates one table, `{prefix}facheiro_findings`. Then:

1. **Facheiro (admin menu) → Start scan.** The scan runs in the background through WP-Cron, so you can close the tab and come back; it changes nothing on the site. Findings appear worst-first with severity filters and can be exported as text or NDJSON. The **Settings** tab sets the access log file or directory that every scan checks, switch scans to run only while the page is open (for hosts where WP-Cron is unreliable), and set up daily, twice-daily or weekly automatic scans. Each setting has a **?** with more detail, and the screen's **Help** tab explains the whole page.
2. **Review the findings.** *False positive* records a reviewed, benign finding with a note: later scans keep it in the record (and in the JSON export, flagged `"false_positive": true`) but out of the counts and the default view. A mark on a file stores the file's SHA-256 and stops applying as soon as the file changes, so the finding comes back. A mark on a database finding (an option, a post, `siteurl`/`home`, role definitions) does the same with the SHA-256 of the value the scan read, so a payload swapped inside a cleared option row comes back even while the same signature matches. Database marks saved before values were hashed come back once; mark them again. *Download sample* packs a flagged file into a zip encrypted with the password `infected` (AES-256), with a `manifest.json`, for you to submit to an analyst or sandbox; Facheiro never uploads anything, and never packages `wp-config.php` or files outside the WordPress root. File findings also show the SHA-256 with a VirusTotal lookup link (hash only, opened by your browser).
3. **Signatures tab.** Add custom signatures for files, option values or post content, test them against a pasted sample or a file of the site, and import/export them as JSON (see [Custom signatures](Custom-signatures)). Custom signatures only detect.
4. **Hardening tab.** Server rules that refuse what should never be served (see [Hardening](Hardening)).
5. **Recovery tab.** A key for recovery mode, the page that scans the site when WordPress no longer loads (see [Recovery mode](Recovery-mode)).
6. **Act on the results from WP-CLI**, after taking a backup:

```
wp facheiro scan --dryrun                        # preview the signature cleanup
wp facheiro scan                                 # remove known malware from infected files
wp facheiro scan --allfiles                      # ... scanning every file, not just risky extensions
wp facheiro integrity --restore --dryrun         # preview restoring modified/missing core, plugin, theme files
wp facheiro integrity --restore --quarantine-dir=/path/outside/webroot
```

Every scanner is also a WP-CLI command, with `--format=json` for NDJSON and the [exit codes](https://facheiro.space.fast/en/reference/#json) described in the reference:

```
wp facheiro scanall [--log=/var/log/apache2] [--format=json]   # every scanner, report-only
wp facheiro quick                                # PHP in uploads, prepend hooks, mu-plugins, hidden PHP
wp facheiro integrity [--checksum-dir=/path] [--locale=pt_BR]
wp facheiro times                                # timestamp anomaly report
wp facheiro db                                   # read-only database scan
wp facheiro cron                                 # current user's crontab
wp facheiro log /var/log/apache2 [--correlate] [--window=300]
```

```
wp facheiro harden [--server=apache|nginx] [--preset=recommended|strict] [--features=a,b] [--print|--apply [--unverified]|--remove|--check]
wp facheiro recovery-key create|status|revoke [--expires=<days>|never]
```

`wp help facheiro <command>` lists each command's options. On multisite the menu is in the Network Admin and limited to super admins.

The plugin stores the latest report in one table (`{prefix}facheiro_findings`) and its scan state in an option; uninstalling removes both, the work folder under `wp-content/uploads/facheiro/`, Facheiro's `.htaccess` blocks, the recovery key and state, and the tamper seal.
