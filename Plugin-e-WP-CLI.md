[Read in English](Plugin-and-WP-CLI)

O Facheiro ainda não está no WordPress.org. Instale a partir deste repositório; a pasta precisa se chamar `facheiro`:

```
cd wp-content/plugins
git clone https://github.com/fcavallari/Facheiro.git facheiro
wp plugin activate facheiro
```

(ou baixe o repositório como zip, descompacte em `wp-content/plugins/facheiro/` e ative na tela de Plugins). A ativação cria uma tabela, `{prefix}facheiro_findings`. Depois:

1. **Facheiro (menu do painel) → Iniciar varredura.** A varredura roda em segundo plano pelo WP-Cron, então você pode fechar a aba e voltar depois; ela não altera nada no site. Os achados aparecem do mais grave ao mais leve, com filtros por gravidade, e podem ser exportados em texto ou NDJSON. A aba **Configurações** define o arquivo ou a pasta de logs de acesso que toda varredura examina, permite rodar as varreduras só enquanto a página estiver aberta (para servidores em que o WP-Cron não é confiável) e agenda varreduras automáticas diárias, duas vezes por dia ou semanais. Cada configuração tem um **?** com mais detalhes, e a aba **Ajuda** da tela explica a página inteira.
2. **Revise os achados.** *Marcar como falso positivo* registra, com uma nota, um achado revisado e inofensivo: as varreduras seguintes o mantêm no registro (e na exportação JSON, com `"false_positive": true`), mas fora das contagens e da visão padrão. A marca num arquivo guarda o SHA-256 dele e deixa de valer assim que o arquivo muda, então o achado volta. A marca num achado do banco de dados (uma opção, um post, `siteurl`/`home`, definições de papéis) faz o mesmo com o SHA-256 do valor que a varredura leu, então uma carga trocada dentro de uma opção já liberada volta a aparecer, mesmo que a mesma assinatura continue batendo. Marcas de banco de dados salvas antes de os valores passarem a ter hash voltam uma vez; marque de novo. *Baixar amostra* empacota um arquivo apontado num zip criptografado com a senha `infected` (AES-256), com um `manifest.json`, para você enviar a um analista ou a uma sandbox; o Facheiro nunca envia nada, e nunca empacota o `wp-config.php` nem arquivos de fora da raiz do WordPress. Achados de arquivo também mostram o SHA-256 com um link de consulta ao VirusTotal (só o hash, aberto pelo seu navegador).
3. **Aba Assinaturas.** Adicione assinaturas personalizadas para arquivos, valores de opções ou conteúdo de posts, teste contra uma amostra colada ou um arquivo do site e importe/exporte em JSON (veja [Assinaturas personalizadas](Assinaturas-personalizadas)). Assinaturas personalizadas só detectam.
4. **Aba Blindagem.** Regras de servidor que recusam o que nunca deveria ser servido (veja [Blindagem](Blindagem)).
5. **Aba Recuperação.** Uma chave para o modo de recuperação, a página que faz a varredura do site quando o WordPress não carrega mais (veja [Modo de recuperação](Modo-de-recuperação)).
6. **Aja sobre os resultados pelo WP-CLI**, depois de fazer um backup:

```
wp facheiro scan --dryrun                        # simula a limpeza por assinaturas
wp facheiro scan                                 # remove malware conhecido dos arquivos infectados
wp facheiro scan --allfiles                      # ... examinando todos os arquivos, não só as extensões de risco
wp facheiro integrity --restore --dryrun         # simula a restauração de arquivos alterados/ausentes do core, plugins e temas
wp facheiro integrity --restore --quarantine-dir=/path/outside/webroot
```

Cada scanner também é um comando do WP-CLI, com `--format=json` para NDJSON e os [códigos de saída](https://facheiro.space.fast/referencia/#json) descritos na referência:

```
wp facheiro scanall [--log=/var/log/apache2] [--format=json]   # todos os scanners, só relatório
wp facheiro quick                                # PHP em uploads, ganchos prepend, mu-plugins, PHP oculto
wp facheiro integrity [--checksum-dir=/path] [--locale=pt_BR]
wp facheiro times                                # relatório de anomalias de datas
wp facheiro db                                   # varredura do banco de dados, só leitura
wp facheiro cron                                 # crontab do usuário atual
wp facheiro log /var/log/apache2 [--correlate] [--window=300]
```

```
wp facheiro harden [--server=apache|nginx] [--preset=recommended|strict] [--features=a,b] [--print|--apply [--unverified]|--remove|--check]
wp facheiro recovery-key create|status|revoke [--expires=<days>|never]
```

`wp help facheiro <comando>` lista as opções de cada comando. Em multisite o menu fica no painel da rede e é restrito a super administradores. A saída da linha de comando e os detalhes dos achados ficam em inglês, em qualquer idioma do site.

O plugin guarda o relatório mais recente em uma tabela (`{prefix}facheiro_findings`) e o estado da varredura em uma opção; a desinstalação remove as duas, a pasta de trabalho em `wp-content/uploads/facheiro/`, os blocos do Facheiro nos `.htaccess`, a chave e o estado de recuperação e o selo de adulteração.
