[Read in English](Recovery-mode)

`wp-content/plugins/facheiro/recovery.php` faz a varredura do site **sem carregar o WordPress**, para quando um erro fatal ou um malware derruba o site (e o painel junto). Ele mostra os erros fatais de PHP mais recentes dos logs, com o plugin ou tema para o qual apontam, a versão do WordPress e o estado do `.maintenance`, e roda a mesma varredura só de relatório do painel, banco de dados incluído (credenciais lidas do `wp-config.php`, que nunca é executado), avançando em requisições curtas.

Ele fica inerte enquanto não existir uma chave: sem `wp-content/facheiro-recovery-key.php` (ou com uma chave expirada) responde 404. Crie a chave na aba Recuperação ou com `wp facheiro recovery-key create --expires=7`; o Facheiro guarda apenas o SHA-256 dela. Se o site já estiver quebrado, crie o arquivo à mão:

```
<?php exit; ?>
{"key":"pelo-menos-24-caracteres-aleatorios-seus"}
```

O login define um cookie assinado por HMAC, HttpOnly e SameSite=Strict, válido por uma hora e preso à chave (trocar ou revogar a chave encerra todas as sessões); as ações levam um token preso à sessão; uma chave gerada errada é simplesmente recusada (com cerca de 190 bits, um atraso não acrescenta nada e só deixaria qualquer pessoa ocupar os processos do PHP), e para chaves escritas à mão cada tentativa errada custa um segundo, com bloqueio do cliente por 15 minutos depois de 10 tentativas erradas (atrás de um proxy, vale o endereço do cliente encaminhado; no máximo 500 clientes são acompanhados). Chaves geradas nunca bloqueiam ninguém, então um invasor não consegue trancar o dono do lado de fora. A pasta de estado precisa pertencer ao usuário do PHP e estar fechada para todos os outros (uma pasta compartilhada em `/tmp` criada por outra conta é ignorada), e cada passo reconstrói as opções da varredura, de modo que um arquivo de estado adulterado não consegue transformar a varredura em limpeza. A página guarda o estado em arquivos protegidos por `exit` na pasta temporária do sistema (ou em `wp-content/facheiro-recovery/`). Revogue a chave quando terminar.
