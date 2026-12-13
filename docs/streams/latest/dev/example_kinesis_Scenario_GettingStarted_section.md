

# Learn Kinesis Data Streams basics using an AWS SDK

The following code examples show how to:
+ Create a stream and wait for it to become ACTIVE.
+ List streams and verify creation.
+ Describe stream summary to get metadata.
+ List shards in the stream.
+ Batch put records using PutRecords.
+ Get a shard iterator and read records.
+ Add tags to the stream.
+ List tags for the stream.
+ Remove tags from the stream.
+ Register an enhanced fan-out consumer.
+ Deregister the consumer.
+ Clean up all resources.

------
#### [ Java ]

**SDK for Java 2.x**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/javav2/example_code/kinesis#code-examples). 
Run a scenario that demonstrates Kinesis basics.  

```java
/**
 * Demonstrates Amazon Kinesis Data Streams basics: list and inspect streams
 * and shards, write a batch of records, read them back with a shard iterator,
 * manage tags, and register and deregister an enhanced fan-out consumer.
 * <p>
 * The scenario creates a stream during setup and deletes it during cleanup.
 * </p>
 */
public class KinesisScenario {

    private static final Logger logger = LoggerFactory.getLogger(KinesisScenario.class);
    private static final String DASHES = "-".repeat(80);
    private static final String CONSUMER_NAME = "sdk-example-consumer";

    public static void main(String[] args) {
        try (KinesisActions actions = new KinesisActions()) {
            runScenario(actions);
        } catch (RuntimeException e) {
            // Log the failure, then rethrow so the process exits with a nonzero status.
            logger.error("The Kinesis scenario failed: {}", e.getMessage());
            throw e;
        }
    }

    /**
     * Runs the scenario steps in order and always cleans up the resources it created.
     *
     * @param actions the {@link KinesisActions} wrapper used to call Kinesis
     */
    public static void runScenario(KinesisActions actions) {
        String streamName = "sdk-example-stream-" + UUID.randomUUID().toString().substring(0, 8);
        boolean streamCreated = false;
        String consumerArn = null;
        RuntimeException failure = null;

        logger.info(DASHES);
        logger.info("Welcome to the Amazon Kinesis Data Streams Scenario.");
        logger.info("This scenario demonstrates advanced stream management, batch data");
        logger.info("ingestion, shard inspection, tagging, and enhanced fan-out consumers.");
        logger.info(DASHES);

        try {
            // Setup: create a stream with one shard and wait for it to become ACTIVE.
            logger.info("Setting up resources...");
            logger.info("Creating Kinesis stream: {}", streamName);
            actions.createStreamAsync(streamName, 1).join();
            streamCreated = true;
            logger.info("Waiting for stream to become ACTIVE...");
            actions.waitForStreamActiveAsync(streamName).join();
            logger.info("Stream is now ACTIVE.");
            logger.info(DASHES);

            // Step 1: List streams and verify that the new stream is present.
            logger.info("Step 1: Listing streams in your account...");
            List<StreamSummary> streams = actions.listStreamsAsync().join();
            boolean found = false;
            for (StreamSummary stream : streams) {
                logger.info("  Stream: {} (Status: {}, Mode: {})", stream.streamName(),
                    stream.streamStatus(),
                    stream.streamModeDetails() == null ? "UNKNOWN" : stream.streamModeDetails().streamMode());
                found = found || streamName.equals(stream.streamName());
            }
            logger.info("Found {} stream(s). Our scenario stream is {}.", streams.size(),
                found ? "present" : "not yet listed");
            logger.info(DASHES);

            // Step 2: Describe the stream summary and save the stream ARN.
            logger.info("Step 2: Describing stream summary...");
            StreamDescriptionSummary summary = actions.describeStreamSummaryAsync(streamName).join();
            String streamArn = summary.streamARN();
            logger.info("  Stream Name: {}", summary.streamName());
            logger.info("  Stream ARN: {}", streamArn);
            logger.info("  Status: {}", summary.streamStatus());
            logger.info("  Retention Period: {} hours", summary.retentionPeriodHours());
            logger.info("  Open Shard Count: {}", summary.openShardCount());
            logger.info("  Encryption: {}", summary.encryptionType());
            logger.info("  Stream Mode: {}",
                summary.streamModeDetails() == null ? "UNKNOWN" : summary.streamModeDetails().streamMode());
            logger.info(DASHES);

            // Step 3: List the shards and save the first shard ID.
            logger.info("Step 3: Listing shards in the stream...");
            List<Shard> shards = actions.listShardsAsync(streamName).join();
            for (Shard shard : shards) {
                logger.info("  Shard ID: {}", shard.shardId());
                logger.info("    Hash Key Range: {} - {}", shard.hashKeyRange().startingHashKey(),
                    shard.hashKeyRange().endingHashKey());
                logger.info("    Starting Sequence Number: {}",
                    shard.sequenceNumberRange().startingSequenceNumber());
            }
            logger.info("Found {} shard(s).", shards.size());
            String shardId = shards.get(0).shardId();
            logger.info(DASHES);

            // Step 4: Write a batch of simulated sensor readings with PutRecords.
            logger.info("Step 4: Putting 5 records into the stream using PutRecords...");
            List<PutRecordsRequestEntry> entries = new ArrayList<>();
            for (String[] reading : sensorReadings()) {
                entries.add(PutRecordsRequestEntry.builder()
                    .partitionKey(reading[0])
                    .data(SdkBytes.fromUtf8String(reading[1]))
                    .build());
            }
            PutRecordsResponse putResponse = actions.putRecordsAsync(streamName, entries).join();
            List<PutRecordsResultEntry> results = putResponse.records();
            for (int i = 0; i < results.size(); i++) {
                PutRecordsResultEntry result = results.get(i);
                if (result.errorCode() == null) {
                    logger.info("  Record {}: ShardId={}, SequenceNumber={}", i + 1, result.shardId(),
                        result.sequenceNumber());
                } else {
                    logger.warn("  Record {} failed: {} - {}", i + 1, result.errorCode(),
                        result.errorMessage());
                }
            }
            int recordsWritten = results.size() - putResponse.failedRecordCount();
            logger.info("Successfully put {} record(s) with {} failures.",
                recordsWritten, putResponse.failedRecordCount());
            if (recordsWritten == 0) {
                // Nothing was accepted, so there is nothing to read back. Fail the
                // scenario; the cleanup below still runs.
                throw new IllegalStateException("Kinesis rejected all " + results.size()
                    + " records in the PutRecords batch.");
            }
            logger.info(DASHES);

            // Step 5: Get a shard iterator and read the records back.
            logger.info("Step 5: Getting shard iterator (TRIM_HORIZON) and reading records...");
            String shardIterator = actions.getShardIteratorAsync(streamName, shardId,
                ShardIteratorType.TRIM_HORIZON).join();
            logger.info("  Obtained shard iterator for {}.", shardId);
            logger.info("  Reading records from the stream...");
            int recordsRead = readRecords(actions, shardIterator, recordsWritten);
            if (recordsRead < recordsWritten) {
                logger.info("Read {} of {} record(s). Fewer records than written were returned "
                    + "because new records can take a few seconds to become readable.",
                    recordsRead, recordsWritten);
            } else {
                logger.info("Read {} record(s) from the stream.", recordsRead);
            }
            logger.info(DASHES);

            // Step 6: Add tags to the stream.
            logger.info("Step 6: Adding tags to the stream...");
            Map<String, String> tags = new LinkedHashMap<>();
            tags.put("Project", "kinesis-demo");
            tags.put("Environment", "development");
            tags.put("CostCenter", "12345");
            actions.addTagsToStreamAsync(streamName, tags).join();
            tags.forEach((key, value) -> logger.info("  Added tag: {} = {}", key, value));
            logger.info("Tags added successfully. Tags help you organize and track costs for streams.");
            logger.info(DASHES);

            // Step 7: List the tags on the stream.
            logger.info("Step 7: Listing tags for the stream...");
            List<Tag> streamTags = actions.listTagsForStreamAsync(streamName).join();
            streamTags.forEach(tag -> logger.info("  Tag: {} = {}", tag.key(), tag.value()));
            logger.info("Found {} tag(s).", streamTags.size());
            logger.info(DASHES);

            // Step 8: Remove a tag and verify the remaining tags.
            logger.info("Step 8: Removing the CostCenter tag from the stream...");
            actions.removeTagsFromStreamAsync(streamName, List.of("CostCenter")).join();
            logger.info("Tag removed successfully.");
            logger.info("Verifying remaining tags...");
            List<Tag> remainingTags = actions.listTagsForStreamAsync(streamName).join();
            remainingTags.forEach(tag -> logger.info("  Tag: {} = {}", tag.key(), tag.value()));
            logger.info("Confirmed: {} tag(s) remaining after removal.", remainingTags.size());
            logger.info(DASHES);

            // Step 9: Register an enhanced fan-out consumer and wait for it to become ACTIVE.
            logger.info("Step 9: Registering an enhanced fan-out consumer...");
            Consumer consumer = actions.registerStreamConsumerAsync(streamArn, CONSUMER_NAME).join();
            consumerArn = consumer.consumerARN();
            logger.info("  Consumer Name: {}", consumer.consumerName());
            logger.info("  Consumer ARN: {}", consumerArn);
            logger.info("  Status: {}", consumer.consumerStatus());
            logger.info("Waiting for consumer to become ACTIVE...");
            waitForConsumerActive(actions, consumerArn);
            logger.info("Enhanced fan-out consumer registered successfully.");
            logger.info("Each enhanced fan-out consumer gets dedicated read throughput of "
                + "2 MiB/second per shard.");
            logger.info(DASHES);

            // Step 10: Deregister the consumer.
            logger.info("Step 10: Deregistering the enhanced fan-out consumer...");
            actions.deregisterStreamConsumerAsync(consumerArn).join();
            consumerArn = null;
            logger.info("Consumer '{}' deregistered successfully.", CONSUMER_NAME);
            logger.info("Enhanced fan-out charges will stop for this consumer.");
            logger.info(DASHES);

        } catch (RuntimeException e) {
            logger.error("The scenario encountered an error: {}", e.getMessage());
            failure = e;
        }

        List<RuntimeException> cleanupErrors = new ArrayList<>();
        List<String> leftovers = cleanUp(actions, streamName, streamCreated, consumerArn, cleanupErrors);
        if (!leftovers.isEmpty()) {
            String message = "Cleanup was incomplete. Check for and delete these resources: "
                + String.join(", ", leftovers);
            logger.error(message);
            cleanupErrors.add(new IllegalStateException(message));
        }
        for (RuntimeException cleanupError : cleanupErrors) {
            if (failure == null) {
                failure = cleanupError;
            } else {
                // Keep the original scenario error as the main failure.
                failure.addSuppressed(cleanupError);
            }
        }
        if (failure != null) {
            throw failure;
        }

        logger.info("Amazon Kinesis Data Streams scenario complete!");
    }

    /**
     * Reads records with GetRecords until the expected number of records is
     * returned or the attempts are used up.
     */
    private static int readRecords(KinesisActions actions, String shardIterator, int expected) {
        int recordsRead = 0;
        String iterator = shardIterator;
        for (int attempt = 0; attempt < 10 && recordsRead < expected && iterator != null; attempt++) {
            GetRecordsResponse response = actions.getRecordsAsync(iterator, 25).join();
            for (Record record : response.records()) {
                recordsRead++;
                logger.info("  Record {}: {}", recordsRead, record.data().asUtf8String());
            }
            iterator = response.nextShardIterator();
            if (recordsRead < expected) {
                // Newly written records can take a moment to become readable, and a
                // GetRecords call can return an empty batch, so pause before polling again.
                sleep(1000);
            }
        }
        return recordsRead;
    }

    /**
     * Polls DescribeStreamConsumer until the consumer is ACTIVE. The SDK has no
     * waiter for stream consumers.
     */
    private static void waitForConsumerActive(KinesisActions actions, String consumerArn) {
        for (int attempt = 0; attempt < 30; attempt++) {
            ConsumerStatus status = actions.describeStreamConsumerAsync(consumerArn).join().consumerStatus();
            if (status == ConsumerStatus.ACTIVE) {
                logger.info("  Consumer status: {}", status);
                return;
            }
            // Consumer registration takes several seconds, so wait between status checks.
            sleep(2000);
        }
        throw new IllegalStateException("Consumer did not become ACTIVE within 60 seconds.");
    }

    /**
     * Deletes the resources that the scenario created. Each step has its own
     * try/catch so that a failure does not hide the original error.
     * A resource that no longer exists counts as deleted. A consumer that could not be
     * deregistered is not listed once its parent stream is confirmed deleted, but its
     * error is still added to {@code errors} so the caller sees it.
     *
     * @param errors receives the errors raised by cleanup steps
     * @return descriptions of the resources that may still need manual deletion
     */
    private static List<String> cleanUp(KinesisActions actions, String streamName, boolean streamCreated,
                                String consumerArn, List<RuntimeException> errors) {
        logger.info(DASHES);
        logger.info("Cleaning up resources...");
        List<String> leftovers = new ArrayList<>();
        String consumerLeftover = null;
        if (consumerArn != null) {
            logger.info("Ensuring consumer is deregistered...");
            try {
                actions.deregisterStreamConsumerAsync(consumerArn).join();
                logger.info("  Consumer deregistered.");
            } catch (CompletionException e) {
                if (e.getCause() instanceof ResourceNotFoundException) {
                    logger.info("  Consumer already deregistered.");
                } else {
                    logger.warn("  Failed to deregister consumer: {}", e.getMessage());
                    consumerLeftover = "consumer " + consumerArn;
                    errors.add(e);
                }
            }
        }
        boolean streamGone = !streamCreated;
        if (streamCreated) {
            try {
                logger.info("Deleting stream: {}", streamName);
                actions.deleteStreamAsync(streamName).join();
                logger.info("Waiting for stream deletion to complete...");
                actions.waitForStreamDeletedAsync(streamName).join();
                logger.info("Stream deleted successfully.");
                streamGone = true;
            } catch (CompletionException e) {
                if (e.getCause() instanceof ResourceNotFoundException) {
                    logger.info("Stream {} was already deleted.", streamName);
                    streamGone = true;
                } else {
                    logger.warn("Failed to delete stream {}: {}", streamName, e.getMessage());
                    leftovers.add("stream " + streamName);
                    errors.add(e);
                }
            }
        }
        // Deleting a stream also removes its consumers.
        if (consumerLeftover != null && !(streamCreated && streamGone)) {
            leftovers.add(0, consumerLeftover);
        }
        logger.info(DASHES);
        return leftovers;
    }

    /**
     * Returns static sample IoT sensor readings (not live data) as
     * {partition key, JSON payload} pairs.
     * The sensor ID is the partition key so that readings from the same sensor
     * go to the same shard.
     */
    private static List<String[]> sensorReadings() {
        return List.of(
            new String[]{"sensor-001",
                "{\"sensor_id\": \"sensor-001\", \"temperature\": 72.5, \"timestamp\": \"2024-01-15T10:00:00Z\"}"},
            new String[]{"sensor-002",
                "{\"sensor_id\": \"sensor-002\", \"temperature\": 68.3, \"timestamp\": \"2024-01-15T10:00:01Z\"}"},
            new String[]{"sensor-001",
                "{\"sensor_id\": \"sensor-001\", \"temperature\": 73.1, \"timestamp\": \"2024-01-15T10:00:02Z\"}"},
            new String[]{"sensor-003",
                "{\"sensor_id\": \"sensor-003\", \"temperature\": 75.8, \"timestamp\": \"2024-01-15T10:00:03Z\"}"},
            new String[]{"sensor-002",
                "{\"sensor_id\": \"sensor-002\", \"temperature\": 67.9, \"timestamp\": \"2024-01-15T10:00:04Z\"}"});
    }

    private static void sleep(long millis) {
        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Interrupted while waiting.", e);
        }
    }
}
```
A wrapper class for Kinesis SDK methods.  

```java
/**
 * Wrapper class for Amazon Kinesis Data Streams operations that uses the
 * asynchronous {@link KinesisAsyncClient}.
 * <p>
 * Each method returns a {@link CompletableFuture}. Failures are handled in
 * {@code exceptionally()}: the most relevant service exception is rethrown as a
 * {@link CompletionException} with an actionable message, and the original
 * service exception is kept as the cause.
 * </p>
 * <p>
 * Each instance owns its own client. Call {@link #close()} (or use
 * try-with-resources) when you are done so that the client releases its HTTP
 * connections and threads.
 * </p>
 */
public class KinesisActions implements AutoCloseable {

    private static final Logger logger = LoggerFactory.getLogger(KinesisActions.class);
    private static final int LIST_SHARDS_MAX_ATTEMPTS = 16;
    private static final Duration DEFAULT_LIST_SHARDS_RETRY_DELAY = Duration.ofSeconds(2);

    private final Duration listShardsRetryDelay;
    private KinesisAsyncClient kinesisAsyncClient;

    /**
     * Creates a wrapper that builds its own Kinesis client on first use.
     */
    public KinesisActions() {
        this(null, DEFAULT_LIST_SHARDS_RETRY_DELAY);
    }

    /**
     * Creates a wrapper around an existing client and a custom ListShards retry
     * delay. Use this constructor in tests to supply a fake client.
     *
     * @param client               the client to use, or null to build one on first use
     * @param listShardsRetryDelay the pause between ListShards retries
     */
    public KinesisActions(KinesisAsyncClient client, Duration listShardsRetryDelay) {
        this.kinesisAsyncClient = client;
        this.listShardsRetryDelay = listShardsRetryDelay;
    }

    /**
     * Retrieves this instance's asynchronous Kinesis client, creating it on first use.
     *
     * @return the {@link KinesisAsyncClient}
     */
    private synchronized KinesisAsyncClient getAsyncClient() {
        if (kinesisAsyncClient == null) {
            // Pass the builder, not a built client, so closing the Kinesis client
            // also closes the HTTP client and releases its Netty threads.
            NettyNioAsyncHttpClient.Builder httpClientBuilder = NettyNioAsyncHttpClient.builder()
                .protocol(Protocol.HTTP1_1)
                .maxConcurrency(100)
                .connectionTimeout(Duration.ofSeconds(60))
                .readTimeout(Duration.ofSeconds(60))
                .writeTimeout(Duration.ofSeconds(60));

            ClientOverrideConfiguration overrideConfig = ClientOverrideConfiguration.builder()
                .apiCallTimeout(Duration.ofMinutes(2))
                .apiCallAttemptTimeout(Duration.ofSeconds(90))
                .retryStrategy(RetryMode.STANDARD)
                .build();

            kinesisAsyncClient = KinesisAsyncClient.builder()
                .httpClientBuilder(httpClientBuilder)
                .overrideConfiguration(overrideConfig)
                .build();
        }
        return kinesisAsyncClient;
    }

    /**
     * Closes this instance's Kinesis client. A later call creates a new client.
     */
    @Override
    public synchronized void close() {
        if (kinesisAsyncClient != null) {
            kinesisAsyncClient.close();
            kinesisAsyncClient = null;
        }
    }

    /**
     * Creates a provisioned Kinesis data stream.
     *
     * @param streamName the name of the stream to create
     * @param shardCount the number of shards for the stream
     * @return a {@link CompletableFuture} that contains the {@link CreateStreamResponse}
     */
    public CompletableFuture<CreateStreamResponse> createStreamAsync(String streamName, int shardCount) {
        CreateStreamRequest request = CreateStreamRequest.builder()
            .streamName(streamName)
            .shardCount(shardCount)
            .build();

        return getAsyncClient().createStream(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceInUseException) {
                    throw new CompletionException(
                        "Stream '" + streamName + "' already exists or is being created.", cause);
                }
                if (cause instanceof LimitExceededException) {
                    throw new CompletionException(
                        "The shard or stream limit for this account was reached. "
                            + "Delete unused streams or request a limit increase.", cause);
                }
                throw new CompletionException("Failed to create stream: " + cause.getMessage(), cause);
            });
    }

    /**
     * Waits until a stream is ACTIVE by using the SDK waiter.
     *
     * @param streamName the name of the stream
     * @return a {@link CompletableFuture} that completes when the stream is ACTIVE
     */
    public CompletableFuture<WaiterResponse<DescribeStreamResponse>> waitForStreamActiveAsync(String streamName) {
        DescribeStreamRequest request = DescribeStreamRequest.builder()
            .streamName(streamName)
            .build();

        return getAsyncClient().waiter().waitUntilStreamExists(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                throw new CompletionException(
                    "Stream '" + streamName + "' did not become ACTIVE: " + cause.getMessage(), cause);
            });
    }

    /**
     * Lists all streams in the account and Region by using the async paginator.
     *
     * @return a {@link CompletableFuture} that contains the list of {@link StreamSummary} objects
     */
    public CompletableFuture<List<StreamSummary>> listStreamsAsync() {
        ListStreamsRequest request = ListStreamsRequest.builder()
            .limit(100)
            .build();

        // The subscriber callback runs on SDK threads, so collect into a thread-safe list.
        List<StreamSummary> streams = Collections.synchronizedList(new ArrayList<>());
        return getAsyncClient().listStreamsPaginator(request)
            .streamSummaries()
            .subscribe(streams::add)
            .handle((ignored, exception) -> {
                if (exception != null) {
                    Throwable cause = unwrap(exception);
                    if (cause instanceof LimitExceededException) {
                        throw new CompletionException(
                            "The request rate is too high. Wait briefly and then retry.", cause);
                    }
                    throw new CompletionException("Failed to list streams: " + cause.getMessage(), cause);
                }
                return streams;
            });
    }

    /**
     * Gets a summary description of a stream without listing its shards.
     *
     * @param streamName the name of the stream to describe
     * @return a {@link CompletableFuture} that contains the {@link StreamDescriptionSummary}
     */
    public CompletableFuture<StreamDescriptionSummary> describeStreamSummaryAsync(String streamName) {
        DescribeStreamSummaryRequest request = DescribeStreamSummaryRequest.builder()
            .streamName(streamName)
            .build();

        return getAsyncClient().describeStreamSummary(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceNotFoundException) {
                    throw new CompletionException(
                        "Stream '" + streamName + "' was not found. Check the stream name.", cause);
                }
                throw new CompletionException("Failed to describe stream: " + cause.getMessage(), cause);
            })
            .thenApply(DescribeStreamSummaryResponse::streamDescriptionSummary);
    }

    /**
     * Lists all shards in a stream. The async client has no paginator for
     * ListShards, so this method follows {@code nextToken} manually.
     * <p>
     * A newly created stream can report ACTIVE before its shards can be listed.
     * ListShards is eventually consistent, so for a short time it can fail with
     * {@link ResourceInUseException} (the stream is still CREATING) or
     * {@link ResourceNotFoundException}. This method retries on those errors
     * every 2 seconds by default, for up to 16 attempts.
     * </p>
     *
     * @param streamName the name of the stream
     * @return a {@link CompletableFuture} that contains the list of {@link Shard} objects
     */
    public CompletableFuture<List<Shard>> listShardsAsync(String streamName) {
        return listShardsWithRetry(streamName, 1)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceNotFoundException) {
                    throw new CompletionException(
                        "Stream '" + streamName + "' was not found. Verify that it is ACTIVE.", cause);
                }
                if (cause instanceof ResourceInUseException) {
                    throw new CompletionException(
                        "Stream '" + streamName + "' is still being created. Wait and then retry.", cause);
                }
                throw new CompletionException("Failed to list shards: " + cause.getMessage(), cause);
            });
    }

    private CompletableFuture<List<Shard>> listShardsWithRetry(String streamName, int attempt) {
        return listShardsPage(streamName, null, new ArrayList<>())
            .handle((shards, exception) -> {
                if (exception == null) {
                    return CompletableFuture.completedFuture(shards);
                }
                Throwable cause = unwrap(exception);
                boolean notReady = cause instanceof ResourceInUseException
                    || cause instanceof ResourceNotFoundException;
                if (notReady && attempt < LIST_SHARDS_MAX_ATTEMPTS) {
                    logger.info("Stream '{}' is not ready for ListShards yet. Retrying...", streamName);
                    // Wait without blocking a thread, then list the shards again from the first page.
                    Executor delay = CompletableFuture.delayedExecutor(
                        listShardsRetryDelay.toMillis(), TimeUnit.MILLISECONDS);
                    return CompletableFuture.runAsync(() -> { }, delay)
                        .thenCompose(ignored -> listShardsWithRetry(streamName, attempt + 1));
                }
                return CompletableFuture.<List<Shard>>failedFuture(cause);
            })
            .thenCompose(Function.identity());
    }

    private CompletableFuture<List<Shard>> listShardsPage(String streamName, String nextToken,
                                                          List<Shard> shards) {
        // A request that includes nextToken must not also include the stream name.
        ListShardsRequest request = nextToken == null
            ? ListShardsRequest.builder().streamName(streamName).build()
            : ListShardsRequest.builder().nextToken(nextToken).build();

        return getAsyncClient().listShards(request)
            .thenCompose(response -> {
                shards.addAll(response.shards());
                if (response.nextToken() != null) {
                    return listShardsPage(streamName, response.nextToken(), shards);
                }
                return CompletableFuture.completedFuture(shards);
            });
    }

    /**
     * Writes a batch of records to a stream in a single call.
     * <p>
     * A response can complete normally even when some records failed. Check
     * {@link PutRecordsResponse#failedRecordCount()} and resend the failed records.
     * </p>
     *
     * @param streamName the name of the stream
     * @param records    the records to write
     * @return a {@link CompletableFuture} that contains the {@link PutRecordsResponse}
     */
    public CompletableFuture<PutRecordsResponse> putRecordsAsync(String streamName,
                                                                 List<PutRecordsRequestEntry> records) {
        PutRecordsRequest request = PutRecordsRequest.builder()
            .streamName(streamName)
            .records(records)
            .build();

        return getAsyncClient().putRecords(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof InvalidArgumentException) {
                    throw new CompletionException(
                        "A parameter is invalid. Each record must be 1 MiB or less, "
                            + "and each request 5 MiB or less.", cause);
                }
                if (cause instanceof ProvisionedThroughputExceededException) {
                    throw new CompletionException(
                        "The write rate exceeds the stream's shard capacity. "
                            + "Back off and retry, or add shards.", cause);
                }
                throw new CompletionException("Failed to put records: " + cause.getMessage(), cause);
            });
    }

    /**
     * Gets a shard iterator for reading records from a shard.
     *
     * @param streamName        the name of the stream
     * @param shardId           the ID of the shard
     * @param shardIteratorType where in the shard to start reading
     * @return a {@link CompletableFuture} that contains the shard iterator
     */
    public CompletableFuture<String> getShardIteratorAsync(String streamName, String shardId,
                                                           ShardIteratorType shardIteratorType) {
        GetShardIteratorRequest request = GetShardIteratorRequest.builder()
            .streamName(streamName)
            .shardId(shardId)
            .shardIteratorType(shardIteratorType)
            .build();

        return getAsyncClient().getShardIterator(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceNotFoundException) {
                    throw new CompletionException(
                        "Stream or shard '" + shardId + "' was not found. Verify the shard ID.", cause);
                }
                throw new CompletionException("Failed to get shard iterator: " + cause.getMessage(), cause);
            })
            .thenApply(GetShardIteratorResponse::shardIterator);
    }

    /**
     * Reads records from a shard by using a shard iterator.
     *
     * @param shardIterator the shard iterator
     * @param limit         the maximum number of records to return
     * @return a {@link CompletableFuture} that contains the {@link GetRecordsResponse}
     */
    public CompletableFuture<GetRecordsResponse> getRecordsAsync(String shardIterator, int limit) {
        GetRecordsRequest request = GetRecordsRequest.builder()
            .shardIterator(shardIterator)
            .limit(limit)
            .build();

        return getAsyncClient().getRecords(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ExpiredIteratorException) {
                    throw new CompletionException(
                        "The shard iterator expired (iterators last 5 minutes). "
                            + "Get a new shard iterator and read again.", cause);
                }
                if (cause instanceof ProvisionedThroughputExceededException) {
                    throw new CompletionException(
                        "The read rate exceeds the shard's capacity. Back off and retry.", cause);
                }
                throw new CompletionException("Failed to get records: " + cause.getMessage(), cause);
            });
    }

    /**
     * Adds or updates tags on a stream.
     *
     * @param streamName the name of the stream
     * @param tags       the tag keys and values to add
     * @return a {@link CompletableFuture} that contains the {@link AddTagsToStreamResponse}
     */
    public CompletableFuture<AddTagsToStreamResponse> addTagsToStreamAsync(String streamName,
                                                                           Map<String, String> tags) {
        AddTagsToStreamRequest request = AddTagsToStreamRequest.builder()
            .streamName(streamName)
            .tags(tags)
            .build();

        return getAsyncClient().addTagsToStream(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceNotFoundException) {
                    throw new CompletionException(
                        "Stream '" + streamName + "' does not exist for tagging.", cause);
                }
                throw new CompletionException("Failed to add tags: " + cause.getMessage(), cause);
            });
    }

    /**
     * Lists all tags on a stream. ListTagsForStream has no paginator, so this
     * method requests the next page while {@code hasMoreTags} is true.
     *
     * @param streamName the name of the stream
     * @return a {@link CompletableFuture} that contains the list of {@link Tag} objects
     */
    public CompletableFuture<List<Tag>> listTagsForStreamAsync(String streamName) {
        return listTagsPage(streamName, null, new ArrayList<>());
    }

    private CompletableFuture<List<Tag>> listTagsPage(String streamName, String exclusiveStartTagKey,
                                                      List<Tag> tags) {
        ListTagsForStreamRequest request = ListTagsForStreamRequest.builder()
            .streamName(streamName)
            .exclusiveStartTagKey(exclusiveStartTagKey)
            .build();

        return getAsyncClient().listTagsForStream(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceNotFoundException) {
                    throw new CompletionException(
                        "Stream '" + streamName + "' was not found when listing tags.", cause);
                }
                throw new CompletionException("Failed to list tags: " + cause.getMessage(), cause);
            })
            .thenCompose(response -> {
                tags.addAll(response.tags());
                if (Boolean.TRUE.equals(response.hasMoreTags()) && !response.tags().isEmpty()) {
                    String lastKey = response.tags().get(response.tags().size() - 1).key();
                    return listTagsPage(streamName, lastKey, tags);
                }
                return CompletableFuture.completedFuture(tags);
            });
    }

    /**
     * Removes tags from a stream.
     *
     * @param streamName the name of the stream
     * @param tagKeys    the keys of the tags to remove
     * @return a {@link CompletableFuture} that contains the {@link RemoveTagsFromStreamResponse}
     */
    public CompletableFuture<RemoveTagsFromStreamResponse> removeTagsFromStreamAsync(String streamName,
                                                                                     List<String> tagKeys) {
        RemoveTagsFromStreamRequest request = RemoveTagsFromStreamRequest.builder()
            .streamName(streamName)
            .tagKeys(tagKeys)
            .build();

        return getAsyncClient().removeTagsFromStream(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceNotFoundException) {
                    throw new CompletionException(
                        "Stream '" + streamName + "' does not exist for tag removal.", cause);
                }
                throw new CompletionException("Failed to remove tags: " + cause.getMessage(), cause);
            });
    }

    /**
     * Registers an enhanced fan-out consumer with a stream.
     *
     * @param streamArn    the ARN of the stream
     * @param consumerName the name of the consumer
     * @return a {@link CompletableFuture} that contains the registered {@link Consumer}
     */
    public CompletableFuture<Consumer> registerStreamConsumerAsync(String streamArn, String consumerName) {
        RegisterStreamConsumerRequest request = RegisterStreamConsumerRequest.builder()
            .streamARN(streamArn)
            .consumerName(consumerName)
            .build();

        return getAsyncClient().registerStreamConsumer(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceInUseException) {
                    throw new CompletionException(
                        "Consumer '" + consumerName + "' already exists or the stream is not available.",
                        cause);
                }
                throw new CompletionException("Failed to register consumer: " + cause.getMessage(), cause);
            })
            .thenApply(RegisterStreamConsumerResponse::consumer);
    }

    /**
     * Describes a registered stream consumer.
     *
     * @param consumerArn the ARN of the consumer
     * @return a {@link CompletableFuture} that contains the {@link ConsumerDescription}
     */
    public CompletableFuture<ConsumerDescription> describeStreamConsumerAsync(String consumerArn) {
        DescribeStreamConsumerRequest request = DescribeStreamConsumerRequest.builder()
            .consumerARN(consumerArn)
            .build();

        return getAsyncClient().describeStreamConsumer(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceNotFoundException) {
                    throw new CompletionException(
                        "The consumer was not found. Check the consumer ARN.", cause);
                }
                throw new CompletionException("Failed to describe consumer: " + cause.getMessage(), cause);
            })
            .thenApply(DescribeStreamConsumerResponse::consumerDescription);
    }

    /**
     * Deregisters an enhanced fan-out consumer from a stream.
     *
     * @param consumerArn the ARN of the consumer
     * @return a {@link CompletableFuture} that contains the {@link DeregisterStreamConsumerResponse}
     */
    public CompletableFuture<DeregisterStreamConsumerResponse> deregisterStreamConsumerAsync(String consumerArn) {
        DeregisterStreamConsumerRequest request = DeregisterStreamConsumerRequest.builder()
            .consumerARN(consumerArn)
            .build();

        return getAsyncClient().deregisterStreamConsumer(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceNotFoundException) {
                    throw new CompletionException(
                        "The consumer was already deregistered or does not exist.", cause);
                }
                throw new CompletionException("Failed to deregister consumer: " + cause.getMessage(), cause);
            });
    }

    /**
     * Deletes a stream, including any registered consumers.
     *
     * @param streamName the name of the stream to delete
     * @return a {@link CompletableFuture} that contains the {@link DeleteStreamResponse}
     */
    public CompletableFuture<DeleteStreamResponse> deleteStreamAsync(String streamName) {
        DeleteStreamRequest request = DeleteStreamRequest.builder()
            .streamName(streamName)
            .enforceConsumerDeletion(true)
            .build();

        return getAsyncClient().deleteStream(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                if (cause instanceof ResourceNotFoundException) {
                    throw new CompletionException(
                        "Stream '" + streamName + "' was not found. It may already be deleted.", cause);
                }
                if (cause instanceof ResourceInUseException) {
                    throw new CompletionException(
                        "Stream '" + streamName + "' is still being created or updated. "
                            + "Wait until it is ACTIVE and then delete it.", cause);
                }
                throw new CompletionException("Failed to delete stream: " + cause.getMessage(), cause);
            });
    }

    /**
     * Waits until a stream is deleted by using the SDK waiter.
     *
     * @param streamName the name of the stream
     * @return a {@link CompletableFuture} that completes when the stream no longer exists
     */
    public CompletableFuture<WaiterResponse<DescribeStreamResponse>> waitForStreamDeletedAsync(String streamName) {
        DescribeStreamRequest request = DescribeStreamRequest.builder()
            .streamName(streamName)
            .build();

        return getAsyncClient().waiter().waitUntilStreamNotExists(request)
            .exceptionally(exception -> {
                Throwable cause = unwrap(exception);
                throw new CompletionException(
                    "Stream '" + streamName + "' was not deleted: " + cause.getMessage(), cause);
            });
    }

    /**
     * Returns the underlying cause of an async failure, which the SDK wraps
     * in a {@link CompletionException}.
     */
    private static Throwable unwrap(Throwable exception) {
        if (exception instanceof CompletionException && exception.getCause() != null) {
            return exception.getCause();
        }
        return exception;
    }
}
```
+ For API details, see the following topics in *AWS SDK for Java 2.x API Reference*.
  + [AddTagsToStream](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/AddTagsToStream)
  + [CreateStream](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/CreateStream)
  + [DeleteStream](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/DeleteStream)
  + [DeregisterStreamConsumer](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/DeregisterStreamConsumer)
  + [DescribeStreamSummary](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/DescribeStreamSummary)
  + [GetRecords](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/GetRecords)
  + [GetShardIterator](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/GetShardIterator)
  + [ListShards](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/ListShards)
  + [ListStreams](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/ListStreams)
  + [ListTagsForStream](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/ListTagsForStream)
  + [PutRecord](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/PutRecord)
  + [PutRecords](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/PutRecords)
  + [RegisterStreamConsumer](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/RegisterStreamConsumer)
  + [RemoveTagsFromStream](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/RemoveTagsFromStream)

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/kinesis#code-examples). 
Run the Kinesis Data Streams basics scenario.  

```python
def run_scenario(kinesis_wrapper):
    """
    Runs the Kinesis Data Streams basics scenario.

    :param kinesis_wrapper: A KinesisWrapper instance.
    """
    stream_name = f"sdk-example-stream-{int(time.time())}"
    consumer_name = "sdk-example-consumer"
    consumer_arn = None
    stream_arn = None

    print(DASHES)
    print("Welcome to the Amazon Kinesis Data Streams Scenario.")
    print(
        "This scenario demonstrates advanced stream management, batch data\n"
        "ingestion, shard inspection, tagging, and enhanced fan-out consumers."
    )
    print(DASHES)

    try:
        # --- Setup: Create stream ---
        print("\nSetting up resources...")
        print(f"Creating Kinesis stream: {stream_name}")
        kinesis_wrapper.kinesis_client.create_stream(
            StreamName=stream_name, ShardCount=1
        )
        print("Waiting for stream to become ACTIVE...")
        summary = kinesis_wrapper.wait_for_stream_active(stream_name)
        stream_arn = summary.get("StreamARN", "")
        print("Stream is now ACTIVE.")
        print(DASHES)

        # --- Step 1: List Streams ---
        print("\nStep 1: Listing streams in your account...")
        streams = kinesis_wrapper.list_streams()
        for s in streams:
            mode = s.get("StreamModeDetails", dict()).get("StreamMode", "N/A")
            print(
                f"  Stream: {s.get('StreamName')} "
                f"(Status: {s.get('StreamStatus')}, Mode: {mode})"
            )
        found = any(s.get("StreamName") == stream_name for s in streams)
        print(
            f"Found {len(streams)} stream(s). "
            f"Our scenario stream is {'present' if found else 'NOT found'}."
        )
        print(DASHES)

        # --- Step 2: Describe Stream Summary ---
        print("\nStep 2: Describing stream summary...")
        summary = kinesis_wrapper.describe_stream_summary(stream_name)
        print(f"  Stream Name: {summary.get('StreamName')}")
        print(f"  Stream ARN: {summary.get('StreamARN')}")
        print(f"  Status: {summary.get('StreamStatus')}")
        print(f"  Retention Period: {summary.get('RetentionPeriodHours')} hours")
        print(f"  Open Shard Count: {summary.get('OpenShardCount')}")
        print(f"  Encryption: {summary.get('EncryptionType', 'NONE')}")
        mode = summary.get("StreamModeDetails", dict()).get("StreamMode", "N/A")
        print(f"  Stream Mode: {mode}")
        stream_arn = summary.get("StreamARN", stream_arn)
        print(DASHES)

        # --- Step 3: List Shards ---
        print("\nStep 3: Listing shards in the stream...")
        shards = kinesis_wrapper.list_shards(stream_name)
        first_shard_id = None
        for shard in shards:
            shard_id = shard.get("ShardId", "")
            if first_shard_id is None:
                first_shard_id = shard_id
            hash_range = shard.get("HashKeyRange", dict())
            seq_range = shard.get("SequenceNumberRange", dict())
            print(f"  Shard ID: {shard_id}")
            print(
                f"    Hash Key Range: {hash_range.get('StartingHashKey')} - "
                f"{hash_range.get('EndingHashKey')}"
            )
            print(
                f"    Starting Sequence Number: "
                f"{seq_range.get('StartingSequenceNumber')}"
            )
        print(f"Found {len(shards)} shard(s).")
        print(DASHES)

        # --- Step 4: PutRecords ---
        print("\nStep 4: Putting 5 records into the stream using PutRecords...")
        sensor_data = [
            {
                "sensor_id": "sensor-001",
                "temperature": 72.5,
                "timestamp": "2024-01-15T10:00:00Z",
            },
            {
                "sensor_id": "sensor-002",
                "temperature": 68.3,
                "timestamp": "2024-01-15T10:00:01Z",
            },
            {
                "sensor_id": "sensor-001",
                "temperature": 73.1,
                "timestamp": "2024-01-15T10:00:02Z",
            },
            {
                "sensor_id": "sensor-003",
                "temperature": 75.8,
                "timestamp": "2024-01-15T10:00:03Z",
            },
            {
                "sensor_id": "sensor-002",
                "temperature": 67.9,
                "timestamp": "2024-01-15T10:00:04Z",
            },
        ]
        records = [
            {
                "Data": json.dumps(data).encode("utf-8"),
                "PartitionKey": data["sensor_id"],
            }
            for data in sensor_data
        ]
        put_response = kinesis_wrapper.put_records(stream_name, records)
        for idx, rec in enumerate(put_response.get("Records", list()), 1):
            if rec.get("ErrorCode"):
                print(
                    f"  Record {idx}: FAILED - {rec.get('ErrorCode')}: "
                    f"{rec.get('ErrorMessage')}"
                )
            else:
                print(
                    f"  Record {idx}: ShardId={rec.get('ShardId')}, "
                    f"SequenceNumber={rec.get('SequenceNumber')}"
                )
        failed = put_response.get("FailedRecordCount", 0)
        print(f"Successfully put 5 record(s) with {failed} failures.")
        print(DASHES)

        # --- Step 5: GetShardIterator and read records ---
        print("\nStep 5: Getting shard iterator (TRIM_HORIZON) and reading records...")
        shard_iterator = kinesis_wrapper.get_shard_iterator(
            stream_name, first_shard_id, "TRIM_HORIZON"
        )
        print(f"  Obtained shard iterator for {first_shard_id}.")
        print("  Reading records from the stream...")
        get_response = kinesis_wrapper.kinesis_client.get_records(
            ShardIterator=shard_iterator, Limit=10
        )
        data_records = get_response.get("Records", list())
        for idx, rec in enumerate(data_records, 1):
            payload = rec.get("Data", b"").decode("utf-8")
            print(f"  Record {idx}: {payload}")
        print(f"Read {len(data_records)} record(s) from the stream.")
        print(DASHES)

        # --- Step 6: Add Tags ---
        print("\nStep 6: Adding tags to the stream...")
        tags = {
            "Project": "kinesis-demo",
            "Environment": "development",
            "CostCenter": "12345",
        }
        kinesis_wrapper.add_tags_to_stream(stream_name, tags)
        for key, value in tags.items():
            print(f"  Added tag: {key} = {value}")
        print("Tags added successfully.")
        print(DASHES)

        # --- Step 7: List Tags ---
        print("\nStep 7: Listing tags for the stream...")
        tag_list, has_more_tags = kinesis_wrapper.list_tags_for_stream(stream_name)
        for tag in tag_list:
            print(f"  Tag: {tag.get('Key')} = {tag.get('Value')}")
        print(f"Found {len(tag_list)} tag(s). HasMoreTags: {has_more_tags}")
        print(DASHES)

        # --- Step 8: Remove Tags ---
        print("\nStep 8: Removing the CostCenter tag from the stream...")
        kinesis_wrapper.remove_tags_from_stream(stream_name, ["CostCenter"])
        print("Tag removed successfully.")
        print("Verifying remaining tags...")
        remaining_tags, _ = kinesis_wrapper.list_tags_for_stream(stream_name)
        for tag in remaining_tags:
            print(f"  Tag: {tag.get('Key')} = {tag.get('Value')}")
        print(f"Confirmed: {len(remaining_tags)} tag(s) remaining after removal.")
        print(DASHES)

        # --- Step 9: Register Consumer ---
        print("\nStep 9: Registering an enhanced fan-out consumer...")
        consumer = kinesis_wrapper.register_stream_consumer(stream_arn, consumer_name)
        consumer_arn = consumer.get("ConsumerARN", "")
        print(f"  Consumer Name: {consumer.get('ConsumerName')}")
        print(f"  Consumer ARN: {consumer_arn}")
        print(f"  Status: {consumer.get('ConsumerStatus')}")
        print("Waiting for consumer to become ACTIVE...")
        desc = kinesis_wrapper.wait_for_consumer_active(stream_arn, consumer_name)
        print(f"  Consumer status: {desc.get('ConsumerStatus')}")
        print("Enhanced fan-out consumer registered successfully.")
        print(DASHES)

        # --- Step 10: Deregister Consumer ---
        print("\nStep 10: Deregistering the enhanced fan-out consumer...")
        kinesis_wrapper.deregister_stream_consumer(consumer_arn)
        print(f"Consumer '{consumer_name}' deregistered successfully.")
        print("Enhanced fan-out charges will stop for this consumer.")
        consumer_arn = None
        print(DASHES)

    finally:
        # --- Cleanup ---
        print(DASHES)
        print("Cleaning up resources...")

        # Deregister consumer if still registered
        if consumer_arn:
            print("Ensuring consumer is deregistered...")
            try:
                kinesis_wrapper.deregister_stream_consumer(consumer_arn)
                print("  Consumer deregistered during cleanup.")
            except ClientError as err:
                if err.response["Error"]["Code"] == "ResourceNotFoundException":
                    print("  Consumer already deregistered.")
                else:
                    logger.error("Error deregistering consumer: %s", err)

        # Delete the stream
        print(f"Deleting stream: {stream_name}")
        try:
            kinesis_wrapper.kinesis_client.delete_stream(
                StreamName=stream_name, EnforceConsumerDeletion=True
            )
            print("Waiting for stream deletion to complete...")
            # Use the built-in waiter so the expected "not found" result
            # isn't logged as an error while polling.
            waiter = kinesis_wrapper.kinesis_client.get_waiter("stream_not_exists")
            waiter.wait(
                StreamName=stream_name,
                WaiterConfig={"Delay": 2, "MaxAttempts": 60},
            )
            print("Stream deleted successfully.")
        except WaiterError as err:
            logger.error("Timed out waiting for stream deletion: %s", err)
        except ClientError as err:
            if err.response["Error"]["Code"] == "ResourceNotFoundException":
                print("Stream already deleted.")
            else:
                logger.error("Error deleting stream: %s", err)

        print(DASHES)
        print("Amazon Kinesis Data Streams scenario complete!")


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")
    wrapper = KinesisWrapper.from_client()
    run_scenario(wrapper)
```
Define a wrapper class that is called by the scenario to manage Kinesis actions.  

```python
class KinesisWrapper:
    """Encapsulates Amazon Kinesis Data Streams operations."""

    def __init__(self, kinesis_client):
        """
        Initializes the KinesisWrapper with a Kinesis client.

        :param kinesis_client: A Boto3 Kinesis client.
        """
        self.kinesis_client = kinesis_client

    @classmethod
    def from_client(cls):
        """
        Creates a KinesisWrapper instance with a default Kinesis client.

        :return: A KinesisWrapper instance.
        """
        kinesis_client = boto3.client("kinesis")
        return cls(kinesis_client)


    def list_streams(self, limit=100):
        """
        Lists Kinesis data streams in the account.

        :param limit: The maximum number of streams to list.
        :return: A list of stream summary dictionaries.
        """
        try:
            streams = list()
            response = self.kinesis_client.list_streams(Limit=limit)
            streams.extend(response.get("StreamSummaries", list()))
            while response.get("HasMoreStreams", False):
                summaries = response.get("StreamSummaries", list())
                if not summaries:
                    break
                next_name = summaries[-1]["StreamName"]
                response = self.kinesis_client.list_streams(
                    Limit=limit, ExclusiveStartStreamName=next_name
                )
                streams.extend(response.get("StreamSummaries", list()))
            logger.info("Listed %s stream(s).", len(streams))
            return streams
        except ClientError as err:
            if err.response["Error"]["Code"] == "LimitExceededException":
                logger.error(
                    "Request rate too high for ListStreams. Retry after a brief delay."
                )
            raise


    def describe_stream_summary(self, stream_name):
        """
        Provides a summarized description of a Kinesis data stream.

        :param stream_name: The name of the stream to describe.
        :return: A dictionary containing the stream description summary.
        """
        try:
            response = self.kinesis_client.describe_stream_summary(
                StreamName=stream_name
            )
            summary = response.get("StreamDescriptionSummary", dict())
            logger.info(
                "Described stream summary for '%s'. Status: %s.",
                stream_name,
                summary.get("StreamStatus", "UNKNOWN"),
            )
            return summary
        except ClientError as err:
            if err.response["Error"]["Code"] == "ResourceNotFoundException":
                logger.error(
                    "Stream '%s' not found. Verify the stream name.", stream_name
                )
            raise


    def list_shards(self, stream_name, max_wait=30, poll_interval=2):
        """
        Lists the shards in a Kinesis data stream.

        A freshly created stream can report ACTIVE via DescribeStreamSummary
        before its shards are listable. Because ListShards is eventually
        consistent, it may briefly raise ResourceInUseException ("in state
        CREATING") or ResourceNotFoundException. This method retries on those
        errors until the shards become available or ``max_wait`` elapses.

        :param stream_name: The name of the stream whose shards to list.
        :param max_wait: Maximum seconds to retry while the stream is still
                         settling after creation.
        :param poll_interval: Seconds between retries.
        :return: A list of shard dictionaries.
        """
        elapsed = 0
        while True:
            try:
                shards = list()
                response = self.kinesis_client.list_shards(StreamName=stream_name)
                shards.extend(response.get("Shards", list()))
                while "NextToken" in response:
                    response = self.kinesis_client.list_shards(
                        NextToken=response["NextToken"]
                    )
                    shards.extend(response.get("Shards", list()))
                logger.info(
                    "Listed %s shard(s) for stream '%s'.", len(shards), stream_name
                )
                return shards
            except ClientError as err:
                code = err.response["Error"]["Code"]
                retryable = ("ResourceInUseException", "ResourceNotFoundException")
                if code in retryable and elapsed < max_wait:
                    logger.info(
                        "Stream '%s' not ready for ListShards yet. Retrying...",
                        stream_name,
                    )
                    time.sleep(poll_interval)
                    elapsed += poll_interval
                    continue
                if code == "ResourceNotFoundException":
                    logger.error(
                        "Stream '%s' not found. Verify the stream is ACTIVE.",
                        stream_name,
                    )
                raise


    def put_records(self, stream_name, records):
        """
        Writes multiple data records into a Kinesis data stream in a single call.

        :param stream_name: The name of the stream to write records to.
        :param records: A list of dicts, each with 'Data' (bytes) and 'PartitionKey' (str).
        :return: The response from the PutRecords call.
        """
        try:
            response = self.kinesis_client.put_records(
                StreamName=stream_name, Records=records
            )
            failed_count = response.get("FailedRecordCount", 0)
            logger.info(
                "Put %s record(s) to stream '%s' with %s failure(s).",
                len(records),
                stream_name,
                failed_count,
            )
            return response
        except ClientError as err:
            if err.response["Error"]["Code"] == "InvalidArgumentException":
                logger.error(
                    "Invalid argument for PutRecords. Check record sizes and parameters."
                )
            raise


    def get_shard_iterator(self, stream_name, shard_id, iterator_type="TRIM_HORIZON"):
        """
        Gets a shard iterator for reading data records from a shard.

        :param stream_name: The name of the stream.
        :param shard_id: The ID of the shard.
        :param iterator_type: The shard iterator type (e.g., TRIM_HORIZON, LATEST).
        :return: A shard iterator string.
        """
        try:
            response = self.kinesis_client.get_shard_iterator(
                StreamName=stream_name,
                ShardId=shard_id,
                ShardIteratorType=iterator_type,
            )
            shard_iterator = response.get("ShardIterator", None)
            logger.info(
                "Got shard iterator for shard '%s' of type '%s'.",
                shard_id,
                iterator_type,
            )
            return shard_iterator
        except ClientError as err:
            if err.response["Error"]["Code"] == "ResourceNotFoundException":
                logger.error(
                    "Stream '%s' or shard '%s' not found. Verify shard ID is correct.",
                    stream_name,
                    shard_id,
                )
            raise


    def add_tags_to_stream(self, stream_name, tags):
        """
        Adds or updates tags for a Kinesis data stream.

        :param stream_name: The name of the stream to tag.
        :param tags: A dictionary of tag key-value pairs.
        """
        try:
            self.kinesis_client.add_tags_to_stream(StreamName=stream_name, Tags=tags)
            logger.info("Added %s tag(s) to stream '%s'.", len(tags), stream_name)
        except ClientError as err:
            if err.response["Error"]["Code"] == "ResourceNotFoundException":
                logger.error("Stream '%s' not found. Cannot add tags.", stream_name)
            raise


    def list_tags_for_stream(self, stream_name):
        """
        Lists the tags for a Kinesis data stream.

        :param stream_name: The name of the stream whose tags to list.
        :return: A tuple of (list of tag dictionaries with 'Key' and 'Value',
                 bool indicating whether more tags are available).
        """
        try:
            response = self.kinesis_client.list_tags_for_stream(StreamName=stream_name)
            tags = response.get("Tags", list())
            has_more = response.get("HasMoreTags", False)
            logger.info(
                "Listed %s tag(s) for stream '%s'. HasMoreTags: %s.",
                len(tags),
                stream_name,
                has_more,
            )
            return tags, has_more
        except ClientError as err:
            if err.response["Error"]["Code"] == "ResourceNotFoundException":
                logger.error("Stream '%s' not found when listing tags.", stream_name)
            raise


    def remove_tags_from_stream(self, stream_name, tag_keys):
        """
        Removes tags from a Kinesis data stream.

        :param stream_name: The name of the stream to remove tags from.
        :param tag_keys: A list of tag keys to remove.
        """
        try:
            self.kinesis_client.remove_tags_from_stream(
                StreamName=stream_name, TagKeys=tag_keys
            )
            logger.info("Removed tag(s) %s from stream '%s'.", tag_keys, stream_name)
        except ClientError as err:
            if err.response["Error"]["Code"] == "ResourceNotFoundException":
                logger.error("Stream '%s' not found for tag removal.", stream_name)
            raise


    def register_stream_consumer(self, stream_arn, consumer_name):
        """
        Registers an enhanced fan-out consumer with a Kinesis data stream.

        :param stream_arn: The ARN of the stream.
        :param consumer_name: The name for the consumer.
        :return: A dictionary containing consumer details.
        """
        try:
            response = self.kinesis_client.register_stream_consumer(
                StreamARN=stream_arn, ConsumerName=consumer_name
            )
            consumer = response.get("Consumer", dict())
            logger.info(
                "Registered consumer '%s' with status '%s'.",
                consumer_name,
                consumer.get("ConsumerStatus", "UNKNOWN"),
            )
            return consumer
        except ClientError as err:
            if err.response["Error"]["Code"] == "ResourceInUseException":
                logger.error(
                    "Consumer '%s' already exists or stream is not available.",
                    consumer_name,
                )
            raise


    def deregister_stream_consumer(self, consumer_arn):
        """
        Deregisters an enhanced fan-out consumer.

        :param consumer_arn: The ARN of the consumer to deregister.
        """
        try:
            self.kinesis_client.deregister_stream_consumer(ConsumerARN=consumer_arn)
            logger.info("Deregistered consumer with ARN '%s'.", consumer_arn)
        except ClientError as err:
            if err.response["Error"]["Code"] == "ResourceNotFoundException":
                logger.error(
                    "Consumer not found. It may have already been deregistered."
                )
            raise
```
+ For API details, see the following topics in *AWS SDK for Python (Boto3) API Reference*.
  + [AddTagsToStream](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/AddTagsToStream)
  + [CreateStream](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/CreateStream)
  + [DeleteStream](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/DeleteStream)
  + [DeregisterStreamConsumer](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/DeregisterStreamConsumer)
  + [DescribeStreamSummary](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/DescribeStreamSummary)
  + [GetRecords](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/GetRecords)
  + [GetShardIterator](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/GetShardIterator)
  + [ListShards](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/ListShards)
  + [ListStreams](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/ListStreams)
  + [ListTagsForStream](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/ListTagsForStream)
  + [PutRecord](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/PutRecord)
  + [PutRecords](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/PutRecords)
  + [RegisterStreamConsumer](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/RegisterStreamConsumer)
  + [RemoveTagsFromStream](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/RemoveTagsFromStream)

------
#### [ SAP ABAP ]

**SDK for SAP ABAP**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/sap-abap/services/kns#code-examples). 

```sap-abap
    DATA lo_stream_describe_result TYPE REF TO /aws1/cl_knsdescrstreamoutput.
    DATA lo_stream_description TYPE REF TO /aws1/cl_knsstreamdescription.
    DATA lo_sharditerator TYPE REF TO /aws1/cl_knsgetsharditerator01.
    DATA lo_record_result TYPE REF TO /aws1/cl_knsputrecordoutput.

    "Create stream."
    TRY.
        lo_kns->createstream(
            iv_streamname = iv_stream_name
            iv_shardcount = iv_shard_count ).
        MESSAGE 'Stream created.' TYPE 'I'.
      CATCH /aws1/cx_knsinvalidargumentex.
        MESSAGE 'The specified argument was not valid.' TYPE 'E'.
      CATCH /aws1/cx_knslimitexceededex.
        MESSAGE 'The request processing has failed because of a limit exceeded exception.' TYPE 'E'.
      CATCH /aws1/cx_knsresourceinuseex.
        MESSAGE 'The request processing has failed because the resource is in use.' TYPE 'E'.
    ENDTRY.

    "Wait for stream to becomes active."
    lo_stream_describe_result = lo_kns->describestream( iv_streamname = iv_stream_name ).
    lo_stream_description = lo_stream_describe_result->get_streamdescription( ).
    WHILE lo_stream_description->get_streamstatus( ) <> 'ACTIVE'.
      IF sy-index = 30.
        EXIT.               "maximum 5 minutes"
      ENDIF.
      WAIT UP TO 10 SECONDS.
      lo_stream_describe_result = lo_kns->describestream( iv_streamname = iv_stream_name ).
      lo_stream_description = lo_stream_describe_result->get_streamdescription( ).
    ENDWHILE.

    "Create record."
    TRY.
        lo_record_result = lo_kns->putrecord(
            iv_streamname = iv_stream_name
            iv_data       = iv_data
            iv_partitionkey = iv_partition_key ).
        MESSAGE 'Record created.' TYPE 'I'.
      CATCH /aws1/cx_knsinvalidargumentex.
        MESSAGE 'The specified argument was not valid.' TYPE 'E'.
      CATCH /aws1/cx_knskmsaccessdeniedex.
        MESSAGE 'You do not have permission to perform this AWS KMS action.' TYPE 'E'.
      CATCH /aws1/cx_knskmsdisabledex.
        MESSAGE 'KMS key used is disabled.' TYPE 'E'.
      CATCH /aws1/cx_knskmsinvalidstateex.
        MESSAGE 'KMS key used is in an invalid state. ' TYPE 'E'.
      CATCH /aws1/cx_knskmsnotfoundex.
        MESSAGE 'KMS key used is not found.' TYPE 'E'.
      CATCH /aws1/cx_knskmsoptinrequired.
        MESSAGE 'KMS key option is required.' TYPE 'E'.
      CATCH /aws1/cx_knskmsthrottlingex.
        MESSAGE 'The rate of requests to AWS KMS is exceeding the request quotas.' TYPE 'E'.
      CATCH /aws1/cx_knsprovthruputexcdex.
        MESSAGE 'The request rate for the stream is too high, or the requested data is too large for the available throughput.' TYPE 'E'.
      CATCH /aws1/cx_knsresourcenotfoundex.
        MESSAGE 'Resource being accessed is not found.' TYPE 'E'.
    ENDTRY.

    "Create a shard iterator in order to read the record."
    TRY.
        lo_sharditerator = lo_kns->getsharditerator(
          iv_shardid = lo_record_result->get_shardid( )
          iv_sharditeratortype = iv_sharditeratortype
          iv_streamname = iv_stream_name ).
        MESSAGE 'Shard iterator created.' TYPE 'I'.
      CATCH /aws1/cx_knsinvalidargumentex.
        MESSAGE 'The specified argument was not valid.' TYPE 'E'.
      CATCH /aws1/cx_knsprovthruputexcdex.
        MESSAGE 'The request rate for the stream is too high, or the requested data is too large for the available throughput.' TYPE 'E'.
      CATCH /aws1/cx_sgmresourcenotfound.
        MESSAGE 'Resource being accessed is not found.' TYPE 'E'.
    ENDTRY.

    "Read the record."
    TRY.
        oo_result = lo_kns->getrecords(                    " oo_result is returned for testing purposes. "
            iv_sharditerator   = lo_sharditerator->get_sharditerator( ) ).
        MESSAGE 'Shard iterator created.' TYPE 'I'.
      CATCH /aws1/cx_knsexpirediteratorex.
        MESSAGE 'Iterator expired.' TYPE 'E'.
      CATCH /aws1/cx_knsinvalidargumentex.
        MESSAGE 'The specified argument was not valid.' TYPE 'E'.
      CATCH /aws1/cx_knskmsaccessdeniedex.
        MESSAGE 'You do not have permission to perform this AWS KMS action.' TYPE 'E'.
      CATCH /aws1/cx_knskmsdisabledex.
        MESSAGE 'KMS key used is disabled.' TYPE 'E'.
      CATCH /aws1/cx_knskmsinvalidstateex.
        MESSAGE 'KMS key used is in an invalid state. ' TYPE 'E'.
      CATCH /aws1/cx_knskmsnotfoundex.
        MESSAGE 'KMS key used is not found.' TYPE 'E'.
      CATCH /aws1/cx_knskmsoptinrequired.
        MESSAGE 'KMS key option is required.' TYPE 'E'.
      CATCH /aws1/cx_knskmsthrottlingex.
        MESSAGE 'The rate of requests to AWS KMS is exceeding the request quotas.' TYPE 'E'.
      CATCH /aws1/cx_knsprovthruputexcdex.
        MESSAGE 'The request rate for the stream is too high, or the requested data is too large for the available throughput.' TYPE 'E'.
      CATCH /aws1/cx_knsresourcenotfoundex.
        MESSAGE 'Resource being accessed is not found.' TYPE 'E'.
    ENDTRY.

    "Delete stream."
    TRY.
        lo_kns->deletestream(
            iv_streamname = iv_stream_name ).
        MESSAGE 'Stream deleted.' TYPE 'I'.
      CATCH /aws1/cx_knslimitexceededex.
        MESSAGE 'The request processing has failed because of a limit exceeded exception.' TYPE 'E'.
      CATCH /aws1/cx_knsresourceinuseex.
        MESSAGE 'The request processing has failed because the resource is in use.' TYPE 'E'.
    ENDTRY.
```
+ For API details, see the following topics in *AWS SDK for SAP ABAP API reference*.
  + [AddTagsToStream](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [CreateStream](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [DeleteStream](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [DeregisterStreamConsumer](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [DescribeStreamSummary](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [GetRecords](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [GetShardIterator](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [ListShards](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [ListStreams](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [ListTagsForStream](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [PutRecord](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [PutRecords](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [RegisterStreamConsumer](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)
  + [RemoveTagsFromStream](https://docs.aws.amazon.com/sdk-for-sap-abap/v1/api/latest/index.html)

------

For a complete list of AWS SDK developer guides and code examples, see [Using this service with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.