[Leia em português](Restauração-e-integridade-offline)

## Restoring files

With `scanintegrity=1 restore=1` (CLI) or `wp facheiro integrity --restore`, every `INTEGRITY_MODIFIED` and `INTEGRITY_MISSING` file is restored from the official package zip for the exact installed version. Safety properties:

- **Take a backup first**, and preview with `dryrun=1` / `--dryrun` (reports `INTEGRITY_RESTORABLE` without writing).
- Every file is **byte-verified against the reference checksum manifest before writing** — a tampered or mismatched zip is refused (`RESTORE_FAILED`), never written.
- `EXTRA` files are **never touched**: deleting unknown files is the operator's call.
- Every write **stays inside the package directory**: a manifest or zip entry that is not a plain relative path is refused, a target that is a symbolic link is refused, and a target folder that resolves (through a planted symlink) outside the plugin, theme or core tree is refused, each as `RESTORE_FAILED`. Version headers that are not plain version strings make the package `INTEGRITY_NO_REFERENCE` instead of reaching a URL or a file name.
- Overwriting a backdoored file destroys evidence. Set `quarantinedir=/path` / `--quarantine-dir` (outside the webroot) to copy each original aside as `*.quarantine` before it's overwritten; if quarantining fails, the file is left alone.
- Offline: with `checksumdir=` / `--checksum-dir`, package zips are read as `core-{version}.zip` / `plugin-{slug}-{version}.zip` / `theme-{slug}-{version}.zip` from the same directory. Non-`en_US` core restore isn't supported yet (plugin and theme restore are locale-independent).

## Integrity checks without network access

On hosts with no outbound network, download the reference data on another machine, put it in one directory, and pass `checksumdir=/path` (`--checksum-dir`). With that option set the tool never touches the network: anything missing from the directory reports as `INTEGRITY_NO_REFERENCE`.

```
core-{version}.json           from https://api.wordpress.org/core/checksums/1.0/?version={version}&locale={locale}
plugin-{slug}-{version}.json  from https://downloads.wordpress.org/plugin-checksums/{slug}/{version}.json
theme-{slug}-{version}.zip    from https://downloads.wordpress.org/theme/{slug}.{version}.zip
```

Themes have no checksum API, so verifying them offline needs the theme package zip itself (and the PHP zip extension). The core manifest is named by version only: for a non-English site, download it with your locale in the URL and still save it as `core-{version}.json`. For restores, add `core-{version}.zip` and `plugin-{slug}-{version}.zip` (from `https://wordpress.org/wordpress-{version}.zip` and `https://downloads.wordpress.org/plugin/{slug}.{version}.zip`); the theme zip already covers theme restores.

TLS verification stays on for all API requests — this tool runs on already-compromised hosts, and an "all clean" answer must not be attacker-supplied.
