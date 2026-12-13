

**AWS Mainframe Modernization self-managed experience** is no longer open to new customers. For capabilities similar to AWS Mainframe Modernization self-managed experience, explore capabilities from vendor-direct offerings and from AWS Transform. Existing customers can continue to use the service as normal. For more information, see [AWS Mainframe Modernization availability change](https://docs.aws.amazon.com/m2/latest/userguide/mainframe-modernization-availability-change.html). 

**AWS Mainframe Modernization Service (Managed Runtime Environment experience)** is no longer open to new customers. For capabilities similar to AWS Mainframe Modernization Service (Managed Runtime Environment experience) explore AWS Mainframe Modernization Service (Self-Managed Experience). Existing customers can continue to use the service as normal. For more information, see [AWS Mainframe Modernization availability change](https://docs.aws.amazon.com/m2/latest/userguide/mainframe-modernization-availability-change.html). 

# AWS Transform for mainframe Runtime Redis Error Codes

Redis error codes, prefixed with `BA-R`.

## Redis Configuration Errors
<a name="redis-configuration-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R0001 | Fatal | Missing Redis configuration for feature through specified path. Either specify the configuration at the given path or define global Redis settings. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0002 | Fatal | Error retrieving Redis configuration variables from path %s: %s. Check configuration file and environment settings. |  | 
| BA-R0003 | Warn | No explicite Redis configuration found for path. Gapwalk Redis configuration will be used for connection. You can ignore if intended. |  | 
| BA-R0004 | Fatal | Error retrieving Redis configuration variables from path %s. Check configuration file and environment settings. |  | 
| BA-R0005 | Fatal | Redis Configuration Error : Missing Redis configuration parameter %s. Please add the required parameter. |  | 

## Redis Property Validation Errors
<a name="redis-property-validation-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R0020 | Error | Redis Configuration Error: Invalid Redis configuration value for parameter. |  | 
| BA-R0021 | Fatal | Redis Configuration Error: Invalid Redis mode. Must be one of the two specified modes. |  | 
| BA-R0022 | Error | Error setting property. Check property value format and constraints. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0023 | Error | Property key or value is null for entry in properties map. Ensure all property keys and values are non-null. |  | 
| BA-R0024 | Error | Unknown or unsupported Property key. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0025 | Error | Invalid numeric value for property. Ensure the value can be converted to the required numeric type. |  | 

## Redis Connection Errors
<a name="redis-connection-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R0080 | Info | Successfully established Redis connection for : %s | Informational success log. | 
| BA-R0081 | Fatal | Failed to connect to Redis server - Connection refused. Verify Redis server is running and the host/port are correct. |  | 
| BA-R0082 | Fatal | Connection timeout while connecting to Redis server. Check network connectivity or increase connection timeout. |  | 
| BA-R0083 | Fatal | Read timeout while connecting to Redis server. Check Redis server performance or increase read timeout. |  | 
| BA-R0084 | Fatal | SSL error connecting to Redis. Verify SSL settings and certificates. |  | 
| BA-R0085 | Fatal | Failed to establish Redis connection. Check Redis server status and configuration. |  | 
| BA-R0086 | Fatal | Authentication failed for Redis connection. Verify Redis authentication credentials. |  | 
| BA-R0087 | Fatal | Redis data exception. Check Redis server logs for more details. |  | 
| BA-R0088 | Fatal | Unexpected error connecting to Redis for prefix %s (Host: %s, Port: %d): %s. Details: %s. Review error message and Redis configuration. |  | 
| BA-R0089 | Fatal | Unexpected error connecting to Redis for path : %s. Details: %s. Review error message and Redis configuration. |  | 
| BA-R0090 | Fatal | Failed to create Redis pool configuration. Review error message and Redis configuration. |  | 
| BA-R0091 | Warn | Redis client I/O thread %s (%s) has run no task for %d ms (pending tasks: %d). Thread stack:%s Commands cannot be written on the connections served by this thread until it runs again. Look for the blocking call in the thread stack |  | 
| BA-R0092 | Warn | Closed %d Redis connection(s) served by the stalled I/O thread %s. The connection pools open new connections on demand. |  | 
| BA-R0093 | Warn | Redis client I/O thread stall timeout of %d ms is below the minimum, %d ms is used instead A shorter timeout would report threads that are only busy. Set bluesam.redis.eventLoopStallTimeoutMillis to at least the minimum, or to 0 to disable the check |  | 

## Feature-specific Configuration Errors
<a name="feature-specific-configuration-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R0100 | Error | Blusam Cache Configuration Error: Blusam cache is configured to use redis (bluesam.cache : redis) the required hostName and port configuration missing are missing. Either specify the Redis configuration at path bluesam.redis or define global Redis settings using the gapwalk.redis. If you don't want to use redis, either remove the blusam.cache property for default or set it to a different value. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0200 | Error | Blusam Locks Configuration Error: Blusam locks is configured to use redis (bluesam.locks : redis) the required hostName and port configuration missing are missing. Either specify the Redis configuration at path bluesam.locks or define global Redis settings using the gapwalk.redis. If you don't want to use redis, either remove the blusam.locks property for default or set it to a different value. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0300 | Error | Gapwalk File Locks Configuration Error: Gapwalk file locks is configured to use redis (filesLocks.provider : redis) the required hostName and port configuration missing are missing. Either specify the Redis configuration at path filesLocks.redis or define global Redis settings using the gapwalk.redis. If you don't want to use redis, either remove the filesLocks.provider property for default or set it to a different value. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0400 | Error | Dataset Catalog Configuration Error: Dataset catalog is configured to use redis (datasimplifier.catalogImplementation : redis) the required hostName and port configuration missing are missing. Either specify the Redis configuration at path datasimplifier.redis or define global Redis settings using the gapwalk.redis. If you don't want to use redis, either remove the datasimplifier.catalogImplementation property for default or set it to a different value. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0500 | Error | Session Cache Configuration Error: Session cache is configured to use redis (spring.session.store-type : redis) the required hostName and port configuration missing are missing. Either specify the Redis configuration at path jics.redis or define global Redis settings using the gapwalk.redis. If you don't want to use redis, either remove the spring.session.store-type property for default or set it to a different value. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0550 | Error | Session Tracker Configuration Error: Session tracker is configured to use redis (session-tracker.store-type : redis) the required hostName and port configuration missing are missing. Either specify the Redis configuration at path session-tracker.redis or define global Redis settings using the gapwalk.redis. If you don't want to use redis, either remove the session-tracker.store-type property for default or set it to a different value. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0600 | Error | JICS Resource Definitions Configuration Error: JICS resource definitions is configured to use redis (jics.resource-definitions.store-type : redis) the required hostName and port configuration missing are missing. Either specify the Redis configuration at path jics.redis or define global Redis settings using the gapwalk.redis. If you don't want to use redis, either remove the jics.resource-definitions.store-type property for default or set it to a different value. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0700 | Error | JICS TS Queues Configuration Error: JICS TS queues is configured to use redis (jics.parameters.tsqimpl : redis) the required hostName and port configuration missing are missing. Either specify the Redis configuration at path jics.queues.ts.redis or define global Redis settings using the gapwalk.redis. If you don't want to use redis, either remove the jics.parameters.tsqimpl property for default or set it to a different value. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0800 | Error | JCL Checkpoint Configuration Error: JCL checkpoint is configured to use redis (jcl.checkpoint.provider : redis) the required hostname and port configuration missing are missing. Either specify the Redis configuration at path jcl.redis or define global Redis settings using the gapwalk.redis. If you don't want to use redis, either remove the jcl.checkpoint.provider property for default or set it to a different value. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 
| BA-R0900 | Error | Blu4iv Locks Configuration Error: Blu4iv locks is configured to use redis (blu4iv.lock : redis) the required hostName and port configuration missing are missing. Either specify the Redis configuration at path blu4iv.lock.redis or define global Redis settings using the gapwalk.redis. If you don't want to use redis, either remove the blu4iv.lock property for default or set it to a different value. | [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md) | 

## Blusam Redis Cache Errors
<a name="blusam-redis-cache-errors"></a>

### Blusam Redis Cache Configuration & Connection Errors
<a name="blusam-redis-cache-configuration-connection-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R1200 | Error | Failed to initialize \*\*\*\*\*\*\* Redis cache. Verify Redis connection and configuration parameters. |  | 
| BA-R1201 | Error | Failed to close Redis connection. Check Redis connection state and verify that a connection was previously established. This error may occur if attempting to close a non-existent connection. |  | 
| BA-R1202 | Warn | Bluesam legacy key index skipped: %s Clears of datasets without tracked ids keep the full keyspace clear. Check the Redis connection; the index is retried at the next startup. |  | 
| BA-R1203 | Warn | Bluesam legacy key index not used: Redis maxmemory-policy is '%s'. An allkeys-\* policy can evict an id set while its keys remain, so the first clear of each dataset, and the next one after its id set is evicted, scan the whole keyspace. Use a volatile-\* or noeviction policy to make those clears scan-free too. |  | 

### Cache Operations
<a name="cache-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R1300 | Error | Failed to get cache for name. Verify cache name and Redis connection. |  | 
| BA-R1301 | Error | Failed to get cache indexes for name. Verify cache name and Redis connection. |  | 

### Metadata Management
<a name="metadata-management"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R1400 | Error | Failed to retrieve metadata for cache. Check metadata key and Redis connection. |  | 
| BA-R1401 | Error | Failed to store metadata for cache. Verify metadata object and Redis connection. |  | 
| BA-R1402 | Error | Failed to remove metadata for cache. Check cache name and Redis connection. |  | 

### Cache Warm-up
<a name="cache-warm-up"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R1500 | Error | Failed to check warm-up status for cache. Verify cache name and Redis connection. |  | 
| BA-R1501 | Error | Failed to mark cache as warmed up. Check cache name and Redis connection. |  | 
| BA-R1502 | Error | Failed to mark cache as not warmed up: %s, error: %s. Check cache name and Redis connection. |  | 

### Publisher/Subscriber Operations
<a name="publisher-subscriber-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R1600 | Error | Failed to create metadata update listener for cache. Check Redis pub/sub properties: subscriptionsPerConnection (default: 10), subscriptionConnectionPoolSize (default: 100), connectTimeout (default: 10000). |  | 
| BA-R1601 | Error | Failed to publish metadata update for cache. Check Redis pub/sub properties: connectTimeout (default: 10000), readTimeout (default: 2000). |  | 
| BA-R1602 | Error | Failed to create cache invalidation listener for cache. Check Redis pub/sub properties and adjust based on invalidation load. |  | 
| BA-R1603 | Error | Failed to publish cache invalidation for cache. Consider increasing timeout values for large invalidation sets. |  | 
| BA-R1604 | Warn | Failed to remove listener from topic: %s, error: %s. The listener belongs to a data set instance that is not used anymore (data set deleted or recreated). Check the Redis connection. Until the listener is removed, the memory of that data set instance may not be released. |  | 

### Cache Record Operations
<a name="cache-record-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R1710 | Error | Failed to retrieve record from cache. Verify record exists and Redis connection is active. |  | 
| BA-R1711 | Error | Failed to store record in cache. Check Redis connection and record data. |  | 
| BA-R1712 | Error | Failed to store multiple records in cache. Verify Redis connection and batch operation settings. |  | 
| BA-R1720 | Error | Batch operation failed during paginated write. Check pageSizeInBytes and connectTimeout properties. |  | 
| BA-R1721 | Error | Failed to execute bulk operation. Verify Redis cluster status and connection settings. |  | 
| BA-R1722 | Warn | Bulk write of %d records to cache %s failed, sending them again in %d ms (retry %d of %d): %s. A Redis client I/O thread may be stalled (BA-R0091): the retry runs once its connections are closed. Check the Redis connection if the retries fail too. |  | 
| BA-R1723 | Warn | No asynchronous bulk write completed within %d ms while %d writes were in flight: this write is sent without waiting further, and so are the next commit writes until a slot is free. Redis is not keeping up with the bulk writes, or a Redis client I/O thread is stalled (BA-R0091). Check the Redis node load and the JVM host memory. |  | 
| BA-R1724 | Warn | Records read from persistence not cached: %d records of cache %s, they are read from persistence again on their next miss: %s. Check the Redis connection. If a Redis client I/O thread was reported as stalled (BA-R0091), look for the blocking call in its stack. |  | 
| BA-R1730 | Error | Failed to delete record from cache. Check record exists and Redis connection. |  | 
| BA-R1731 | Error | Batch delete operation partially failed. Verify Redis cluster status and record existence. |  | 
| BA-R1732 | Error | Failed to clear cache. Check Redis connection and cache name. |  | 
| BA-R1733 | Error | Failed to clear cache %s due to resource limits: %s. Set bluesam.redis.clearStrategy=REDISSON in application configuration to resolve this issue. |  | 
| BA-R1734 | Warn | Scoped clear of cache %s failed, falling back to a full clear: %s. Check the Redis connection. |  | 
| BA-R1735 | Warn | Failed to evict the tracked ids of deleted cache %s: %s. The next clear of a dataset with this name does a full clear. Check the Redis connection. |  | 
| BA-R1736 | Warn | Clear of cache %s failed on a transient Redis error, retrying in %d ms (retry %d of %d): %s. A Redis client I/O thread may be stalled (BA-R0091): the retry runs once its connections are closed. Check the Redis connection if the retries fail too. |  | 

### Cache Index Operations
<a name="cache-index-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R1801 | Error | Failed to retrieve index from cache. Verify index exists and Redis connection is active. |  | 
| BA-R1802 | Error | Failed to store index in cache. Check Redis connection and index data integrity. |  | 
| BA-R1803 | Error | Invalid key format encountered while processing index keys in cache. Check for data corruption or invalid key patterns. |  | 
| BA-R1804 | Error | Failed to retrieve index keys from cache. Verify Redis connection and cache name. |  | 
| BA-R1805 | Error | Failed to delete index from cache. Check index exists and Redis connection. |  | 
| BA-R1811 | Warn | Skipped processing of invalid index key. Verify key format and data integrity. |  | 

### Cache Invalidation Operations
<a name="cache-invalidation-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R1900 | Error | Failed to initialize cache invalidation listener for dataset. Verify subscription parameters in configuration. |  | 
| BA-R1901 | Error | Error processing cache invalidation message for dataset. Check consumer implementation and message format. |  | 
| BA-R1902 | Error | Received invalid invalidation message for dataset. Verify message format and content. |  | 
| BA-R1903 | Error | Failed to maintain subscriber connection for dataset. Check Redis subscription parameters and connection settings. |  | 

## Blusam Redis Locks Error Codes
<a name="blusam-redis-locks-errors"></a>

### Lock Operations
<a name="redis-lock-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R2300 | Error | Invalid parameters for Bluesam lock operation: Dataset %s or lock %s cannot be null. Verify parameters are not null. |  | 
| BA-R2301 | Error | Invalid parameters for Bluesam lock operation: Dataset %s, Record id %s or lock %s cannot be null. Verify parameters are not null. |  | 
| BA-R2302 | Error | Failed to save dataset lock %s for %s. Check Redis connection and lock state. |  | 
| BA-R2303 | Error | Failed to save record lock for dataset %s, record %d. Verify record exists and Redis connection is active. |  | 
| BA-R2304 | Error | Failed to remove dataset lock for %s. Check if lock exists and Redis connection is active. |  | 
| BA-R2305 | Error | Failed to remove record lock for dataset %s, record %d. Verify lock parameters are not null. |  | 
| BA-R2306 | Error | Invalid Bluesam lock state : cannot be null. Verify dataset name and lock parameters are not null. |  | 

### Lock State Operations
<a name="redis-lock-state-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R2310 | Error | Invalid lock state cleanup parameters. Provide positive value for maxAge parameter. |  | 
| BA-R2311 | Warn | Lock state integrity warning. Check for data corruption in lock states. |  | 
| BA-R2312 | Error | Failed to clean lock state. Verify Redis connection and state integrity. |  | 
| BA-R2313 | Error | Lock state cleanup operation failed. Check Redis connection and available memory. |  | 
| BA-R2314 | Error | Failed to get dataset state. Check Redis connection and dataset existence. |  | 
| BA-R2315 | Error | Failed to get record state for dataset. Verify record exists and Redis connection is active. |  | 
| BA-R2316 | Error | Failed to check dataset write permission. Check Redis connection and lock state. |  | 
| BA-R2317 | Error | Failed to check record write permission for dataset. Verify record and lock state. |  | 
| BA-R2318 | Error | Failed to check dataset read permission. Check Redis connection and lock state. |  | 
| BA-R2319 | Error | Failed to check record read permission for dataset. Verify record and lock state. |  | 
| BA-R2320 | Error | Failed to save state. Check Redis connection and state data integrity. |  | 
| BA-R2321 | Error | The application is stopping while %d Bluesam lock(s) are still held locally: %s. Their lock state entries keep a non zero counter in Redis, the lock state reaper will not reclaim them, and every dataset listed stays unavailable for write until they are removed. A lock still held at shutdown means a job was interrupted: drain the jobs before stopping the application. Then, once no job is running, remove the listed entries from the Bluesam locks Redis database: for each entry <id>, run 'DEL DatasetRecordLockState:<id>' followed by 'SREM DatasetRecordLockState <id>' (the second command drops the id from the index set Spring Data maintains). The reaper only deletes entries whose readLock and writeLock are both 0, which is why it cannot do it for you. Note that the counters are deliberately not decremented at shutdown: a job thread may still be writing, and returning its counter would let another instance write the same dataset concurrently. |  | 
| BA-R2322 | Error | Failed to release the Bluesam %s locks of dataset %s at job boundary: %s. These locks stay held for the terminated job, and with the Redis locker the lock state entry of that dataset keeps a non zero counter that the reaper will not reclaim, denying the write to every later execution. With the Redis locker, once no job is running, remove the entry from the Bluesam locks Redis database: 'DEL DatasetRecordLockState:<dataset>' then 'SREM DatasetRecordLockState <dataset>', adding the '<dataset>::R::<record>' entries for record level locks. With the in memory locker, restarting the application releases them. In both cases the stack trace logged at debug level tells whether the cause is the cache or the lock registry itself. |  | 

### Lock Timeout Errors
<a name="redis-lock-timeout-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R2330 | Error | Timeout while waiting for dataset write permission. Consider increasing the lock timeout or check for deadlocks. |  | 
| BA-R2331 | Error | Timeout while acquiring lock for dataset. Verify if there are long-running operations holding the lock. |  | 
| BA-R2332 | Error | Interrupted while waiting to lock dataset %s: %s. Check for thread interruptions or system issues. |  | 
| BA-R2333 | Error | Timeout while acquiring lock for record in dataset. Consider increasing the lock timeout or optimize record access patterns. |  | 
| BA-R2334 | Error | Interrupted while waiting to lock record in dataset. Investigate thread interruptions or system-level issues. |  | 

## GWFileLocks Error Codes
<a name="gwfilelocks-errors"></a>

### Configuration and Initialization Errors
<a name="gwfilelocks-configuration-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R3099 | Error | Failed to shutdown GWFileLocks Redisson client. Check for active operations and retry shutdown. |  | 
| BA-R3101 | Fatal | Failed to create Redission Client For GapWalk Files Locks. Please verify your configuration at 'filesLocks.redis' or global Redis settings 'gapwalk.redis' if used. |  | 
| BA-R3102 | Fatal | Redisson client cannot be null For GapWalk Files Locks. Please verify your configuration at 'filesLocks.redis' or global Redis settings 'gapwalk.redis' if used. |  | 

### GWFileLocks Operations
<a name="gwfilelocks-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R3200 | Warn | Lock metadata is null for file. This can cause data inconsistency and lead to locking failures or deadlocks. Verify Redis data integrity and check for outdated/corrupted lock metadata. |  | 
| BA-R3210 | Error | Failed to check lock status for file. Check Redis connection and file path. |  | 
| BA-R3220 | Error | Lock acquisition interrupted for file. Check for thread interruptions. |  | 
| BA-R3230 | Error | Failed to store lock metadata for file. Verify Redis connection and memory availability. |  | 
| BA-R3235 | Error | Failed to cleanup lock after error: %s |  | 
| BA-R3236 | Warn | Metadata not available for lock %s maybe still persisting, retrying automatically once after %d ms. Verify Redis data integrity and check for outdated/corrupted lock metadata. |  | 
| BA-R3240 | Info | File is locked by job. Wait for the current operation to complete. |  | 
| BA-R3250 | Error | Failed to lock file. Check Redis connection and lock configuration. |  | 
| BA-R3260 | Error | Failed to release lock for file. Verify lock exists and connection is active. |  | 
| BA-R3270 | Error | Failed to release locks for job. Check job context and Redis connection. |  | 
| BA-R3280 | Error | Failed to retrieve locks for job context. Verify job context exists and Redis connection. |  | 
| BA-R3290 | Error | Lock metadata corruption detected for file. Check Redis data integrity. |  | 

## Dataset Catalog Error Codes
<a name="dataset-catalog-errors"></a>

### Dataset Operations
<a name="dataset-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R4200 | Error | Failed to register dataset. Check Redis connection and dataset data. |  | 
| BA-R4201 | Error | Failed to check existence of dataset. Verify dataset identifier and Redis connection. |  | 
| BA-R4220 | Error | Failed to retrieve dataset. Check dataset identifier and Redis connection. |  | 
| BA-R4221 | Error | Failed to retrieve all datasets. Verify Redis connection and retry operation. |  | 
| BA-R4300 | Error | Failed to remove dataset. Check Redis connection and dataset existence. |  | 
| BA-R4400 | Error | Failed to store the DCB attributes of deleted dataset %s. Check Redis connection. A later job recreating this dataset without a DCB will not inherit its record format. |  | 
| BA-R4420 | Error | Failed to retrieve the DCB attributes of deleted dataset %s. Check Redis connection. The DD recreating this dataset without a DCB is allocated without inherited record format. |  | 
| BA-R4430 | Error | Failed to remove the DCB attributes of deleted dataset %s. Check Redis connection. The stale attributes are ignored while a dataset of that name exists. |  | 

## Session & Session Tracker Error Codes
<a name="session-errors"></a>

### Session Operations
<a name="session-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R5050 | Error | Failed to get Redis connection for session tracker. Check Redis connection settings and server status. |  | 
| BA-R5051 | Error | Failed to deserialize session data. Verify session data format and integrity. |  | 
| BA-R5052 | Error | Failed to retrieve sessions for node. Check node ID and Redis connection. |  | 
| BA-R5053 | Error | Failed to persist session. Verify Redis connection and session data. |  | 
| BA-R5054 | Error | Failed to clean up session. Check session ID and Redis connection. |  | 
| BA-R5055 | Warn | No sessions found for node. Verify node ID or sessions might have expired. |  | 
| BA-R5056 | Error | Failed to serialize session list to JSON. Check session data integrity. |  | 
| BA-R5057 | Error | Invalid session tracker operation parameter. Verify all required parameters are provided. |  | 
| BA-R5058 | Error | Batch operation failed for sessions. Check Redis connection and retry operation. |  | 
| BA-R5059 | Warn | Session expiration warning. Session timeout might need adjustment. |  | 
| BA-R5065 | Warn | Sessions %s not found for node %s. Session may have been removed by Redis Expiration. Verify node ID or sessions might have expired. |  | 

## JICS Resources Definitions Error Codes
<a name="jics-resources-errors"></a>

Redis error codes, prefixed with BA-R.

### Configuration Errors
<a name="jics-configuration-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R6101 | Error | Failed to update Redis resource with ID. Check Redis connection and verify write permissions. |  | 
| BA-R6102 | Error | Failed to retrieve resource from Redis. Check Redis connection and verify the resource exists. |  | 
| BA-R6110 | Error | Failed to perform Redis template operation. Check Redis connection and server status. |  | 

### JICS List Operations
<a name="jics-list-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R6200 | Error | JICS list not found in Redis cache. Verify the list name and ensure it exists in the Redis cache. |  | 
| BA-R6201 | Error | Failed to retrieve JICS list from Redis. Check Redis connection and verify the list exists. |  | 
| BA-R6202 | Error | Failed to retrieve all JICS lists. Check Redis connection and server status. |  | 
| BA-R6203 | Error | Failed to persist JICS list. Check Redis connection and verify write permissions. |  | 
| BA-R6204 | Error | Failed to delete JICS list. Check Redis connection and verify delete permissions. |  | 
| BA-R6205 | Error | Failed to find list by ID. Verify the list ID and ensure Redis connection is working. |  | 
| BA-R6206 | Error | Failed to retrieve list with children. Check Redis connection and verify the list exists. |  | 

### JICS Group Operations
<a name="jics-group-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R6300 | Error | JICS group not found in Redis cache. Verify the group name and ensure it exists in the Redis cache. |  | 
| BA-R6301 | Error | Failed to retrieve JICS group with lists. Check Redis connection and verify the group exists. |  | 
| BA-R6302 | Error | List referenced by group not found. Verify the list exists before associating it with a group. |  | 
| BA-R6303 | Error | Failed to retrieve group list for JICS list. Check Redis connection and verify the list exists. |  | 
| BA-R6304 | Error | Failed to retrieve for group. Check Redis connection and verify the resources exist. |  | 
| BA-R6305 | Error | Failed to retrieve group with all children. Check Redis connection and verify the group exists. |  | 
| BA-R6306 | Error | Failed to retrieve all JICS groups. Check Redis connection and server status. |  | 
| BA-R6307 | Error | Failed to find groups in list. Check Redis connection and verify the list exists. |  | 
| BA-R6308 | Error | Failed to check if group is present. Check Redis connection and server status. |  | 
| BA-R6309 | Error | Failed to count groups. Check Redis connection and server status. |  | 
| BA-R6310 | Error | Failed to add groups to list. Check Redis connection and verify write permissions. |  | 
| BA-R6311 | Error | Failed to persist JICS group. Check Redis connection and verify write permissions. |  | 
| BA-R6312 | Error | Failed to delete for group. Check Redis connection and verify delete permissions. |  | 
| BA-R6313 | Error | Failed to delete JICS group. Check Redis connection and verify delete permissions. |  | 

## JICS File Operations
<a name="jics-file-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R6400 | Error | File not found in group. Verify the file name and ensure it exists in the specified group. |  | 
| BA-R6401 | Error | Failed to get file ID for in group. Check Redis connection and verify the file exists. |  | 
| BA-R6402 | Error | Failed to get active file IDs. Check Redis connection and verify the file exists. |  | 
| BA-R6403 | Error | Failed to find files by name. Check Redis connection and verify the files exist. |  | 
| BA-R6404 | Error | Failed to find file by ID. Check Redis connection and verify the file exists. |  | 
| BA-R6405 | Error | Failed to find files in group. Check Redis connection and verify the group exists. |  | 
| BA-R6406 | Error | Failed to get first file from group. Check Redis connection and verify the file exists. |  | 
| BA-R6407 | Error | Failed to persist file. Check Redis connection and verify write permissions. |  | 
| BA-R6408 | Error | Failed to delete file with ID. Check Redis connection and verify delete permissions. |  | 
| BA-R6409 | Error | File with ID not found for deletion. Verify the file ID exists before attempting to delete. |  | 
| BA-R6410 | Error | Failed to initialize file list for group. Check Redis connection and verify the group exists. |  | 

## JICS Program Operations
<a name="jics-program-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R6500 | Error | Program not found in group. Verify the program name and ensure it exists in the specified group. |  | 
| BA-R6501 | Error | Failed to get program ID for in group. Check Redis connection and verify the program exists. |  | 
| BA-R6502 | Error | Failed to get active program IDs. Check Redis connection and verify the program exists. |  | 
| BA-R6503 | Error | Failed to find programs by name. Check Redis connection and verify the programs exists. |  | 
| BA-R6504 | Error | Failed to find program by ID. Check Redis connection and verify the program exists. |  | 
| BA-R6505 | Error | Failed to find programs in group. Check Redis connection and verify the group exists. |  | 
| BA-R6506 | Error | Failed to get first program from group. Check Redis connection and verify the program exists. |  | 
| BA-R6507 | Error | Failed to persist program. Check Redis connection and verify write permissions. |  | 
| BA-R6508 | Error | Failed to delete program with ID. Check Redis connection and verify delete permissions. |  | 
| BA-R6509 | Error | Program with ID not found for deletion. Verify the program ID exists before attempting to delete. |  | 
| BA-R6510 | Error | Failed to initialize program list for group. Check Redis connection and verify the group exists. |  | 

## JICS Transaction Operations
<a name="jics-transaction-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R6600 | Error | Transaction not found in group. Verify the transaction name and ensure it exists in the specified group. |  | 
| BA-R6601 | Error | Failed to get transaction ID for in group. Check Redis connection and verify the transaction exists. |  | 
| BA-R6602 | Error | Failed to get active transaction IDs. Check Redis connection and verify the transaction exists. |  | 
| BA-R6603 | Error | Failed to find transactions by name. Check Redis connection and verify the transactions existS. |  | 
| BA-R6604 | Error | Failed to find transaction by ID. Check Redis connection and verify the transaction exists. |  | 
| BA-R6605 | Error | Failed to find transactions in group. Check Redis connection and verify the group exists. |  | 
| BA-R6606 | Error | Failed to persist transaction. Check Redis connection and verify write permissions. |  | 
| BA-R6607 | Error | Failed to delete transaction with ID. Check Redis connection and verify delete permissions. |  | 
| BA-R6608 | Error | Failed to initialize transaction list for group. Check Redis connection and verify the group exists. |  | 

## JICS TDQueue Operations
<a name="jics-tdqueue-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R6700 | Error | TDQueue not found in group. Verify the TDQueue name and ensure it exists in the specified group. |  | 
| BA-R6701 | Error | Failed to get TDQueue ID for in group. Check Redis connection and verify the TDQueue exists. |  | 
| BA-R6702 | Error | Failed to get active TDQueue IDs. Check Redis connection and verify the TDQueue exists. |  | 
| BA-R6703 | Error | Failed to find TDQueues by name. Check Redis connection and verify the TDQueues exists. |  | 
| BA-R6704 | Error | Failed to find TDQueue by ID. Check Redis connection and verify the TDQueue exists. |  | 
| BA-R6705 | Error | Failed to find TDQueues in group. Check Redis connection and verify the group exists. |  | 
| BA-R6706 | Error | Failed to persist TDQueue. Check Redis connection and verify write permissions. |  | 
| BA-R6707 | Error | Failed to delete TDQueue with ID. Check Redis connection and verify delete permissions. |  | 
| BA-R6708 | Error | Failed to initialize TDQueue list for group. Check Redis connection and verify the group exists. |  | 

## JICS TSModel Operations
<a name="jics-tsmodel-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R6800 | Error | TSModel not found in group. Verify the TSModel name and ensure it exists in the specified group. |  | 
| BA-R6801 | Error | Failed to get TSModel ID for in group. Check Redis connection and verify the TSModel exists. |  | 
| BA-R6802 | Error | Failed to get active TSModel IDs. Check Redis connection and verify the TSModel exists. |  | 
| BA-R6803 | Error | Failed to find TSModels by name. Check Redis connection and verify the TSModels exists. |  | 
| BA-R6804 | Error | Failed to find TSModel by ID. Check Redis connection and verify the TSModel exists. |  | 
| BA-R6805 | Error | Failed to find TSModels in group. Check Redis connection and verify the group exists. |  | 
| BA-R6806 | Error | Failed to persist TSModel. Check Redis connection and verify write permissions. |  | 
| BA-R6807 | Error | Failed to delete TSModel with ID. Check Redis connection and verify delete permissions. |  | 
| BA-R6808 | Error | Failed to initialize TSModel list for group. Check Redis connection and verify the group exists. |  | 

## Authentication Errors
<a name="jics-authentication-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R6900 | Error | Failed to get connected username. Check security context and authentication status. |  | 
| BA-R6901 | Error | Authentication error while accessing Redis resource. Verify user permissions and authentication configuration. |  | 

## TS Queue Redis Error Codes
<a name="tsqueue-errors"></a>

### TS Queue General Operations
<a name="tsqueue-general-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R7000 | Warn | TS Queue operation warning : Fetching from task-scoped registry instead of Redis storage. Configure Redis TS Queue storage if you want to use it. |  | 

### Configuration Errors
<a name="tsqueue-configuration-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R7110 | Error | Jics TS Queue Redis initialization error: Failed to initialize list operations. Verify Redis template configuration. |  | 

### Queue Operations
<a name="tsqueue-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R7711 | Error | Failed to read from TS Queue. Verify queue exists and data integrity. |  | 
| BA-R7712 | Error | Failed to write to TS Queue. Check Redis connection and write permissions. |  | 
| BA-R7713 | Error | Failed to delete TS Queue. Verify queue exists and delete permissions. |  | 
| BA-R7714 | Error | TS Queue list operation failed. Check Redis list operations availability. |  | 
| BA-R7715 | Error | Invalid index access for TS Queue. Verify index is within bounds. |  | 
| BA-R7716 | Warn | TS Queue size operation warning. Check queue existence and connection. |  | 

## AWS Transform for mainframe Runtime JCL Checkpoint Error Codes
<a name="jcl-checkpoint-errors"></a>

### Configuration Errors
<a name="jcl-checkpoint-configuration-errors"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R8110 | Error | JCL Checkpoint Redis initialization error: Failed to initialize list operations. Verify Redis template configuration. |  | 

### Checkpoint Retrieval Operations
<a name="jcl-checkpoint-retrieval-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R8200 | Error | Failed to retrieve JCL checkpoints for job. Check Redis connection and job name. |  | 
| BA-R8210 | Error | Error in retrieving JCL checkpoint(s) from persistence. Check Redis connection and job name. |  | 
| BA-R8600 | Warn | No checkpoints found for job. Verify job name and checkpoint existence. |  | 

### Checkpoint Persistence Operations
<a name="jcl-checkpoint-persistence-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R8300 | Error | Failed to persist JCL checkpoints for job. Verify Redis connection and write permissions. |  | 
| BA-R8305 | Error | Failed to set expiration for job checkpoints. Verify Redis connection and expiration settings. |  | 
| BA-R8400 | Error | Checkpoint deserialization failed. Verify checkpoint data integrity. |  | 

### Checkpoint Purge Operations
<a name="jcl-checkpoint-purge-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R8500 | Error | Failed to purge JCL checkpoints from redis persistence. Check Redis connection and deletion permissions. |  | 
| BA-R8501 | Error | Failed to purge JCL checkpoint from redis persistence. Check Redis connection and deletion permissions. |  | 

## Blu4iv Lock Error Codes
<a name="blu4iv-lock-errors"></a>

### Lock Operations
<a name="blu4iv-lock-operations"></a>


| Key | Severity | Text | Additional details | 
| --- | --- | --- | --- | 
| BA-R9200 | Error | Failed to save Blu4iv lock for record. Check Redis connection and lock data. |  | 
| BA-R9201 | Error | Failed to check lock repository status. Verify Redis connection and repository state. |  | 
| BA-R9210 | Error | Failed to check lock permission. Verify Redis connection and timeout settings. |  | 
| BA-R9220 | Error | Failed to remove Blu4iv lock. Check Redis connection and lock existence. |  | 
| BA-R9225 | Error | Failed to clear Blu4iv locks. Check Redis connection and permissions. |  | 
| BA-R9900 | Warn | Lock already exists for record. Verify lock status and record identifier. |  | 