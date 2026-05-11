# classBonus2

which step of your
pipeline would break first if the input grew 1000×, and which Spark feature would you reach
for to fix it?

The first bottleneck at 1000× scale would be the memory sinks — each writeStream with format("memory") holds its full result set in the driver's JVM heap, so 1000× the rows would exhaust memory and crash the job. To fix this, I would replace memory sinks with format("delta") or format("parquet") written to disk, and query those files from Streamlit instead. A second failure point would be the file-source ingester writing thousands of tiny JSON files, which Spark handles poorly — the fix is replacing the file source with Apache Kafka as the streaming input.
