[Read in English](Custom-signatures)

Assinaturas específicas de um site não exigem mudança no código. Escreva-as na aba Assinaturas do plugin ou num arquivo JSON, o mesmo formato que a aba exporta. **[Writing malware signatures](https://github.com/fcavallari/Facheiro/blob/main/docs/writing-signatures.md)** (em inglês) é o guia completo: o que cada alvo enxerga, como transformar uma amostra em regra, como mantê-la rápida e sem falsos positivos, testes, compartilhamento e exemplos resolvidos ([`docs/examples/signatures.json`](https://github.com/fcavallari/Facheiro/blob/main/docs/examples/signatures.json)).

```json
{"facheiro_signatures": 1, "signatures": [
  {"id": "acme-loader", "target": "file", "severity": "HIGH", "description": "ACME loader backdoor",
   "match": [{"string": "acme_loader"}, {"regex": "/eval\\s*\\(\\s*\\$/"}]},
  {"id": "casino-spam", "target": "db_post", "severity": "LOW", "pattern": "@casino-bonus\\.example@i"}
]}
```

`target` é `file`, `db_option` ou `db_post`. Assinaturas de arquivo listam de 1 a 10 condições que precisam bater todas, sendo a primeira o pré-filtro. Assinaturas de banco de dados levam um único `pattern`; as de post enxergam o conteúdo de todo post ativo (com uma assinatura personalizada de post instalada, a varredura lê todos os posts, e não só os que têm marcas parecidas com código). Uma assinatura personalizada sempre só relata, como `SIGNATURE_MATCH` para arquivos, com a gravidade que ela mesma define, e nunca limpa, nem numa execução real de `wp facheiro scan`. As assinaturas embutidas são verificadas primeiro. Uma regex que não compila, ou que bate numa string vazia, é recusada. A CLI independente aceita o mesmo arquivo:

```
php bin/facheiro.php scanall=1 scandirectory=/var/www/html signatures=/path/signatures.json
```

As regexes são padrões PCRE completos, com delimitadores e flags. Todo padrão (incluindo os conjuntos de crontab, logs de acesso e banco de dados) é compilado para conferência antes de a varredura começar, então uma regex malformada interrompe a execução e nomeia a assinatura quebrada, em vez de nunca bater em silêncio. `remove_regex` falha com alarde se não bateu em nada, e a simulação cobre os dois tipos de ação.
