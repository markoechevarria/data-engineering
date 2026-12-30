# Data Ingestion in Databricks

## Lakeflow Spark declarative pipelines

* A Higher Level abstraction built on top of Apache Spark structured streaming
* Allows to build entire ETL pipelines declaratively
* Instead of writing all the ETL logic, we simply define what we wanna do and Databricks takes care of things like scheduling, data quality, monitoring, error handling
* Supports Spark-based connectors such as autoloaders, kafka, etc
* Spark Structured Streaming allows decide how the pipeline is structured, where the checkpoints are written, etc. But Lakeflow declarative pipelines delegate Databricks to decide where to write the checkpoint and we have less control over it

## Lakeflow Connect (Managed Connectors)

* We don't write any ingestion logic
* We configure a source, select the data we want and Databricks handles the ingestion for you
* Authentication, incremental loading, schema evolution, error handling and retries are fully managed by Databricks
* Databricks offers conectors for SaaS applications such as Salesforce, Wrokday, etc and also connectors to databases such as SQL Server, MySQL, PosgreSQL, etc
