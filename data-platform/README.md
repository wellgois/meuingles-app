# MeuInglês Data Platform

[![CI](https://github.com/wellgois/meuingles-app/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/wellgois/meuingles-app/actions/workflows/ci.yml)

[Português](README.pt-BR.md) · [App](https://meuingles.wellgois.com) · [Public progress panel](https://meuingles.wellgois.com/evolucao/) (owner's data only)

The data pipeline behind [MeuInglês](../README.md), a spoken-English trainer for data professionals: PostgreSQL → pseudonymized Parquet → Delta Lake → dbt.

> Personal project with a small user base. The table below separates what runs daily from what is tested only in CI.

## 1. Project Overview

Each practice attempt creates scores by word and by phoneme. This pipeline takes that data out of the application database, removes direct identifiers and prepares it for analysis.

| Layer | Status |
|---|---|
| Extraction and pseudonymization | **Runs daily** (cron) |
| Upload to ADLS Gen2 landing | **Runs daily** |
| Public panel | **Live**, rebuilt daily |
| Bronze and silver (Spark + Delta) | Implemented, tested in CI; not deployed to Databricks |
| Gold (dbt) | Implemented, tested in CI on DuckDB; Databricks target not used yet |
| Airflow DAG | Tested in CI, not deployed |

## 2. Business Problem

- Which sounds are hardest for Brazilian learners?
- How long do users take to move up a level?
- Do they come back in the following weeks?
- Which channels bring users who actually practice?
- How much do audio scoring and AI feedback cost per day?

Running these queries on the application database would mix analytics with production and expose personal data.

## 3. Technical Objectives

1. Extract without changing the application database.
2. Keep names, e-mails and free text out of the lake.
3. Make every layer safe to run again.
4. Carry account deletions through to the lake.
5. Stop the pipeline when data is invalid.
6. Test the whole path at no cloud cost.

## 4. Architecture

```mermaid
flowchart LR
  A[(PostgreSQL)] -->|read-only| E[Extractor<br/>Python + pyarrow]
  E -->|pseudonymized Parquet| U[Uploader]
  U --> L[(ADLS Gen2<br/>landing)]
  L -.-> B[(Bronze<br/>Delta)]
  B -.-> S[(Silver<br/>Delta)]
  S -.-> G[Gold<br/>dbt]
  E --> P[Public panel<br/>DuckDB + HTML]
```

Solid lines run daily. Dotted lines run locally and in CI.

## 5. Technology Stack

| Layer | Technology |
|---|---|
| Source | PostgreSQL 16 |
| Extraction | Python 3.12, psycopg, pyarrow |
| Cloud storage | Azure Data Lake Storage Gen2 |
| Processing | PySpark 3.5, Delta Lake |
| Modeling | dbt, DuckDB |
| Orchestration | cron; Airflow DAG tested in CI |
| Delivery | Docker, GitHub Actions |

## 6. Data Flow

1. **Extract.** One read-only, consistent transaction per partition set. Four tables are partitioned by day (`attempts`, `attempt_words`, `attempt_phonemes`, `visits`) and three are snapshots (`users`, `review_items`, `deleted_users`).
2. **Check and write.** Quality rules run first. Files are then replaced atomically, and each run leaves a JSON manifest.
3. **Upload.** Only Parquet files and manifests on an allow-list are sent. Landing files expire after 30 days.
4. **Bronze.** `replaceWhere` rewrites only the date window being loaded.
5. **Silver.** Rows are typed, deduplicated by business key and written with `MERGE`.
6. **Gold.** Six dbt models:

| Model | Question it answers |
|---|---|
| `gold_user_daily_progress` | How much did each user practice, and how well? |
| `gold_phoneme_difficulty` | Which sounds have the lowest scores? |
| `gold_level_progression` | How many days between levels? |
| `gold_funnel_by_source` | Which channels bring active users? |
| `gold_weekly_retention` | Who returns in later weeks? |
| `gold_daily_cost` | What is the estimated daily cost? |

## 7. Repository Structure

```text
extractor/      extraction, pseudonymization, checks and upload
lake/           bronze and silver (Spark + Delta), load into DuckDB
dbt/            gold models, macros and tests
orchestration/  Airflow DAG and the restricted command script
panel/          public panel generator
tests/          extractor, lake, gold, orchestration and panel tests
run_*.sh        entry points used on the server
```

## 8. Installation

Requirements: Python 3.12. Java 17 is needed only for Spark.

```bash
git clone https://github.com/wellgois/meuingles-app
cd meuingles-app/data-platform
pip install -r requirements.txt -r requirements-gold.txt pytest
pip install -r requirements-lake.txt   # Spark and Delta
```

## 9. Configuration

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Source PostgreSQL |
| `PSEUDO_KEY` or `PSEUDO_KEY_FILE` | Pseudonymization key, at least 32 characters |
| `EXTRACT_OUT` | Output folder |
| `LAKE_SAS_URL` or `LAKE_SAS_FILE` | Write-only URL for the storage container |
| `LAKE_PREFIX` | Folder in the container (default: `landing`) |
| `DBT_DUCKDB_PATH` | DuckDB file used by dbt |

Never commit these values.

## 10. Execution

Run each step from `data-platform/`:

```bash
python -m extractor.run --since 2026-10-01 --out ./out
python -m extractor.upload --root ./out --dry-run        # lists files, sends nothing
python -m lake.run --root <lake> --from 2026-10-01 --to 2026-10-31
python -m lake.load_duckdb --silver <lake>/silver --db ./gold.duckdb
(cd dbt && DBT_DUCKDB_PATH=../gold.duckdb dbt build --profiles-dir . --target local)
```

`<lake>` is a folder with the extracted files inside `landing/`. The `run_*.sh` scripts wrap these steps in Docker and use fixed server paths.

## 11. Testing

```bash
pytest -q tests/gold tests/panel   # no database or Java needed
pytest -q tests/lake               # needs Java 17; downloads Delta packages
```

- **Spark and Delta:** 8 tests cover repeated loads, `MERGE`, account deletion and invalid data.
- **dbt:** 17 data tests, plus Python tests that compare results with values worked out by hand.
- **Extractor:** integration tests run against PostgreSQL 16 in CI.
- **Airflow:** tests cover DAG import, task order, retries and allowed commands.
- CI fails if a test that should run is skipped.

## 12. Data Quality

| Stage | Checks |
|---|---|
| Before writing | Scores from 0 to 100, levels from 1 to 5, unique keys, orphan rows, possible e-mails, raw IDs |
| Silver | Ranges, known scoring engines, negative durations, orphan words and phonemes |
| Gold | Required and unique fields, funnel order, valid level progression |

A failed check stops the step.

## 13. Security and Privacy

- User and visitor IDs are replaced using HMAC-SHA256. The key stays on the server.
- Names, e-mails, transcripts and AI feedback are not extracted.
- Deleting an account removes its rows from bronze and silver, and reloading old files does not bring them back.
- The upload URL can write but not read, and it has an expiry date.
- Pseudonymized data is still treated as personal data, so it is not published.

## 14. Results

- Extraction, upload and the public panel run every day.
- Six gold models and 17 dbt tests pass on DuckDB with synthetic data.
- Repeated bronze and silver loads do not duplicate rows, as shown by automated tests.
- The full path runs locally, so development needs no cluster.

Not claimed: large volumes, or a Databricks deployment.

## 15. Challenges

- **The panel stopped for 16 days without an alert (Oct 4–20, 2026).** Its Docker image had been removed from the server. The script now rebuilds the image, and a panel failure sends its own e-mail. Lesson: a failure you tolerate still needs an alert.
- **A dependency update broke the DuckDB loader.** A newer DuckDB rejects a new command while the previous result is still open. The loader now reads the full result before moving on.
- **Two SQL engines.** Only two dbt macros differ between DuckDB and Spark SQL, which keeps the models portable.
- **Cost.** Cron is enough for two daily steps, so Airflow and Databricks stay off until they are needed.

## 16. Future Improvements

- [ ] Run bronze and silver as a Databricks job, with a budget alert.
- [ ] Run dbt with the Databricks target.
- [ ] Pin exact dependency versions.
- [ ] Compare Azure Data Factory with the Airflow DAG using measured results.

---

**Author:** Wellington Gois · [LinkedIn](https://www.linkedin.com/in/wellingtongois) · [GitHub](https://github.com/wellgois)
