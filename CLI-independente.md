[Read in English](Standalone-CLI)

Para um site que não carrega mais, ou um servidor sem WP-CLI, rode os mesmos scanners direto da pasta do plugin. As opções são argumentos `chave=valor`:

Mantenha o Facheiro numa pasta só dele: a pasta do plugin, ou qualquer pasta que contenha apenas o `bin/` e o `includes/` dele. A própria pasta nunca é escaneada (as assinaturas do código-fonte bateriam nelas mesmas), então um diretório de varredura que seja essa pasta, ou esteja dentro dela, é recusado com um erro, em vez de ser dado como limpo. Enviar `bin/` e `includes/` direto para a pasta home, acima de `public_html`, é o jeito mais comum de cair nisso.

```
php bin/facheiro.php scanall=1 scandirectory=/path/to/wp-root         # todos os scanners, só relatório
php bin/facheiro.php scanall=1 scanlog=/var/log/apache2 scandirectory=/path/to/wp-root  # ... com os logs
php bin/facheiro.php scanall=1 format=json scandirectory=/path/to/wp-root               # legível por máquina
```

`scanall=1` roda as verificações rápidas, de integridade, de datas, do crontab, do banco de dados e (com `scanlog=`) dos logs de acesso, depois a varredura por assinaturas de malware, e **não altera nada**. No modo texto os achados são reunidos e impressos de uma vez no fim, do mais grave ao mais leve; com `format=json` eles saem à medida que cada scanner os produz. Só um modo de varredura é aceito por execução.

Para corrigir o que foi encontrado:

```
php bin/facheiro.php dryrun=1 scandirectory=/path/to/site   # simula a limpeza por assinaturas, não grava nada
php bin/facheiro.php scandirectory=/path/to/site            # remove malware conhecido dos arquivos infectados
php bin/facheiro.php allfiles=1 scandirectory=/path/to/site # ... examinando todos os arquivos, não só as extensões de risco
php bin/facheiro.php scanintegrity=1 restore=1 dryrun=1 scandirectory=/path/to/wp-root  # simula a restauração
php bin/facheiro.php scanintegrity=1 restore=1 quarantinedir=/safe/place scandirectory=/path/to/wp-root
```

A limpeza por assinaturas é o modo padrão, então sem nenhuma opção de modo o script modifica arquivos; `dryrun=1` é a chave que o torna só de relatório. (`allfiles=1` se chamava `scan_all=1` em versões anteriores; o nome antigo agora para com um erro, porque era fácil demais confundi-lo com `scanall=1`.)

Para rodar um scanner de cada vez:

```
php bin/facheiro.php scancron=1               # procura malware no crontab do usuário atual
php bin/facheiro.php scanlog=/var/log/apache2/access.log   # procura IoCs em um log de acesso
php bin/facheiro.php scanlog=/var/log/apache2 # examina todos os logs de acesso de uma pasta (.gz incluídos)
php bin/facheiro.php scanlog=/var/log/apache2 correlate=1 scandirectory=/path/to/wp-root  # liga o tráfego aos arquivos
php bin/facheiro.php scanintegrity=1 scandirectory=/path/to/wp-root   # confere core, plugins e temas
php bin/facheiro.php scanintegrity=1 checksumdir=/path/to/manifests   # ... sem acesso à rede
php bin/facheiro.php scanintegrity=1 locale=pt_BR scandirectory=/path/to/wp-root  # core que não é em inglês
php bin/facheiro.php scantimes=1 scandirectory=/path/to/wp-root       # relatório de anomalias de datas
php bin/facheiro.php scandb=1 scandirectory=/path/to/wp-root          # varredura do banco de dados (só leitura)
php bin/facheiro.php quickscan=1 scandirectory=/path/to/wp-root       # PHP em uploads, ganchos prepend, mu-plugins
php bin/facheiro.php help=1                   # mostra o uso
```

**Pasta de conteúdo movida.** Plugins, temas, uploads e mu-plugins são procurados onde o WordPress os carrega, e não só em `<raiz>/wp-content`. Dentro do WordPress (painel, WP-CLI, assistentes) o plugin passa `WP_CONTENT_DIR` e `WP_PLUGIN_DIR`, e a página de recuperação passa a pasta de plugins de onde ela roda. A CLI independente lê `WP_CONTENT_DIR` e `WP_PLUGIN_DIR` do `wp-config.php` quando são uma string simples, ou `__DIR__`, `dirname(__FILE__)` ou `ABSPATH` seguidos de uma string; qualquer outra coisa (o `Config::define()` do Bedrock, variáveis, `getenv()`) precisa de `contentdir=/path` (e de `plugindir=/path` quando os plugins ficam em outro lugar). Uma pasta fora da raiz é percorrida por todos os scanners, e `<raiz>/wp-content` também é escaneada sempre que existe. Uma pasta realocada que foi encontrada gera `CONTENT_DIR` (INFO), para o relatório dizer onde olhou. Uma que não pode ser encontrada, um define que não pode ser avaliado, ou um define apontando para `/`, para a raiz ou para uma das pastas acima dela (um `wp-config.php` adulterado pode apontar para qualquer lugar) gera `CONTENT_DIR_UNKNOWN` (ERROR). Uma execução de limpeza ou restauração nunca segue um define do `wp-config.php` para fora da raiz (o arquivo pode ser gravado pelo invasor, e o operador pode estar rodando com mais privilégios que o usuário web): ela relata `CONTENT_DIR_UNKNOWN` até que `contentdir=` confirme a pasta, ou que `dryrun=1` torne a execução só de relatório.

`scandirectory=` assume o diretório atual por padrão. A varredura por assinaturas e `correlate=1` aceitam qualquer diretório; `scanintegrity`, `scantimes`, `quickscan`, `scandb` e `scanall` precisam da raiz do WordPress (o diretório que contém `wp-includes/`) e param com um erro caso contrário. Os argumentos são interpretados como uma query string de URL, então coloque entre aspas os caminhos que contêm espaços ou `&`, e escreva `+` como `%2B` e `%` como `%25` (um `+` literal seria lido como espaço). A varredura do banco lê as credenciais do `wp-config.php` com expressões regulares e nunca o executa.

**Sempre faça um backup antes de limpar.** `dryrun=1` é o jeito seguro de ver antes o que mudaria.
