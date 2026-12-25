# Structured Streaming methods

## DataStreamReader

* Can be used to read input stream from a external data source
```
df = spark.readStream
          .format("format")
          .schema(schema)
          .load("path")
```
* Most of the common methods available for batch processing are also available for stream processing
* There are some operations which are not supported due to the continuous and unbounded nature of the streaming data. Mainly, these operations are the ones which require the full dataset rather than just the data from the micro-batch, things like order by aggreations, etc. Structured streaming enables techniques such as watermarking and windowing to handle these kind of scenarios

## DataStreamWriter

* To write the data to the sink
```
stream = df.writeStream
    .format("format")
    .option("checkpointLocation", "checkpoint_path")
    .toTable("path")
```
* Stop a streaming `stream.stop()`

## Processing Modes

* Micro-Batch Processing (default): Sparks collect the data from the source at small intervals and processes that data as a batch
* Continuous Processing (experimental): Data is processed record by record with ultra low latenc, supports limited syncs and provides lower fault tolerance

## Trigger

* Helps define the frequency of the microbatches
* Defined on the DataStreamWriter API to invoke micro batches at a specific interval

|Trigger type | Trigger syntax | Description|
|---|---|---|
| Default | No trigger specified | 500 microseconds interval |
| Fixed Interval | .trigger(processingTime = "2 minutes" | Micro batch starts at the user specified interval |
| Available Now | .trigger(availableNow=True) | Processes all data available as multiple micro-batch and stops |
| Continuous | .trigger(continuous="2 seconds") | Processes data continously, but ckeckpoints at interval specifiec (experimental)

## Output Mode

* Controls how to process data is returned to the sink
* Defined on the DataStreamWriter API
| Output Mode | Description |
|---|---|
| Append (default) | Writes the new rows arrived since the last micro-batch, can't be used for aggregations as spark can't update past results in this mode |
| Complete | Writes the entire result to the sink every time, used when performing aggregations which affect past results, it's onlyy recommended for writing to console sinks for debugging |
| Update | Writes only the rows that have changed since the last micro-batch, it's more efficient that the complete mode, and it's buitable for aggregations with watermarks |

## Checkpointing

* Fault-tolerance mechanism in Spark Structured Streaming that lets a query recover from failures and resume from where it left off (paired with replayable sources and idempotent/transactional sinks for end-to-end exactly-once semantics)
* Stores query identity/metadata (e.g., metadata/), processed source offsets (offsets/), committed micro-batches (commits/), and operator state (for stateful queries)
* Never share a checkpoint location across multiple streaming queries
* Batch lifecycle: The engine records the micro-batch's offset range in the offset log (a write-ahead log) before running the batch; after the write to the sink succeeds, it records the batch in the commit log
* Restart/recovery: Spark compares the offset log and commit log to identify any uncommitted batch and replays that same offset range
