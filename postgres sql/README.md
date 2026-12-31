# PostgreSQL – Customer Data Management

## Overview

This component uses PostgreSQL (hosted on Neon) to store and manage customer profile and transaction-related reference data for the FinGuard fraud detection project.

It includes SQL scripts for initializing the customer table with historical records and applying incremental customer changes.

## Database Structure

The `customers` table stores customer information, including:

- Customer identification and personal profile details
- Location and account information
- Annual income and customer segment
- Risk score and transaction limit
- Preferred spending range and location
- Trusted device identifier
- Card type and card number
- Email and record update timestamp

## SQL Scripts

### 1. `customers_historic.sql`

Initializes the customer table and loads the historical customer dataset.

Operations:
- Begins a database transaction.
- Drops the existing `customers` table, if present.
- Creates the `customers` table with customer profile and risk-related columns.
- Inserts the historical customer records.
- Commits the transaction.

**Note:** This script recreates the table, so running it again removes the existing customer data before reloading the historical dataset.

### 2. `customers_incremental.sql`

Applies incremental changes to the customer dataset.

Operations:
- Inserts two new customer records.
- Updates an existing customer's annual income, risk score, city, and state.
- Refreshes the `update_timestamp`.
- Commits the transaction.

## Execution Order

Run the scripts in the following order:

1. Execute `customers_historic.sql` to create and populate the customer table.
2. Execute `customers_incremental.sql` to insert new customers and update an existing customer.

## Database Configuration

The database is hosted on Neon PostgreSQL.

Configure the PostgreSQL connection securely in your database client or application. Do not commit database connection strings, passwords, or other credentials to GitHub.

**Email Placeholder Configuration:** Before executing the SQL scripts, replace every occurrence of `your_email@gmail.com` with your own email address if you want to use your email for the sample customer records.

## Data Security

- Use synthetic customer and card data for development and demonstrations.
- Keep actual customer information and payment-card data out of the repository.
- Store database credentials outside source code.
- Replace email placeholders with your own email address only in your local copy. Do not commit personal email addresses to the public repository.

## Technologies

- PostgreSQL
- Neon
- SQL
- Git and GitHub