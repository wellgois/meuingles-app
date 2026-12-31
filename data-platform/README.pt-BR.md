# Plataforma de Dados do MeuInglês

[![CI](https://github.com/wellgois/meuingles-app/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/wellgois/meuingles-app/actions/workflows/ci.yml)

[English](README.md) · [App](https://meuingles.wellgois.com) · [Painel público de evolução](https://meuingles.wellgois.com/evolucao/) (somente dados do dono)

O pipeline de dados do [MeuInglês](../README.pt-BR.md), um treinador de inglês falado para profissionais de dados: PostgreSQL → Parquet pseudonimizado → Delta Lake → dbt.

> Projeto pessoal com base pequena de usuários. A tabela abaixo separa o que roda todo dia do que é testado apenas no CI.

## 1. Visão geral

Cada tentativa de treino gera notas por palavra e por fonema. Este pipeline retira esses dados do banco da aplicação, remove os identificadores diretos e os prepara para análise.

| Camada | Situação |
|---|---|
| Extração e pseudonimização | **Roda todo dia** (cron) |
| Envio para a landing no ADLS Gen2 | **Roda todo dia** |
| Painel público | **No ar**, refeito todo dia |
| Bronze e silver (Spark + Delta) | Implementadas e testadas no CI; não implantadas no Databricks |
| Gold (dbt) | Implementada e testada no CI com DuckDB; destino Databricks ainda não usado |
| DAG do Airflow | Testada no CI, não implantada |

## 2. Problema de negócio

- Quais sons são mais difíceis para brasileiros?
- Quanto tempo os usuários levam para subir de nível?
- Eles voltam nas semanas seguintes?
- Quais canais trazem usuários que de fato treinam?
- Quanto custam por dia a avaliação de áudio e o feedback de IA?

Rodar essas consultas no banco da aplicação misturaria análise com produção e exporia dados pessoais.

## 3. Objetivos técnicos

1. Extrair sem alterar o banco da aplicação.
2. Manter nomes, e-mails e texto livre fora do lake.
3. Permitir que cada camada seja reexecutada com segurança.
4. Levar a exclusão de contas até o lake.
5. Parar o pipeline quando houver dado inválido.
6. Testar o caminho inteiro sem custo de nuvem.

## 4. Arquitetura

```mermaid
flowchart LR
  A[(PostgreSQL)] -->|somente leitura| E[Extrator<br/>Python + pyarrow]
  E -->|Parquet pseudonimizado| U[Envio]
  U --> L[(ADLS Gen2<br/>landing)]
  L -.-> B[(Bronze<br/>Delta)]
  B -.-> S[(Silver<br/>Delta)]
  S -.-> G[Gold<br/>dbt]
  E --> P[Painel público<br/>DuckDB + HTML]
```

As linhas contínuas rodam todo dia. As pontilhadas rodam localmente e no CI.

## 5. Tecnologias

| Camada | Tecnologia |
|---|---|
| Origem | PostgreSQL 16 |
| Extração | Python 3.12, psycopg, pyarrow |
| Armazenamento em nuvem | Azure Data Lake Storage Gen2 |
| Processamento | PySpark 3.5, Delta Lake |
| Modelagem | dbt, DuckDB |
| Orquestração | cron; DAG do Airflow testada no CI |
| Entrega | Docker, GitHub Actions |

## 6. Fluxo de dados

1. **Extração.** Uma transação consistente e somente leitura por conjunto de partições. Quatro tabelas são particionadas por dia (`attempts`, `attempt_words`, `attempt_phonemes`, `visits`) e três são fotografias (`users`, `review_items`, `deleted_users`).
2. **Checagem e gravação.** As regras de qualidade rodam primeiro. Depois os arquivos são trocados de forma atômica, e cada execução deixa um manifesto JSON.
3. **Envio.** Só vão arquivos Parquet e manifestos de uma lista de permissão. Os arquivos da landing expiram em 30 dias.
4. **Bronze.** O `replaceWhere` regrava somente a janela de datas em carga.
5. **Silver.** As linhas são tipadas, deduplicadas pela chave de negócio e gravadas com `MERGE`.
6. **Gold.** Seis modelos dbt:

| Modelo | Pergunta que responde |
|---|---|
| `gold_user_daily_progress` | Quanto cada usuário treinou, e com que resultado? |
| `gold_phoneme_difficulty` | Quais sons têm as notas mais baixas? |
| `gold_level_progression` | Quantos dias entre um nível e outro? |
| `gold_funnel_by_source` | Quais canais trazem usuários ativos? |
| `gold_weekly_retention` | Quem volta nas semanas seguintes? |
| `gold_daily_cost` | Qual é o custo diário estimado? |

## 7. Estrutura do repositório

```text
extractor/      extração, pseudonimização, checagens e envio
lake/           bronze e silver (Spark + Delta), carga no DuckDB
dbt/            modelos gold, macros e testes
orchestration/  DAG do Airflow e script de comandos permitidos
panel/          gerador do painel público
tests/          testes do extrator, lake, gold, orquestração e painel
run_*.sh        pontos de entrada usados no servidor
```

## 8. Instalação

Requisitos: Python 3.12. O Java 17 só é necessário para o Spark.

```bash
git clone https://github.com/wellgois/meuingles-app
cd meuingles-app/data-platform
pip install -r requirements.txt -r requirements-gold.txt pytest
pip install -r requirements-lake.txt   # Spark e Delta
```

## 9. Configuração

| Variável | Finalidade |
|---|---|
| `DATABASE_URL` | PostgreSQL de origem |
| `PSEUDO_KEY` ou `PSEUDO_KEY_FILE` | Chave de pseudonimização, com no mínimo 32 caracteres |
| `EXTRACT_OUT` | Pasta de saída |
| `LAKE_SAS_URL` ou `LAKE_SAS_FILE` | URL do contêiner, somente para escrita |
| `LAKE_PREFIX` | Pasta no contêiner (padrão: `landing`) |
| `DBT_DUCKDB_PATH` | Arquivo DuckDB usado pelo dbt |

Nunca faça commit desses valores.

## 10. Execução

Rode cada etapa a partir de `data-platform/`:

```bash
python -m extractor.run --since 2026-10-01 --out ./out
python -m extractor.upload --root ./out --dry-run        # lista os arquivos, não envia nada
python -m lake.run --root <lake> --from 2026-10-01 --to 2026-10-31
python -m lake.load_duckdb --silver <lake>/silver --db ./gold.duckdb
(cd dbt && DBT_DUCKDB_PATH=../gold.duckdb dbt build --profiles-dir . --target local)
```

`<lake>` é uma pasta com os arquivos extraídos dentro de `landing/`. Os scripts `run_*.sh` executam essas etapas em Docker e usam caminhos fixos do servidor.

## 11. Testes

```bash
pytest -q tests/gold tests/panel   # não precisa de banco nem de Java
pytest -q tests/lake               # precisa do Java 17; baixa os pacotes do Delta
```

- **Spark e Delta:** 8 testes cobrem cargas repetidas, `MERGE`, exclusão de conta e dados inválidos.
- **dbt:** 17 testes de dados, além de testes em Python que comparam os resultados com valores calculados à mão.
- **Extrator:** os testes de integração rodam no CI com PostgreSQL 16.
- **Airflow:** os testes cobrem importação da DAG, ordem das tarefas, novas tentativas e comandos permitidos.
- O CI falha se um teste que deveria rodar for ignorado.

## 12. Qualidade de dados

| Etapa | Checagens |
|---|---|
| Antes de gravar | Notas de 0 a 100, níveis de 1 a 5, chaves únicas, linhas órfãs, possíveis e-mails, IDs crus |
| Silver | Faixas de valores, mecanismos de avaliação conhecidos, durações negativas, palavras e fonemas órfãos |
| Gold | Campos obrigatórios e únicos, ordem do funil, progressão de nível válida |

Uma checagem reprovada interrompe a etapa.

## 13. Segurança e privacidade

- Os IDs de usuários e visitantes são substituídos com HMAC-SHA256. A chave fica só no servidor.
- Nomes, e-mails, transcrições e feedback de IA não são extraídos.
- Excluir uma conta remove suas linhas do bronze e do silver, e recarregar arquivos antigos não as traz de volta.
- A URL de envio permite escrever, mas não ler, e tem data de validade.
- Dados pseudonimizados continuam sendo tratados como dados pessoais, por isso não são publicados.

## 14. Resultados

- A extração, o envio e o painel público rodam todos os dias.
- Seis modelos gold e 17 testes dbt passam no DuckDB com dados sintéticos.
- Cargas repetidas em bronze e silver não duplicam linhas, como mostram os testes automatizados.
- O caminho completo roda localmente, então o desenvolvimento dispensa cluster.

O projeto não afirma ter grandes volumes nem implantação no Databricks.

## 15. Desafios

- **O painel ficou parado 16 dias sem alerta (4 a 20/10/2026).** A imagem Docker dele tinha sido removida do servidor. O script agora reconstrói a imagem, e uma falha do painel envia um e-mail próprio. Lição: falha tolerada também precisa de alerta.
- **Uma atualização de dependência quebrou a carga no DuckDB.** Uma versão mais nova recusa um novo comando enquanto o resultado anterior está aberto. A carga agora lê o resultado inteiro antes de seguir.
- **Dois motores SQL.** Apenas duas macros do dbt mudam entre DuckDB e Spark SQL, o que mantém os modelos portáveis.
- **Custo.** O cron basta para duas etapas diárias, então Airflow e Databricks ficam desligados até serem necessários.

## 16. Melhorias futuras

- [ ] Rodar bronze e silver como job no Databricks, com alerta de orçamento.
- [ ] Rodar o dbt com o destino Databricks.
- [ ] Fixar as versões exatas das dependências.
- [ ] Comparar o Azure Data Factory com a DAG do Airflow usando resultados medidos.

---

**Autor:** Wellington Gois · [LinkedIn](https://www.linkedin.com/in/wellingtongois) · [GitHub](https://github.com/wellgois)
