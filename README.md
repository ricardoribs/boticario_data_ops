# Beauty Retail Data Lakehouse

An end-to-end data engineering demonstration for retail order analytics, built with Apache Airflow, MinIO, PostgreSQL, and dbt Core.

This is an independent portfolio project inspired by beauty retail operations. It is not affiliated with or endorsed by Grupo Boticário.

## Executive Summary

The project orchestrates a compact ELT workflow that creates a fixed set of seven sample orders, stores the raw CSV in MinIO, loads the records into PostgreSQL, and builds an analytical table with dbt.

The resulting model adds an order value category and a logistics issue flag. The repository demonstrates local orchestration and data modeling; it does not connect to live retail systems, external APIs, or a production data lake.

## Architecture

```mermaid
flowchart LR
    A[Airflow DAG] --> B[Generate 7 sample orders]
    B --> C[CSV file]
    C --> D[(MinIO landing-zone bucket)]
    D --> E[(PostgreSQL vendas_bronze table)]
    E --> F[dbt transformation]
    F --> G[(PostgreSQL vendas_analiticas table)]
```

Airflow runs the tasks in this order:

1. `gerar_dados` creates the sample order data and writes `/tmp/vendas_perfumaria.csv`.
2. `upload_minio` uploads the CSV to the `landing-zone` bucket as `vendas_perfumaria.csv`.
3. `ingestao_postgres` reads the object from MinIO and replaces the `vendas_bronze` table in PostgreSQL.
4. `transformacao_dbt` runs the dbt project and materializes the `vendas_analiticas` model as a table.

The DAG ID is `03_pipeline_boticario_final`. It has no schedule and is created in a paused state by the current Compose configuration, so it must be unpaused and triggered in Airflow.

## Analytical Rules

The dbt model in `dags/transformacao_dbt/models/vendas_analiticas.sql` applies two rules:

- `classe_pedido`: orders above 200 are `Premium`; orders above 150 are `Padrão`; all remaining orders are `Básico`.
- `teve_problema`: set to `true` when `status_entrega` is `Atrasado` or `Cancelado`; otherwise `false`.

The current sample has seven fixed orders in the `Perfumaria` category. It is illustrative data, not a representative retail dataset.

## Technology Stack

- Apache Airflow 2.9.1 for workflow orchestration
- MinIO for S3-compatible object storage
- PostgreSQL 13 for the raw and analytical tables
- dbt Core 1.7.10 with the PostgreSQL adapter
- Python and pandas for sample data generation and ingestion
- Docker Compose for the local environment

## Repository Structure

```text
boticario_data_ops/
|-- dags/pipeline_ingestao.py
|-- dags/transformacao_dbt/
|   |-- dbt_project.yml
|   |-- profiles.yml
|   `-- models/vendas_analiticas.sql
|-- docker-compose.yaml
|-- Dockerfile
|-- requirements.txt
|-- airflow_graph.png.PNG
|-- resultado_final.png.PNG
`-- README.md
```

## Run Locally

### Requirements

- Git
- Docker Engine with the Docker Compose plugin, or Docker Desktop with Compose enabled
- Local ports `5432`, `8080`, `9000`, and `9001` available

Clone the repository and start the services:

```bash
git clone https://github.com/ricardoribs/boticario_data_ops.git
cd boticario_data_ops
docker compose up --build -d
```

### Service Access

| Service | URL | Local demonstration credentials |
| --- | --- | --- |
| Airflow | [http://localhost:8080](http://localhost:8080) | `airflow` / `airflow` |
| MinIO Console | [http://localhost:9001](http://localhost:9001) | `minioadmin` / `minioadmin` |
| MinIO API | `http://localhost:9000` | Used by the pipeline |
| PostgreSQL | `localhost:5432` | Database `airflow`, user `airflow`, password `airflow` |

### Configure the Airflow PostgreSQL Connection

The DAG uses the Airflow connection ID `airflow_db`. The Compose file does not define this connection. In the Airflow UI, open **Admin > Connections** and add:

| Field | Value |
| --- | --- |
| Connection Id | `airflow_db` |
| Connection Type | `Postgres` |
| Host | `postgres` |
| Database | `airflow` |
| Username | `airflow` |
| Password | `airflow` |
| Port | `5432` |

### Run the DAG

In the Airflow UI, unpause `03_pipeline_boticario_final` and select **Trigger DAG**. After the run succeeds, query the analytical table with:

```bash
docker compose exec postgres psql -U airflow -d airflow -c "SELECT classe_pedido, teve_problema, COUNT(*) FROM vendas_analiticas GROUP BY classe_pedido, teve_problema ORDER BY classe_pedido, teve_problema;"
```

The DAG replaces the MinIO object and the PostgreSQL tables on each run.

### Stop the Services

Stop the containers and retain their named volumes:

```bash
docker compose down
```

To also delete the local PostgreSQL and MinIO volumes and their stored data:

```bash
docker compose down -v
```

## Demonstration Screenshots

### Airflow Pipeline

![Airflow pipeline graph](airflow_graph.png.PNG)

### Analytical Result

![Sample analytical result](resultado_final.png.PNG)

## Scope and Operational Notes

- The order data is a small, fixed sample generated in code. No live business or customer data source is integrated.
- MinIO, PostgreSQL, Airflow, and dbt run in a local Docker Compose environment; no cloud deployment is configured.
- The Compose setup uses default demonstration credentials and exposes service ports on the host. Do not use these credentials with sensitive data or expose the services to an untrusted network.
- The Airflow metadata database and pipeline tables share the same PostgreSQL service and database in this demonstration.
- The repository does not include automated tests or a GitHub Actions CI/CD workflow.