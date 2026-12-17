# Data Profiling

## Using UI

* Select `Data Profile` in the cell

## Using DBUtils Package

* Use the `dbutils.data.summarize( dataframe )`

## Manually

* `SELECT COUNT(*), COUNT(<column_name>) FROM <catalog>.<scehema>.<object>` 
* `SELECT COUNT_IF( <column_name> IS NULL) FROM <catalog>.<schema>.<object>`
* `SELECT COUNT(*) FROM <catalog>.<schema>.<object> WHERE <column_name> IS NULL`
* `SELECT COUNT(*), COUNT( DISTINCT <column_name>) FROM <catalog>.<scehema>.<object>` 
