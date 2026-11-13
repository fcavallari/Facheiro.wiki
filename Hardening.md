[Leia em português](Blindagem)

The Hardening tab (and `wp facheiro harden`) writes web server rules for a template (**Recommended** or **Strict**) or any mix of protections:

| Protection | Template | Apache/LiteSpeed (`.htaccess`) | Nginx |
|---|---|---|---|
| Block PHP in uploads | Recommended | `uploads/.htaccess` `FilesMatch` deny | `location ~* ^/wp-content/uploads/.*\.php` deny |
| Block WordPress internals | Recommended | `wp-includes/.htaccess` (allows `wp-tinymce.php`, `ms-files.php`), `wp-admin/includes/.htaccess` | regex location with the same exceptions, `^~ /wp-admin/includes/` |
| Protect wp-config files | Recommended | `^wp-config` (also `.bak`, `.old` copies) | `^/wp-config` |
| Block backups, logs, server settings | Recommended | `.bak .old .orig .save .swp .sql .log .ini .sh ~`, `readme.html`, `license.txt` | same |
| Block hidden files and folders | Recommended | dotfiles plus a rewrite for dot-folders, `.well-known` allowed | `location ~ /\.(?!well-known)` |
| Turn off folder listings | Recommended | `Options -Indexes` | `autoindex off` |
| Block direct PHP in themes | Strict | `themes/.htaccess` | regex location |
| Security headers | Strict | `nosniff`, `X-Frame-Options SAMEORIGIN`, `Referrer-Policy` | `add_header ... always` |
| Turn off XML-RPC | Strict | `xmlrpc.php` deny | `location = /xmlrpc.php` |
| Block direct PHP in plugins | custom only | rewrite rule, `facheiro/recovery.php` allowed | regex location, same exception |

On Apache/LiteSpeed the rules go between `# BEGIN Facheiro` and `# END Facheiro` (`insert_with_markers()`). Before writing, every needed file must be writable and the site must be able to reach itself over HTTP: the home page, login, admin-ajax and one address inside every other folder being written (a stylesheet in `wp-includes`, the active theme's `style.css`…) are requested before and after, and if any starts failing (a 5xx because `Options` is not allowed by `AllowOverride`, no answer, or a page that was served and is now refused) every file is restored byte-for-byte. A rule the server rejects answers every request with a 500, the admin included, so when the site cannot reach itself (loopback requests blocked by the host) nothing is written unless you tick **Apply without the safety check** (`--unverified`); removing rules never needs it. Removing takes the blocks out and deletes files Facheiro created. Nginx configuration is downloaded (or printed with `--print`) and included in the `server { }` block above the PHP location. **Check now** / `--check` requests files that do not exist (a PHP file in uploads, a `.sql` dump, a dot-folder…) and reports a protection as active only when the server refuses them, so it verifies hand-made rules too and creates nothing.
