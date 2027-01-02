# Delta Transaction Log

* Create Delta Table
	* Databricks registers the table metadata in Unity Catalog
	* Databricks creates a folder in the cloud storage to keep the data files and transaction log files related to this table
	* A transaction log file is created with the action carried out during the transaction

* Transaction 1 - Insert Data
	* A new transaction log file is created to indicate that we've added some data to the table

* A specific version can be queried
* Insted of giving other users with partially written data, Delta Lake can query just the data from the fully completed transactions

## Query Delta Lake table history

* Get the history of a table `DESCRIBE HISTORY <table>;`
* Query data from a specific version `SELECT * FROM <table> VERSION AS OF <version>;`
* Query data from a specific time `SELECT * FROM <table> TIMESTAMP AS OF <timestamp>;`
* Restore Data in the Table to a specific version `RESTORE TABLE <table> VERSION AS OF <version>;`

## ACID transactions

* Transaction Logs are written at the end of the transaction
* Readers will always read the transaction logs first to identity the list of data files to read
