

**AWS Mainframe Modernization self-managed experience** is no longer open to new customers. For capabilities similar to AWS Mainframe Modernization self-managed experience, explore capabilities from vendor-direct offerings and from AWS Transform. Existing customers can continue to use the service as normal. For more information, see [AWS Mainframe Modernization availability change](https://docs.aws.amazon.com/m2/latest/userguide/mainframe-modernization-availability-change.html). 

**AWS Mainframe Modernization Service (Managed Runtime Environment experience)** is no longer open to new customers. For capabilities similar to AWS Mainframe Modernization Service (Managed Runtime Environment experience) explore AWS Mainframe Modernization Service (Self-Managed Experience). Existing customers can continue to use the service as normal. For more information, see [AWS Mainframe Modernization availability change](https://docs.aws.amazon.com/m2/latest/userguide/mainframe-modernization-availability-change.html). 

# Enable properties for AWS Transform for mainframe Runtime

In Spring Boot applications `application-main.yml` is the configuration file in which we define different kinds of properties such as the listening port, database connectivity, and many more. You can use this page to learn about the available properties for AWS Transform for mainframe Runtime and how to enable them.

**Topics**
+ [YML notation](#ba-runtime-key-value-yml)
+ [Quick start / Use cases](#ba-runtime-key-value-use-cases)
+ [Available properties for the main application](#ba-runtime-key-value-main)
+ [Available properties for optional web applications](#ba-runtime-key-value-web)
+ [Available properties for the client application](#ba-runtime-key-value-client)
+ [Configure API access logging](#ba-runtime-api-access-logging)
+ [Configure Distributed Tracing](#ba-runtime-distributed-tracing)

## YML notation
<a name="ba-runtime-key-value-yml"></a>

In the following documentation, a property such as `parent.child1.child2=true` is written as follows in YAML format.

```yml
 parent:
  child1:
    child2: true
```

## Quick start / Use cases
<a name="ba-runtime-key-value-use-cases"></a>

The following use cases show examples of the applicable keys and values.
+ Default application-main.yml

  ```
  ----
  #### DEFAULT APPLICATION-MAIN.YML FILE      #####
  #### SHOWING USEFUL CONFIGURATION ELEMENTS #####
  #### SHOULD BE OVERRIDDEN AND EXTERNALIZED   #####
  
  #################################
  ##### Logging configuration #####
  #################################
  logging:
    config: classpath:logback-main.xml
    level.org.springframework.beans.factory.support.DefaultListableBeanFactory : WARN
  
  ################################
  ##### Spring configuration #####
  ################################
  spring:
    quartz:
      auto-startup: false
      scheduler-name: Default
      properties:
        org.quartz.threadPool.threadCount: 1
    jta:
      enabled: false
      atomikos.properties.maxTimeout : 600000 
      atomikos.properties.default-jta-timeout : 100000 
    jpa:
  # DISABLE OpenEntityManagerInViewInterceptor   
      open-in-view: false
      # Fix Postgres JPA Error:
      # Method org.postgresql.jdbc.PgConnection.createClob() is not yet implemented.
      properties.hibernate.temp.use_jdbc_metadata_defaults : false
  #####################################
  ##### Jics tables configuration #####
  #####################################
  
      # The dialect should match the jics datasource choice
      database-platform : org.hibernate.dialect.PostgreSQLDialect # org.hibernate.dialect.PostgreSQLDialect, org.hibernate.dialect.SQLServerDialect
      
      # those properties can be used to create and initialize jics tables automatically.
  #    properties:
  #      hibernate:
  #      globally_quoted_identifiers: true
  #        hbm2ddl:
  #           import_files_sql_extractor : org.hibernate.tool.hbm2ddl.MultipleLinesSqlCommandExtractor
  #           import_files : file:./setup/initJics.sql
  #           auto : create
  
  ##########################
  ###### Level 2 cache #####
  ##########################
  #        cache:
  #          use_second_level_cache: true
  #          use_query_cache: true
  #          region:
  #            factory_class: org.hibernate.cache.ehcache.EhCacheRegionFactory
  #      javax:
  #        persistence:
  #          sharedCache:
  #            mode: ENABLE_SELECTIVE
  ##########################
  ###### Redis settings #####
  ##########################
    session:
      store-type: none #redis
      
  # Secret manager configuration for global Redis cache
      aws:
        client:
          gapwalk:
            redis:
              secret: arn:aws:secretsmanager:XXXX
  
  #########################################
  ##### JICS datasource configuration #####
  #########################################
  datasource:
    jicsDs:
      driver-class-name : org.postgresql.Driver # org.postgresql.Driver, com.microsoft.sqlserver.jdbc.SQLServerDriver
      url: jdbc:postgresql://localhost/jics # jdbc:postgresql://localhost:5433/jics, jdbc:sqlserver://localhost\SQLEXPRESS:1434;databasename=jics;
      username: jics
      password: jics
      type : org.postgresql.ds.PGSimpleDataSource # org.postgresql.ds.PGSimpleDataSource, com.microsoft.sqlserver.jdbc.SQLServerDataSource
  
  #####################################################
  ##### Embedded Bluesam datasource configuration #####
  #####################################################
    bluesamDs :
      driver-class-name : org.postgresql.Driver
      url : jdbc:postgresql://localhost/bluesam
      username : bluesam
      password : bluesam
      type : org.postgresql.ds.PGSimpleDataSource
  
  ##########################################
  ##### Embedded Bluesam configuration #####
  ##########################################
  bluesam :
    cache : ehcache
    persistence : pgsql
    ehcache:
      resource-pool:
        size: 4GB
    write-behind:
      enabled: true
    pgsql :
      dataSource : bluesamDs
  
  #########################
  ##### Jics settings #####
  #########################
  rabbitmq.host: localhost
  jics: 
    cache: false #redis
    resource-definitions.store-type: jpa # default value: jpa, other possible value: redis
    
  jics.disableSyncpoint : false
  #jics.initList:
  #jics.parameters.datform: DDMMYY
  #jics.parameters.applid: VELOCITY
  #jics.parameters.sysid: CICS
  #jics.parameters.eibtrmid: TERM
  #jics.parameters.userid: MYUSERID
  #jics.parameters.username: MYUSERNAME
  #jics.parameters.opid: XXX
  #jics.parameters.cwa.length: 0
  #jics.parameters.netname: MYNETNAME
  #jics.parameters.jobname: MJOBNAME
  #jics.parameters.sysname: SYSNAME
  
  ##############################################
  ##### Jics RunUnitLauncher pool settings #####
  ##############################################
  #jics.runUnitLauncherPool.enable: false
  #jics.runUnitLauncherPool.size: 20
  #jics.runUnitLauncherPool.validationInterval: 1000
  
  #########################
  ##### Jhdb settings #####
  #########################
  #jhdb.lterm: LTERMVAL
  #jhdb.identificationCardData: SomeIDData
  
  ###################################
  ##### DateHelper configuration ####
  ###################################
  #forcedDate: "2013-08-26T12:59:58+01:57"
  #forcedDateMode: HYBRID
  
  #############################
  ##### Sort configuration ####
  #############################
  #externalSort.threshold: 256MB
  
  ###################################
  ##### Server timeout (10 min)  ####
  ###################################
  spring.mvc.async.request-timeout: 600000
  
  ###############################
  ##### DATABASE STATISTICS  ####
  ###############################
  databaseStatistics : false
  # Allow a positioned UPDATE/DELETE (WHERE CURRENT OF) on a PostgreSQL table that has no
  # primary key, by locating the current row with its CTID. Opt-in : left to false, the statement is
  # delegated to the JDBC driver, which refuses it on such a table.
  #database.cursor.positioned.update.without.primary.key.allowed : false
  
  ######################
  ##### CALLS GRAPH ####
  ######################
  callGraph : false
  
  ####################################
  #####     SSL configuration    #####
  ####################################
  gapwalk.ssl.enabled : true
  gapwalk.ssl.trustStore : "./config/clientkey.jks"
  gapwalk.ssl.trustStorePassword : mysslcertifpassword
   
  ##################################
  ##### MQ settings #####
  ##################################
  mq.queues: jmsmq
  mq.queues.jmsMQQueueManagers[0].jmsMQQueueManager: QM1
  mq.queues.jmsMQQueueManagers[0].jmsMQAppName: Gapwalk
  mq.queues.jmsMQQueueManagers[0].jmsMQChannel: DEV.APP.SVRCONN
  mq.queues.jmsMQQueueManagers[0].jmsMQHost: localhost
  mq.queues.jmsMQQueueManagers[0].jmsMQPort: 1415
  mq.queues.jmsMQQueueManagers[0].jmsMQUserid: app
  mq.queues.jmsMQQueueManagers[0].jmsMQSSLCipher: "*TLS12ORHIGHER"
  mq.queues.jmsMQQueueManagers[1].jmsMQQueueManager: QM2
  mq.queues.jmsMQQueueManagers[1].jmsMQAppName: Gapwalk
  mq.queues.jmsMQQueueManagers[1].jmsMQChannel: DEV.APP.SVRCONN
  mq.queues.jmsMQQueueManagers[1].jmsMQHost: localhost
  mq.queues.jmsMQQueueManagers[1].jmsMQPort: 1415
  mq.queues.jmsMQQueueManagers[1].jmsMQUserid: app
  
  #########################################################
  ##### Configuration properties for JMS MQ connection ####
  #########################################################
  mq.queues.jms.connectionfactory.borrow-connection-timeout: 31 # Timeout, in seconds, for borrowing connections from the pool.
  mq.queues.jms.connectionfactory.ignore-session-transacted-flag: true # Whether or not to ignore the transacted flag when creating a session.
  mq.queues.jms.connectionfactory.local-transaction-mode: false # Whether or not to include local transactions.
  mq.queues.jms.connectionfactory.maintenance-interval: 62 # The time, in seconds, between runs of the pool's maintenance thread.
  mq.queues.jms.connectionfactory.max-idle-time: 63 # The time, in seconds, after which connections are cleaned up from the pool.
  mq.queues.jms.connectionfactory.max-lifetime: 0 # The time, in seconds, that a connection can be pooled for before being destroyed. 0 denotes no limit.
  mq.queues.jms.connectionfactory.max-pool-size: 1 # The maximum size of the pool. This property will be overwritten by mq.queues.jmsMQQueueManagers[N].jmsMQMaxPoolSize property (if provided).
  mq.queues.jms.connectionfactory.min-pool-size: 1 # The minimum size of the pool.
  mq.queues.jms.connectionfactory.reap-timeout: 0 # The reap timeout, in seconds, for borrowed connections. 0 denotes no limit.
  
  
  ###############################
  ##### SQL SHIFT CODE POINT ####
  ###############################
  # Code point 384 match unicode character \u0180
  sqlCodePointShift : 384 
  
  ###############################
  ##### LOCK TIMEOUT RECORD  ####
  ###############################
  # Blu4IV record lock timeout 
  lockTimeout : 100
  
  ##############################
  ##### REPORTS OUTPUT PATH ####
  ##############################
  reportOutputPath: reports
  
  ##############################
  ##### TASK EXECUTOR       ####
  ##############################
  taskExecutor: 
    corePoolSize: 5
    maxPoolSize: 10
    queueCapacity: 50
    allowCoreThreadTimeOut: false
    
  ##############################
  ##### PROGRAM NOT FOUND   ####
  ##############################
  stopExecutionWhenProgNotFound: false
  
  ######################################################
  #####  DISP DEFAULT VALUE (to be removed one day) ####
  ######################################################
  defaultKeepExistingFiles: true
  
  ######################################################
  #####  BLOCKSIZE DEFAULT VALUE  ####
  ######################################################
  #blockSizeDefault: 32760
  
  #####################################
  #####  JOBQUEUE CONFIGURATION    ####
  #####################################
  jobqueue:
    api.enabled: false
    impl: none # possible values: quartz, none
    schedulers:  # list of schedulers
      -
        name: queue1
        threadCount: 5
      -
        name: queue2
        threadCount: 5
        
  ################################################################################
  ##### QUERY BUILDING                                                          ##
  # useConcatCondition : false by default 
  # if true, in the query, the where condition is build with key concatenation  ##
  ################################################################################
  # query.useConcatCondition: true
  
  ########################################
  #####  JCL Batch Restart Mechanism  ####
  ########################################
  jcl:
  checkpoint:
  enabled: false
  #expireTimeout: -1
  #expireTimeoutUnit: SECONDS # Supported values: java.util.concurrent.TimeUnit
  #provider: redis
  
  ##############################
  #####  System parameters  ####
  ##############################
  system.date.format:MDY  
  system.date.separator: "/"
  
  #############################################################
  #####  Database metadata schema inclusion configuration  ####
  #############################################################
  gapwalk:
    database:
      metadata:
         schema-inclusion:
            enabled: false
            schemas:
              global:
                - "SCHEMA1"
                - "SCHEMA2"
  
  ##############################
  #####  URL configuration  ####
  ##############################
  gapwalk.post.script.mediatype.json: false
  
  ########################################
  #####  CBLQDA parameters  ####
  ########################################
  gapwalk.cobol.cblqda.enabled: false
  
  
  ########################################################################
  # blu4iv.break-message.poll-timeout-ms                                 #
  # Server-side deadline for a single /break/message long poll, in ms.    #
  # The server always completes the poll itself and returns an empty      #
  # response; the frontend then re-polls. This releases the pooled        #
  # thread within a known interval.                                      #
  # MUST be lower than the smallest idle timeout in the request path      #
  # (ALB, CloudFront, API Gateway, nginx/Apache, corporate proxy).        #
  # If it is higher, the intermediary severs the connection first and the #
  # client re-polls while the previous server task is still parked,       #
  # which needlessly holds two threads per terminal.                     #
  # Break-message delivery latency is unaffected by this value.          #
  #                  Default value: 25000                                #
  ########################################################################
  blu4iv.break-message.poll-timeout-ms: 25000
  
  ----
  ```
+ Use variable length files with LISTCAT commands

  ```
  [**/*.*]
  encoding=IBM930
  reencoding=false
  
  [global]
  listcat.variablelengthpreprocessor.enabled=true
  listcat.variablelengthpreprocessor.type=rdw
  # use "rdw" if your .listcat file contains a set of records (RDW)
  # use "bdw" if your .listcat file contains a set of blocks (bdw)
  ```
+ Provide Null Byte Indicator Value in LOAD/UNLOAD utility

  ```
  # Unload properties 
  # For date/time: if use database configuration is enabled, formats are ignored
  # For nbi; use hexadecimal syntax to specify the byte value
  # - When the value is null in database : the value dumped to the file is filled by low value characters and the NBI is
  # equal to the byte 6F (the ? character)
  # - When the value is not null in database and the column is nullable: the NBI is equal to the byte 00 (low value) and NOT
  # equal to the byte 40 (space)
  unload:
    sqlCodePointShift: 0
    nbi:
      whenNull: "6F"
      whenNotNull: "00"
    useDatabaseConfiguration: false
    format:
      date: MM/dd/yyyy
      time: HH.mm.ss
      timestamp: yyyy-MM-dd-HH.mm.ss.SSSSSS
  ```

## Available properties for the main application
<a name="ba-runtime-key-value-main"></a>

This table provides an exhaustive view of key/values parameters.

**Note**  
If you are migrating to version 5.1.0 or later and using bluesam with default openWarmUp behavior:  
The default value of `bluesam.openWarmUp` has changed from `true` to `false`
To maintain existing behavior, you must explicitly set `bluesam.openWarmUp=true`


| Key | Type | Default value | Description | Release version | 
| --- | --- | --- | --- | --- | 
| `blockSizeDefault` | number | 32760 | The default block size to be used for BDW bytes. |  | 
| `blu4iv.break-message.poll-timeout-ms` | number (long, milliseconds) | 25000 | Specifies the server-side deadline of a single `/break/message` long poll. When the deadline passes, the server completes the poll with an empty response and the frontend polls again. This releases the pooled thread within a known interval and does not change how fast break messages arrive. Set this value lower than the smallest idle timeout in the request path, such as a load balancer, CloudFront, API Gateway, a proxy, or nginx. Otherwise, the intermediary closes the connection first and each terminal holds two threads. | 5.323.0 | 
| `blu4iv.dataaccess.useOldDaoDesign` | boolean | false | A global flag that determines if the application is to use the old DAO architecture or the new. This is dependent on whether the DAO's were generated using old or new design. |  | 
| `blu4iv.logging.terminalIdMdc` | boolean | false | When set to `true`, adds the terminal ID of a terminal dialog to the logging context (MDC key `terminalId`) of both the HTTP request thread and the worker thread running its program, so log lines of a terminal session can be correlated. To print it, add `%X{terminalId}` to your logback pattern. Only `true` enables it; any other value leaves it disabled and is reported at startup as `BA-H0001`. The default is `false`. | 5.323.0 | 
| `blu4iv.propagatedHeaders` | string[] | None | Lists the HTTP request headers your program can read during a terminal dialog.<br />+  Your program receives the values of the listed headers on every turn of the dialog. <br />+  Your program reads a value with `getRequestData("<header-name>")` on the `TerminalManager` object of the dialog. <br />+  The property accepts a YAML list or a single comma-separated value, for example `Client-Id,Codes`. <br />+  Header names are case-insensitive. <br />+  A listed header that the client doesn't send on a turn has the value `null`. <br />+  An unset or empty property passes no headers to your program. <br />Your program receives header values exactly as the client sends them, without verification. You must not use these values for authentication or authorization, because a client can spoof them to bypass access controls. | 5.322.0 | 
| `blu4iv.userspace.batchThreshold` | int | 1 | Specifies the number of update or set operations on a userspace after which the userspace is persisted in an external data repository. | 5.75.0 | 
| `blu4iv.userspace.pageSize` | int | 4096 | Specifies the page size which is used to allocate storage for user spaces. The size of the user space at any given time is always a multiple of this number specified. | 4.10.0 | 
| `blu4iv.userspace.redis.*` | Supported Redis properties |  | Specifies configuration properties for the user spaces redis store, see [Available Redis cache properties in AWS Transform for mainframe Runtime](ba-runtime-redis-configuration.md). | 4.10.0 | 
| `blu4iv.userspace.store-type` | string | memory | Specifies the store type that is used for user space registry. Supported values are memory and redis. If no store type is provided, memory is used by default. | 4.10.0 | 
| `bluesam.applyDependingOnRecordLength` | boolean | true | Specifies whether the `RECORD VARYING DEPENDING ON` field of a file sets the length of the records you write to a Blusam data set. Set to `false` to write records with their full length. | 5.323.0 | 
| `bluesam.bluesamStatusPollingInterval` | number | 1000 | Specifies time (in millisecond) to wait between each iteration when polling bluesam status to check online activities. | 4.5.0 | 
| `bluesam.cache` | string |  | If not set, the Blusam cache will not be used. Possible values (cache implementations) are ehcache and redis ([Redis cache properties](ba-runtime-redis-configuration.md#ba-runtime-redis-caches-properties)). |  | 
| `bluesam.checkBluesamStatus` | boolean | false | Specifies whether or not to check bluesam dataset status before accessing it. | 4.5.0 | 
| `bluesam.datasetPrefetchWindowSize` | string[] |  | Specifies per-dataset prefetch window size overrides. Each entry format: `"datasetName:size"`. If a dataset is not listed, it falls back to the global `bluesam.prefetchWindowSize` value.<br />**Note:**<br />- Do not add spaces around the colon separator.<br />- Dataset names containing `\|` are supported (uses last colon as delimiter).<br />- Wrap entries in double quotes or ensure no spaces in the entry.<br />- Example: `"fileset1\|MYFILE:10000"` |  | 
| `bluesam.disabled` | boolean | false | Whether to disable Blusam entirely. |  | 
| `bluesam.externalDdlManagement` | boolean | false | When enabled, BlueSAM will not auto-create tables and instead adopts externally managed tables by registering metadata only. |  | 
| `bluesam.fastIndexBuild` | boolean | false | Specifies whether Blusam builds the unique-key indexes of a large KSDS data set in the order of the records, without sorting the keys. Blusam compresses each index page and saves it on a background thread. This applies to a load that does not append to an existing data set, and to keys without duplicate values. It requires the file to be loaded in key order. When the file is not in key order, Blusam removes the pages it already saved and runs the sorting build instead. A load that appends to an existing data set, and a key that has duplicate values, always use the sorting build. | 5.348.0 | 
| `bluesam.fileList` | string[] |  | Specifies the list of bluesam dataset to be cached during open.<br />**Note:**<br />**- This parameter is only effective when `bluesam.openWarmUp` is set to `false`.** | 5.1.0 | 
| `bluesam.fileLoading.commitInterval` | number | 100000 | The bluesam commit interval. |  | 
| `bluesam.indexBuildKeyParallelism` | number | 4 | Specifies the maximum number of keys whose indexes are built at the same time when you append to an existing data set and set `bluesam.indexBuildMaxResidentPages`. Each of these keys uses two database connections while it builds, so your data source must allow twice this number of connections. The setting has no effect when `bluesam.indexBuildMaxResidentPages` is `0`. | 5.323.0 | 
| `bluesam.indexBuildMaxResidentPages` | number | 0 | Specifies the maximum number of index pages kept in memory when you append to an existing Blusam data set. With `0`, Blusam loads all existing index pages up front, which is the fastest option but needs heap in proportion to the size of the index. With a positive value (raised to at least `2`), Blusam loads pages on demand and keeps only that many in memory. Each resident page can use more heap than the configured indexing page size, because pages are stored compressed and expanded in memory. | 5.323.0 | 
| `bluesam.listCachedIndexesWithKeys` | boolean | false | Specifies whether closing a data set lists the cached index objects of each index table with one Redis `KEYS` command. With `false`, Blusam reads the index pages of the table from the database and checks each of them in the cache. `KEYS` blocks Redis while it scans the whole keyspace, so set `true` only when the Redis instance holds few keys. When Redis denies `KEYS` or the command times out, Blusam uses the database lookup. | 5.348.0 | 
| `bluesam.locks.locksCleanupIntervalMillis` | number (long, milliseconds) | -1 | Interval, in milliseconds, at which the in-memory (non-Redis) Blusam locker reclaims released record locks to bound heap growth during long-running processing. A value <= 0 disables the cleanup (default). A positive value below 60000 ms is clamped up to the 60000 ms floor to avoid sustained back-to-back cleanup passes. Requires `bluesam.locks.locksDeadTime` to be set when enabled: startup fails with an `IllegalStateException` if the interval is > 0 while `locksDeadTime` is unset, to prevent the reaper from reaping still-held locks using the 1000 ms fallback age. | 5.274.0 | 
| `bluesam.locks.locksDeadTime` | number (long, milliseconds) | (none, must be set explicitly when the reaper is enabled) | Age threshold, in milliseconds, above which a released lock's tracking entry is considered dead and eligible for reclamation by the reaper. Mandatory when `bluesam.locks.locksCleanupIntervalMillis` > 0. |  | 
| `bluesam.maxBlueSamDisablingThreadPoolSize` | number | 10 | Specifies maximum threadpool size used to disable bluesam datasets for batch processing. | 4.5.0 | 
| `bluesam.maxBluesamStatusPollingRetry` | number | 3 | Specifies maximum number of retries when polling bluesam status is failing. | 4.5.0 | 
| `bluesam.metadataWarmUpAsync` | boolean | false | Specifies whether the metadata warm-up loads the index pages on a background thread. With `true`, startup registers the tables and does not wait for the index pages. The background load stops reading pages when `bluesam.warmUpMetadataCacheLimit` is reached, and pauses while the heap is above `bluesam.warmUpMetadataMaxHeapPercent`. The background load reads the tables in the order of the configuration, with or without a cache limit. With `false`, startup waits until all indexes are loaded and ignores `bluesam.warmUpMetadataMaxHeapPercent`. | 5.323.0 | 
| `bluesam.metadataWarmUpFileList` | string[] |  | Specifies the list of bluesam datasets whose index metadata will be pre-loaded into a permanent in-memory cache at application startup.<br />**Note:**<br />- Indexes are loaded on ApplicationReadyEvent and persist for the full application lifecycle.<br />- Only effective for large datasets. |  | 
| `bluesam.openWarmUp` | boolean | false | Specifies whether to cache any bluesam datasets during open.<br />**Warning: Breaking Change in version 5.1.0**<br />**- Default value changed from `true` to `false`.** | 5.1.0 | 
| `bluesam.pgsql.copyLoaderPipeSize` | number (bytes) | 0 | Specifies the buffer size of the pipes that connect the file reader to the `COPY` writers of the large data set loaders (KSDS and ESDS) when `bluesam.pgsql.useCopyLoader` is `true`. With `0`, the loaders keep the JDK default buffer of 1024 bytes. A negative value is handled as `0`. A value above 8388608 (8 MB) is lowered to 8388608, because each chunk allocates one pipe for each key plus one for the records. A value out of range is logged as a warning at startup. | 5.348.0 | 
| `bluesam.prefetchWindowMultiples` | int | 5 | Specifies the multiplier for prefetch window size to determine maximum prefetch window capacity. The maximum capacity is calculated as `prefetchWindowSize × prefetchWindowMultiples`. This property is only effective when using Redis cache. |  | 
| `bluesam.prefetchWindowSize` | int | 1000 | Specifies the number of records to prefetch and cache in memory for Redis cache optimization. This property is only effective when using Redis cache. |  | 
| `bluesam.recordWriter.commitInterval` | int | 0 | Specifies the number of records that a utility program, such as SORT or ICETOOL, writes to a Blusam data set between two intermediate commits. A value of 0 or less turns intermediate commits off, so the records are committed only when the writer closes and stay in memory until then. | 5.323.0 | 
| `bluesam.redis.batchClearSize` | int | 1000 | Batch size for Redis cache clear operations when `bluesam.redis.enableBatchClear` is enabled. |  | 
| `bluesam.redis.clearStrategy` | string | DEFAULT | Specifies the strategy for cache clear operations.<br />`DEFAULT` uses the Spring `RedisCache.clear()` method.<br />`REDISSON` uses the Redisson `unlinkByPattern` method, which is cluster-safe and avoids out-of-memory errors.<br />`REDISSON_BATCHED` uses a Redisson SCAN operation with batched expire calls, which gives you maximum control over the Redis load. |  | 
| `bluesam.redis.deleteAllBatchSize` | int | 1500 | Batch size for Redis deleteAll operations to optimize performance when working with large datasets. |  | 
| `bluesam.redis.enableBatchClear` | boolean | false | Enable batch processing for Redis cache clear operations when working with large datasets. |  | 
| `bluesam.redis.eventLoopStallTimeoutMillis` | number (long, milliseconds) | 5000 | Specifies how long a Redisson I/O thread can run no task before the runtime reports it and closes its connections. Set to `0` to disable the check. A positive value below `1000` is raised to `1000`. | 5.323.0 | 
| `bluesam.redis.pageSizeInBytes` | number (bytes) | 1048576 | Specifies the size in bytes of a page of the Redis bulk write operations. The runtime encodes one page into a single buffer on a Redisson I/O thread. The default of 1 MiB (1048576) is the largest buffer that Netty pools, so a page needs no new native memory allocation. In earlier releases the default was 25 MiB (26214400). A value of `0` or less selects the default. | 5.348.0 | 
| `bluesam.redis.pendingIndexTrackingEnabled` | boolean | false | Specifies whether the Blusam index caches in Redis track the pages that have pending updates. With `true`, closing a data set reads only those pages, instead of looking up every cached page of each index table. Every node that shares the Redis instance must run a runtime release that supports this property and must use the same value. Change it by restarting all the nodes at the same time, not with a rolling restart. | 5.348.0 | 
| `bluesam.redis.readBatchSize` | int | 1500 | Batch size for Redis cache read operations (bulk read from cache by IDs). |  | 
| `bluesam.redis.scopedClearEnabled` | boolean | true | Specifies whether deleting or emptying a data set evicts only the Redis keys tracked for that data set. Set to `false` to scan the whole Redis keyspace instead, for example while nodes that run an earlier version still share the Redis instance. | 5.323.0 | 
| `bluesam.sizesCleanUpThreshold` | int | 1000 | Maximum number of entries retained in the internal offset-tracking map per data set for large data sets (LargeKSDS, LargeESDS) during concurrent multi-threaded writes. When the map exceeds this threshold, it is trimmed to the 10 most recent entries to prevent heap exhaustion while preserving enough entries to avoid NullPointerException from concurrent thread access. Reduce this value if heap pressure is observed during high-volume large dataset bulk loads. |  | 
| `bluesam.slowIndexCommitMillis` | number (long, milliseconds) | 1000 | Specifies the duration from which an index commit is logged as slow, with the error code `BA-B2016`. A value of 0 or less turns this log off. | 5.348.0 | 
| `bluesam.warmUpMetadataCacheLimit` | long | 0 | Maximum number of index entries allowed in the metadata warm-up cache. Set to 0 for unlimited.<br />**Note:**<br />- This is a global limit across all datasets configured in `bluesam.metadataWarmUpFileList`.<br />- When the limit is reached, additional indexes are skipped with a warning log. |  | 
| `bluesam.warmUpMetadataMaxHeapPercent` | number | 0 | Specifies the old-generation heap occupancy, in percent of the maximum heap, above which the background metadata warm-up pauses. The warm-up keeps the pages it already loaded, checks the heap again after a wait that grows from 1 to 30 seconds, and resumes when occupancy falls below the threshold. Set to `0` to disable the check. Valid values are `0` to `99`. This property applies only when `bluesam.metadataWarmUpAsync` is `true`. | 5.323.0 | 
| `cacheMetadata` | boolean | true | Specifies whether to cache database metadata. |  | 
| `card.encoding` | string | CP1145 | Card encoding: to be used with`useControlMVariable`. |  | 
| `card.recordLength` | number | 80 | Specifies the record length that the runtime assumes for a control card data set when the JCL declares no record length. The runtime applies it only when no catalog entry describes the data set, the file holds more than one card and its size is an exact multiple of this length, and the content looks like a deck of card images. The runtime then reads the file as fixed-length records of this length, instead of as one record, and logs a warning. Only the control-card readers of ICETOOL, SORT, SYNCSORT, ICEMAN, IDCAMS, IKJEFT01, ICEGENER, SYNCGENR, DSNUTILB, INFUTILB and INZUTILB use it. A GDG generation keeps the previous behavior. Set `0` or less to read such a file as one record, as in earlier releases. | 5.348.0 | 
| `check-groovy-file` | boolean | true | Specifies whether to check groovy files content before registering. |  | 
| `checkinputfilesize` | boolean | false | Specifies whether to release a check if the file size is a multiple of record size. |  | 
| `cl.configuration.context.encoding` | string | CP1047 | The encoding of CL files. Expects a valid encoding`CP1047`,`IBM930`,`ASCII`,`UTF-8`... Default value is`CP1047` |  | 
| `cl.zonedMode` | string | EBCDIC\_STRICT | The mode for encoding or decoding control language (CL) commands. Allowed values are`EBCDIC_STRICT` /`EBCDIC_MODIFIED` /`AS400`. |  | 
| `clcommand.rtvmbrd.hasHeader` | string | true | Specify if the files contain headers that should not be included when counting the rows. |  | 
| `cleanTempFilesDirectoryAtStartup` | boolean | true | Specifies whether to purge the contents of the temporary files folder at application startup. |  | 
| `context.preconstruct.enable` | boolean | false | Specifies whether to activate pre construction of program context. |  | 
| `context.preconstruct.frequencyInMillis` | number | 100 | The interval between each run of the task that adjusts the size of the pool. |  | 
| `context.preconstruct.minInstances` | number | 2 | The number of instances that will be created the first time a context is needed. |  | 
| `context.preconstruct.parallelism` | number | 5 | The number of threads used to produce the missing instances in the queue when the adjustment task runs. |  | 
| `database.cursor.overflow.allowed` | boolean | true | Specifies whether to allow the cursor overflow. Set to`true` to perform a next call on the cursor whatever its position. Set to`false` to check whether the cursor is at the last position before performing a next call on cursor. Only enable if cursor is SCROLLABLE (SENSITIVE or INSENSITIVE). |  | 
| `database.cursor.positioned.update.without.primary.key.allowed` | boolean | false | Specifies whether a positioned `UPDATE` or `DELETE` (`WHERE CURRENT OF`) on a PostgreSQL table without a primary key locates the current row with its `CTID`. With `false`, the runtime passes the statement to the JDBC driver, which refuses it on such a table. | 5.323.0 | 
| `database.cursor.raise.already.opened.error` | boolean | false | Specifies whether to enable raising SQLCODE error 502 when an already opened cursor is opening. |  | 
| `databaseStatistics` | boolean | false | Specifies whether to allow SQL builders to collect and display statistics information. |  | 
| `dataSimplifier.byteRangeBoundsCheck` | boolean | false | When set to true, it ensures that no ByteRange is created with improper values. The default is false. |  | 
| `dataSimplifier.cacheDefaultValues` | boolean | false | When set to true, enables per-instance caching of computed default-value byte patterns in `RecordEntity`, `ElementaryRange`, and `RangeType` subclasses. The default is false. |  | 
| `dataSimplifier.doubleFloatingType` | string | IEEE\_754 | The double floating type is the format used to encode and decode a floating-point number. Allowed values are `IEEE_754` / `HFP`(for Hexadecimal Floating Point format). Default value is `IEEE_754`. | 4.7.0 | 
| `dataSimplifier.numproc` | string | PFD | numproc compiler specification. Allowed values are `PFD`/`NOPFD`/`MIG`/. Default is `PFD`. |  | 
| `dataSimplifier.onInvalidNumericData` | string | reject | How to react when decoding invalid numeric data. Allowed values are`reject` /`toleratespaces` /`toleratespaceslowvalues` /`toleratemost`. Default is`reject`. |  | 
| `dataSimplifier.warningOnInvalidNumericData` | boolean | false | Specifies whether the runtime logs a warning and continues, instead of failing, when it decodes invalid zoned decimal data. This is the equivalent of the `NUMCHECK(ZON,MSG)` compiler option. When enabled, processing continues with the value of the digit (low) nibbles, and this takes precedence over `dataSimplifier.onInvalidNumericData`, including the value `reject`. When disabled or not set, the runtime applies the behavior of `dataSimplifier.onInvalidNumericData`. | 5.348.0 | 
| `dataSimplifier.zeroInvalidBcdNibbles` | boolean | true | When set to true, bytes containing invalid BCD nibbles (hex digits `A`-`F` in digit positions) are treated as `00` during packed decimal decode. The default is true. |  | 
| `datasource.bluesamDs` \+ -`driver-class-name` \+ -`url` \+ -`username` \+ -`password` \+ -`type` | Standard spring datasource with subkeys |  | Contains the connection information for the Blusam database. Alternately, use of AWS secrets is strongly encouraged, as explained in [Blusam database](ba-runtime-config-app-secrets.md#blusam-database). |  | 
| `datasource.jicsDs` \+ -`driver-class-name` \+ -`url` \+ -`username` \+ -`password` \+ -`type` | Standard spring datasource with subkeys |  | Contains the connection information for the Jics database. Alternately, use of AWS secrets is strongly encouraged, as explained in [JICS database](ba-runtime-config-app-secrets.md#jics-database). |  | 
| `dateTimeFormat` | string | ISO | The dateTimeFormat describes how to spill database date time timestamp type into data simplifier entities. Allowed values are`ISO` /`EUR` /`JIS` /`USA` /`LOCAL` |  | 
| `dbDateFormat` | string | yyyy-MM-dd | The db target date format. |  | 
| `dbTimeFormat` | string | HH:mm:ss | The db target time format. |  | 
| `dbTimestampFormat` | string | yyyy-MM-dd HH:mm:ss.SSSSSS | The db target timestamp format. |  | 
| `defaultKeepExistingFiles` | boolean | true | Specifies whether to set the dataset default previous value. |  | 
| `disposition.checkexistence` | boolean | false | Specifies whether to release a check on file existence for Dataset with DISP SHR or OLD. |  | 
| `enableActivePgmIdCache` | boolean | false | Specifies whether to enable active program ID local cache. Use carefully this feature because JICS resources can be shared amongst programs and users. Those resources can be changed externally by any administrators and the local cache put in place might be invalidated. |  | 
| `encoding` | string | ASCII | The encoding used in projects (not in groovy files). Expects a valid encoding`CP1047`,`IBM930`,`ASCII`,`UTF-8`... |  | 
| `externalSort.threshold` | datasize (example: 12 MB) |  | The sort threshold: determines when the system should switch from in-memory to external merge sorting using temporary files on the file system. If not specified (default=`null`), the threshold is set to half of the available memory at each new sort task. To estimate the available memory, a call to System.gc() is performed. |  | 
| `fetchSize` | number |  | The fetchSize value for cursors. Use when fetching data using chunks by load/unload utils. |  | 
| `file.stdoutIntoLogger` | boolean | false | Specifies whether to enable writing to logger instead of the default system output stream in the default `SYSPRINT` and `SYSPUNCH` files. |  | 
| `filesDirectory` | string |  | The directory for batches input/output files. |  | 
| `forcedDate` | string |  | Forces the date to the date provided if there is one. |  | 
| `forcedDateMode` | string |  | Specifies the forced date mode. When set to `HYBRID`, the date portion is the configured forced date but the time portion reflects the actual system time. Applies only if `forcedDate` is also set. |  | 
| `forceDisableSQLTrimStringType` | boolean | false | Specifies whether to disable trim of all sql string parameters. |  | 
| `forceHR` | boolean | false | Specifies whether to use Human Readable SYSPRINT, either on console or file output. |  | 
| `frozenDate` | boolean | true | Specifies whether to freeze the date. Applies only if`forcedDate` is also set. |  | 
| `gapwalk-application.defaultSuperAdminUserName` | string | `sadmin` | When `gapwalk-application.security` is disabled, specifies the default local super user name. |  | 
| `gapwalk-application.defaultSuperAdminUserPwd` | string | `sadmin` | When `gapwalk-application.security` is disabled, specifies the default local super user password. |  | 
| `gapwalk-application.security` | string | `disabled` | Toggle global security configuration (XSS, CORS, CSRF, OAUTH authentication...). Allowed values are `disabled` and `enabled`. |  | 
| `gapwalk-application.security.allowedOrigins` | string[] | `null` | The list of origins to allow. This option requires `gapwalk-application.identity` to be set to `oauth`. |  | 
| `gapwalk-application.security.blockedURIs` | string[] | null | The list of URIs to block. This option is required when `gapwalk-application.security.filterURIs` is `enabled`. |  | 
| `gapwalk-application.security.claimGroupName` | string | `cognito:groups` | The claim attribute that contains the list of all the groups a user belongs to. Use `cognito:groups` for Amazon Cognito, or any other string for a foreign IdP. |  | 
| `gapwalk-application.security.customAllowedHeaders` | string[] | null | The list of custom headers to allow. This option requires `gapwalk-application.identity` to be set to `oauth`. | 4.8.0 | 
| `gapwalk-application.security.filterURIs` | string | `disabled` | Toggle filtering URIs configuration. Allowed values are `disabled` and `enabled`. |  | 
| `gapwalk-application.security.identity` | string | null | Global authentication method. The allowed value is `oauth`. This option is required when `gapwalk-application.security` is `enabled`. |  | 
| `gapwalk-application.security.issuerURI` | string | null | The issuer URI of the identity provider (IdP). The canonical property is `issuerURI`; Spring relaxed binding also accepts `issuer-uri`. This option is required when `gapwalk-application.identity` is `oauth`. |  | 
| `gapwalk-application.security.userAttributeName` | string | `username` | The claim attribute name used to identify a user request. Use `username` for Amazon Cognito, `preferred_username` for Keycloak, or any other string for a foreign IdP. |  | 
| `gapwalk.cobol.cblqda.enabled` | boolean | false | Enables a CBLQDA feature that controls QSAM files' dynamic allocation during an OPEN statement. This configuration helps to dynamically allocate temporary files declared in the program, even if the files are not defined in the JCL script. |  | 
| `gapwalk.script.propagateRequestContext` | boolean | false | When set to true, propagates the HTTP request context to the groovy script for synchronous execution endpoints. This lets scripts access the original request headers. The default is false. |  | 
| `gapwalk.database.metadata.schema-inclusion.enabled` | boolean | false | Enables a memory optimization feature that control which database schemas are cached by a application. This configuration helps reduce memory footprint while maintaining system stability by intelligently managing schema metadata. It automatically includes some common database system schemas which maybe required for proper operation. | 4.9.0 | 
| `gapwalk.database.metadata.schema-inclusion.schemas.global` | list<String> | null | Defines a list of schemas that should be cached. | 4.9.0 | 
| `gapwalk.database.support.useSavePointToRestoreFail` | boolean | false | Enables transaction recovery in case of failure by using savepoints on insert queries. Enabling this property may impact database performance. You can override this setting for specific queries using the query-to-database mapping configuration. | 4.6.0 | 
| `gapwalk.io.sequential.readBufferSize` | integer | 8192 | Sets the buffer size (in bytes) for `BufferedInputStream` when reading sequential files. Increasing this value reduces the number of I/O read operations, which can improve performance when reading large files from network-attached storage such as Amazon EFS. |  | 
| `gapwalk.line.separator` | string | null | Specifies line separator type in gapwalk. The allowed values are WIN (CRLF) / UNIX (LF) / LINUX (LF). Other values are ignored and System line.sepatator property is used. |  | 
| `gapwalk.optimizedPaths` | boolean | false | Specifies whether the runtime uses optimized code paths for the field offset computation, the initialization of a group item, the test of a blank field, and the tracking of run units in `CALL` statements. They give the same results as the default paths and use less memory and CPU. | 5.348.0 | 
| `gapwalk.post.script.mediatype.json` | boolean | false | Specifies whether the `Content-Type` header of the response from endpoint `/post/script/{scriptId:.+}` is set to `application/json`, depending on the value of a boolean variable. If set to false, the default is `text/plain; charset=utf-8`. |  | 
| `gapwalk.ssl.enabled` | boolean | false | Indicated to set the following `gapwalk.ssl.*` properties to the current JVM system properties if there are not already set at application start. |  | 
| `gapwalk.ssl.keyStore` | string | null | Set the value to the system property `javax.net.ssl.keyStore` if not already setup at application start. |  | 
| `gapwalk.ssl.keyStorePassword` | string | null | Set the value to the system property `javax.net.ssl.keyStorePassword` if not already setup at application start. Alternately, use of AWS secrets is strongly encouraged, as explained in [Secret manager for SSL password settings](ba-runtime-config-app-secrets.md#ba-runtime-ssl-secrets-properties). |  | 
| `gapwalk.ssl.trustStore` | string | null | Set the value to the system property `javax.net.ssl.trustStore` if not already set at application start. |  | 
| `gapwalk.ssl.trustStorePassword` | string | null | Set the value to the system property `javax.net.ssl.trustStorePassword` if not already setup at application start. Alternately, use of AWS secrets is strongly encouraged, as explained in [Secret manager for SSL password settings](ba-runtime-config-app-secrets.md#ba-runtime-ssl-secrets-properties). |  | 
| `gapwalk.ssl.trustStoreType` | string | null | Set the value to the system property `javax.net.ssl.trustStoreType` if not already setup at application start. |  | 
| `gapwalk.zos.sysplexName` | string | null | Specifies the sysplex name value for the emulated CVT (Communications Vector Table). | 5.202.0 | 
| `gapwalk.zos.systemName` | string | null | Specifies the system name value for the emulated CVT (Communications Vector Table). | 5.202.0 | 
| `gdgDirectoryPath` | string | `output/gdg` | GDG directory path is the directory where the gdg files are stored. | 4.6.0 | 
| `ims.messages.extendedSize` | boolean | false | Specifies whether to set the extended size on IMS messages. |  | 
| `ims.programs` | string |  | List of IMS programs to use. Separate each parameter with a semicolon (`;`) and each transaction with a comma (`,`). For example:`PCP008,PCT008;PCP054,PCT054;PCP066,PCT066;PCP068,PCT068;`  |  | 
| `invalidDataTolerence` | boolean | true | Specifies whether invalid data is tolerated for packed type. |  | 
| `jcl.checkpoint.enabled` | boolean | false | Specifies if JCL checkpoint mechanism is enabled to allow job restart. JCL checkpoints are created and saved to the in-memory registry at the start of each step or main program invocation. All the step level checkpoints are persisted at the end of the job, if persistence provider is defined. |  | 
| `jcl.checkpoint.expireTimeout` | number | -1 |  Specifies time duration to retain JCL checkpoints in the persistence provider or in-memory registry. |  | 
| `jcl.checkpoint.expireTimeoutUnit` | string | SECONDS | Specifies time duration unit for the `jcl.checkpoint.expireTimeout` property. Supported enum constant values: java.util.concurrent.TimeUnit. |  | 
| `jcl.checkpoint.provider` | string | null | Specifies JCL checkpoint mechanism persistence provider. Allowed values are `redis`.  |  | 
| `jcl.checkpoint.redis.*` | Supported Redis properties |  |  Specifies configuration properties for JCL checkpoint mechanism's REDIS persistence provider, see [Supported Redis properties](ba-runtime-redis-configuration.md#ba-runtime-redis-supported-properties). |  | 
| `jcl.nullJclEof` | boolean | true | Specifies how null JCL statements (//) are handled during job execution. When true, // terminates the job immediately (EOF mode). When false, // is treated as a null statement and execution continues (IGNORE mode). |  | 
| `jhdb.checkpointPath` | string | file:./setup/ | If`jhdb.checkpointPersistence` is not`none` then this parameter allows you to setup the checkpoint persistence path (checkpoint.dat file storage location), all the checkpoints data contained in the registry are serialized and backed up in a file (checkpoint.dat) located in provided folder. Note that only checkpoint data (scriptId, stepId, database position and checkpoint area) are concerned by this backup. |  | 
| `jhdb.checkpointPersistence` | string | none | The checkpoint persistence mode. Allowed values are`none` /`add` /`end`. Use`add` to persist checkpoints when a new one is created and added to the registry. Use`end` too persist checkpoint at server shutdown. Any other values disable the persistence. Note that each time a new checkpoint is added to the registry, all the existing checkpoints will be serialized and the file will be erased. It is not an append to the existing data in the file. So depending on the number of checkpoints, it can have some effects on performances. |  | 
| `jhdb.configuration.context.encoding` | string | CP297 | The JHDB (Java Hierarchical Database) encoding. Expects a valid encoding string`CP1047`,`IBM930`,`ASCII`,`UTF-8`... |  | 
| `jhdb.identificationCardData` | string |  | Used to hard-code some "operator identification card data" to the MID field designated by the CARD parameter. Blank by default, no input restriction. |  | 
| `jhdb.lterm` | string |  | Allow you to force a common logical terminal ID in the case of an IMS emulation. If not set then sessionId is used. |  | 
| `jhdb.metadata.extrapath` | string | file:./setup/ | A configuration parameter that specifies an extra, runtime-specific root folder for psbs and dbds folders. |  | 
| `jhdb.navigation.cachenexts` | number | 5000 | The maximum number of following sibling segments read in one SQL query (read-ahead) in hierarchical navigation for an RDBMS. Read-ahead applies only to GN and GNP calls whose SSA for the segment being read has a qualification. The rows read ahead are kept until the end of the call. The value must be 1 or more. A value of 1 disables read-ahead. |  | 
| `jhdb.navigation.confs.{{program}}.{{table}}` | number |  | Overrides `jhdb.navigation.cachenexts` for one segment table when the DL/I call is issued by the given program. {{table}} is the name of the segment table: the segment name, prefixed with the database name and `_` when `jhdb.use-db-prefix` is true. Segment tables that are not listed use `jhdb.navigation.cachenexts`. For example:<pre>jhdb:<br />  navigation:<br />    cachenexts: 50<br />    confs:<br />      PGMA0001:<br />        DBA01_ROOTSEG: 1<br />        DBA01_CHILDA: 200</pre> |  | 
| `jhdb.optim.cacheRetention` | boolean | false | Specifies whether to retain the node cache across consecutive read operations. When enabled, sequential reads reuse the cache, and only write operations (commit or rollback) clear it. |  | 
| `jhdb.navigation.procseq.keyset-mode` | string | off | Controls keyset (seek) navigation for procseq secondary-index reads, which avoids the `row_number()` index view. `off` uses the legacy row\_index navigation; `validate` runs both and returns the legacy result after comparing them; `enabled` uses the keyset result. Only applied to root segments whose secondary index is built from their own fixed-length fields; otherwise falls back to legacy. |  | 
| `jhdb.concatkeysize` | string |  | The concatenated key size used by the JHDB RDBMS metadata store. |  | 
| `jhdb.lock` | string | single | Selects the JHDB lock mode. Default is `single`. |  | 
| `jhdb.query.limitJoinUsage` | boolean | true | Specifies whether to use the limit join usage parameter on RDBMS graphs. |  | 
| `jhdb.use-db-prefix` | boolean | true | Specifies whether to enable a database prefix in hierarchical navigation for an RDBMS. |  | 
| `jics.data.dataJsonInitLocation` | string |  | Location of a JSON file used to initialize JICS data. Empty by default. |  | 
| `jics.db.dataScriptLocation` | string |  | Defines the path to SQL scripts used for initializing the JICS database. Accepts a comma-separated list of files and directories, allowing for multiple scripts and folders to be specified. |  | 
| `jics.db.dataTestQueryLocation` | string |  | Location of a sql script containing a single sql query that is expected to return a count of objects (for example: counting number of records in the jics program table). If the count equals 0, database will be loaded using the`jics.db.dataScriptLocation` script, otherwise database load will be skipped. |  | 
| `jics.db.ddlScriptLocation` | string |  | The Jics DDL script location. Allows you to initiate the Jics database schema using a .sql script. Blank by default. For example,`./jics/sql/jics.sql`. |  | 
| `jics.db.schemaTestQueryLocation` | string |  | Location of the sql file that should contain a unique query that returns the number of objects in the jics schema (if any). |  | 
| `jics.initList` | string |  | The initialize JICS list, separated by commas. If present, it defines comma-separated names of lists to activate at Apache Tomcat startup among CICS lists. Example value: `$UUU,DFH$IVPL,PEZ1`. This will cascade to groups contained in those lists and their underlying resource definitions, which will then be visible to the runtime. Empty by default. |  | 
| `jics.jcl.rt.encoding` | string | CP037 | The encoding of the JCL scripts written in the dedicated JICS queue. |  | 
| `jics.jcl.rt.queue` | string | JICS | The name of the queue to which JCL scripts can be written line by line at runtime. |  | 
| `jics.parameters.applid` | string | VELOCITY | The applied to identify application in JICS (at least 4 characters, no max length). |  | 
| `jics.parameters.charset` | string | CP037 | JICS globally used character set. |  | 
| `jics.parameters.cwa.length` | number | 0 | The length of the common work area (CWA). |  | 
| `jics.parameters.datform` | string | MMDDYY | The date form. |  | 
| `jics.parameters.eibtrmid` | string | TERM | The terminal identifier (4 characters maximum, 1 minimum). |  | 
| `jics.parameters.jobname` | string | MJOBNAME | The job name. |  | 
| `jics.parameters.netname` | string | MYNETNAME | The network name (8 characters maximum, 1 minimum). |  | 
| `jics.parameters.opid` | string | XXX | The 3-character operator identification. |  | 
| `jics.parameters.sysid` | string | CICS | The system identification (SYSID). |  | 
| `jics.parameters.sysname` | string | SYSNAME | The AS400 system name (sysname). |  | 
| `jics.parameters.tsqimpl` | string | bluesam | JICS Temporary Storage Queue (TSQ) implementation (allowed values are`bluesam` /`memory` /`redis`) |  | 
| `jics.parameters.userid` | string |  | The user id (8 characters maximum, no minimum). When no value is provided (blank by default) the HTTP session id is used as the user id.  |  | 
| `jics.parameters.username` | string | MYUSERNAME | The username (10 characters maximum, 1 minimum). |  | 
| `jics.queues.sqs.region` | string |  | The AWS Region for Amazon Simple Queue Service, used in JICS. The region is deployment-supplied (no shipped default). |  | 
| `jics.queues.rabbitMQHost` | string |  | The RabbitMQ host for JICS queues. |  | 
| `jics.queues.rabbitMQPort` | number |  | The RabbitMQ port for JICS queues. |  | 
| `jics.queues.rabbitMQVirtualHost` | string |  | The RabbitMQ virtual host for JICS queues. |  | 
| `jics.queues.rabbitMQUsername` | string |  | The RabbitMQ user name for JICS queues. |  | 
| `jics.queues.rabbitMQPassword` | string |  | The RabbitMQ password for JICS queues. |  | 
| `jics.task-execution.runners[n].type` | string |  | The task runner type. Required. `awslambda` is the implemented type. An unknown type throws "Unknown runner type" at resolution. |  | 
| `jics.task-execution.runners[n].transactions` | string |  | The transactions handled by this task runner. Required. |  | 
| `jics.task-execution.runners[n].region` | string |  | The AWS Region for the Lambda task runner. Required for the `awslambda` type. |  | 
| `jics.task-execution.runners[n].functionName` | string |  | The Lambda function name. Required for the `awslambda` type. |  | 
| `jics.task-execution.runners[n].accessKey` | string |  | The AWS access key for the Lambda task runner. Optional. |  | 
| `jics.task-execution.runners[n].secretKey` | string |  | The AWS secret key for the Lambda task runner. Optional. |  | 
| `jobqueue.schedulers[n].name` | string | default | The scheduler name. The shipped example YAML uses `queue1` / `queue2` as an override. |  | 
| `jobqueue.schedulers[n].threadCount` | number | 1 | The number of scheduler threads. The shipped example YAML uses `5` as an override. |  | 
| `jics.queues.ts.redis.*` | Supported Redis properties |  | Specifies configuration properties for the JICS TS Queues Redis server, see [Supported Redis properties](ba-runtime-redis-configuration.md#ba-runtime-redis-supported-properties). |  | 
| `jics.queues.ts.redis.hostname` | string | 127.0.0.1 | The hostname of the JICS TS Queues Redis server. |  | 
| `jics.queues.ts.redis.port` | int | 6379 | The port of the JICS TS Queues Redis server. |  | 
| `jics.queues.ts.redis.password` | string | redis | The password for the JICS TS Queues Redis server. |  | 
| `jics.queues.ts.redis.username` | string |  | The username for the JICS TS Queues Redis server. |  | 
| `jics.queues.ts.redis.mode` | string | standalone | The connection mode for the JICS TS Queues Redis server. Allowed values are `standalone` and `cluster`. |  | 
| `jics.redis.*` | Supported Redis properties |  | Specifies configuration properties for the JICS Redis server connection factory, see [Supported Redis properties](ba-runtime-redis-configuration.md#ba-runtime-redis-supported-properties). |  | 
| `jics.queues` | string | gapwalk | Selects the JICS queue implementation. Allowed values are `gapwalk`, `rabbitmq`, and `sqs`. |  | 
| `jics.resource-definitions.store-type` | string | jpa | Selects the JICS resource-definitions store. Allowed values are `jpa` and `redis`. |  | 
| `jics.disableSyncpoint` | boolean | false | Specifies whether to disable JICS syncpoint handling. |  | 
| `jics.enableDeprecatedRawText` | boolean | false | Specifies whether to enable the deprecated raw-text handling in JICS. |  | 
| `jics.runUnitLauncherPool.enable` | boolean | false | Specifies whether to activate the run unit launcher pool in JICS. |  | 
| `jics.runUnitLauncherPool.parallelism` | number | 2 | The number of threads used to produce the missing instances in the queue when the adjustment task runs. |  | 
| `jics.runUnitLauncherPool.size` | number | 20 | The run unit launcher pool size in JICS. |  | 
| `jics.runUnitLauncherPool.validationInterval` | number | 1000 | The interval between each run of the task that adjusts the size of the pool. |  | 
| `jics.spool.smtp.debug` | boolean | false | Specifies the debug mode for the SMTP server. |  | 
| `jics.spool.smtp.hostname` | string | null | Specifies the SMTP server host. Example: `smtp.xxx.com` |  | 
| `jics.spool.smtp.password` | string | null | Specifies the login password of the SMTP server. |  | 
| `jics.spool.smtp.port` | string | null | Specifies the SMTP server port. Example: 25 |  | 
| `jics.spool.smtp.username` | string | null | Specifies the username of the SMTP server. |  | 
| `jics.xa.agent.timeout` | number |  | The XA agent timeout, in milliseconds. Empty by default (no timeout applied when unset). |  | 
| `jcl.systemout.mapping` | Map |  | Maps SYSTEMOUT DD names to file paths. |  | 
| `jildb.backend` | string |  | Specifies the database type used in the Jildb backend, for example, Oracle. |  | 
| `jildb.encoding` | string |  | The encoding used by the Jildb backend. |  | 
| `jildb.datasource` \+ -`driver-class-name` \+ -`url` \+ -`username` \+ -`password` | Standard spring datasource with subkeys |  | Contains the connection information for the Jics database. |  | 
| `jildb.record-hold-timeout` | int | 10000 | Specifies the wait timeout period, in milliseconds, for the record holding mechanism in Jildb. |  | 
| `job.default.encoding` | string | CP1047 | Specifies the default encoding which is used to initialize the job level storage. For example, switches in BLU4IV application uses this encoding to initialize to zeroes. | 4.9.0 | 
| `listOfMDCUrlParams` | string | `null` | The list of URL parameters to add to the MDC when executing Groovy batch script.  |  | 
| `localDateFormat` | string |  | List of local date formats.Separate each format with`\`. |  | 
| `localTimeFormat` | string |  | List of local time formats. Separate each format with`\` |  | 
| `localTimestampFormat` | string |  | List of local timestamp formats. Separate each format with`\`. |  | 
| `lockTimeout` | number | 100 | The Blu4IV record lock timeout, in milliseconds. |  | 
| `logging.config` | Path | classpath:logback-main.xml | Standard key for the reference to the logback configuration file. Other standard logging keys are available too. |  | 
| `mapTransfo.prefixes` | string | &,@,%% | List of prefixes to be used when transforming controlM variables. Each one separated by comma. |  | 
| `mf.runtime.switch.N` | boolean | true | Enables null insertion for MF nature line-sequential files. | 4.4.0 | 
| `mf.runtime.switch.T` | boolean | false | Enables insertion of tab characters in MF nature line-sequential files. | 4.4.0 | 
| `mq.connection.pool.share` | boolean | false | Indicate whether to share or recreate the JMS connection pool with the same Queue Manager. | 4.9.0 | 
| `mq.queues` | string | `sqs` | Specifies which supported queue brocker to use among `sqs` using Amazon SQS, `rabbitmq` using on-prem Rabbit MQ or `jms` using on-prem IBMMQ. |  | 
| `mq.queues.default.syncpoint` | boolean | false | Specifies the default behavior for MQ PUT commands when neither MQPMO\_SYNCPOINT nor MQPMO\_NO\_SYNCPOINT are set. When set to true, it acts as `MQPMO_SYNCPOINT` and messages are NOT directly committed during the PUT command. When set to false, it acts as `MQPMO_NO_SYNCPOINT` and messages are directly committed during the PUT command. |  | 
| `mq.queues.jmsMQQueueManagers[N].jmsMQStandbyList` | string[] |  | The list of standby IBM MQ connections for the queue manager at index N. |  | 
| `mq.queues.jmsMQQueueManagers[N].secret` | string |  | The credential secret ARN for the queue manager at index N, resolved by the AWS secrets listener. See [AWS Transform for mainframe Runtime secrets](ba-runtime-config-app-secrets.md). |  | 
| `mq.queues.jms.connectionfactory.*` | Supported Atomikos connection factory properties |  | Specifies configuration properties for the JMS MQ connection pool. |  | 
| `dataqueue.queues` | string | gapwalk | Specifies the backend for AS/400 data queues. Allowed values are `gapwalk` (in memory, single JVM, entries are lost on restart), `sqs` (Amazon SQS, shared across instances, available from 5.323.0), `rabbitmq`, and `jmsmq`. The `sqs` backend supports FIFO queues only, with one message group per data queue. It does not support keyed data queues or non-destructive reads, and a send is not part of an XA transaction. Credentials come from `spring.aws.credentials` when set, otherwise from the default provider chain. |  | 
| `dataqueue.queues.sqs.region` | string | eu-west-3 | The Region that hosts the queues when `dataqueue.queues` is `sqs`. | 5.323.0 | 
| `dataqueue.queues.sqs.endpoint-override` | string | None | The alternate endpoint for a local SQS-compatible server. Leave it empty to use the default endpoint. | 5.323.0 | 
| `dataqueue.queues.sqs.queue-name-prefix` | string | None | The prefix that the runtime adds to every mapped queue name. Use it to isolate environments that share an account. | 5.323.0 | 
| `dataqueue.queues.sqs.name-separator` | string | \_\_ | The text that replaces the dot between the library name and the queue name. | 5.323.0 | 
| `dataqueue.queues.sqs.create-queues-if-missing` | boolean | true | Specifies whether the runtime creates a queue on first use when it does not exist. Set to `false` when you provision queues with infrastructure as code. | 5.323.0 | 
| `dataqueue.queues.sqs.visibility-timeout-seconds` | number | 30 | The visibility timeout, in seconds, that the runtime sets on queues it creates. | 5.323.0 | 
| `dataqueue.queues.sqs.long-poll-seconds` | number | 20 | The long-polling duration, in seconds. SQS caps this value at `20`. | 5.323.0 | 
| `dataqueue.queues.sqs.clear-strategy` | string | drain | Specifies how `QCLRDTAQ` empties a queue. Allowed values are `drain` and `purge`. | 5.323.0 | 
| `dataqueue.queues.sqs.clear-max-messages` | number | 10000 | The maximum number of messages that the `drain` strategy removes. | 5.323.0 | 
| `dataqueue.queues.sqs.zero-wait-retry` | boolean | true | Specifies whether a receive with a zero wait time polls a second time before it reports an empty queue. | 5.323.0 | 
| `dataqueue.queues.sqs.api-call-timeout-seconds` | number | 90 | The timeout, in seconds, of a whole SQS call, including retries. | 5.323.0 | 
| `dataqueue.queues.sqs.api-call-attempt-timeout-seconds` | number | 30 | The timeout, in seconds, of a single SQS call attempt. At startup, the runtime raises this value to at least 10 seconds more than the long-poll duration (`dataqueue.queues.sqs.long-poll-seconds`, capped at 20 seconds). | 5.323.0 | 
| `dataqueue.queues.sqs.connection-timeout-seconds` | number | 10 | The timeout, in seconds, for establishing a connection to SQS. | 5.323.0 | 
| `dataqueue.queues.sqs.poison-message-max-receives` | number | 3 | The number of deliveries the runtime allows an entry whose body it cannot decode before it discards the entry. Because all entries of a data queue share one message group, such an entry blocks the data queue. Set to `0` to keep redelivering it. | 5.323.0 | 
| `dataqueue.queues.rabbitMQHost` | string |  | The RabbitMQ host for data queues. |  | 
| `dataqueue.queues.rabbitMQPort` | number |  | The RabbitMQ port for data queues. |  | 
| `dataqueue.queues.rabbitMQVirtualHost` | string |  | The RabbitMQ virtual host for data queues. |  | 
| `dataqueue.queues.rabbitMQUsername` | string |  | The RabbitMQ user name for data queues. |  | 
| `dataqueue.queues.rabbitMQPassword` | string |  | The RabbitMQ password for data queues. |  | 
| `dataqueue.queues.rabbitMQSslEnabled` | boolean | false | Specifies whether SSL/TLS is enabled for the data queue RabbitMQ connection. |  | 
| `dataqueue.queues.rabbitMQSsl.keyStorePath` | string |  | The key store path for the data queue RabbitMQ SSL connection. |  | 
| `dataqueue.queues.rabbitMQSsl.keyStoreType` | string |  | The key store type for the data queue RabbitMQ SSL connection. |  | 
| `dataqueue.queues.rabbitMQSsl.keyStorePassword` | string |  | The key store password for the data queue RabbitMQ SSL connection. |  | 
| `dataqueue.queues.rabbitMQSsl.trustStorePath` | string |  | The trust store path for the data queue RabbitMQ SSL connection. |  | 
| `dataqueue.queues.rabbitMQSsl.trustStorePassword` | string |  | The trust store password for the data queue RabbitMQ SSL connection. |  | 
| `dataqueue.queues.rabbitMQSsl.algorithm` | string | TLSv1.2 | The SSL algorithm for the data queue RabbitMQ connection. |  | 
| `dataqueue.queues.rabbitMQRestApi` | string |  | The RabbitMQ management REST API endpoint for data queues. |  | 
| `dataqueue.queues.jmsMQQueueManager.jmsMQAppName` | string | None | The IBMMQ application name for data queues, when `dataqueue.queues` is `jmsmq`. |  | 
| `dataqueue.queues.jmsMQQueueManager.jmsMQChannel` | string | None | The IBMMQ channel name for data queues, when `dataqueue.queues` is `jmsmq`. |  | 
| `dataqueue.queues.jmsMQQueueManager.jmsMQHost` | string | None | The IBMMQ host name for data queues, when `dataqueue.queues` is `jmsmq`. |  | 
| `dataqueue.queues.jmsMQQueueManager.jmsMQMaxPoolSize` | number | None | The maximum size of the IBMMQ connection pool for data queues, when `dataqueue.queues` is `jmsmq`. If you don't set this property, the connection pool keeps its own default. |  | 
| `dataqueue.queues.jmsMQQueueManager.jmsMQPassword` | string | None | The IBMMQ user password for data queues, when `dataqueue.queues` is `jmsmq`. |  | 
| `dataqueue.queues.jmsMQQueueManager.jmsMQPort` | number | None | The IBMMQ port for data queues, when `dataqueue.queues` is `jmsmq`. |  | 
| `dataqueue.queues.jmsMQQueueManager.jmsMQQueueManager` | string | None | The IBMMQ queue manager name for data queues, when `dataqueue.queues` is `jmsmq`. |  | 
| `dataqueue.queues.jmsMQQueueManager.jmsMQUserid` | string | None | The IBMMQ user name for data queues, when `dataqueue.queues` is `jmsmq`. |  | 
| `dataqueue.queues.rabbitMQChannelCacheSize` | number | 25 | The RabbitMQ channel cache size for data queues. |  | 
| `dataqueue.queues.rabbitMQChannelCheckoutTimeout` | number | 0 | The channel checkout timeout, in milliseconds, for data queues. `0` means no timeout. |  | 
| `blu4ivmq.queues.rabbitMQHost` | string |  | The RabbitMQ host for Blu4iv MQ queues. |  | 
| `blu4ivmq.queues.rabbitMQPort` | number |  | The RabbitMQ port for Blu4iv MQ queues. |  | 
| `blu4ivmq.queues.rabbitMQVirtualHost` | string |  | The RabbitMQ virtual host for Blu4iv MQ queues. |  | 
| `blu4ivmq.queues.rabbitMQUsername` | string |  | The RabbitMQ user name for Blu4iv MQ queues. |  | 
| `blu4ivmq.queues.rabbitMQPassword` | string |  | The RabbitMQ password for Blu4iv MQ queues. |  | 
| `blu4ivmq.queues.rabbitMQSslEnabled` | boolean | false | Specifies whether SSL/TLS is enabled for the Blu4iv MQ RabbitMQ connection. |  | 
| `blu4ivmq.queues.rabbitMQSsl.keyStorePath` | string |  | The key store path for the Blu4iv MQ RabbitMQ SSL connection. |  | 
| `blu4ivmq.queues.rabbitMQSsl.trustStorePath` | string |  | The trust store path for the Blu4iv MQ RabbitMQ SSL connection. |  | 
| `blu4ivmq.queues.rabbitMQSsl.algorithm` | string | TLSv1.2 | The SSL algorithm for the Blu4iv MQ RabbitMQ connection. |  | 
| `mq.queues.jmsMQQueueManagers[N]` |  |  | When `mq.queues` is `jms`, enables to specify an IBM MQ connection list. `mq.queues.jmsMQQueueManagers[0]` for the first connection, `mq.queues.jmsMQQueueManagers[1]` for the second and so on. |  | 
| `mq.queues.jmsMQQueueManagers[N].jmsMQAppName` | string | null | The IBMMQ application name. |  | 
| `mq.queues.jmsMQQueueManagers[N].jmsMQChannel` | string | null | The IBMMQ channel name. |  | 
| `mq.queues.jmsMQQueueManagers[N].jmsMQHost` | string | null | The IBMMQ hostname. |  | 
| `mq.queues.jmsMQQueueManagers[N].jmsMQMaxPoolSize` | number | 0 | The IBMMQ maximum pool size . With 0, an infinite number of physical connections are enabled. |  | 
| `mq.queues.jmsMQQueueManagers[N].jmsMQPassword` | string | null | The IBMMQ user password. Alternately, use of AWS secrets is strongly encouraged, as explained in [Secret manager for IBM MQ password settings](ba-runtime-config-app-secrets.md#ba-runtime-IBMMQ-secrets-properties). |  | 
| `mq.queues.jmsMQQueueManagers[N].jmsMQPort` | number | null | The IBMMQ port. |  | 
| `mq.queues.jmsMQQueueManagers[N].jmsMQQueueManager` | string | null | The IBMMQ queue manager name. |  | 
| `mq.queues.jmsMQQueueManagers[N].jmsMQSSLCipher` | string | null | The IBMMQ SSL cipher suite. An example could be `"*TLS12ORHIGHER"`. Refer to the official documentation [TLS CipherSpecs and CipherSuites in IBM MQ classes for JMS](https://www.ibm.com/docs/en/ibm-mq/9.2?topic=jms-tls-cipherspecs-ciphersuites-in-mq-classes) for more details. |  | 
| `mq.queues.jmsMQQueueManagers[N].jmsMQUserid` | string | null | The IBMMQ user name. |  | 
| `mq.queues.non.jms.client` | boolean | false | Indicate whether target client for sending messages to is non-JMS. Native MQ format will be used for non-JMS client while RFH2 format will be used for JMS. | 4.5.0 | 
| `mq.queues.rabbitMQHost` | string | null | The Rabbit MQ hostname. |  | 
| `mq.queues.rabbitMQPassword` | string | null | The Rabbit MQ password. |  | 
| `mq.queues.rabbitMQPort` | number | null | The Rabbit MQ port. |  | 
| `mq.queues.rabbitMQUsername` | string | null | The Rabbit MQ user. |  | 
| `mq.queues.rabbitMQVirtualHost` | string | null | The Rabbit MQ virtual hostname. |  | 
| `mq.queues.sqs.region` | string |  | The AWS Region for the AWS SQS MQ service. The region is deployment-supplied (no shipped default). |  | 
| `pgmDateFormat` | string | yyyy-MM-dd | The date time format. |  | 
| `pgmTimeFormat` | string | HH.mm.ss | The time format used for pgm (programs) execution. |  | 
| `pgmTimestampFormat` | string | yyyy-MM-dd-HH.mm.ss.SSSSSS | The timestamp format. |  | 
| `program.timeout` | number | -1 | Specifies a timeout for any program/transaction execution in seconds. After this time, the system will try to interrupt the program. |  | 
| `qtemp.cleanup.threshold.hours` | number | 0 | To specify when`qtemp.dblog` is enabled. The db partition lifetime (in hours). |  | 
| `qtemp.allow-session` | boolean | false | Specifies whether to allow session-scoped QTEMP. |  | 
| `system.time.format` | string | ISO | The system time format. |  | 
| `query.useRowComparison` | boolean | true | Specifies whether to build WHERE conditions using row comparison. |  | 
| `qtemp.dblog` | boolean | false | Whether to enable QTEMP Database logging. |  | 
| `qtemp.uuid.length` | number | 9 | The QTEMP unique id length. |  | 
| `quartz.scheduler.stand-by-if-error` | boolean | false | Specifies whether to trigger job execution if the job scheduler is in standby mode. If true, When enabled job execution is not triggered. |  | 
| `query.useConcatCondition` | boolean | false | Specifies whether key condition is built by key concatenation or not. |  | 
| `reportOutputPath` | string | `/reports` | (Deprecated) The report output path. Retained for backward compatibility; use `report.output.path.template` instead. When `report.output.path.template` is empty, this value is used as `reportOutputPath/{PROGID}`. |  | 
| `report.output.path.template` | string | `reports/{PROGID}` | The template for the report output path. Replaces the deprecated `reportOutputPath`. |  | 
| `report.output.name.template` | string | `{PRINTERNAME}_{DATE}{TIME}` | The template for the report output file name. |  | 
| `report.output.name.override.template` | string | `{PRINTERNAME}-{USRDTA}-{DATE}{TIME}` | The override template for the report output file name. |  | 
| `report.output.time.format` | string | `HHmmss` | The time format used for the `{TIME}` placeholder in report output name templates. For example, at 14:42:18.123456, `HHmmss` gives `144218`, `HHmmssSSS` adds milliseconds (`144218123`), and `HHmmssSSSSSS` adds microseconds (`144218123456`). Use a sub-second pattern to avoid overwriting reports when you print the same printer file more than once within the same second. |  | 
| `report.output.date.format` | string | `yyyyMMdd` | The date format used in report output name templates. |  | 
| `report.output.jobName.default` | string | `Interactive` | The default job name used in report output name templates. |  | 
| `report.output.jobNumber.default` | string | `000000` | The default job number used in report output name templates. |  | 
| `reportOutputPath.username.enabled` | boolean | false | Specifies whether to include a per-user subfolder in the report output path. |  | 
| `report.overflow-handling-enabled` | boolean | false | Specifies whether report overflow handling is enabled. |  | 
| `reportFormat` | string | `PDF` | The output format for generated reports. |  | 
| `reportName.timestamp.format` | string |  | The timestamp format used in the report name. |  | 
| `returnHttp5xxResponseForFailedSyncJob` | boolean | false | Specifies whether to return HTTP response code of 500 series for unsuccessful synchronized job execution. | 4.10.0 | 
| `rollbackOnRTE` | boolean | false | Specifies whether to rollback implicit run unit transaction on runtime exceptions. |  | 
| `sctThreadLimit` | long | 5 | The thread limit for triggering scripts. |  | 
| `server.servlet.session.timeout` | string | 30m | Specifies the session timeout duration. Examples: `60s` (60 seconds), `4m` (4 minutes), `4h` (4 hours). |  | 
| `server.servlet.session.tracking-modes` | string | cookie | Specifies the session tracking modes to use. Possible values are `url`, `cookie`, `ssl`. Multiple values can be specified separated by commas. Note: When deploying on Tomcat, you need to set `cookies=false` in context.xml because Tomcat takes precedence for tracking mode configuration. |  | 
| `sort.streamingMerge` | boolean | false | Specifies whether a `SORT` control card with `MERGE` streams its inputs to the output, instead of sorting them, with no temporary files. The inputs must already be in sequence on the `MERGE` fields, as DFSORT requires. An input record out of sequence stops the step with error `BA-U2019`. With `false`, the runtime processes `MERGE` as a `SORT`. The step parameter `sortStreamingMerge` overrides this key for one step. The runtime still sorts the inputs when the step uses an E15 exit, `INREC`, a record limit or a key range, or when an input is MF-compatible. | 5.348.0 | 
| `spring.aws.application.credentials` | string | null | Load the AWS credentials from the credential profiles file in JICS. |  | 
| `spring.aws.client.bluesam.locks.redis.secret` | string | null | Specifies the credential secret ARN for Bluesam locks Redis cache, see [AWS Transform for mainframe Runtime secrets](ba-runtime-config-app-secrets.md). |  | 
| `spring.aws.client.bluesam.redis.secret` | string | null | Specifies the credential secret ARN for Bluesam Redis cache, see [AWS Transform for mainframe Runtime secrets](ba-runtime-config-app-secrets.md). |  | 
| `spring.aws.client.jcl.checkpoint.redis.secret` | string | null |  Specifies the credential secret ARN for JCL checkpoint mechanism's Redis persistence provider, see [AWS Transform for mainframe Runtime secrets](ba-runtime-config-app-secrets.md).  |  | 
| `spring.aws.client.jics.queues.ts.redis.secret` | string | null | Specifies the credential secret ARN for JICS TS Queues Redis server, see [AWS Transform for mainframe Runtime secrets](ba-runtime-config-app-secrets.md). |  | 
| `spring.aws.client.jics.redis.secret` | string | null |  Specifies the credential secret ARN for JICS Redis server connection factory, see [AWS Transform for mainframe Runtime secrets](ba-runtime-config-app-secrets.md). |  | 
| `spring.aws.credentials` | string | None | Specifies the path of a credentials file for the `sqs` data queue backend. If you don't set this property, or the file doesn't exist, the backend uses the default credentials provider chain. | 5.323.0 | 
| `spring.jta.enabled` | boolean | false | Standard key. If the datasource support mode is not static-xa, spring JTA transactions autoconfiguration must be disabled. |  | 
| `spring.session.store-type` | string | none | The session cache for high-availability environments. Possible values are`none` or`redis`. Default is`none`. |  | 
| `sqlCodePointShift` | number |  | Optional. The sql code point shift. Shifts the codepoint for control characters that we might encounter when migrating legacy RDBMS data to a modern RDBMS. For example, you can specify`384` to match Unicode character`\u0180`. |  | 
| `sqlConnectionAutoCommitEnabled` | boolean | true | Enables automatic commit of current connection during connection reset operations. When enabled, automatically commits the current connection before switching to a new datasource connection in non-XA environments to prevent connection instability. When disabled, logs a warning message about potential connection issues during reset operations. | 4.10.0 | 
| `sqlIntegerOverflowAllowed` | boolean | false | Specifies whether to allow the SQL integer overflow, meaning whether placing larger values in the host variable is allowed. |  | 
| `startDefaultJob` | string | `false` | Specify whether to initialize default job at first transaction. |  | 
| `stepFailWhenAbend` | boolean | true | Specifies whether to raise an abend if a step fails or completes execution. |  | 
| `stopExecutionWhenProgNotFound` | boolean | false | Specifies whether to stop running if a program isn't found. If set to`true`, interrupts the run if a program is not found. The shipped `application-main.yml` sets this to `false`; the code `@Value` fallback is `true` when no yml value is present. |  | 
| `system.date.format` | string  | MDY | The system date format DATFMT. | --- | 
| `system.date.separator` | string  | / | The system date separator DATSEP.<br />Possible values are slash (`/`), dash (`–`), period (`.`), comma (`,`) or blank (` `). Value needs to be specified in double quotes `""`. | 5.17.0 | 
| `system.qdecfmt` | string |  | The decimal format (QDECFMT) system value. Empty by default. |  | 
| `gapwalk.zos.sysplexName` | string |  | The z/OS sysplex name exposed to the runtime. Empty by default. |  | 
| `gapwalk.zos.systemName` | string |  | The z/OS system name exposed to the runtime. Empty by default. |  | 
| `interactive-job.persist` | boolean | false | Specifies whether interactive job state is persisted. |  | 
| `interactive-job.subsystem` | string | QINTER | The subsystem name used for interactive jobs. |  | 
| `taskExecutor.allowCoreThreadTimeOut` | boolean | false | Specifies whether to allow core threads to time out in JCIS. This enables dynamic growing and shrinking even in combination with a non-zero queue (since the max pool size will only grow once the queue is full). |  | 
| `taskExecutor.corePoolSize` | number | 5 | When a transaction in a terminal is initiated via a groovy script, a new thread is created. Use this parameter to setup the core pool size. **Note:** the `gapwalk-gs21.war` web application applies different defaults for the `taskExecutor.*` properties (`corePoolSize` 200, `maxPoolSize` 500, `queueCapacity` 10). |  | 
| `taskExecutor.maxPoolSize` | number | 200 | When a transaction in a terminal is initiated via a groovy script, a new thread is created. Use this parameter to setup the max pool size (max number of parallel threads). |  | 
| `taskExecutor.propagateSecurityContext` | boolean | false | Specifies whether the JICS task executor runs each task with the Spring Security context of the thread that submitted it. With this context, audit and display reads on pooled worker threads see the correct user. Applies only when `gapwalk-application.security` is `enabled`. You must not use the propagated authentication for authorization decisions. | 5.323.0 | 
| `taskExecutor.queueCapacity` | number | 0 | When a transaction in a terminal is initiated via a groovy script, a new thread is created. Use this parameter to setup the queue size. (= maximum number of pending transactions when`taskExecutor.maxPoolSize` is reached) |  | 
| `tempFilesDirectory` | string | null | Specifies the name of the folder location of the temporary files that are generated. |  | 
| `tempFolderPattern` | string | null | Specifies a pattern that will be used to dynamically build the name of the temporary folder based on the following predefined and customizable information.<br />HOST: the host name.<br />JOBID: the ID of the job.<br />HASHCODE: the hash code of the job context.<br />TIMESTAMP: the pattern to use when getting the timestamp. Target name of the temporary folder is TMP\_DIR\_{tempFolderPattern}. For example, in the case of the following pattern, the name will start with the job ID and end with the “timestamp”: tempFolderPattern: JOBID,HOST=xxxxx,HASHCODE,TIMESTAMP=yyyymmddhhmmss. If the property `tempFolderPattern` is not added to the YAML file or is empty, the name of the temporary folder will be "TMP\_DIR\_" \+ this.hashCode() (DefaultJobContext). |  | 
| `uppercaseUserInput` | boolean | true | Specifies whether user input must be in uppercase.  |  | 
| `useControlMVariable` | boolean | false | Specifies whether to use control-M specification for variable replacement. |  | 
| `xmlGeneratorPrettyFormat` | boolean | true | Determines the formatting style of the generated XML output within the XmlGenerator class. When set to `true`, the XML output is formatted in a human-readable, indented structure (pretty-printed). When set to `false`, the output is in a compact, single-line format without additional whitespace. | 4.8.0 | 

## Available properties for optional web applications
<a name="ba-runtime-key-value-web"></a>

Depending on your modernized application, you might need to configure one or more optional web applications that represent support for dependencies such as z/OS, AS/400, or IMS/MFS. The following tables contain lists of the available key/value parameters for configuring each optional web application.

### gapwalk-utility-pgm.war
<a name="ba-runtime-key-value-web-utility"></a>

This optional web application contains support for Z/OS utility programs.

This table provides an exhaustive view of key/values parameters for this application.


| Key | Type | Default value | Description | Release version | 
| --- | --- | --- | --- | --- | 
| `convertGraphicDataToFullWidth` |  boolean |  true | Specifies whether to convert graphic data to full-width format. |  | 
| `encoding` |  string |  ASCII |  The encoding used in utility programs. Expects a valid encoding `CP1047`,`IBM930`,`ASCII`,`UTF-8`. |  | 
| `forcedDate` |  string |   |  Forces the date to the date provided if there is one. |  | 
| `forcedDateMode` |  string |  |  Specifies the forced date mode. When set to `HYBRID`, the date portion is the configured forced date but the time portion reflects the actual system time. Applies only if `forcedDate` is also set. |  | 
| `frozenDate` |  boolean |  true |  Specifies whether to freeze the date. Applies only if`forcedDate` is also set. |  | 
| `hasGraphic` |  boolean |  false |  Whether the INFUTILB utility needs to handle GRAPHIC DB2 columns. |  | 
| `idcams.deleteFromAllSubfolders` | boolean | false | Whether the IDCAMS DELETE command should also remove matching files from every sub-folder of the files directory. | 5.155.0 | 
| `idcams.encoding.forced` |  string |  |  The encoding used in IDCAMS utility program. Expects a valid encoding `CP1047`, `IBM930`, `ASCII`, `UTF-8`. | 4.4.0 | 
| `idcams.repro.failOnMissingOutput` | boolean | false | If set to true, IDCAMS REPRO will early fail if an output Blusam dataset, having either SHR or OLD disposition, is missing. | 5.185.0 | 
| `jcl.type` |  string |  mvs |  .jcl file type. Allowed values are`jcl` /`vse`. The IDCAMS utility PRINT/REPRO commands return 4 if the file is empty for non-vse jcl. |  | 
| `load.applyRollback` | boolean | false | Set this parameter to `true` to indicate that you want the service to roll back table changes if it encounters an error while loading data into the database. |  | 
| `load.batchSize` |  number |  0 |  The load utility batch size. |  | 
| `load.format.dbDate` |  string |  yyyy-MM-dd |  The load utility database format to use. |  | 
| `load.format.dbTime` |  string |  HH:mm:ss |  The load utility database time to use. |  | 
| `load.format.localDate` |  string |  dd.MM.yyyy\\dd/MM/yyyy\\yyyy-MM-dd |  The load utility local date format to use. |  | 
| `load.format.localTime` |  string |  HH:mm:ss\\HH.mm.ss |  The load utility local time format to use. |  | 
| `load.sqlCodePointShift` |  number |  0s |  The SQL code pointshift for load utility. Runs the shifting characters process. Required when your target database from DB2 is Postgresql. |  | 
| `logging.config` |  Path |  classpath:logback-utility.xml |  Standard key for the reference to the logback configuration file. Other standard logging keys are available too. |  | 
| `primary.datasource` -`driver-class-name` -`url` -`username` -`password` |  Standard spring datasource with subkeys |   |  Contains the connection information for the application database, if not using JNDI. Must have the same configuration as in the modernized application YAML file.<br /> Alternately, use of AWS secrets is strongly encouraged, as explained in [Client database](ba-runtime-config-app-secrets.md#client-database). |  | 
| `pkunzip.defaults.data-type` | string | `DETECT` | Specifies the default value of the `DATA_TYPE` command of PKUNZIP, used when `SYSIN` does not code it. Allowed values are `DETECT` (uses the text attribute stored in the archive), `DETECTX`, `TEXT` and `BINARY`. | 5.348.0 | 
| `pkunzip.defaults.translate-table` | string | `JOB` | Specifies the default value of the `TRANSLATE_TABLE_DATA` command of PKUNZIP, used when `SYSIN` does not code it. Allowed values are `JOB` (converts between the job encoding and ISO-8859-1), `PKNOTRAN`, `EBC#8859`, `TRTEURO` and `TRTFRFR`. | 5.348.0 | 
| `pkunzip.enabled` | boolean | true | Specifies whether the runtime registers its own PKUNZIP utility. Set to `false` to keep a program of your application that has the same name. | 5.348.0 | 
| `pkunzip.identifiers` | string[] | `[PKUNZIP]` | Specifies the program identifiers under which the runtime registers the PKUNZIP utility. | 5.348.0 | 
| `pkzip.defaults.concatenation-name` | string | `FIRST` | Specifies the default archive name of a concatenated `INFILE`, used when `SYSIN` does not code it. `FIRST` uses the first data set and `LAST` uses the last data set. | 5.348.0 | 
| `pkzip.defaults.crlf` | string | `Y` | Specifies the default value of the `CRLF` command of PKZIP, used when `SYSIN` does not code it. Allowed values are `Y`, `N` and `C` (no delimiter after the last record). | 5.348.0 | 
| `pkzip.defaults.data-delimiter` | string | `CRLF` | Specifies the default value of the `DATA_DELIMITER` command of PKZIP, used when `SYSIN` does not code it. Use `CR`, `LF`, `CZ` combinations, or a hexadecimal value. An empty string sets no delimiter. | 5.348.0 | 
| `pkzip.defaults.data-type` | string | `DETECT` | Specifies the default value of the `DATA_TYPE` command of PKZIP, used when `SYSIN` does not code it. Allowed values are `DETECT`, `TEXT` and `BINARY`. | 5.348.0 | 
| `pkzip.defaults.entry-timestamp` | string | `NOW` | Specifies the time stamp that PKZIP gives to the archive entries. Use `NOW` for the current time, or a fixed local date and time in the format `yyyy-MM-ddTHH:mm:ss`, with a year from 1980 to 2107, to create reproducible archives. | 5.348.0 | 
| `pkzip.defaults.file-terminator` | string | `CZ` | Specifies the default value of the `FILE_TERMINATOR` command of PKZIP, which PKZIP writes after the last text record. An empty string writes no terminator. | 5.348.0 | 
| `pkzip.defaults.not-found-return-code` | number | 4 | Specifies the return code of PKZIP when a file selection is not found and other selections are found. | 5.348.0 | 
| `pkzip.defaults.text-attribute` | boolean | true | Specifies whether PKZIP sets the ZIP text attribute for the files it stores as text. PKUNZIP with `DATA_TYPE DETECT` reads this attribute. | 5.348.0 | 
| `pkzip.defaults.translate-table` | string | `JOB` | Specifies the default value of the `TRANSLATE_TABLE_DATA` command of PKZIP, used when `SYSIN` does not code it. Allowed values are `JOB` (converts between the job encoding and ISO-8859-1), `PKNOTRAN`, `EBC#8859`, `TRTEURO` and `TRTFRFR`. | 5.348.0 | 
| `pkzip.defaults.zipped-dsn-separator` | string | `/` | Specifies the default value of the `ZIPPED_DSN_SEPARATOR` command of PKZIP: the character that replaces the `.` of data set names in the archive entry names. Use `.` to keep the data set names as they are. | 5.348.0 | 
| `pkzip.enabled` | boolean | true | Specifies whether the runtime registers its own PKZIP utility. Set to `false` to keep a program of your application that has the same name. | 5.348.0 | 
| `pkzip.identifiers` | string[] | `[PKZIP]` | Specifies the program identifiers under which the runtime registers the PKZIP utility. | 5.348.0 | 
| `spring.datasource.primary.jndi-name` |  string |  jdbc/primary |  The JNDI name (Java Naming And Directory Interface) for the primary datasource, if using JNDI. |  | 
| `spring.jta.enabled` |  boolean |  false |  Standard key. If the datasource support mode is not static-xa, spring JTA transactions auto configuration must be disabled. |  | 
| `sysPunchEncoding` |  string |  ASCII |  The syspunch encoding character set. Expects a valid encoding`CP1047`,`IBM930`,`ASCII`,`UTF-8`. |  | 
| `systin.encoding` |  string |  ASCII |  The encoding character set of SYSTIN file dataset. Expects a valid encoding`CP1047`,`IBM930`,`ASCII`,`UTF-8`. | 4.5.0 | 
| `unload.DFSIGDCB` |  boolean |  false |  Specifies whether to apply DFSIGDCB handling in the unload utility. |  | 
| `adastrip.batchSize` |  number |  1000 |  The batch size used by the ADASTRIP utility. |  | 
| `spliceLimitMemoryUsage` |  boolean |  true |  Specifies whether to limit memory usage during splice processing. This is a top-level key (no prefix). |  | 
| `treatLargeNumberAsInteger` |  boolean |  false |  Specifies whether to treat large numbers as`Integer`. They are treated as`BigDecimal` by default. |  | 
| `unload.bmc.useInto` |  boolean |  false |  Specifies whether to handle INTO bmc control keyword for unload utility. |  | 
| `unload.chunkSize` |  number |  0 |  Chunk size used for unload utility. |  | 
| `unload.columnFiller` |  string |  space |  The unload utility column filler. |  | 
| `unload.computeRecordSizeIfNull` |  boolean |  false | Determines whether to compute the record size if not specified. If specified, the value remains unchanged. |  | 
| `unload.fetchSize` |  number |  0 |  Allows you to tune the fetch size when handling cursors in the unload utility. |  | 
| `unload.format.date` |  string |  MM/dd/yyyy |  If`unload.useDatabaseConfiguration` is enabled, the date format to use in the unload utility. |  | 
| `unload.format.time` |  string |  HH.mm.ss |  If`unload.useDatabaseConfiguration` is enabled, the time format to use in the unload utility. |  | 
| `unload.format.timestamp` |  string |  yyyy-MM-dd-HH.mm.ss.SSSSSS |  If`unload.useDatabaseConfiguration` is enabled, the timestamp format to use in the unload utility. |  | 
| `unload.nbi.whenNotNull` |  hexadecimal |  00 |  The Null Byte Indicator (NBI) value to add when value from database is not null. |  | 
| `unload.nbi.whenNull` |  hexadecimal |  6F |  The Null Byte Indicator (NBI) value to add when value from database is null. |  | 
| `unload.nbi.writeNullIndicator` |  boolean |  false |  Specifies whether to write out the null indicator in the unload output file. |  | 
| `unload.noPad` |  boolean |  true |  Indicates that variable-length character (VARCHAR) fields are to be unloaded without any padding to the maximum length. | 4.5.0 | 
| `unload.sqlCodePointShift` |  number |  0 |  The SQL code pointshift for unload utility. Runs the shifting characters process. Required when your target database from DB2 is Postgresql. |  | 
| `unload.useDatabaseConfiguration` |  boolean |  false |  Specifies whether to use the date or time configuration from application-main.yml in unload utility.  |  | 
| `unload.varCharIsNull` |  boolean |  false |  Use this parameter in INFTILB program, if set to`true` then all not nullable fields with blank (space) values returns an empty string. |  | 
| `xmitip.attachment.encoding` | string | None | The character set of `FORMAT TXT` attachment data sets. If unset, XMITIP uses the utility encoding. | 5.323.0 | 
| `xmitip.attachment.fail-if-empty` | boolean | false | Specifies whether an empty attachment fails the step. With `false`, XMITIP attaches the empty file. | 5.323.0 | 
| `xmitip.attachment.fail-if-missing` | boolean | true | Specifies whether a missing attachment data set fails the step with return code 8. With `false`, XMITIP sends the message without the attachment and sets return code 4. | 5.323.0 | 
| `xmitip.delivery.eml-dir` | string | xmitip-out | The directory where XMITIP writes the `.eml` files. A relative path resolves under the files directory. | 5.323.0 | 
| `xmitip.delivery.mode` | string | file | Specifies how XMITIP delivers a message. With `file`, it writes an `.eml` file only. With `smtp`, it submits the message to the SMTP relay only. With `both`, it writes the `.eml` file first and then submits the message, so a relay failure still leaves the message on disk. | 5.323.0 | 
| `xmitip.from-default` | string | None | The sender XMITIP uses when the deck has no `FROM` keyword. If unset, such a deck fails. | 5.323.0 | 
| `xmitip.recipients.override.enabled` | boolean | false | Specifies whether XMITIP redirects every e-mail to the single address in `xmitip.recipients.override.to`. XMITIP keeps the deck recipients in the `X-XMITIP-Original-To` and `X-XMITIP-Original-Cc` headers and in a banner at the top of the body. Use it in every non-production environment that points at a real relay. | 5.323.0 | 
| `xmitip.recipients.override.to` | string | None | The address that receives every e-mail when `xmitip.recipients.override.enabled` is `true`. | 5.323.0 | 
| `xmitip.smtp.allow-plaintext-credentials` | boolean | false | Specifies whether XMITIP sends SMTP credentials when `xmitip.smtp.auth` is `true` and `xmitip.smtp.starttls` is `false`. By default, XMITIP refuses to send credentials over an unencrypted connection. Set to `true` only for an internal relay that requires authentication without STARTTLS. | 5.323.0 | 
| `xmitip.smtp.auth` | boolean | false | Specifies whether XMITIP authenticates with the SMTP relay. | 5.323.0 | 
| `xmitip.smtp.host` | string | localhost | The SMTP relay that XMITIP submits messages to. | 5.323.0 | 
| `xmitip.smtp.password` | string | None | The password for SMTP authentication. | 5.323.0 | 
| `xmitip.smtp.port` | number | 25 | The port of the SMTP relay. | 5.323.0 | 
| `xmitip.smtp.starttls` | boolean | false | Specifies whether XMITIP requires STARTTLS and checks the relay certificate against the host name. If the relay does not offer STARTTLS, the step fails instead of sending the message in clear text. | 5.323.0 | 
| `xmitip.smtp.timeout-ms` | number (milliseconds) | 30000 | The connection, read, and write timeout for the SMTP relay. | 5.323.0 | 
| `xmitip.smtp.user` | string | None | The user name for SMTP authentication. | 5.323.0 | 
| `xmitip.systsin.truncate-column` | number | 72 | The column after which XMITIP ignores the rest of a `SYSTSIN` record. TSO ignores columns 73 to 80, the sequence-number field. | 5.323.0 | 
| `zonedMode` |  string |  EBCDIC\_STRICT |  The mode for encoding or decoding zoned data types. Allowed values are`EBCDIC_STRICT` /`EBCDIC_MODIFIED` /`AS400`. |  | 

### gapwalk-cl-command.war
<a name="ba-runtime-key-value-web-cl"></a>

This optional web application contains support for AS/400 utility programs.

This table provides an exhaustive view of key/values parameters for this application.


| Key | Type | Default value | Description | 
| --- | --- | --- | --- | 
|  `encoding` |  string |  ASCII |  The encoding used in utility programs. Expects a valid encoding`CP1047`,`IBM930`,`ASCII`,`UTF-8`... | 
|  `forcedDate` |  string |   | Forces the date to the date provided if there is one. | 
| `forcedDateMode` |  string |   | Specifies the forced date mode. When set to `HYBRID`, the date portion is the configured forced date but the time portion reflects the actual system time. Applies only if `forcedDate` is also set. | 
| `clcommand.sndpgmmsg.abortOnEmptyCallTree` |  boolean |  true | Specifies whether to abort `SNDPGMMSG` when the call tree is empty. | 
| `clcommand.catchMonMsgException` |  boolean |  false | Specifies whether `MONMSG` catches exceptions. | 
| `clcommand.sort.function` |  string |   | The sort function name used by CL commands. | 
| `clcommand.sort.function.specific.column` |  boolean |  false | Specifies whether the CL command sort function targets a specific column. | 
| `clcommand.cpyf.outputIsAFile` |  boolean |   | Specifies whether the `CPYF` output target is a file. | 
| `clcommand.sbmjob.inheritSwitches` | boolean | false | Specifies whether a job that `SBMJOB` submits without the `SWS` parameter, or with `SWS(*JOBD)`, gets the switches (U1 to U8) of the submitting job. Available from release 5.348.0. | 
|  `logging.config` |  Path |  classpath:logback-utility.xml |  Standard key for the reference to the logback configuration file. Other standard logging keys are available too. | 
|  `primary.datasource` \+ -`driver-class-name` \+ -`url` \+ -`username` \+ -`password` |  Standard spring datasource with subkeys |   |  Contains the connection information for the application database, if not using JNDI. Must have the same configuration as in the modernized application YAML file.<br /> Alternately, use of AWS secrets is strongly encouraged, as explained in [Client database](ba-runtime-config-app-secrets.md#client-database). | 
|  `spring.datasource.primary.jndi-name` |  string |  jdbc/primary |  The JNDI name (Java Naming And Directory Interface) for the primary datasource, if using JNDI.  | 
|  `spring.jta.enabled` |  boolean |  false |  Standard key. If the datasource support mode is not static-xa, spring JTA transactions auto configuration must be disabled. | 
|  `zonedMode` |  string |  EBCDIC\_STRICT |  The mode for encoding or decoding zoned data types. Allowed values are`EBCDIC_STRICT` /`EBCDIC_MODIFIED` /`AS400`. | 

### gapwalk-hierarchical-support.war
<a name="ba-runtime-key-value-web-hierarchical"></a>

This optional web application contains IMS/MFS transaction support.

This table provides an exhaustive view of key/values parameters for this application.


| Key | Type | Default value | Description | 
| --- | --- | --- | --- | 
| `jhdb.backend` | string |  | Jhdb backend type. Expected value is `rdbms` | 
|  `jhdb.checkpointPersistence` |  string |  none |  The checkpoint persistence mode. Allowed values are`none` /`add` /`end`. Use`add` to persist checkpoints when a new one is created and added to the registry. Use`end` too persist checkpoint at server shutdown. Any other values disable the persistence. Note that each time a new checkpoint is added to the registry, all the existing checkpoints will be serialized and the file will be erased. It is not an append to the existing data in the file. So depending on the number of checkpoints, it can have some effects on performances. | 
|  `jhdb.configuration.context.encoding` |  string |   |  The JHDB (Java Hierarchical Database) encoding. Expects a valid encoding string`CP1047`,`IBM930`,`ASCII`,`UTF-8`... | 
| `jhdb.keepParent` | boolean | false | Whether to keep \_parent and \_logicalparent during IMS insertion. When set to true the IMS ISRT call will insert \_parent and \_logicalparent into database columns. | 
| `jhdb.query.timeout` | int | -1 | Specifies a timeout for any jhdb transaction execution in seconds. After this time, the system will try to interrupt the program. No timeout is set if the value is -1 (default). | 
| `jhdb.transaction.scope.programs` | string |  | list of programs to be declared as a whole transaction. Separate each program with a comma (`,`). For example:`PCP008,PCT008` | 
| `jhdb.janus.storageBackend` | string |  | The JanusGraph storage backend used by JHDB. No code default. Note: the shipped example YAML sets `janus.storageBackend` (top-level, not `jhdb.janus`), which does not bind; the canonical prefix is `jhdb.janus`. | 
| `jhdb.janus.storageHostname` | string |  | The JanusGraph storage hostname. No code default. | 
| `jhdb.janus.storageUserName` | string |  | The JanusGraph storage user name. No code default. | 
| `jhdb.janus.storagePassword` | string |  | The JanusGraph storage password. No code default. | 
| `jhdb.janus.storageDirectory` | string |  | The JanusGraph storage directory. No code default. Note: the shipped `berkeleyje` example is set under a top-level `janus.*` prefix and is not wired to `@ConfigurationProperties(prefix="jhdb")`. | 
|  `logging.config` |  Path |  classpath:logback-utility.xml |  Standard key for the reference to the logback configuration file. Other standard logging keys are available too. | 
| `metadata.datasource` \+ -`driver-class-name` \+ -`url` \+ -`username` \+ -`password` \+ -`type` | string | Standard spring datasource with subkeys | Contains the metadata information for the jhdb database, including psbs, dbds, connections. Alternately, use of AWS secrets is strongly encouraged. | 
|  `spring.jta.enabled` |  boolean |  false |  Standard key. If the datasource support mode is not static-xa, spring JTA transactions auto configuration must be disabled. | 

### gapwalk-gs21.war
<a name="ba-runtime-key-value-web-gs21"></a>

Use this optional web application to run Fujitsu GS21 platform programs in your AWS Mainframe Modernization environment. Install this application only if your modernized workload includes GS21 programs.

The following table describes the key-value parameters for this application.


| Key | Type | Default value | Description | 
| --- | --- | --- | --- | 
| `datasource.gs21Ds` \+ -`driver-class-name` \+ -`url` \+ -`username` \+ -`password` \+ -`type` | Standard Spring datasource with subkeys | None | Contains the connection information for the GS21 database, which stores the GS21 resource definitions (tables `MENUGEN`, `MENUGEN_KEYS` and `SECGEN`). If the application server defines the JNDI resource `jdbc/gs21`, the application uses it instead of these keys. Alternately, use of AWS secrets is strongly encouraged, as explained in [Client database](ba-runtime-config-app-secrets.md#client-database). | 
| `gs21.ndb.pessimisticLocking` | map of string to list of strings | None (no row locks) | Specifies, for each program, the NDB tables or GS21 record ids whose retrievals lock the rows they read `FOR UPDATE` until the end of the transaction. Available from release 5.348.0. By default, GS21 NDB retrievals (`GET` and `FIND`) take no row lock, and a `MODIFY` on a row that another transaction changed since it was read is reconciled column by column.<br />Use the name of the main program of the run unit as each key. This is the program that starts the step or the transaction, not the program that runs the database operation. To apply the tables to every program, use `"[*]"`, with the brackets. Without the brackets, Spring Boot binds `*` as the key `0` and the runtime logs a warning. Each value is a list of table names, as the DAOs name the tables, or of GS21 record ids. The comparison of program names, table names and record ids is not case-sensitive. When this key and `gs21.ndb.sharedLocking` apply to the same program and table, `FOR UPDATE` wins.<br />In the following example, replace `PROGRAM1` with the name of your main program, and `order_set` and `item_set` with your table names: `gs21.ndb.pessimisticLocking.PROGRAM1: [order_set, item_set]`<br />A locking retrieval holds its locks until the transaction ends. A cursor scan (`NEXT`, `PRIOR` or `DUPLICATE` within a set, an index or a subrange) locks at once every record that it can reach, not only the records that the program then reads. Configure locking only for the programs and tables that need it. | 
| `gs21.ndb.sharedLocking` | map of string to list of strings | None (no row locks) | Specifies, for each program, the NDB tables or GS21 record ids whose retrievals lock the rows they read `FOR SHARE` until the end of the transaction. Available from release 5.348.0. The format is the same as `gs21.ndb.pessimisticLocking`.<br />`FOR SHARE` readers do not block each other. They block, until they commit, the updates and deletes of their rows by other transactions (`MODIFY`, `ERASE`, `CONNECT`, `DISCONNECT`), and the `FOR UPDATE` retrievals of the programs configured with `gs21.ndb.pessimisticLocking`. If two transactions that hold the same row `FOR SHARE` both issue a `MODIFY` on it, PostgreSQL ends one of them with a deadlock, which the runtime reports as `DB-EXCEPTION 88`. | 
| `gs21.resource-definitions.store-type` | string | `jpa` | Storage type of the GS21 resource definitions. `jpa` is the only supported value. With any other value, the GS21 database is not configured and the application does not start. | 
| `spring.jpa.database-platform` | string | None | Hibernate dialect used for the GS21 database, for example `org.hibernate.dialect.PostgreSQLDialect`. If this key is not set, the application logs a warning at startup. | 
| `spring.jpa.properties` \+ -`hibernate.hbm2ddl.auto` \+ -`hibernate.hbm2ddl.import_files` \+ -`hibernate.hbm2ddl.import_files_sql_extractor` | string | None | Hibernate schema generation options applied to the GS21 database. No other `spring.jpa.properties` key is applied to the GS21 database. | 
| `aim.sockets.socketConfigurations` | list | empty list | Configures Application Integration Module (AIM) socket connections. Each entry is either a socket server or a socket client. An entry is a socket client when `targetHost`, `targetPort` and `targetName` are all set. Otherwise, it is a socket server, even if one or two of these keys are set. The keys of an entry are described in the following rows. A socket server listens on all network interfaces of the host and has no TLS or authentication: any client that can reach the port can send messages to the AIM program. Restrict access to the port with security groups or firewall rules. | 
| `aim.sockets.socketConfigurations[n].smqn` | string | None | Required. SMQN name of the AIM program that receives the messages of the connection. A socket server starts listening when this program first reads its messages. | 
| `aim.sockets.socketConfigurations[n].port` | integer | None | Required. Socket server: TCP port on which the application listens. The port accepts one connection at a time. When a connection ends or fails, the application stops listening for 30 seconds before it accepts a new connection. Socket client: identifier of the connection only. The application does not open this port, and the operating system chooses the local port of the outgoing connection. Use a different value for each socket client. | 
| `aim.sockets.socketConfigurations[n].remote` | string | None | Required. Socket server: name of the connection, which the program receives in DESTINATION-1 of each message from this socket. Socket client: name of the remote server, which the program puts in DESTINATION-1 of its connection request. Use a different value for each socket client. | 
| `aim.sockets.socketConfigurations[n].targetName` | string | None | Socket client only. Name of the target server, which the program receives in DESTINATION-1 of the messages and confirmations for this connection. | 
| `aim.sockets.socketConfigurations[n].targetHost` | string | None | Socket client only. Host name or IP address of the target server. | 
| `aim.sockets.socketConfigurations[n].targetPort` | integer | None | Socket client only. TCP port of the target server. The application connects when the program sends its connection request, not at startup. It does not reconnect automatically. | 
| `aim.sockets.socketConfigurations[n].messageFraming` | `LENGTH_PREFIXED`, `FIXED`, or `PREFIX` | `LENGTH_PREFIXED` | Socket server only. Defines how the application splits the received data into messages. `LENGTH_PREFIXED`: each message starts with a 4-byte little-endian binary length, which includes these 4 bytes. `FIXED`: each message is `fixedMessageSize` bytes long. `PREFIX`: each message starts with a text prefix listed in `prefixSizes`, which gives the total message length. The program receives each complete message, including its length or prefix. Data written by the program is sent as is, without framing or character conversion. | 
| `aim.sockets.socketConfigurations[n].fixedMessageSize` | integer | None | Socket server only. Required when `messageFraming` is `FIXED`. Size in bytes of each received message. Must be greater than 0. | 
| `aim.sockets.socketConfigurations[n].prefixSizes` | map of string to integer | None | Socket server only. Required when `messageFraming` is `PREFIX`. Maps each message prefix to the total message length in bytes, prefix included, for example `EFTS00Z: 45`. All prefixes must have the same length and use only single-byte characters. Each length must be greater than or equal to the prefix length. When a message starts with a prefix that is not listed, the application closes the connection. | 
| `aim.sockets.socketConfigurations[n].encoding` | string | GS21 character set | Socket server only. Character set used to decode the message prefix when `messageFraming` is `PREFIX`. It does not convert the message content. An unknown character set name stops the application at startup. Omit this key to use the GS21 character set. | 
| `taskExecutor` \+ -`corePoolSize` \+ -`maxPoolSize` \+ -`queueCapacity` \+ -`allowCoreThreadTimeOut` | integer, integer, integer, boolean | `200`, `500`, `10`, `false` | Spring thread pool executor of the AIM controller. It runs the AIM programs, the AIM queue readers, the socket listeners, and one thread for each socket conversation that waits for a reply from the program. Most of these tasks keep their thread for a long time. When `corePoolSize` threads are busy, new tasks wait in a queue of `queueCapacity` entries. Extra threads, up to `maxPoolSize`, start only when the queue is full, and the application rejects further tasks. Write these keys in camelCase, exactly as shown. | 
| `spring.task.scheduling.pool.size` | integer | `1` | Standard Spring Boot key. Number of threads that run AIM `POST TIME` timers, the programs started for `ACSQ` destinations, and ACS broadcasts. With the default value, these tasks run one at a time. | 
| `gapwalk-application.security` | string | `disabled` | The `application-gs21.yml` file packaged in this application sets this key to `disabled`. With this value, and when `gapwalk-application.security.identity` is not set, the HTTP endpoints of this application accept requests without authentication. Set it to `enabled` and configure an identity provider before you expose the application. | 

The following example configures a socket server that receives fixed-size messages, a socket server that uses message prefixes, and a socket client.

```
aim:
  sockets:
    socketConfigurations:
      # Socket server: listens on port 5006
      - remote: PARTNER1
        smqn: SMQNSRV1
        port: 5006
        messageFraming: FIXED
        fixedMessageSize: 258
      # Socket server: message length given by the first 7 characters
      - remote: PARTNER2
        smqn: SMQNSRV2
        port: 5027
        messageFraming: PREFIX
        prefixSizes:
          EFTS00Z: 45
      # Socket client: connects to the target host on port 7001 when the
      # program sends a connection request with DESTINATION-1 = PARTNER3
      - remote: PARTNER3
        targetName: PARTNER3
        smqn: SMQNCLI1
        port: 6001
        targetHost: remote-host
        targetPort: 7001
taskExecutor:
  corePoolSize: 200
  maxPoolSize: 500
  queueCapacity: 10
  allowCoreThreadTimeOut: false
```

## Available properties for the client application
<a name="ba-runtime-key-value-client"></a>

Your modernized application may require specific property configurations for the client Spring application. These properties initialize beans from classes packaged in runtime JAR files. The `application-profile.yaml` file, where the profile value is set during application generation, allows you to configure these properties. The following table lists the key/value parameters available for configuring the client web application that uses beans from classes packaged in the Gapwalk runtime


| Key | Type | Default value | Description | Release version | 
| --- | --- | --- | --- | --- | 
| `blu4iv.dao.cache.enabled` | boolean | false | Enable the In-memory cache. | 4.8.0 | 
| `blu4iv.dao.cache.enabledHits` | boolean | false | Add the tracking of number of requests to the cache. | 4.8.0 | 
| `blu4iv.dao.cache.entries.fileIds` | string |  | The list of database tables to be cached. | 4.8.0 | 
| `blu4iv.dao.cache.entries.programIds` | string |  | The program's identifiers where the cache should be activated for the specified tables. The cache is available for all sub-programs in the execution stacks. | 4.8.0 | 
| `blu4iv.dao.cache.maxResults` | number | 10000 | The size of the cache. | 4.8.0 | 
| `blu4iv.dao.data.max` | number | 10 | The size of the internal cache for input DAO operations. This cache exists at the program level (single instance). | 4.9.0 | 
| `blu4iv.dao.sort.function` | string |  | The sort function name for the blu4iv database. | 4.9.0 | 
| `blu4iv.dao.sort.function.specific.column` | boolean | false | Specifies whether the sort function targets a specific column for the blu4iv database. |  | 
| `blu4iv.dao.support` | string | JPA | Specifies the data access implementation to use (JPA or JDBC). | 4.9.0 | 
| `blu4iv.dtaara.library.disable` | boolean | false | Controls the usage of library in the context of data area operations. If set to true, library usage is disabled for data area operations, but this does not affect the usage of QTemp. If set to false, library is considered when performing CRUD operations for data area. | 4.5.0 | 
| `blu4iv.librarylist.enabled` | boolean | false | Enable the use of the library list to resolve a file library. | 4.10.0 | 
| `blu4iv.librarylist.libraries` | string |  | The initial list of libraries ordered from left to right. | 4.10.0 | 
| `blu4iv.lock` | string | gapwalk | Selects the Blu4iv lock manager implementation. Default is `gapwalk`. When set to `redis`, configure the `blu4iv.lock.redis.*` properties and `blu4iv.lock.timeout`. |  | 
| `blu4iv.screen.table.maxRowsPerRequest` | number | 9999 | The maximum number of rows returned per request for Blu4iv screen tables. |  | 

### Configure the In-Memory cache for AS400 applications
<a name="ba-runtime-in-memory-cache-as400"></a>

The in-memory cache feature enables users to cache read-only data within memory, significantly improving performance for data-intensive programs. The cache system optimizes performance in three ways: loading data only on first access, creating data access maps on demand, and storing cached data efficiently near program memory. This design minimizes memory overhead while maximizing speed improvements.

```yml
###################################################################
# Cache configuration for read operations called from DAO classes #
###################################################################
blu4iv:
 dao:
   cache:
     enabled: true
     enabledHits: true
     maxResults: 100000
     entries:
     -
       fileIds: [${TABLEA}]
       programIds: [${PROGRAM1}]
     -
       fileIds: [${TABLEB},${TABLEC}]
       programIds: [${PROGRAM2}]
  librarylist:
         enabled: true
         libraries: ["LIBA","LIBC","LIBE"]
```

## Configure API access logging
<a name="ba-runtime-api-access-logging"></a>

The API access logging feature records detailed information about API requests to BAC, JAC, and Gapwalk applications, helping meet security requirements by tracking who accessed what and when.


| Key | Type | Default value | Description | Release version | 
| --- | --- | --- | --- | --- | 
| `api.logging.enabled` | boolean | false | Enables API access logging for BAC, JAC, and Gapwalk applications. When enabled, logs all API requests with details. | 5.0.0 | 

When enabled, user can provide logback file configuration to log API access logs in chosen place using the logger name `api.access`. The logs can include the following MDC fields:


| MDC Field | Description | 
| --- | --- | 
| `api-context` | Where the API is hosted | 
| `api-date` | The date and time when the API request was made | 
| `api-duration` | How long it took to process the API request (milliseconds) | 
| `api-host` | The source address that the API request came from | 
| `api-method` | The type of HTTP request made (e.g., GET, POST, DELETE, ...) | 
| `api-name` | The endpoint/URI that was accessed | 
| `api-retcode` | The status code returned after the API request completed | 
| `api-scheme` | The transfer protocol used, for example, HTTP or HTTPS. | 
| `api-secure` | The security method used to protect the API call (e.g., OAuth2, Token, Anonymous) | 
| `api-sessionid` | A unique identifier for the user's current login session | 
| `api-user` | The username or identifier of the person making the API request | 

To configure a dedicated log file for API access logs, add the following to your logback configuration:

```xml
<!-- File appender -->
<appender name="ApiAccessFile" class="ch.qos.logback.core.FileAppender">
    <file>logs/main/main-api-access.log</file>
    <immediateFlush>true</immediateFlush>
    <encoder>
        <pattern>%date %X{api-scheme} %X{api-host} %X{api-method} %X{api-name} - Return code: %X{api-retcode} - Start date: %X{api-date} - Duration: %X{api-duration} ms - User: %X{api-user} - SessionId: %X{api-sessionid} - SecureMethod: %X{api-secure} %n</pattern>
    </encoder>
</appender>

<logger name="api.access" level="info" additivity="false">
    <appender-ref ref="ApiAccessFile" />
    <appender-ref ref="CONSOLE" />
</logger>
```

Sample log output:

```
2025-06-13 22:24:36,174 http 127.0.0.1 GET /bac/api/services/rest/bluesamservice/listDataSet - Return code: 200 - Start date: 06-13-2025 22:24:35.863+0200 - Duration: 308 ms - User: velocity_admin - SessionId:
1X1X1X1X1X1X1X1X1X1X1X1X1X1X1X1X- SecureMethod: Oauth2
```

## Configure Distributed Tracing
<a name="ba-runtime-distributed-tracing"></a>

The distributed tracing feature enables end-to-end request tracking across GapWalk applications by propagating traceId and spanId from HTTP requests, allowing correlation of logs across the entire request lifecycle.


| Key | Type | Default value | Description | Release version | 
| --- | --- | --- | --- | --- | 
| `gapwalk.tracing.enabled` | boolean | false | Enables distributed tracing for GapWalk applications. When enabled, propagates traceId and spanId for batch job execution. |  | 

When enabled, the tracing feature propagates trace context. The logs can include the following MDC fields:


| MDC Field | Description | 
| --- | --- | 
| spanId | Unique identifier for the current operation within the trace | 
| traceId | Unique identifier for the entire request flow across all services and threads | 

To configure distributed tracing, update your logback configuration to include traceId and spanId in the log pattern. Add or update the following property:

```
<property name="DEFAULT_LOG_PATTERN"
        value="%date{yyyy-MM-dd HH:mm:ss} %-15.15contextName %-5.5level [%X{traceId:-},%X{spanId:-}] - %-40.40logger{15} - %msg%n" />
```

Sample log output:

```
2026-02-02 20:00:00 default INFO [6966b3c1dc96c2da73be7e2b6f9f25dc,73be7e2b6f9f25dc] - q.t.s.i.TestJobProcessImpl - Length is: 100
```