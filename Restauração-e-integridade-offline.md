[Read in English](Restoring-files-and-offline-checks)

## Restauração de arquivos

Com `scanintegrity=1 restore=1` (CLI) ou `wp facheiro integrity --restore`, cada arquivo `INTEGRITY_MODIFIED` e `INTEGRITY_MISSING` é restaurado a partir do zip do pacote oficial da versão exata instalada. Garantias de segurança:

- **Faça um backup antes**, e simule com `dryrun=1` / `--dryrun` (relata `INTEGRITY_RESTORABLE` sem gravar).
- Cada arquivo é **conferido byte a byte com o manifesto de checksums de referência antes de ser gravado**: um zip adulterado ou que não confere é recusado (`RESTORE_FAILED`), nunca gravado.
- Arquivos `EXTRA` **nunca são tocados**: apagar arquivos desconhecidos é decisão do operador.
- Toda gravação **fica dentro do diretório do pacote**: uma entrada do manifesto ou do zip que não seja um caminho relativo simples é recusada, um destino que seja um link simbólico é recusado, e uma pasta de destino que resolva (por um link simbólico plantado) para fora da árvore do plugin, do tema ou do core é recusada, cada caso como `RESTORE_FAILED`. Cabeçalhos de versão que não sejam strings de versão simples tornam o pacote `INTEGRITY_NO_REFERENCE`, em vez de chegarem a uma URL ou a um nome de arquivo.
- Sobrescrever um arquivo com backdoor destrói evidência. Defina `quarantinedir=/path` / `--quarantine-dir` (fora da raiz web) para copiar cada original como `*.quarantine` antes de ele ser sobrescrito; se a quarentena falhar, o arquivo é deixado como está.
- Offline: com `checksumdir=` / `--checksum-dir`, os zips dos pacotes são lidos como `core-{version}.zip` / `plugin-{slug}-{version}.zip` / `theme-{slug}-{version}.zip` do mesmo diretório. A restauração do core em idiomas diferentes de `en_US` ainda não é suportada (a restauração de plugins e temas independe do idioma).

## Verificação de integridade sem acesso à rede

Em servidores sem saída para a rede, baixe os dados de referência em outra máquina, coloque tudo em um diretório e passe `checksumdir=/path` (`--checksum-dir`). Com essa opção definida a ferramenta nunca toca a rede: o que faltar no diretório sai como `INTEGRITY_NO_REFERENCE`.

```
core-{version}.json           de https://api.wordpress.org/core/checksums/1.0/?version={version}&locale={locale}
plugin-{slug}-{version}.json  de https://downloads.wordpress.org/plugin-checksums/{slug}/{version}.json
theme-{slug}-{version}.zip    de https://downloads.wordpress.org/theme/{slug}.{version}.zip
```

Os temas não têm API de checksums, então conferi-los offline exige o próprio zip do pacote do tema (e a extensão zip do PHP). O manifesto do core leva só a versão no nome: para um site que não é em inglês, baixe-o com o seu idioma na URL e salve mesmo assim como `core-{version}.json`. Para restaurações, acrescente `core-{version}.zip` e `plugin-{slug}-{version}.zip` (de `https://wordpress.org/wordpress-{version}.zip` e `https://downloads.wordpress.org/plugin/{slug}.{version}.zip`); o zip do tema já cobre as restaurações de tema.

A verificação TLS fica ligada em todas as requisições às APIs: esta ferramenta roda em servidores já comprometidos, e um "tudo limpo" não pode vir de um invasor.
