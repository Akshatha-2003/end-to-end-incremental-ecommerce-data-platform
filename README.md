
# End-to-End Incremental E-Commerce Data Platform

An end-to-end data engineering project built using the Brazilian Olist e-commerce dataset.

## Architecture

MySQL Source → Python Incremental Extraction → Bronze Parquet → PySpark Silver → Data Quality Validation → MySQL Data Warehouse → dbt Analytics → Metabase Dashboard

Apache Airflow orchestrates the incremental pipeline.

## Technology Stack

- Python and Pandas
- MySQL
- Apache Spark / PySpark
- Apache Airflow
- dbt
- Great Expectations
- Docker and GitHub Actions
- Metabase
- SQL performance optimisation

## Key Features

- Incremental extraction with watermarks
- Deterministic source data change simulation
- Bronze and Silver processing layers
- Data quality validation and quarantine
- SCD Type 1 and Type 2 warehouse dimensions
- dbt transformations and tests
- Airflow orchestration
- Performance benchmarking
- Docker-based unit testing and CI

## Testing

Run local unit tests:

```bash
python -m pytest -q
```

Run MySQL integration tests:

```bash
python -m pytest -m integration -q
```

Run Docker unit tests:

```bash
docker compose run --rm ci-tests
```

## Dataset

Brazilian E-Commerce Public Dataset by Olist.

Dataset attribution and licensing details are documented in `docs/dataset_notes.md`.

## Project Status

Local pipeline implementation and validation completed. Cloud deployment and further documentation are separate extensions.
