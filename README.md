# Currency Exchange Rate Data Pipeline

An automated **serverless data pipeline** that collects real-time currency exchange rate data, stores raw data in a cloud data lake, and processes it into structured tables for analytics.
The system integrates **AWS Lambda, Amazon S3, and Snowflake** to build an end-to-end ETL workflow. Exchange rate data is retrieved from the **Open Exchange Rates API**, saved in Amazon S3 as JSON files, and transformed inside Snowflake to create an analytics-ready dataset.

# Project Overview
This project demonstrates how to design a **cloud-native ETL pipeline** using managed services with minimal infrastructure management.
The pipeline performs the following steps:

1. Retrieves the latest exchange rates from the Open Exchange Rates API  
2. Stores the raw JSON response in an Amazon S3 bucket  
3. Loads the data into Snowflake raw tables  
4. Processes and transforms the data using a Snowflake stored procedure  
5. Produces a clean analytics-ready dataset

This architecture separates **data ingestion, staging, and transformation**, which makes the pipeline easier to scale and maintain.

# Architecture
The pipeline is built using the following cloud services:

### AWS Lambda
Executes the ETL process. The Lambda function calls the API, stores the response in S3, and loads the data into Snowflake.

### Amazon S3
Acts as a **data lake storage layer** where raw exchange rate JSON files are stored in a structured format.

### AWS Secrets Manager
Securely stores Snowflake credentials so they are not exposed in the application code.

### Snowflake
Handles **data storage, transformation, and analytics queries**.

# Data Pipeline Workflow
The pipeline runs through the following sequence:

1. **Amazon EventBridge** triggers the Lambda function on a scheduled interval.
2. The Lambda function calls the **Open Exchange Rates API**.
3. The API response is saved as a JSON file in **Amazon S3**.
4. The same data is inserted into a **Snowflake raw table**.
5. A **Snowflake stored procedure** processes and transforms the raw data.
6. The processed data is merged into a final analytics table.

This workflow allows automated ingestion and transformation of financial data.

# Project Structure
.
├── code/
│ ├── lambda_function.py
│ ├── snowflake_provider.py
│ └── snowflake.sql
│
├── environment-variables.txt
├── roles.txt
├── secret-manager.txt
└── convention.txt


### File Descriptions

**lambda_function.py**  
Contains the main ETL logic executed by AWS Lambda.

**snowflake_provider.py**  
Handles Snowflake database connection and helper utilities.

**snowflake.sql**  
Contains SQL scripts to create databases, schemas, tables, and stored procedures.

**environment-variables.txt**  
Lists the required environment variables used by the Lambda function.

**roles.txt**  
Defines IAM role permissions required for the pipeline.

**secret-manager.txt**  
Provides instructions for configuring AWS Secrets Manager.

**convention.txt**  
Documents naming conventions used across the project.

# Prerequisites

Before running this project, ensure the following tools and accounts are available:

- AWS account with permissions for Lambda, S3, IAM, and EventBridge
- Snowflake account
- Python 3.12 or later
- Open Exchange Rates API key

You can generate an API key from:
https://openexchangerates.org/

# AWS Setup
## 1. Create IAM Role

Create an IAM role for the Lambda function with permissions to access required AWS services.

Recommended permissions:

- AmazonS3FullAccess
- AWSLambdaBasicExecutionRole
- EventBridge access
- CloudWatch Logs access

Attach this role to your Lambda function.

## 2. Configure AWS Secrets Manager

Store Snowflake credentials securely inside Secrets Manager.
Create a secret with the ID:

db/currency-exchange-rate

Example secret structure:

json
{
  "fusion_snowflake": {
    "username": "your_username",
    "password": "your_password",
    "account_name": "your_snowflake_account"
  }
}

## 3. Create Amazon S3 Bucket
Create a bucket where exchange rate JSON files will be stored.
Example bucket name:
s3-currency-exchange-rate-ar

## Snowflake Setup
Run the SQL scripts located in:
code/snowflake.sql

## Database
CURRENCY_DB

## Schema
CURRENCY

## Tables
EXCHANGE_RATES_RAW
EXCHANGE_RATES_STG
EXCHANGE_RATES

## Stored Procedure
SP_EXCHANGE_RATE_LOADING

## Lambda Function Deployment
Create a Lambda function using Python runtime.
Upload the following files to the Lambda environment:
lambda_function.py
snowflake_provider.py

## Environment Variables
Configure the following environment variables inside the Lambda function.

environment=DEV
oer_app_id=YOUR_API_KEY
oer_base_currency=USD
oer_base_url=https://openexchangerates.org/api/latest.json
region_name=us-east-1
s3_bucket_name=s3-currency-exchange-rate-qh
snowflake_db=CURRENCY_DB
snowflake_role=ACCOUNTADMIN
snowflake_wh=COMPUTE_WH

These variables allow the Lambda function to connect to AWS resources and the external API.

## Scheduling the Pipeline
Use Amazon EventBridge to trigger the Lambda function automatically.

## Example schedules:
Every hour
Once per day
Custom cron expressions
This enables automated updates of exchange rate data.

## S3 Data Storage Format
Exchange rate files are stored using a partitioned structure in Amazon S3.
exchange_rates/{year}/{month}/{day}/exchange-rates-{hour}.json

## Example:
exchange_rates/2026/03/12/exchange-rates-14.json

## Data Processing in Snowflake
The pipeline follows a three-layer architecture.
## Raw Layer
Stores the unprocessed API response.
## Table:
EXCHANGE_RATES_RAW

## Staging Layer
Extracts required attributes from the raw data.

## Table:
EXCHANGE_RATES_STG
## Curated Layer
Stores the final structured dataset used for analytics and reporting.
## Table:
EXCHANGE_RATES

## Monitoring and Logging
The pipeline can be monitored using the following services.

### AWS CloudWatch
Used for:
Lambda execution logs
Error tracking
Debugging

### Snowflake Monitoring

Provides insights into:
Query history
Warehouse usage
Data validation
