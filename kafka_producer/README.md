# Credit Card Transaction Simulator

A production-oriented Python simulator that generates realistic credit card transactions and publishes them to a Kafka topic for downstream fraud detection workflows.

## Features

- Generates realistic customer and merchant datasets.
- Simulates spending behavior that is consistent per customer.
- Applies configurable fraud rules and scores.
- Publishes JSON transactions to Confluent Cloud Kafka.
- Logs delivery status, transaction metadata, and runtime statistics.
- Handles keyboard interrupts and graceful shutdown.

## Installation

### 1. Create a virtual environment

```bash
python -m venv .venv
```

### 2. Activate the environment

**On Windows:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**On macOS/Linux:**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## Environment Configuration

Create a `.env` file inside the `kafka_producer` directory and configure your Confluent Cloud Kafka credentials and producer settings.

```env
BOOTSTRAP_SERVERS=your-bootstrap-servers:9092
API_KEY=your_api_key
API_SECRET=your_api_secret
TOPIC_NAME=credit_card_transactions
TRANSACTIONS_PER_SECOND=5
FRAUD_PERCENTAGE=0.08
TOTAL_CUSTOMERS=1000
TOTAL_MERCHANTS=200
RANDOM_SEED=42
```

The application automatically loads these settings from the `.env` file at runtime. The `.env` file is excluded from version control to protect credentials.

## Running the Producers

Run the producer scripts in separate terminals from the `kafka_producer` directory.

**Terminal 1 – Normal transactions**

```bash
python producer_normal.py
```

**Terminal 2 – Fraudulent transactions**

```bash
python producer_fraud_transaction.py
```

The producer applications:

1. Generate customer and merchant datasets if they do not already exist.
2. Generate transaction events using the configured simulation settings.
3. Publish transaction messages to the configured Kafka topic.
4. Log transaction details and delivery information.
5. Handle graceful shutdown when interrupted.

## Example Output

```text
INFO - TXN000001 | Amount=1450.50 | Merchant=Amazon India | Fraud=15 | Reason=NORMAL | Offset=None
INFO - TXN000002 | Amount=9500.00 | Merchant=Delhi Grocers | Fraud=45 | Reason=VELOCITY_FRAUD | Offset=12
```

*Example output illustrating transaction logging and Kafka delivery information.*

## Project Architecture

- [config.py](config.py) – Loads and validates application configuration from `.env`.
- [models.py](models.py) – Defines dataclasses for customers, merchants, transactions, and statistics.
- [customer_generator.py](customer_generator.py) – Generates realistic customer records.
- [merchant_generator.py](merchant_generator.py) – Generates merchant records.
- [transaction_generator.py](transaction_generator.py) – Simulates transaction behavior.
- [fraud_engine.py](fraud_engine.py) – Evaluates fraud conditions and assigns fraud scores.
- [producer_normal.py](producer_normal.py) – Generates and publishes normal transaction events.
- [producer_fraud_transaction.py](producer_fraud_transaction.py) – Generates and publishes fraudulent transaction events.
- [producer_fraud_card.py](producer_fraud_card.py) – Provides the additional fraudulent card producer workflow.
- [consumer.py](consumer.py) – Kafka consumer implementation.
- [utils.py](utils.py) – Contains shared utility functions.

## Folder Explanation

- `data/` – Stores generated customer and merchant CSV files.
- `.env` – Contains local runtime configuration and Kafka credentials. This file should never be committed.
- `requirements.txt` – Lists Python project dependencies.

## Future Enhancements

- Add schema validation using JSON Schema or Pydantic.
- Support multiple Kafka topics for fraud and normal transaction traffic.
- Persist transaction history for replay and testing.
- Add Prometheus metrics for monitoring.