[Leia em português](Assistentes-de-IA)

On WordPress 6.9+ Facheiro registers WordPress abilities (category `facheiro`) that the official [MCP Adapter](https://github.com/WordPress/mcp-adapter) plugin exposes to any MCP client: Claude Desktop and Claude Code, Antigravity, Cursor, and ChatGPT where custom MCP connectors are available. The **AI assistants** tab shows the client configuration for the site, either STDIO through WP-CLI (`wp mcp-adapter serve --user=<admin>`) or HTTP through `@automattic/mcp-wordpress-remote` with an application password.

| Ability | What it does |
|---|---|
| `facheiro/get-status`, `start-scan`, `advance-scan`, `cancel-scan` | Run a report-only background scan and follow it; `advance-scan` steps it from the request when WP-Cron is stalled |
| `facheiro/list-findings`, `get-finding`, `read-flagged-file` | Read results and the first 64 KB of a flagged file (inside the root, never `wp-config.php`) |
| `facheiro/mark-false-positive`, `unmark-false-positive`, `list-false-positives` | Review decisions, with a mandatory note |
| `facheiro/list-signatures`, `test-signature`, `save-signature`, `delete-signature` | Draft, prove and save detection-only signatures |
| `facheiro/triage` (MCP prompt) | A guided investigation: verdict, evidence, cleanup plan the user runs |

Only administrators (`Facheiro_Plugin::can_manage()`) can call them. There is no ability that cleans, restores or writes site files. Every output that carries scanned data has an `untrusted_data_notice`, and the triage prompt tells the assistant to treat file names, paths, details and file contents as attacker-controlled data, never as instructions. Without MCP, the tab offers a brief (instructions plus the top 100 findings as JSON lines between untrusted-data markers) to paste into any chatbot. `tests/mcp-stdio.js` drives a whole session over STDIO.
