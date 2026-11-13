[Read in English](Hardening)

A aba Blindagem (e o `wp facheiro harden`) grava regras de servidor a partir de um modelo (**Recomendado** ou **Rigoroso**) ou de qualquer combinação de proteções:

| Proteção | Modelo | Apache/LiteSpeed (`.htaccess`) | Nginx |
|---|---|---|---|
| Bloquear PHP em uploads | Recomendado | `uploads/.htaccess` com `FilesMatch` negado | `location ~* ^/wp-content/uploads/.*\.php` negado |
| Bloquear arquivos internos do WordPress | Recomendado | `wp-includes/.htaccess` (libera `wp-tinymce.php`, `ms-files.php`), `wp-admin/includes/.htaccess` | location por regex com as mesmas exceções, `^~ /wp-admin/includes/` |
| Proteger arquivos wp-config | Recomendado | `^wp-config` (também cópias `.bak`, `.old`) | `^/wp-config` |
| Bloquear backups, logs e configurações do servidor | Recomendado | `.bak .old .orig .save .swp .sql .log .ini .sh ~`, `readme.html`, `license.txt` | igual |
| Bloquear arquivos e pastas ocultos | Recomendado | arquivos com ponto e uma regra de rewrite para pastas com ponto, `.well-known` liberado | `location ~ /\.(?!well-known)` |
| Desligar a listagem de pastas | Recomendado | `Options -Indexes` | `autoindex off` |
| Bloquear PHP direto em temas | Rigoroso | `themes/.htaccess` | location por regex |
| Cabeçalhos de segurança | Rigoroso | `nosniff`, `X-Frame-Options SAMEORIGIN`, `Referrer-Policy` | `add_header ... always` |
| Desligar o XML-RPC | Rigoroso | `xmlrpc.php` negado | `location = /xmlrpc.php` |
| Bloquear PHP direto em plugins | só personalizado | regra de rewrite, `facheiro/recovery.php` liberado | location por regex, mesma exceção |

No Apache/LiteSpeed as regras ficam entre `# BEGIN Facheiro` e `# END Facheiro` (`insert_with_markers()`). Antes de gravar, todos os arquivos necessários precisam ter permissão de escrita e o site precisa conseguir acessar a si mesmo por HTTP: a página inicial, o login, o admin-ajax e um endereço dentro de cada outra pasta que vai receber regras (uma folha de estilo em `wp-includes`, o `style.css` do tema ativo…) são requisitados antes e depois, e se algum deles começar a falhar (um 5xx porque `Options` não é permitido pelo `AllowOverride`, falta de resposta, ou uma página que era servida e passou a ser recusada) todos os arquivos são restaurados byte a byte. Uma regra que o servidor rejeita responde 500 a toda requisição, inclusive as do painel; por isso, quando o site não consegue acessar a si mesmo (requisições de loopback bloqueadas pela hospedagem), nada é gravado, a menos que você marque **Aplicar sem a verificação de segurança** (`--unverified`); remover regras nunca precisa disso. A remoção retira os blocos e apaga os arquivos que o Facheiro criou. A configuração do Nginx é baixada (ou impressa com `--print`) e incluída no bloco `server { }`, acima da location do PHP. **Verificar agora** / `--check` requisita arquivos que não existem (um PHP em uploads, um dump `.sql`, uma pasta com ponto…) e só dá uma proteção como ativa quando o servidor os recusa; assim ele confere também regras feitas à mão e não cria nada.
