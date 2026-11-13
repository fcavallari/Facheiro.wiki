[Leia em português](Modo-de-recuperação)

`wp-content/plugins/facheiro/recovery.php` scans the site **without loading WordPress**, for when a fatal error or malware takes the site (and its admin) down. It shows the latest PHP fatal errors from the logs with the plugin or theme they point at, the WordPress version and `.maintenance` state, and runs the same report-only scan as the admin page, database included (credentials parsed from `wp-config.php`, never executed), stepping it in short requests.

It is inert unless a key exists: without `wp-content/facheiro-recovery-key.php` (or with an expired one) it answers 404. Create the key on the Recovery tab or with `wp facheiro recovery-key create --expires=7`; Facheiro stores only its SHA-256. If the site is already broken, create the file by hand:

```
<?php exit; ?>
{"key":"at-least-24-random-characters-of-your-own"}
```

Sign-in sets an HMAC-signed, HttpOnly, SameSite=Strict cookie for one hour, bound to the key (replacing or revoking the key ends every session); actions carry a session-bound token; a wrong generated key is simply refused (at ~190 bits a delay adds nothing and would only let anyone tie up PHP workers), and for hand-written keys each wrong try costs a second and a client is locked out for 15 minutes after 10 wrong tries (behind a proxy, the forwarded client address counts; at most 500 clients are tracked). Generated keys never lock anyone out, so an attacker cannot block the owner. The state folder must be owned by the PHP user and closed to everyone else (a shared `/tmp` folder created by another account is ignored), and every step rebuilds the scan options, so a tampered state file cannot turn the scan into a cleanup. The page keeps its state in exit-guarded files in the system temp folder (or `wp-content/facheiro-recovery/`). Revoke the key when you are done.
