# CuraNex: Metadata-Driven Healthcare Data Platform (Azure Data Factory)

An end-to-end Azure data platform for a hospital network. It loads data from PostgreSQL and CSV files through landing, bronze, silver and gold layers, logs every table, and emails a status report after each run.

**To add a table from an existing source, add a row to the control table. No new pipeline is needed.**

> Databricks notebooks: [Curanex-adb-repo](https://github.com/YOUR_USERNAME/Curanex-adb-repo)

## Architecture

```mermaid
flowchart LR
  PG[(Neon PostgreSQL)] --> ADF[Azure Data Factory]
  CSV[CSV files in ADLS] --> ADF
  ADF --> L[Landing] --> B[(Bronze)] --> S[(Silver)] --> G[(Gold)]
  G --> D[Dashboard and Genie]
  C[(Azure SQL<br/>config, watermark, audit)] -. controls .-> ADF
  ADF --> E[Logic App email]
```

## Tech stack
Azure Data Factory, Azure Databricks, Delta Lake, Unity Catalog, ADLS Gen2, Azure SQL Database, Key Vault, Logic Apps, GitHub

## Pipelines

| Pipeline | Purpose |
|---|---|
| `PL_MASTER` | Runs both sources in parallel, then gold, then the email |
| `PL_SOURCE_TO_SILVER_MAIN` | Reads the control table and loops over active tables |
| `PL_SOURCE_TO_SILVER_INNER` | Loads one table from source to silver |
| `PL_SILVER_TO_GOLD` | Runs the gold notebook for each gold table |
| `PL_SEND_EMAIL` | Builds and sends the status report |

## Control tables (Azure SQL)

| Table | Purpose |
|---|---|
| `ctrl.table_config` | What to load, from where, and how |
| `ctrl.watermark` | How far each table has been loaded |
| `ctrl.audit_log` | Status, row count and times for every table in every run |

## Data loaded

| Table | Source | Load type |
|---|---|---|
| hospitals | PostgreSQL | Full |
| doctors | PostgreSQL | Full |
| patients | PostgreSQL | Merge (watermark) |
| lab_results | CSV | Append (new files only) |
| insurance_providers | CSV | Full |


## Screenshots

### Master pipeline
![Master pipeline](docs/images/pl_master.png)

### Success email
![Success email](docs/images/email_success.png)

### Failure email
![Failure email](docs/images/email_failed.png)

### Watermark test
![Watermark test](docs/images/watermark_test.png)
