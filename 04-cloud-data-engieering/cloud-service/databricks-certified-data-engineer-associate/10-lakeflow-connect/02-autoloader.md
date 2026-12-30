# Auto Loader

* A structured streaming source designed for large-scale data ingestion
* Incrementally and Efficiently processes new data files as they arrive in the cloud storage
* Simplifies large-scale data ingestion by providing scalabel file discovery, schema inference and schema evolution

## Limitations of Traditional File Stream Source when processing large amount of data:

* Repeatedly scan entire directories to detect new files
* Spark maintains metadata about files that have already been processed to prevent duplicate ingestion. Traditional file sources can incur significant metadata and driver-side memory overhead at scale.
* Users must manually define the schema before the streaming starts. If a new column appears in the incoming data, it may lead to data loss or requires manual intervention

### Advantages of Auto Loader over Traditional File Stream Source when processing large amount of data

* Supports file notification mode, which leverages cloud storage events and notiffication queues to discover new files without repeatedly listing the entire directory. It also supports directoy listing mode
* Uses RocksDB, a embeded key-value store, to maintain file discovery and processing state. This reduces reliance on driver JVM memory and allows it to scale to billions of files
* Can automatically infer the schema from incoming files and detect new columns. Depending on the configured evolution mode, it can update the schema or rescue unexpected data into a separate column

## Options

1. `.format("cloudFiles")`: Specifies that the streaming source is Databricks Auto Loader
2. `.option("cloudFiles.format", "json")`: Specifies the format of the incoming files and determines how Auto Loader parses the files
3. `.option("cloudFiles.useNotifications", "true")`: Enables file notification mode, uses cloud storage events and notification queues to detect newly arrived files
4. `.option("cloudFiles.schemaLocation", "schema_location")`: specifies the location where Auto Loader stores the inferred schema and subsequent schema changes.
5. `.option("cloudFiles.inferColumnTypes", "true")`: allows Auto Loader to infer appropriate data types instead of treating all inferred columns as strings
6. `.option("cloudFiles.schemaEvolutionMode", "addNewColumns")`: Defines how Auto Loader handles new columns discovered in incoming files
	* addNewColumns: Adds new columns to the schema. Stream stops and requires a restart. Needs `.option("mergeSchema", "true")` in the `.writeStream`
	* rescue: Does not evolve the schema. Unexpected columns are stored in the rescued data column
	* failOnNewColumns: Fails when new columns are detected
	* none: Ignores new columns unless rescued data is configured
7. `.option("cloudFiles.schemaHints", "column TYPE")`: Provides additional schema information during schema inference and can be used for particular columns
8. `.option("modifiedAfter", "timestamp")`: Only processes files whose last modification timestamp is later than the specified timestamp
9. `.option("modifiedBefore", "timestamp")`: Only processes files whose last modification timestamp is earlier than the specified timestamp
10. `.option("pathGlobFilter", "pattern")`: Filters files based on their names using glob patterns
11. `.option("recursiveFileLookup", "true")`: Enables recursive file discovery through nested directories
12. `.option("rescuedDataColumn", "_rescued_data")`: captures data that doesn't match the table schema

```
df = spark.readStream
	  .format("cloudFiles")
	  .option("cloudFiles.format", "file_format")
	  .option("cloudFiles.useNotifications", "true")
	  .option("cloudFiles.schemaLocation", "schema_location")
	  .option("cloudFiles.inferColumnTypes", "true")
	  .option("cloudFiles.schemaEvolutionMode", "addNewColumns")
	  .option("modifiedAfter", "timestamp")
	  .option("modifiedBefore", "timestamp")
	  .option("pathGlobFilter", "pattern")
	  .option("recursiveFileLookup", "true")
	  .option("cloudFiles.schemaHints", "column TYPE")
	  .option("rescuedDataColumn", "_rescued_data")
	  .load("path")
```

## Ingesting Streaming Event Data

* We ingest events continuously as they are generated

```
df = spark.readStream
	  .format("kafka")
	  .option("kafka.bootstrap.servers", "host:port")
	  .option("subscribe", "topic_name")
	  .option("startingOffsets", "earliest")
	  .load()
```

* Kafka returns the data in binary format so it's needed to convert it into a string before applying transformations
