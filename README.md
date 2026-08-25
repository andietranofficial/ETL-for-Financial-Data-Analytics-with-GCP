# ETL-for-Financial-Data-Analytics-with-GCP

## Business Overview

This project builds an efficient ETL pipeline for a financial dataset on Google Cloud Platform, using Infrastructure as Code (IaC) via GCP Deployment Manager to automate and manage infrastructure setup. Defining infrastructure as code makes deployments consistent and repeatable, eliminating variation from manual configuration and making environments easy to reproduce for testing, staging, or development. IaC also enables version control and collaboration, letting teams track changes, review modifications, and roll back when needed. It brings scalability and agility, so infrastructure can be extended or modified quickly as business needs change and organizations can respond to market dynamics. It strengthens disaster recovery, since infrastructure can be recreated from code to minimize downtime and reduce financial and reputational risk after an incident. It also supports cost optimization through templated best practices such as rightsizing instances, spot instances, and auto-scaling. Together, these practices reduce manual errors, improve collaboration, and give the project greater operational efficiency, agility, and scalability.

## Aim

The aim of this project is to build an ETL pipeline for the Financial Data Set on GCP, enabling the extraction, transformation, and loading of data from a SQL server to BigQuery for analytics purposes.

## Dataset Description

This project uses equity financial data from [BseIndia](https://www.bseindia.com/), which includes stock price history from various industry segments. A few of the fields included in the dataset are as follows:

- Open_price
- High_price
- Low_price
- Close_price
- No_of_shares
- No_of_Trades
- Total_turnover

## Approach

1. Use GCP Deployment Manager to create necessary resources like GCS buckets, BigQuery tables, and a virtual machine.
2. Install Apache NiFi on the virtual machine to extract data from the SQL server and dump it into a GCS bucket.
3. Create a cloud function to monitor the bucket for changes and trigger a PySpark job using Cloud Dataproc.
4. Utilize workflow templates to create a Dataproc cluster and execute the PySpark transformation job.
5. Load the transformed data into BigQuery for analytics and optionally store a backup in a cloud storage bucket.

## Tech Stack

**Language:** Python, SQL

**Services:** SQL Server, AWS RDS, GCP Compute Engine, GCP Cloud Functions, Apache NiFi, GCP Cloud Storage, GCP BigQuery, GCP Dataproc, GCP Deployment Manager

## Architecture

![Architecture diagram](assets/architecture.png)

## Key Learning Takeaways

- Understanding the Project Overview and Architecture
- Understanding the Equity Dataset
- Setting up SQL server on AWS RDS for simulation
- Importing Data into SQL Server
- Introduction to GCP IaC using Deployment Manager
- Using Deployment Manager to spin-up GCP resources
- Installing NiFi on Compute Engine VM
- Setting up ETL pipeline using NiFi Processors
- Loading data into GCP Cloud Storage
- Deploying a trigger on Cloud Functions
- Dataproc automation for transformation using Spark
- Loading transformed data into BigQuery
- Perform stock data analysis on BigQuery to derive insights
- Using Cloud Shell to terminate the resources
