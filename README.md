# API-Automation-Reporting
# Automated Data Ingestion & Reporting using Public API

## Project Overview
This project demonstrates an automated data ingestion and reporting pipeline using a public REST API. The script fetches real-time cryptocurrency price data, parses JSON responses, stores structured data in CSV format, and generates an automated summary report.

## Technologies Used
- Python
- Requests
- Pandas
- REST API (CoinGecko)

## Workflow
1. Fetches real-time cryptocurrency prices from a public API
2. Parses JSON response data
3. Stores processed data in CSV format
4. Generates an automated summary report

## Output
- `crypto_prices.csv`: Stores timestamped price data
- Console-based summary report displaying latest prices

## Use Case
This automation reduces manual data collection and supports recurring reporting and analysis tasks.

## How to Run
```bash
python fetch_crypto_prices.py
