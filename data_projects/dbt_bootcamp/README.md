# Airbnb Data Transformation | dbt & Snowflake

## Objetivo

Configurar um ambiente de transformação de dados utilizando dbt Core e Snowflake, a partir de dados de hospedagens, anfitriões e avaliações do Airbnb. O projeto é desenvolvido como parte do curso *Complete dbt Bootcamp: Zero to Hero*.

## Arquitetura

```mermaid
flowchart LR
    S3[Amazon S3] -->|Ingestão| RAW[Snowflake: RAW]
    RAW -->|Transformações SQL| DEV[Snowflake: DEV]
    GH[GitHub] <-->|Versionamento| IDE[VS Code / WSL]
    IDE --> DBT[dbt Core + Adapter Snowflake]
    DBT -->|Autenticação RSA e instruções SQL| WH[Virtual Warehouse]
    WH -.->|Processamento| RAW
    WH -.->|Materialização| DEV
    DEV -.->|Consumo previsto| P[Preset]
```

O dbt Core organiza e compila as transformações localmente. O Snowflake executa as instruções SQL utilizando o Virtual Warehouse e armazena os resultados. O Preset é a ferramenta de visualização prevista para uma etapa posterior.

## Tecnologias

| Tecnologia | Finalidade |
|---|---|
| VS Code / WSL Ubuntu | Ambiente de desenvolvimento |
| Python 3.10 | Ambiente de execução local |
| dbt Core 1.11.7 | Organização e execução dos modelos de transformação |
| dbt-snowflake 1.11.3 | Integração entre dbt e Snowflake |
| Snowflake | Armazenamento e processamento de dados |
| Amazon S3 | Origem dos arquivos de dados |
| Git / GitHub | Versionamento |
| RSA / OpenSSL | Autenticação por par de chaves |
| Preset | Visualização de dados (prevista) |

## 1. Configuração do ambiente local

O repositório do curso foi disponibilizado em um fork no GitHub e clonado para um workspace dedicado no WSL. Foi criado um ambiente virtual exclusivo para isolar as dependências do projeto.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install dbt-core==1.11.7 dbt-snowflake==1.11.3
dbt --version
```

## 2. Configuração do Snowflake

### Estrutura de armazenamento e processamento

| Recurso | Finalidade |
|---|---|
| AIRBNB | Database principal do projeto |
| AIRBNB.RAW | Armazenamento dos dados brutos |
| AIRBNB.DEV | Destino dos modelos em desenvolvimento |
| COMPUTE_WH | Virtual Warehouse X-Small utilizado para processamento |

A separação entre RAW e DEV preserva os dados de origem e permite realizar transformações em uma camada posterior.

### Ingestão dos dados

Os arquivos disponibilizados no Amazon S3 foram carregados em tabelas nativas do Snowflake utilizando recursos de carregamento como `FILE_FORMAT` e `COPY INTO`.

| Tabela de origem | Registros carregados |
|---|---:|
| RAW_LISTINGS | 17.499 |
| RAW_REVIEWS | 410.284 |
| RAW_HOSTS | 14.111 |

As contagens correspondem à carga inicial do projeto.

## 3. Controle de acesso e autenticação

Foram configurados usuários de serviço e roles específicas para separar as responsabilidades de transformação e consumo dos dados.

| Usuário | Role | Responsabilidade |
|---|---|---|
| DBT | TRANSFORM | Transformação e materialização dos modelos |
| PRESET | REPORTER | Consulta dos dados para visualização |

A autenticação utiliza pares de chaves RSA distintos. As chaves públicas foram cadastradas nos respectivos usuários do Snowflake, enquanto as chaves privadas foram armazenadas fora do repositório.

### Privilégios

O setup do curso concedeu privilégios de utilização do Warehouse e de acesso aos objetos do Snowflake por meio de `GRANT`. A role TRANSFORM recebeu permissões mais abrangentes sobre o Warehouse do que a role REPORTER.

Como referência para ambientes corporativos, a distribuição abaixo representa uma alternativa baseada no princípio do menor privilégio, e não uma alteração já implementada no projeto:

| Recurso | TRANSFORM | REPORTER |
|---|---|---|
| COMPUTE_WH | USAGE | USAGE |
| AIRBNB.RAW | Consulta | Sem acesso |
| AIRBNB.DEV | Consulta, criação e gerenciamento dos próprios objetos | Consulta |

## 4. Configuração do dbt

O arquivo `profiles.yml`, mantido no diretório `~/.dbt/`, define a conexão com o Snowflake. O arquivo `dbt_project.yml`, versionado no repositório, define a organização e as configurações compartilhadas do projeto.

Exemplo sanitizado da configuração de conexão (substituir os placeholders pelos valores do ambiente):

```yaml
<nome_do_perfil>:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: <conta_snowflake>
      user: DBT
      role: TRANSFORM
      warehouse: COMPUTE_WH
      database: AIRBNB
      schema: DEV
      private_key_path: <caminho_da_chave_privada>
      private_key_passphrase: "{{ env_var('DBT_ENV_SECRET_KEY_PASSPHRASE') }}"
      threads: 4
```

O nome do perfil deve corresponder ao parâmetro `profile` do `dbt_project.yml`. O valor de `threads` acima é ilustrativo.

A passphrase é disponibilizada ao dbt por uma variável de ambiente. Para evitar inserir o segredo diretamente no histórico do terminal, uma alternativa no Bash é:

```bash
read -rs -p "Passphrase: " DBT_ENV_SECRET_KEY_PASSPHRASE
export DBT_ENV_SECRET_KEY_PASSPHRASE
printf '\n'
```

A variável permanece disponível na sessão atual e nos seus processos filhos.

## 5. Validação do ambiente

```bash
dbt debug
```

Resultado obtido:

```text
All checks passed!
```

A validação confirmou a configuração e a conexão com o Snowflake. Esse resultado não garante, isoladamente, todos os privilégios necessários à execução dos modelos nem a validade das transformações SQL.

## Decisões técnicas e segurança

- Ambiente virtual dedicado para isolamento de dependências.
- dbt Core local para permitir a utilização de diferentes plataformas por meio de adapters.
- Separação entre dados brutos e dados transformados.
- Separação de responsabilidades por roles e usuários de serviço.
- Chaves privadas e credenciais mantidas fora do repositório.
- Passphrase referenciada por variável de ambiente, sem inclusão do segredo no YAML.
- Warehouse X-Small com atenção às configurações de suspensão e retomada automáticas para controle de consumo.

## Status do projeto

- [x] Configuração do ambiente local
- [x] Configuração do Snowflake
- [x] Ingestão dos dados brutos
- [x] Configuração de usuários, roles e autenticação
- [x] Configuração e validação da conexão dbt
- [ ] Desenvolvimento dos modelos de transformação
- [ ] Implementação de testes e documentação dos modelos
- [ ] Integração e visualização no Preset

## Referências

- [Repositório original do curso](https://github.com/zoltanctoth/complete-dbt-bootcamp-zero-to-hero)
- [Documentação do dbt](https://docs.getdbt.com/)
- [Documentação do Snowflake](https://docs.snowflake.com/)