<div align="center">

<h1>💱 Real-Time Currency Exchange Rate Pipeline</h1>

<p>
<b>Serverless data engineering pipeline for fetching live currency exchange rates, storing raw JSON in AWS S3, and loading analytics-ready data into Snowflake.</b>
</p>

<p>
<img src="https://img.shields.io/badge/AWS%20Lambda-Serverless-orange">
<img src="https://img.shields.io/badge/EventBridge-Scheduler-purple">
<img src="https://img.shields.io/badge/AWS%20S3-Raw%20Storage-green">
<img src="https://img.shields.io/badge/Snowflake-Data%20Warehouse-29B5E8">
<img src="https://img.shields.io/badge/Python-3.11-blue">
<img src="https://img.shields.io/badge/API-OpenExchangeRates-lightgrey">
</p>

</div>

---

## 📌 Project Overview

This project implements a real-time currency exchange rate data pipeline using **AWS Lambda**, **Amazon EventBridge**, **AWS S3**, **AWS Secrets Manager**, and **Snowflake**.

The pipeline fetches live exchange rate data from the **OpenExchangeRates API**, stores the raw API response in **Amazon S3**, and loads the data into **Snowflake** using a stored procedure. Snowflake then processes the JSON response through a simple warehouse pattern:

```text
RAW → STAGING → FINAL TABLE
```

This project is useful for learning serverless ingestion, API-based data pipelines, cloud storage, Snowflake loading, JSON flattening, and idempotent warehouse inserts.

---

## 🎯 Objectives

- Fetch live exchange rate data from an external API
- Automate execution using AWS EventBridge
- Run the pipeline serverlessly using AWS Lambda
- Store raw JSON responses in Amazon S3
- Secure Snowflake credentials using AWS Secrets Manager
- Load API response data into Snowflake
- Flatten JSON currency rates into tabular format
- Avoid duplicate inserts using Snowflake `MERGE`
- Maintain a clean cloud data engineering project structure

---

## 🏗️ Architecture Overview

```text
OpenExchangeRates API
        │
        ▼
AWS EventBridge
Hourly Schedule
        │
        ▼
AWS Lambda
Python 3.11
        │
        ├──► AWS Secrets Manager
        │       └── Snowflake Credentials
        │
        ├──► AWS S3
        │       └── exchange_rates/YYYY/MM/DD/exchange-rates-HH.json
        │
        └──► Snowflake Stored Procedure
                └── SP_EXCHANGE_RATE_LOADING
                        │
                        ▼
              RAW → STAGING → EXCHANGE_RATES
```

---

## 🔄 Pipeline Workflow

```text
Scheduled Trigger
      │
      ▼
AWS EventBridge
      │
      ▼
Lambda Function
      │
      ├── Reads environment variables
      ├── Gets Snowflake credentials from Secrets Manager
      ├── Calls OpenExchangeRates API
      ├── Saves raw JSON response to S3
      └── Calls Snowflake procedure
               │
               ▼
        Snowflake RAW Table
               │
               ▼
        Snowflake STAGING Table
               │
               ▼
        Final EXCHANGE_RATES Table
```

---

## 📁 Project Structure

```text
Real-Time-Currency-Exchange-Rate-Pipeline/
│
├── lambda_code/
│   ├── lambda_function.py
│   └── snowflake_provider.py
│
├── lambda_function_layer/
│   └── layer.zip
│
├── snowflake_code/
│   └── snowflake.sql
│
├── environment-variables.txt
├── secret-manager.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

## 📊 Snowflake Data Model

### RAW Table

Stores the full API response as a Snowflake `VARIANT`.

```sql
CURRENCY.EXCHANGE_RATES_RAW
```

### STAGING Table

Flattens currency rates from the JSON response into rows.

```sql
CURRENCY.EXCHANGE_RATES_STG
```

### FINAL Table

Stores deduplicated exchange rate records for analytics.

```sql
CURRENCY.EXCHANGE_RATES
```

---

## 🧊 Snowflake Stored Procedure

The main procedure is:

```sql
SP_EXCHANGE_RATE_LOADING(p_json_data, p_datetime)
```

### Procedure Flow

```text
1. Truncate RAW table
2. Insert API JSON response into RAW table
3. Truncate STAGING table
4. Flatten JSON rates into STAGING table
5. Merge STAGING data into EXCHANGE_RATES
6. Prevent duplicate records using timestamp, base currency, and target currency
```

---

## ☁️ AWS Services Used

| AWS Service | Purpose |
|---|---|
| AWS Lambda | Executes the Python pipeline |
| Amazon EventBridge | Triggers Lambda on schedule |
| Amazon S3 | Stores raw JSON API responses |
| AWS Secrets Manager | Stores Snowflake credentials securely |
| IAM Role | Grants Lambda access to AWS resources |

---

## 🔐 Environment Variables

Configure these variables in the AWS Lambda function:

| Variable | Description |
|---|---|
| `environment` | Deployment environment, for example `DEV` |
| `region_name` | AWS region |
| `s3_bucket_name` | Target S3 bucket |
| `oer_base_url` | OpenExchangeRates API endpoint |
| `oer_app_id` | OpenExchangeRates API key |
| `oer_base_currency` | Base currency, for example `USD` |
| `snowflake_db` | Snowflake database name |
| `snowflake_role` | Snowflake role |
| `snowflake_wh` | Snowflake warehouse |

Example file:

```text
environment-variables.txt
```

---

## 🔑 AWS Secrets Manager Format

Create a secret for Snowflake credentials using the same structure expected by the Lambda code.

```json
{
  "fusion_snowflake": {
    "username": "your_snowflake_username",
    "password": "your_snowflake_password",
    "account_name": "your_snowflake_account",
    "db": "CURRENCY_DB",
    "app_id": "your_openexchangerates_app_id"
  }
}
```

> Do not commit real credentials or API keys to GitHub.

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/CodeByMan/Real-Time-Currency-Exchange-Rate-Pipeline.git
cd Real-Time-Currency-Exchange-Rate-Pipeline
```

### 2. Create AWS resources

Create or configure:

- S3 bucket
- Lambda function
- Lambda execution role
- EventBridge schedule
- Secrets Manager secret

---

### 3. Configure Lambda environment variables

Use the values documented in:

```text
environment-variables.txt
```

---

### 4. Upload Lambda code

Upload files from:

```text
lambda_code/
```

Required files:

```text
lambda_function.py
snowflake_provider.py
```

---

### 5. Add Lambda layer

The dependency layer is stored in:

```text
lambda_function_layer/layer.zip
```

This layer should include packages such as:

- `requests`
- `snowflake-connector-python`
- `pandas`
- `numpy`

---

### 6. Run Snowflake SQL setup

Execute the SQL script:

```text
snowflake_code/snowflake.sql
```

This creates the database, schema, tables, and stored procedure required for loading exchange rate data.

---

### 7. Create EventBridge schedule

Use an hourly schedule:

```text
rate(1 hour)
```

---

### 8. Test Lambda

Run the Lambda function manually first. After successful testing, enable the EventBridge schedule.

---

## 🧪 Validation Queries

After Lambda runs successfully, validate Snowflake data:

```sql
SELECT * FROM CURRENCY.EXCHANGE_RATES_RAW;

SELECT * FROM CURRENCY.EXCHANGE_RATES_STG;

SELECT * FROM CURRENCY.EXCHANGE_RATES;

SELECT 
    timestamp_utc,
    COUNT(*) AS total_currency_rates
FROM CURRENCY.EXCHANGE_RATES
GROUP BY timestamp_utc
ORDER BY timestamp_utc DESC;
```

---

## 📦 S3 Output Format

Raw API responses are stored in S3 using a partition-style path:

```text
exchange_rates/YYYY/MM/DD/exchange-rates-HH.json
```

Example:

```text
exchange_rates/2026/07/07/exchange-rates-13.json
```

---

## ⚠️ Important Fixes Before Deployment

Before running this project in AWS, review the following common issues:

### 1. Lambda stored procedure call

In `lambda_function.py`, make sure the procedure call uses the schema name correctly:

```python
query2 = """
CALL CURRENCY.SP_EXCHANGE_RATE_LOADING(%s, %s);
"""
```

### 2. Snowflake procedure database typo

In `snowflake.sql`, make sure the procedure is created under the correct database name:

```sql
CREATE OR REPLACE PROCEDURE CURRENCY_DB.CURRENCY.SP_EXCHANGE_RATE_LOADING(
    p_json_data STRING,
    p_datetime TIMESTAMP_NTZ
)
```

### 3. Secret name spelling

The code currently expects:

```text
db/currency-echange-rate
```

If you want the correct spelling, update both AWS Secrets Manager and code consistently:

```text
db/currency-exchange-rate
```

### 4. Do not expose secrets

Replace real usernames, hosts, passwords, API keys, and account values before pushing to GitHub.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.11 | Lambda runtime |
| AWS Lambda | Serverless execution |
| Amazon EventBridge | Scheduled automation |
| Amazon S3 | Raw JSON storage |
| AWS Secrets Manager | Secure credential management |
| Snowflake | Data warehouse |
| Snowflake Stored Procedure | Data loading and transformation |
| OpenExchangeRates API | Currency exchange rate source |
| Boto3 | AWS SDK for Python |
| Requests | API request handling |

---

## 📌 Key Learning Outcomes

- Serverless data pipeline design
- API ingestion using Python
- AWS Lambda deployment
- EventBridge scheduling
- S3 raw data archiving
- Secrets Manager integration
- Snowflake JSON loading
- Snowflake `VARIANT` data handling
- JSON flattening using Snowflake SQL
- Idempotent inserts using `MERGE`

---

## 👤 Author

**Muhammad Ali Nawaz**  
Cloud Data Engineer

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
<b>⭐ If you found this project useful, consider giving it a star!</b>
</p>
