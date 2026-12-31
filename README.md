# FinGuard – Real-Time Credit Card Fraud Detection Pipeline

FinGuard is an end-to-end data engineering project that simulates credit card transactions, streams transaction events through Apache Kafka, and processes them using Databricks and PySpark to identify potentially fraudulent activity.

The project demonstrates a real-time data pipeline integrating Python, Apache Kafka, Databricks, Spark Structured Streaming, Delta Lake, and PostgreSQL.

It implements transaction generation, streaming ingestion, fraud detection, data processing, and automated email notifications using a Medallion Architecture.

## Architecture

FinGuard follows a real-time event-driven data pipeline architecture.

```text
          Python Transaction Simulator
                    |
                    v
              Apache Kafka
             (Confluent Cloud)
                    |
                    v
       Databricks Structured Streaming
                    |
                    v
             Bronze Layer
          (Raw Transactions)
                    |
                    v
             Silver Layer
       (Cleansing and Transformation)
                    |
                    v
              Gold Layer
        (Fraud Detection / Analytics)
                    |
             +------+------+
             |             |
             v             v
         PostgreSQL    Email Alerts
       (Data Storage)  (Notifications)
```

### Architecture Components

1. **Python Transaction Simulator:** Generates realistic credit card transactions and simulates potentially fraudulent activity.
2. **Apache Kafka:** Publishes transaction events to Kafka topics for real-time consumption.
3. **Databricks Structured Streaming:** Ingests and processes streaming transaction events.
4. **Bronze Layer:** Stores raw incoming transaction data.
5. **Silver Layer:** Performs data cleansing, validation, and transformation.
6. **Gold Layer:** Supports fraud detection and analytical use cases.
7. **PostgreSQL:** Provides relational storage for project data.
8. **Email Notifications:** Sends automated alerts for qualifying fraud-related events.

### Development Environment

All data processing, streaming workflows, fraud detection logic, and notification workflows were developed and executed in **Databricks** using Python, PySpark, and Spark Structured Streaming.

The Kafka producer applications were developed separately in Python, while customer data management is handled through SQL scripts on **Neon PostgreSQL**.

### PostgreSQL and Databricks Integration

Customer profile and reference data is stored in Neon PostgreSQL. Databricks connects to Neon PostgreSQL and reads the customer table to make customer information available for downstream data processing and fraud detection workflows.

Historical customer data initialization and incremental customer updates are managed through PostgreSQL SQL scripts.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Streaming Platform | Apache Kafka, Confluent Cloud |
| Big Data Processing | Apache Spark, PySpark |
| Cloud Data Platform | Databricks |
| Data Storage | Delta Lake, Neon PostgreSQL |
| Data Processing | Spark Structured Streaming, Databricks Auto Loader |
| Data Architecture | Medallion Architecture (Bronze, Silver, Gold) |
| Database Language | SQL |
| Notifications | Automated Email Alerts |
| Version Control | Git, GitHub |

## Project Structure

```text
finguard_project/
│
├── README.md
│
├── databricks_notebooks_and_pipelines/
│   ├── 01_kafka_streaming_test.py
│   ├── 02_Setup_Secret_Scope.py
│   ├── 03_Send_Email.py
│   ├── 04_AutoLoader_test.py
│   ├── Bronze/
│   ├── Silver/
│   ├── Gold/
│   └── fraud_watchlist_generator/
│
├── kafka_producer/
│   ├── README.md
│   ├── config.py
│   ├── consumer.py
│   ├── customer_generator.py
│   ├── merchant_generator.py
│   ├── fraud_engine.py
│   ├── transaction_generator.py
│   └── producer scripts
│
├── postgres sql/
│   ├── README.md
│   └── PostgreSQL scripts
│
└── .gitignore
```

## End-to-End Data Flow

The FinGuard pipeline processes simulated credit card transactions through the following stages:

### 1. Transaction Generation
- Python generates synthetic customer, merchant, and credit card transaction data.
- Transaction behavior is simulated using configurable parameters.
- Fraud scenarios are introduced using predefined fraud rules and scoring logic.

### 2. Kafka Streaming
- Generated transactions are serialized into JSON messages.
- Apache Kafka (Confluent Cloud) acts as the event streaming platform.
- Transaction events are published to Kafka topics for downstream consumption.

### 3. Streaming Ingestion
- Databricks consumes transaction events using Spark Structured Streaming.
- Databricks Auto Loader is used for incremental file-based ingestion of JSON data.
- Incoming records are processed for downstream storage and transformation.

### 4. Bronze Layer – Raw Data
- Captures incoming transaction data.
- Preserves raw transaction records for traceability and further processing.

### 5. Silver Layer – Data Transformation
- Performs data cleansing and validation.
- Applies transformation logic to prepare reliable transaction data.
- Supports downstream fraud detection processing.

### 6. Gold Layer – Fraud Detection and Analytics
- Processes curated transaction data for fraud-related analysis.
- Applies fraud detection logic and identifies suspicious transaction activity.
- Produces data for downstream reporting and alerting workflows.

### 7. PostgreSQL – Customer Data Management

- Uses Neon PostgreSQL as the relational database platform.
- Creates and populates a customer table using historical customer records.
- Applies incremental SQL operations to insert new customers and update existing customer information.
- Maintains customer attributes such as risk score, spending preferences, trusted device information, and transaction limits.
- Uses SQL transactions to group database operations.

### 8. Automated Email Notifications
- Generates email notifications for qualifying fraud-related events.
- Provides alerts to support timely investigation of suspicious transactions.

## Key Features

- **Realistic Transaction Simulation:** Generates synthetic customers, merchants, and credit card transactions using Python.
- **Fraud Scenario Simulation:** Introduces suspicious transaction patterns using configurable fraud rules and scoring logic.
- **Real-Time Event Streaming:** Publishes transaction events to Confluent Cloud Kafka topics.
- **Streaming Data Ingestion:** Processes incoming Kafka events using Databricks and Spark Structured Streaming.
- **Incremental File Ingestion:** Uses Databricks Auto Loader to process incoming JSON files.
- **Medallion Architecture:** Organizes data processing into Bronze, Silver, and Gold layers.
- **Data Quality and Transformation:** Applies validation, cleansing, and transformation logic.
- **Fraud Watchlist Processing:** Generates and processes fraud watchlist data.
- **Automated Fraud Alerts:** Sends email notifications for qualifying fraud-related events.
- **Relational Database Operations:** Uses Neon PostgreSQL and SQL scripts for database operations.
- **Secure Configuration:** Uses environment variables and Databricks secret scopes to manage credentials.
- **Version Control:** Maintains project code using Git and GitHub.

## Setup and Configuration

### Prerequisites

Make sure the following tools and services are available:

- Python 3.x
- Apache Kafka / Confluent Cloud account
- Databricks workspace
- Neon PostgreSQL account
- Git
- Required Python libraries

### Configuration

**Kafka Producer**

1. Navigate to the `kafka_producer/` directory.
2. Install the required Python dependencies.
3. Create a `.env` file using the provided configuration structure.
4. Add the required Kafka connection details and producer settings.
5. Keep actual credentials out of GitHub.

**Databricks**

1. Import the notebooks from `databricks_notebooks_and_pipelines/` into your Databricks workspace.
2. Configure the required Databricks secret scope.
3. Store Kafka and email credentials securely using Databricks secrets.
4. Configure the required storage paths and volumes.

**Neon PostgreSQL**

1. Create or access your Neon PostgreSQL database.
2. Configure the database connection securely.
3. Execute the SQL scripts from the `postgres sql/` directory as required.

## Component Documentation

Detailed documentation for individual components:

- [Kafka Producer](kafka_producer/README.md) – Installation, configuration, and execution instructions.
- [PostgreSQL](postgres%20sql/README.md) – Customer database structure and SQL operations.

## Running Databricks Notebooks and Pipelines

1. Import the notebooks from `databricks_notebooks_and_pipelines/` into your Databricks workspace.
2. Configure the required secret scope (`finguard-scope`) with Kafka and email credentials.
3. Configure the required Unity Catalog volumes and storage paths.

### Kafka Streaming Ingestion

Run `01_kafka_streaming_test.py` to test Kafka connectivity and ingest transaction events using Spark Structured Streaming. The notebook demonstrates reading Kafka messages and writing them to Bronze Delta tables with checkpointing.

### Auto Loader Ingestion

Run `04_AutoLoader_test.py` to demonstrate incremental ingestion of JSON files from a Unity Catalog volume using Databricks Auto Loader.

### Medallion Architecture

The Bronze, Silver, and Gold directories contain notebooks and workflows for the different stages of transaction processing, transformation, and fraud analytics.

### Email Notifications

The email notification notebooks demonstrate sending alerts for qualifying fraud-related events using credentials stored in Databricks secrets.

**Note:** The Kafka streaming and Auto Loader notebooks are test ingestion workflows. They demonstrate separate ingestion approaches and should not be interpreted as one fully automated production pipeline.