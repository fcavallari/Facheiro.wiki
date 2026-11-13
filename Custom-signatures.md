[Leia em português](Assinaturas-personalizadas)

Site-specific signatures do not need code changes. Write them in the plugin's Signatures tab or in a JSON file, the same format the tab exports. **[Writing malware signatures](https://github.com/fcavallari/Facheiro/blob/main/docs/writing-signatures.md)** is the full guide: what each target sees, turning a sample into a rule, keeping it fast and free of false positives, testing, sharing, and worked examples ([`docs/examples/signatures.json`](https://github.com/fcavallari/Facheiro/blob/main/docs/examples/signatures.json)).

```json
{"facheiro_signatures": 1, "signatures": [
  {"id": "acme-loader", "target": "file", "severity": "HIGH", "description": "ACME loader backdoor",
   "match": [{"string": "acme_loader"}, {"regex": "/eval\\s*\\(\\s*\\$/"}]},
  {"id": "casino-spam", "target": "db_post", "severity": "LOW", "pattern": "@casino-bonus\\.example@i"}
]}
```

`target` is `file`, `db_option` or `db_post`. File signatures list 1 to 10 conditions that must all match, the first being the prefilter. Database signatures take one `pattern`; post signatures see the content of every live post (with a custom post signature installed, the scan reads all posts instead of only those with code-like markers). A custom signature always reports, as `SIGNATURE_MATCH` for files with its own severity, and never cleans, not even in a real `wp facheiro scan` run. Built-in signatures are checked first. A regex that does not compile, or that matches an empty string, is refused. The standalone CLI takes the same file:

```
php bin/facheiro.php scanall=1 scandirectory=/var/www/html signatures=/path/signatures.json
```

Regexes are full PCRE patterns with delimiters and flags. Every pattern (including the crontab, access log and database sets) is compile-checked before a scan starts, so a malformed regex stops the run and names the broken signature instead of silently never matching. `remove_regex` fails loudly if it matched nothing, and dry run covers both action types.
