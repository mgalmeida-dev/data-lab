# Tutorial: Ingestão de dados do GitHub para o Amazon S3

## Objetivo

Baixar um pacote da Contoso publicado no [repositório da SQLBI no GitHub](https://github.com/sql-bi/Contoso-Data-Generator-V2-Data) e armazenar o arquivo original em uma landing zone no Amazon S3, usando comandos no terminal do WSL.

Nos comandos deste tutorial, `nome-do-seu-bucket` e `codigo-da-regiao` são marcadores. Substitua-os pelo nome do bucket e pelo código da região que você utilizará.

## 1. Conferir o diretório e as ferramentas

Verifique em qual pasta o terminal está aberto:

```bash
pwd
```

Confira as versões das ferramentas instaladas:

```bash
git --version
```

```bash
gh --version
```

```bash
aws --version
```

## 2. Conferir as autenticações

Verifique a conta autenticada no GitHub:

```bash
gh auth status
```

Confira a identidade usada na AWS:

```bash
aws sts get-caller-identity
```

Quando a autenticação AWS funciona, o retorno contém os campos `UserId`, `Account` e `Arn`.

Na prática, a sessão AWS estava expirada e foi renovada usando:

```bash
aws login
```

Siga as instruções de autenticação no navegador e execute novamente:

```bash
aws sts get-caller-identity
```

## 3. Conferir a região configurada e os buckets existentes

Consulte a região configurada no CLI:

```bash
aws configure get region
```

Liste os buckets da conta:

```bash
aws s3 ls
```

**Atenção:** se a listagem terminar sem erro e sem exibir buckets, ainda não há buckets na conta. Se o bucket que você pretende usar já existir, siga para a etapa 5 usando o nome e a região dele; caso contrário, crie-o na etapa 4.

## 4. Criar o bucket

Crie o bucket no Amazon S3, na região escolhida para o projeto.

```bash
aws s3 mb s3://nome-do-seu-bucket --region codigo-da-regiao
```

- `s3`: seleciona os comandos do Amazon S3.
- `mb`: cria um bucket, de *make bucket*.
- `s3://nome-do-seu-bucket`: informa o nome do bucket a ser criado.
- `--region codigo-da-regiao`: informa a região do bucketdo. Use o código da região escolhida; a consulta da etapa 3 mostra a configuração atual do CLI.

O retorno de sucesso deve ser:

```text
make_bucket: nome-do-seu-bucket
```

## 5. Criar a área de entrada dos arquivos

Crie a pasta `landing-zone/` dentro do bucket:

```bash
aws s3api put-object \
  --bucket nome-do-seu-bucket \
  --key landing-zone/ \
  --region codigo-da-regiao
```

No S3, as pastas são representadas por prefixos nos nomes dos objetos. Neste projeto, `landing-zone/` é o nome escolhido para a área que recebe os arquivos originais.

Confira a criação:

```bash
aws s3 ls s3://nome-do-seu-bucket/ --region codigo-da-regiao
```

O resultado inclui:

```text
PRE landing-zone/
```

`PRE` identifica um prefixo, apresentado como uma pasta.

## 6. Consultar os pacotes CSV publicados pela SQLBI

Os arquivos estão anexados à release `ready-to-use-data` do repositório de origem.

```bash
gh release view ready-to-use-data \
  --repo sql-bi/Contoso-Data-Generator-V2-Data \
  --json assets \
  --jq '.assets[] | select(.name | test("csv"; "i")) | .name'
```

Para esta prática, foi escolhido `csv-100k.7z`. O volume de referência é de aproximadamente 100 mil pedidos, não o total de linhas de todas as tabelas. `.7z` é o formato de compactação do pacote.

## 7. Baixar o pacote no WSL

```bash
gh release download ready-to-use-data \
  --repo sql-bi/Contoso-Data-Generator-V2-Data \
  --pattern 'csv-100k.7z' \
  --dir /tmp/contoso
```

O arquivo fica em `/tmp/contoso/csv-100k.7z`, dentro da pasta temporária `/tmp/contoso` no WSL. Se esse arquivo já existir, o `gh` pode recusar um novo download com o mesmo nome; o arquivo da execução anterior pode ser usado na etapa seguinte.

## 8. Enviar o arquivo original para o S3

Depois que o download terminar com sucesso, execute:

```bash
aws s3 cp /tmp/contoso/csv-100k.7z \
  s3://nome-do-seu-bucket/landing-zone/contoso/csv-100k.7z \
  --region codigo-da-regiao
```

Um novo envio para esse mesmo caminho substitui o objeto atual. Se o bucket tiver versionamento habilitado, aplicam-se as regras de versões do S3.

## 9. Conferir o arquivo no destino

```bash
aws s3 ls s3://nome-do-seu-bucket/landing-zone/contoso/ \
  --human-readable \
  --region codigo-da-regiao
```

`--human-readable` apresenta o tamanho em unidades como KiB e MiB.

Na execução desta prática, a listagem mostrou `csv-100k.7z` com aproximadamente **9,3 MiB**, no destino:

```text
s3://nome-do-seu-bucket/landing-zone/contoso/csv-100k.7z
```

A listagem confirma a presença do arquivo e mostra seu tamanho. O pacote permanece compactado, preservando o arquivo recebido da fonte. A descompactação e a análise dos CSVs ficam para uma próxima etapa.

## Como ler os comandos em várias linhas

A barra invertida `\` no final de uma linha indica que o comando continua na linha seguinte. Copie o bloco inteiro, incluindo essas barras. Elas precisam ser o último caractere da linha, sem espaços depois.

## Erros encontrados durante a prática

| Erro | O que aconteceu e como a prática seguiu |
| --- | --- |
| Sessão AWS expirada | A autenticação foi renovada com `aws login`. |
| `AccessDenied` ao criar o bucket em `us-east-1` | A mensagem indicou uma negação explícita de uma política SCP. Após consultar a região configurada, a criação do bucket funcionou. O erro sozinho não revela a condição exata da política. |
| `NoSuchBucket` ao criar a pasta | O bucket ainda não existia porque a criação anterior havia falhado. A criação do bucket foi concluída antes de repetir a etapa da pasta. Esse passo está descrito na etapa 4. |

## Referências

- [Repositório de origem da SQLBI](https://github.com/sql-bi/Contoso-Data-Generator-V2-Data)
- [Release com os pacotes de dados](https://github.com/sql-bi/Contoso-Data-Generator-V2-Data/releases/tag/ready-to-use-data)
- [Documentação do GitHub CLI](https://cli.github.com/manual/)
- [Documentação do Amazon S3 na AWS CLI](https://docs.aws.amazon.com/cli/latest/reference/s3/)