DATA ENGINEERING ZOOMCAMP: KESTRA MODULE
This project contains the orchestration logic for the NYC Taxi Data pipeline. It covers local ETL into PostgreSQL and cloud-scale ELT into Google Cloud Platform (GCS & BigQuery).

🚀 INFRASTRUCTURE SETUP
1. DOCKER ENVIRONMENT
The stack is managed via docker-compose.yaml. It includes:

KESTRA: The core orchestrator (Standalone server).

POSTGRES (INTERNAL): Stores Kestra metadata and Key-Value (KV) pairs.

POSTGRES (DATA WAREHOUSE): Local destination for taxi data (Mapped to Port 5433).

PGADMIN: Web GUI for managing PostgreSQL (Mapped to Port 8089).

2. GOOGLE CLOUD CONFIGURATION
To connect Kestra to GCP securely:

SERVICE ACCOUNT KEYS: JSON keys are flattened and Base64 encoded.

SECRETS: Managed via a .env_encoded file to handle multi-line JSON strings.

ACCESS: Referenced within Kestra flows using the {{ secret('GCP_CREDS') }} expression.

📂 PROJECT STRUCTURE: THE FLOWS
📍 LOCAL DEVELOPMENT (PHASE 1)
01_hello_world.yaml: Basic connection test.

02_python.yaml: Running Python scripts within Kestra tasks.

03_getting_started_data.yaml: Introduction to basic pipeline patterns.

04_postgres_taxi.yaml: Ingests NYC Taxi CSVs into local Postgres.

05_postgres_taxi_scheduled.yaml: Automates Postgres ingestion with Cron triggers.

☁️ GOOGLE CLOUD INTEGRATION (PHASE 2)
06_gcp_ELT.yaml: Setup flow for GCS Buckets and BigQuery Datasets.

08_gcp_taxi.yaml: The primary Cloud Pipeline (Extract -> GCS -> BigQuery).

EXTRACT: Downloads from GitHub.

STAGING: Uses External Tables and Temp Tables for cleaning.

WAREHOUSE: Performs a MERGE into partitioned production tables.

09_gcp_taxi_scheduled.yaml: Fully automated GCP pipeline with Scheduled Triggers.

🛠️ KEY CONCEPTS LEARNED
IDEMPOTENCY: Ensuring flows can be re-run safely using MERGE and ifExists: SKIP.

DATA PARTITIONING: Optimizing BigQuery performance by slicing tables by Date.

SECRETS MANAGEMENT: Handling sensitive GCP JSON Keys via Base64 environment variables.

BACKFILLING: Re-running historical data using Kestra’s Trigger Date simulation.

🚦 HOW TO RUN
START CONTAINERS:

Bash
docker-compose up -d
INITIALIZE GCP:
Execute 06_gcp_ELT.yaml to create your cloud infrastructure.

RUN PIPELINES:
Select 08_gcp_taxi.yaml, click Execute, and pick a taxi type and date.