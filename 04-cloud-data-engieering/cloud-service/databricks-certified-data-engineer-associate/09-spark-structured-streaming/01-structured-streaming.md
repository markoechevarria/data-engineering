# 01. Spark Structured Streaming

## Batch Processing
Data is collected over a period of time, and then processed in bulk at scheduled intervals
* Insights are delayed
* Not suitable for real time Analytics

## Stream Processing
Data is processed continuously as it arrives, enabling real-time and near real-time analytics

## Spark Structured Streaming
Scalable, fault tolerant Stream Processing Engine built on top of Apache Spark
Treats a data stream (a continuous and unbounded flow of data that's generated over time) as a continuously growing table, where the new data keeps arriving and getting appended over time
* Uses DataFrame and Dataset APIs
* Internally Spark processes the data in micro-batches
* Exactly once guarantees, ensures that there are no duplicate or missing data
* Built-in Fault tolerance, using checkpointing and write ahead logs for reliability
* Scalable to large scale workloads
* Supports various sources and sinks

### How it works

1. It reads the data from a streaming source (message buses, messages queues, Kafka, Eventhub, AWS S3, ADLs G2, Delta tables and some other CDC sources, and also sockets and rate sources)
2. The data read can be processed incrementally using spark transformations to transform the data as required
3. The data can then be returned to a variety of things (message queues, cloud files, delta tables and some databases via console)
4. Keeps track of the process via checkpointing, which provides fault tolerance and reliability
