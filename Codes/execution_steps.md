# Execution Steps

Manual runbook for setting up and running the ETL pipeline.

## 1. Download the source data

Finance data comes from BSE India:

- <https://www.bseindia.com/markets/equity/EQReports/StockPrcHistori.html?flag=0>

## 2. Deploy infrastructure with Deployment Manager

```bash
gcloud deployment-manager deployments create gcp-bq-etl-deployment --config finance_project_deployment.yaml
```

To tear everything down again:

```bash
gcloud deployment-manager deployments delete gcp-bq-etl-deployment
```

## 3. Install NiFi on the VM

```bash
sudo su
apt update
apt install openjdk-8-jdk
wget https://archive.apache.org/dist/nifi/1.16.0/nifi-1.16.0-bin.tar.gz
tar -xzvf nifi-1.16.0-bin.tar.gz
```

Edit `nifi-1.16.0/conf/nifi.properties`:

```properties
nifi.remote.input.http.enabled = false

# web properties #
nifi.web.http.host=
nifi.web.http.port=8080

nifi.web.https.host=
nifi.web.https.port=

# security properties #
nifi.security.keystore=
nifi.security.keystoreType=
nifi.security.keystorePasswd=
nifi.security.keyPasswd=
nifi.security.truststore=
nifi.security.truststoreType=
nifi.security.truststorePasswd=
```

Start NiFi:

```bash
cd nifi-1.16.0/bin
./nifi.sh start
```

## 4. Configure the `PutGCSBucket` processor

Set the `insert_dt` attribute so uploads are partitioned by date:

```
insert_dt=${now():format("yyyy-MM-dd")}/${filename}
```

## 5. Seed the source SQL table

Insert a sample row into the equity data table:

```sql
INSERT INTO [financial_dataset].[dbo].[equity_data_india]
  (Symbol, Date, Open_Price, High_Price, Low_Price, Close_Price, WAP, No_of_Shares,
   No_of_Trades, Total_Turnover, Deliverable_Quantity, Percentage_Deli_Qty_to_Traded_Qty,
   Spread_High_Low, Spread_Close_Open)
VALUES
  ('Adani Ports', '1-March-2023', '3085.05', '3142.00', '3085.05', '3138.90',
   '3114.270295954385012218', '7366', '1258', '22939715.00', '1708', '23.19', '56.95', '53.85');
```

Add an auto-increment primary key column:

```sql
ALTER TABLE new_financial_dataset ADD id_pk INT NOT NULL IDENTITY(1,1);
```

## 6. Pick the right BigQuery/Spark connector jar

- <https://github.com/tfayyaz/cloud-dataproc/blob/master/notebooks/python/1.2.%20BigQuery%20Storage%20%26%20Spark%20SQL%20-%20Python.ipynb>

## 7. Create a Dataproc cluster via workflow template

- [Instantiate an inline workflow template (GCP docs)](https://cloud.google.com/dataproc/docs/samples/dataproc-instantiate-inline-workflow-template#dataproc_instantiate_inline_workflow_template-python)
- [Sample implementation (python-docs-samples)](https://github.com/GoogleCloudPlatform/python-docs-samples/blob/f735455f1faaf7a149c7d16f300bd02cace40302/dataproc/snippets/instantiate_inline_workflow_template.py)

## Reference URLs

| Topic | Link |
| --- | --- |
| Compute VM image details | <https://cloud.google.com/compute/docs/images/os-details#ubuntu_lts> |
| Firewalls | <https://cloud.google.com/compute/docs/reference/rest/v1/firewalls> |
| Dataproc workflow parameters | <https://cloud.google.com/dataproc/docs/concepts/workflows/workflow-parameters#before> |
| Dataproc workflow templates API | <https://cloud.google.com/dataproc/docs/reference/rest/v1/projects.locations.workflowTemplates> |
| PySparkJob API reference | <https://cloud.google.com/dataproc/docs/reference/rest/v1/PySparkJob> |
