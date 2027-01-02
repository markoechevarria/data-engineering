# Delta Lake

* Is the optimized storage layer that provides the foundation for tables in a Lakehouse on Databricks.
* Is open source software that extends Parquet data files with a file-based transaction log for ACID transactions and scalable metadata handling
* It allows to use a single copy of data for both batch and streaming operations and providing incremental processing at scale

## Characteristics

* ACID transactions
	* Atomicity: every step in transaction succeeds, or the database rolls back
	* Consitency: transactions move the database from one valid state to another respecting rules
	* Isolation: concurrent transactions behave as if they ran one at a time, avoiding dirty, non-repeatable, or phantom reads
	* Durability: once commited, changes survive power loss or chashes, typically via write-ahead logging or replication
* Scalable Metadata: every Delta Lake table includes the data in the form of parquet files, as well as metadata in the form of JSON files. Metadata is the transaction log files that provides the ability to performACID transactions
* Time Travel: Delta Lake offers the ability to query previous versions of the table
* Simple Solution Architecture: enables to build a single solution for both streaming and batch workloads, it uses a single spark API for both batch and streaming workloads
* Support for DML operations: Legacy data lakes didn't offer sufficient functionality to update the data once they are loaded, so ingesting incremental data and updating incorrect data was difficult and it took too long to implement. Provide support for all DML operations such as insert, update, delete, merge
* Better performance on the queries executed in the data lakehouse

## Architecture

* Delta Lake stores the data as parquet files. Parquet is a columnar binary file format, efficient for storing and querying large data sets
* Delta Lake also creates a transaction log alongside that file, which is referred to as Delta log, which contains a record of every transaction performed on the data files. This is what provides history versioning as a transaction support, time travel, etc
* Delta tables can be registered with Unity Catalog or Hive Metastore to provide security via roles and access governance, data integrity via constraints as well as better optimizations
* Delta Engine is the spark compatible query engine optimized for better performance on Delta Lake. It also uses spark for munching through the transaction logs on the Delta Lake tables
