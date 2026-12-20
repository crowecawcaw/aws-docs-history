

# Amazon CloudWatch metrics for Database Insights for Amazon RDS for Db2

Database Insights publishes the following metrics for RDS for Db2 to Amazon CloudWatch for each database that has Database Insights turned on. For RDS for Db2 instances, buffer pool metrics have the dimensions `DatabaseName` and `BufferPoolName`. Table space metrics have the dimensions `DatabaseName` and `TablespaceName`.

The following rules determine which buffer pools and table spaces have metrics:
+ Buffer pool metrics cover the buffer pools listed in `SYSCAT.BUFFERPOOLS`. The hidden system buffer pools (`IBMSYSTEMBP*`) aren't included.
+ Table space metrics cover database managed space (DMS) table spaces that aren't temporary table spaces. For each database, Amazon RDS publishes metrics for up to 10 table spaces. Table spaces that are at least 90 percent used and can't grow automatically come first. Amazon RDS fills the remaining places with the table spaces that spend the most time reading and writing.


**CloudWatch metrics for RDS for Db2 buffer pools and table spaces**  

| Metric | Dimensions | Unit | Description | 
| --- | --- | --- | --- | 
| BufferPoolDataHitRatio | DatabaseName, BufferPoolName | Percent | The percentage of data page requests that the buffer pool served. Pages that prefetchers read into the buffer pool count as served. Amazon RDS publishes this metric only when the buffer pool has more than 1,000 data page requests in the collection interval. | 
| BufferPoolIndexHitRatio | DatabaseName, BufferPoolName | Percent | The percentage of index page requests that the buffer pool served. Pages that prefetchers read into the buffer pool count as served. Amazon RDS publishes this metric only when the buffer pool has more than 1,000 index page requests in the collection interval. | 
| BufferPoolDataLogicalReads | DatabaseName, BufferPoolName | Count | Data pages requested from the buffer pool, per second. | 
| BufferPoolDataPhysicalReads | DatabaseName, BufferPoolName | Count | Data pages read from disk into the buffer pool, per second. | 
| BufferPoolIndexLogicalReads | DatabaseName, BufferPoolName | Count | Index pages requested from the buffer pool, per second. | 
| BufferPoolIndexPhysicalReads | DatabaseName, BufferPoolName | Count | Index pages read from disk into the buffer pool, per second. | 
| PoolColPReads | DatabaseName, BufferPoolName | Count/Second | Column-organized pages read from disk into the buffer pool. | 
| PoolXDAPReads | DatabaseName, BufferPoolName | Count/Second | XML storage object (XDA) pages read from disk into the buffer pool. | 
| PoolTempDataPReads | DatabaseName, BufferPoolName | Count/Second | Temporary data pages read from disk into the buffer pool. | 
| PoolTempIndexPReads | DatabaseName, BufferPoolName | Count/Second | Temporary index pages read from disk into the buffer pool. | 
| PoolDataWrites | DatabaseName, BufferPoolName | Count/Second | Data pages written from the buffer pool to disk. | 
| PoolIndexWrites | DatabaseName, BufferPoolName | Count/Second | Index pages written from the buffer pool to disk. | 
| PoolColWrites | DatabaseName, BufferPoolName | Count/Second | Column-organized pages written from the buffer pool to disk. | 
| PoolXDAWrites | DatabaseName, BufferPoolName | Count/Second | XML storage object (XDA) pages written from the buffer pool to disk. | 
| BufferPoolReadTime | DatabaseName, BufferPoolName | Count | Time spent reading pages from disk into the buffer pool, in milliseconds per second. | 
| BufferPoolWriteTime | DatabaseName, BufferPoolName | Count | Time spent writing pages from the buffer pool to disk, in milliseconds per second. | 
| BufferPoolSizePages | DatabaseName, BufferPoolName | Count | The current size of the buffer pool, in pages. | 
| BufferPoolSizeBytes | DatabaseName, BufferPoolName | Bytes | The current size of the buffer pool, in bytes. | 
| TablespaceUsedBytes | DatabaseName, TablespaceName | Bytes | Space used in the table space. | 
| TablespaceUsedPercent | DatabaseName, TablespaceName | Percent | Used pages as a percentage of the usable pages in the table space. | 
| TablespaceLogicalReads | DatabaseName, TablespaceName | Count/Second | Data, index, and XDA pages requested from the buffer pool for the table space. | 
| TablespacePhysicalReads | DatabaseName, TablespaceName | Count/Second | Data, index, and XDA pages read from disk for the table space. | 
| TablespaceReadTime | DatabaseName, TablespaceName | Milliseconds | Time spent reading table space pages from disk, including direct reads, in milliseconds per second. | 
| TablespaceWriteTime | DatabaseName, TablespaceName | Milliseconds | Time spent writing table space pages to disk, including direct writes, in milliseconds per second. | 
| TablespaceAvgReadTime | DatabaseName, TablespaceName | Milliseconds | The average time for each page that the buffer pool read from disk for the table space. | 
| TablespaceAvgWriteTime | DatabaseName, TablespaceName | Milliseconds | The average time for each page that the buffer pool wrote to disk for the table space. | 