# Extract data

* Spark allows to query a single file, multiple files using wildcard characters of a folder altogether
* `` SELECT * FROM <file_format>.`<file_path>` ``
* Supports structured and semi-structured formats such as CSV, JSON, XML, Parquet, Avro, ORC, Delta, Text, Binary
* Select with file metadata `` SELECT _metadata, _metadata.file_path, * FROM <file_format>.`<file_path>` ``. Hidden `_metadata` column must be explicily selected
* Direct querying `(SELECT * FROM format.\path)` works cleanly for self-describing formats (Delta, Parquet, JSON, Avro, ORC). For CSV or XML, it cannot infer headers or delimiters—treating headers as data rows and casting every column to STRING

# Create Views

* A view is a virtual table created on top of the result of a SQL query
* It doesn't physically store any data whenever the user queries the view
* `` CREATE OR REPLACE VIEW <catalog>.<schema>.<view_name> AS SELECT * FROM <file_format>.`<file_path>` ``
* 
``` 
USE CATALOG <catalog>
USE SCHEMA <schema>

CREATE OR REPLACE VIEW <view_name> AS SELECT * FROM <file_format>.`<file_path>` 
```
* Views can be created in Unity Catalog as well as hive Metastore

# Create Temporary Views

* Exists only for the duration of the Spark Session
* Is not an object within Unity Catalog or Hive Metastore, rather it's a concept from Spark
* `` CREATE OR REPLACE TEMPORARY VIEW <view_name> AS SELECT * FROM <file_format>.`<file_path>` ``
* Global Temporary Views are kept available for the duration of the spark application rather than the Spark session (will be available until the cluster has been terminated) `` CREATE OR REPLACE GLOBAL TEMPORARY VIEW <view_name> AS SELECT * FROM <file_format>.`<file_path>` ``. They must be prefixed the name with `global_temp` when querying them
* GLOBAL TEMPORARY VIEW is not supported on Unity Catalog clusters using Standard (formerly Shared) access mode

# Query Files

* Reads every record as one text value and keeps the data as it is
* ``SELECT * FROM text.`<file_path>` `` outputs a single column named value (STRING)

# Read Binary Files

* The cluster must use the "Dedicated Access Mode", "Standard Access Mode" clusters do not support Scala UDFs
* ``SELECT * FROM binaryFile.`<file_path>` `` outputs four columns: path (STRING), modificationTime (TIMESTAMP), length (LONG), content (BINARY)

# Query File - CSV

* Table Values Functions or External Tables can be used
* ``SELECT * FROM csv.`<file_path>` ``
* ``SELECT * FROM read_files( '<file_path>', format => 'csv', delimiter => '\t', header => true) ``
* read_files() automatically infers schema and adds a _rescued_data column to capture malformed rows or mismatched data types without failing the query

# Create External Tables

* External Tables are tables created on the data that already exists
* 
```
CREATE TABLE <catalog_name>.<schema_name>.<table_name> (
    List of column_names column_types
) 
USING <file_format>
OPTIONS (
    List of key = value
)
LOCATION "file_path"
```
* Refresh table is needed for non-Delta external tables (Parquet, CSV, JSON) `REFRESH TABLE <catalog>.<schema>.<view_name>`
* When creating an external table on existing Delta files (USING DELTA), omit the column list—Delta automatically reads the schema from its _delta_log
* Creating external tables in Unity Catalog requires a pre-configured External Location and the CREATE EXTERNAL TABLE privilege

# Querying files with Python

* ``df = spark.sql( 'SELECT * FROM json.`<file_path>`' ) ``
* ``df = spark.read.format('file_format').load('<file_path>')``
* ``df = spark.table('<file_path>')``
