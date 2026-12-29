# CuraNex: Metadata-Driven Healthcare Data Platform (Azure Data Factory)

An end-to-end Azure data platform for a hospital network. It loads data from PostgreSQL and CSV files through landing, bronze, silver and gold layers, logs every table, and emails a status report after each run.

**To add a table from an existing source, add a row to the control table. No new pipeline is needed.**

> Databricks notebooks: [Curanex-adb-repo](https://github.com/YOUR_USERNAME/Curanex-adb-repo)
> Demo video: ADD_LINK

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

## What I improved
This project started from a tutorial. I then reviewed the design and made these changes:

1. **Fixed possible data loss in incremental loads.** The watermark was saved when the load ended, so changes made during the load could be missed. It is now captured before the read and used as the upper limit of the query. In a test run, this closed a gap of 2 min 27 sec.
2. **Fixed a silent failure in alerting.** A wrong filter made the status email always report SUCCESS.
3. **Redesigned the status email.** It now shows table names, layer, row counts, local time and duration.

## Screenshots

### Master pipeline
![Master pipeline](docs/images/pl_master.png)

### Success email
![Success email](docs/images/email_success.png)

### Failure email
![Failure email](docs/images/email_failed.png)

### Watermark test
![Watermark test](docs/images/watermark_test.png)

## How to run
1. Create the Azure resources, and the control tables in Azure SQL.
2. Store the PostgreSQL password, SQL password and Databricks token in Key Vault.
3. Connect Data Factory to this repository and update the linked services.
4. Import the notebooks from the Databricks repository.
5. Publish, then trigger `PL_MASTER`.

## Credits
Based on a project by Narender Kumar ([Data Beli](https://youtu.be/MFK7M9RS85I)). The improvements above are my own work. All data is sample data.
