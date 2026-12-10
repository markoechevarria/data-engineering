# Extract data

* Spark allows to query a single file, multiple files using wildcard characters of a folder altogether
* Most common ``SELECT * FROM <file_format>.`<file_path>` ``
* Supports structured and semi-structured formats such as CSV, JSON, XML, Parquet, Avro, ORC, Delta, Text, Binary
* Select with file metadata `` SELECT _metadata, _metadata.file_path, * FROM <file_format>.`<file_path>` ``

# Create Views

* 
