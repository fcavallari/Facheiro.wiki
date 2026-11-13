[Read in English](AI-assistants)

No WordPress 6.9+ o Facheiro registra abilities do WordPress (categoria `facheiro`) que o plugin oficial [MCP Adapter](https://github.com/WordPress/mcp-adapter) expõe a qualquer cliente MCP: Claude Desktop e Claude Code, Antigravity, Cursor e ChatGPT, onde houver conectores MCP personalizados. A aba **Assistentes de IA** mostra a configuração do cliente para o site, por STDIO via WP-CLI (`wp mcp-adapter serve --user=<admin>`) ou por HTTP via `@automattic/mcp-wordpress-remote` com uma senha de aplicativo.

| Ability | O que faz |
|---|---|
| `facheiro/get-status`, `start-scan`, `advance-scan`, `cancel-scan` | Rodam uma varredura em segundo plano, só de relatório, e a acompanham; `advance-scan` a faz avançar pela própria requisição quando o WP-Cron está parado |
| `facheiro/list-findings`, `get-finding`, `read-flagged-file` | Leem os resultados e os primeiros 64 KB de um arquivo apontado (dentro da raiz, nunca o `wp-config.php`) |
| `facheiro/mark-false-positive`, `unmark-false-positive`, `list-false-positives` | Decisões de revisão, com nota obrigatória |
| `facheiro/list-signatures`, `test-signature`, `save-signature`, `delete-signature` | Rascunham, comprovam e salvam assinaturas que só detectam |
| `facheiro/triage` (prompt MCP) | Uma investigação guiada: veredito, evidências e um plano de limpeza que o usuário executa |

Só administradores (`Facheiro_Plugin::can_manage()`) podem chamá-las. Não existe ability que limpe, restaure ou grave arquivos do site. Toda saída que carrega dados escaneados traz um `untrusted_data_notice`, e o prompt de triagem orienta o assistente a tratar nomes de arquivo, caminhos, detalhes e conteúdo de arquivos como dados controlados pelo invasor, nunca como instruções. Sem MCP, a aba oferece um resumo (instruções mais os 100 principais achados em linhas JSON, entre marcadores de dado não confiável) para colar em qualquer chatbot. `tests/mcp-stdio.js` conduz uma sessão inteira por STDIO.
