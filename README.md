A fully automated data engineering workflow designed to collect, process, and load S&P 500 company information and stock performance data. The system leverages Apache Airflow for orchestration, stores raw data in Amazon S3, and loads processed datasets into Snowflake for analytics.

🚀 Summary

This pipeline automatically performs the following:

Retrieves the most recent S&P 500 company list from Wikipedia.

Pulls current stock price information using the Yahoo Finance API.

Saves unprocessed data to Amazon S3 as the data lake layer.

Cleans and loads the refined dataset into Snowflake, serving as the data warehouse.

Schedules and manages each step using Apache Airflow.

The final product is a seamless system that continuously updates company and stock market data, keeping everything centralized and analytics-ready.

🧱 System Architecture

Technologies Included:

Apache Airflow – Scheduling and workflow management

Python – Data extraction, cleaning, and formatting

Amazon S3 – Storage layer for raw datasets

Snowflake – Data warehouse for optimized analytics

Wikipedia + Yahoo Finance – External data sources

Workflow Overview:

Wikipedia + Yahoo Finance → Airflow → Amazon S3 (Raw Data)
                                   ↓
                          Snowflake (Processed Data)

💡 Highlights

Fully scheduled and automated execution

Organized into clear layers: data lake (S3) → data warehouse (Snowflake)

Built with scalability and modularity in mind

Uses live, publicly available financial data

Easily monitored and controlled through the Airflow interface
