# Lakeflow Connect

## SaaS Connector Architecture

* Managed solution for ingesting data from SaaS applications into the Data Lakehouse
* SaaS applicationes (Salesforce, Workday, HubSpot, etc) expose their data throught APIs
* Databricks connects to SaaS applications using its APIs via HTTPS. The credential required for the connection are stored in the Unity Catalog
* Once the connection is stablished the managed ingestion pipeline processes that data and it runs on a serverless compute
* The pipeline takes care of extracting data from the source, handling incremental ingestion, managing retries and failures and loading that data into the data lakers

## Database Connector Architecture

* A connection is created and managed by Unity Catalog
* Ingestion gateway: most databases have the ability to capture just the changes and write them to logs so that the ingestion gateway can read the changes from the logs and processes. Runs on classic compute continuously
	* Change Tracking: if table has a primary key
	* Change Data Capture: fi table doesn't have a pk
* Once the changes are captured, they are returned to a staging storage, a Unity Catalog volume used as a temporary storage. It allows to separate data capture from processing and recovers pipelines from failures. So even though the ingestion gateway runs continuously, the ingestion pipeline doesn't have to
* Once the data is returned to the temporary storage, the managed ingestion pipeline processes that data, which runs on Serverless compute
