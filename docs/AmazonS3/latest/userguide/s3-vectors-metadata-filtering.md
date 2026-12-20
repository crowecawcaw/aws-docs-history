

# Metadata filtering

Metadata filtering allows you to filter query results based on specific attributes attached to your vectors. You can use metadata filters with query operations to find vectors that match both similarity criteria and specific metadata conditions. 

For document search applications that need tenant access controls and retention or deletion rules, see [Keeping vectors aligned with source documents](#s3-vectors-source-document-alignment).

S3 Vectors supports two types of metadata: filterable metadata and non-filterable metadata. The key difference is that filterable metadata can be used in query filters but has stricter size limitations, while non-filterable metadata can't be used in filters but can store larger amounts of data within its size limits. For more information about metadata limits, including size limits per vector and maximum metadata keys per vector, see [Limitations and restrictions](s3-vectors-limitations.md).

S3 Vectors evaluates your metadata filter before it runs vector search, a technique known as pre-filtering. S3 Vectors first identifies the vectors that match your filter, then only searches those vectors for the most similar ones, ensuring high recall even when filters match a small fraction of vectors. For example, if you search for similar movie embeddings and you filter by genre='mystery', S3 Vectors first identifies the vectors where the genre metadata is 'mystery', then only searches those for the closest matches to your query vector.

Pre-filtering applies to vector indexes whose index mode is `ENHANCED`. An `ENHANCED` index also allows up to 40 KB of filterable metadata per vector. Vector buckets created on or after September 30, 2026 create `ENHANCED` indexes. In a vector bucket created before that date, indexes have the index mode `CLASSIC`.

S3 Vectors performs vector search and filter evaluation in tandem on a vector index whose index mode is `CLASSIC`. S3 Vectors searches through candidate vectors in the index to find the top K similar vectors while simultaneously validating if each candidate vector matches your metadata filter conditions.

A filtered query can return fewer than top K results on an index in either mode. This is more likely on a `CLASSIC` index when the vector index contains very few matching results.

To move an existing index to `ENHANCED`, see [Changing a vector index's mode](s3-vectors-index-mode.md).

**Topics**
+ [Filterable metadata](#s3-vectors-metadata-filtering-filterable)
+ [Filter constraints per query](#s3-vectors-metadata-filtering-constraints)
+ [Examples of valid filterable metadata](#s3-vectors-metadata-filtering-examples)
+ [Non-filterable metadata](#s3-vectors-metadata-filtering-non-filterable)
+ [Query performance with filters](#s3-vectors-metadata-filtering-performance)
+ [Keeping vectors aligned with source documents](#s3-vectors-source-document-alignment)

## Filterable metadata
<a name="s3-vectors-metadata-filtering-filterable"></a>

Filterable metadata allows you to filter query results based on specific metadata values. By default, all metadata fields are filterable in a similarity query unless explicitly specified as non-filterable during vector index creation. S3 Vectors supports string, number, boolean, and list types of metadata with a size limit per vector. The metadata type is ideal for attributes that you want to filter on, such as categories, timestamps, or status values.

On an `ENHANCED` index, up to 40 KB of each vector's metadata can be filterable, within the total metadata limit per vector. Each filterable string value, including each element of a string list, can be up to 2 KB. On a `CLASSIC` index, filterable metadata is limited to 2 KB per vector.

If the metadata size exceeds the supported limits, the [PutVectors](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_PutVectors.html) API operation will return a `400 Bad Request` error. For more information about the filterable metadata size limit per vector, see [Limitations and restrictions](s3-vectors-limitations.md). 

The following operations can be used with filterable metadata.


| Operator | Valid Input Types | Description | 
| --- | --- | --- | 
| $eq | String, Number, Boolean | Exact match comparison for single values.<br />When comparing with an array metadata value, returns true if the input value matches any element in the array. For example, `{"category": {"$eq": "documentary"}}` would match a vector with metadata `"category": ["documentary", "romance"]`. | 
| $ne | String, Number, Boolean | Not equal comparison | 
| $gt | Number | Greater than comparison | 
| $gte | Number | Greater than or equal comparison | 
| $lt | Number | Less than comparison | 
| $lte | Number | Less than or equal comparison | 
| $startsWith | String | Prefix match. Matches values that begin with the specified string. | 
| $in | Non-empty array of primitives | Match any value in array | 
| $nin | Non-empty array of primitives | Match none of the values in array | 
| $exists | Boolean | Check if field exists | 
| $and | Non-empty array of filters | Logical AND of multiple conditions | 
| $or | Non-empty array of filters | Logical OR of multiple conditions | 

`$startsWith` requires `ENHANCED` query behavior. It is available on a vector index whose index mode is `ENHANCED`, and on a `CLASSIC` index when the request sets `queryMode` to `ENHANCED`.

## Filter constraints per query
<a name="s3-vectors-metadata-filtering-constraints"></a>

On a vector index whose index mode is `ENHANCED`, a single query filter can use up to 100 filter constraints. Each value the filter evaluates counts as one constraint: `{"category": "electronics"}` is one, `{"region": {"$in": ["us-east-1", "us-west-2", "eu-west-1"]}}` is three, and `{"$and": [{"category": "electronics"}, {"price": {"$lte": 500}}]}` is two. This limit only applies to `ENHANCED` indexes.

Typical filtered queries are well within 100 constraints. For guidance on writing filters that stay within the limit, see [S3 Vectors best practices](s3-vectors-best-practices.md).

## Examples of valid filterable metadata
<a name="s3-vectors-metadata-filtering-examples"></a>

**Simple equality**  

```json
{"genre": "documentary"}
```
This filter matches vectors where the genre metadata key equals "documentary". When you don't specify an operator, S3 Vectors automatically uses the $eq operator.

**Explicit equality**  

```json
// Example: Exact match
{"genre": {"$eq": "documentary"}}
```

```json
// Example: Not equal to
{"genre": {"$ne": "drama"}}
```

**Numeric comparison**  

```json
{"year": {"$gt": 2019}}
```

```json
{"year": {"$gte": 2020}}
```

```json
{"year": {"$lt": 2020}}
```

```json
{"year": {"$lte": 2020}}
```

**Prefix match**  

```json
{"s3_path": {"$startsWith": "/marketing/"}}
```
This filter matches vectors whose s3\_path metadata begins with "/marketing/". Useful for hierarchical paths and URL prefixes.

**Array operations**  

```json
{"genre": {"$in": ["comedy", "documentary"]}}
```

```json
{"genre": {"$nin": ["comedy", "documentary"]}}
```

**Existence check**  

```json
{"genre": {"$exists": true}}
```
The `$exists` filter matches vectors that have a "genre" metadata key, regardless of the value that's stored for that metadata key.

**Logical operations**  

```json
{"$and": [{"genre": {"$eq": "drama"}}, {"year": {"$gte": 2020}}]}
```

```json
{"$or": [{"genre": {"$eq": "drama"}}, {"year": {"$gte": 2020}}]}
```

**Price range (Multiple conditions on the same field)**  

```json
{"price": {"$gte": 10, "$lte": 50}}
```

For more information about how to query vectors with metadata filtering, see [Metadata filtering](s3-vectors.md#s3-vectors-filtering-metadata).

## Non-filterable metadata
<a name="s3-vectors-metadata-filtering-non-filterable"></a>

Non-filterable metadata can't be used in query filters but can store larger amounts of contextual data than filterable metadata. It's ideal for storing large text chunks, detailed descriptions, or other contextual information that doesn't need to be searchable but can be returned with query results. For example, you might store full document text, image descriptions, or detailed product specifications as non-filterable metadata.

Non-filterable metadata keys must be explicitly configured during vector index creation. Once a metadata key is designated as non-filterable during index creation, it can't be changed to filterable later. You can configure multiple metadata keys as non-filterable per vector index, with each metadata key name limited to 63 characters. For more information about the maximum number of non-filterable metadata keys that's allowed per vector index, see [Limitations and restrictions](s3-vectors-limitations.md).

While you can't filter on non-filterable metadata, you can retrieve it alongside query results using the `returnMetadata` parameter. You can use non-filterable metadata for some use cases as follows.
+ Use it to provide context for your application without parsing separate data sources.
+ Store larger text chunks that would exceed the filterable metadata size limits.
+ Include it in vector exports by using the [ListVectors](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_ListVectors.html) API operation.

For more information about configuring non-filterable metadata, see [Creating a vector index in a vector bucket](s3-vectors-create-index.md).

## Query performance with filters
<a name="s3-vectors-metadata-filtering-performance"></a>

Because an `ENHANCED` index evaluates your filter before it searches, the work a filtered query does depends on the filter you send. Three things increase that work, and with it the query's latency: a larger vector index, a filter that matches a larger share of the vectors in the index, and a filter with more constraints.

Because actual performance varies with your dataset size, dimensions, and filters, we recommend testing with representative data and queries. For guidance on writing filters, see [S3 Vectors best practices](s3-vectors-best-practices.md).

## Keeping vectors aligned with source documents
<a name="s3-vectors-source-document-alignment"></a>

This pattern links vectors to source documents, isolates tenant access, and propagates source deletions. A reconciliation job finds changes that event processing misses.

**Important**  
Vector buckets are separate from Amazon S3 general purpose buckets. Vectors don't inherit source-object retention periods, legal holds, Lifecycle rules, or versioning settings. Your application must propagate the source state that applies to derived vectors.

**Topics**
+ [Linking vectors to source documents](#s3-vectors-source-document-metadata)
+ [Isolating tenant access](#s3-vectors-tenant-isolation)
+ [Propagating source-document deletions](#s3-vectors-source-document-deletion)
+ [Reconciling vectors with source documents](#s3-vectors-source-document-reconciliation)

### Linking vectors to source documents
<a name="s3-vectors-source-document-metadata"></a>

Use filterable metadata to link each vector to its source. Record the `tenant_id`, `document_id`, and, for versioned objects, `object_version`. Store `retention_until` as Unix epoch seconds and `legal_hold` as a Boolean. These values mirror source state; they don't replace the source object or a durable mapping to its vector keys.

The following example uses a numeric retention date so that you can compare it in a metadata filter:

```json
{
    "document_id": "doc-8812",
    "tenant_id": "anycompany",
    "object_version": "version-7",
    "retention_until": 1798761600,
    "legal_hold": false
}
```

Metadata filters shape query results; they don't authorize requests, expire vectors, or enforce legal holds. The following filter assumes that `retention_until` is also the application's search-expiration time. If it isn't, use a separate numeric field such as `expires_at`. Set the cutoff to the current time in Unix epoch seconds:

```json
{
    "$and": [
        {"tenant_id": "anycompany"},
        {"retention_until": {"$gt": 1767225600}}
    ]
}
```

### Isolating tenant access
<a name="s3-vectors-tenant-isolation"></a>

Use IAM roles to isolate tenants. A `tenant_id` filter narrows results but doesn't authorize access. Create one vector index for each tenant and scope each role to that index. Attach an identity-based policy to each role, and have your application assume the role.

In the following policies, the query role can run filtered queries and return metadata, the deletion role can delete known vector keys, and the reconciliation role can list metadata and delete orphaned vectors. Your backend assumes the role of the tenant it works on, so no role can access another tenant's index. A filtered `QueryVectors` request requires `s3vectors:QueryVectors` and `s3vectors:GetVectors`. A `ListVectors` request that returns metadata requires `s3vectors:ListVectors` and `s3vectors:GetVectors`.

The policies scope each role to the tenant's vector index. Replace the account ID, AWS Region, vector bucket name, and vector index name before you use the policies.

The following policy is for the query role:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "TenantQueryAccess",
            "Effect": "Allow",
            "Action": [
                "s3vectors:QueryVectors",
                "s3vectors:GetVectors"
            ],
            "Resource": "arn:aws:s3vectors:{{us-east-1}}:{{123456789012}}:bucket/{{amzn-s3-demo-vector-bucket}}/index/{{anycompany-documents}}"
        }
    ]
}
```

The following policy is for the deletion role:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "TenantDeletionAccess",
            "Effect": "Allow",
            "Action": "s3vectors:DeleteVectors",
            "Resource": "arn:aws:s3vectors:{{us-east-1}}:{{123456789012}}:bucket/{{amzn-s3-demo-vector-bucket}}/index/{{anycompany-documents}}"
        }
    ]
}
```

The following policy is for the reconciliation role:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "TenantReconciliationAccess",
            "Effect": "Allow",
            "Action": [
                "s3vectors:ListVectors",
                "s3vectors:GetVectors",
                "s3vectors:DeleteVectors"
            ],
            "Resource": "arn:aws:s3vectors:{{us-east-1}}:{{123456789012}}:bucket/{{amzn-s3-demo-vector-bucket}}/index/{{anycompany-documents}}"
        }
    ]
}
```

These policies don't revoke access granted by other policies. Check each role's effective permissions. For index and bucket quotas, see [Limitations and restrictions](s3-vectors-limitations.md). For more vector bucket policy examples, see [S3 Vectors resource-based policy examples](s3-vectors-resource-based-policies.md).

### Propagating source-document deletions
<a name="s3-vectors-source-document-deletion"></a>

Configure an event notification on the general purpose source bucket. Use `s3:ObjectRemoved:*` for removals caused by API calls. This event family doesn't include automatic Amazon S3 Lifecycle expiration, so configure the applicable `s3:LifecycleExpiration:*` event types when you use Lifecycle expiration. Configured event types include the `s3:` prefix; delivered `eventName` values don't. Handle the applicable `ObjectRemoved:Delete`, `ObjectRemoved:DeleteMarkerCreated`, `LifecycleExpiration:Delete`, and `LifecycleExpiration:DeleteMarkerCreated` values.

In a versioning-enabled bucket, a simple delete creates a delete marker instead of deleting an object version. Earlier versions remain in the bucket. Decide whether a delete marker should make the current document's vectors unavailable. When a version is permanently deleted, use the event's object key and version ID to identify the vectors created from that version.

Route each applicable event to a deletion worker. Use vector keys that distinguish source versions, such as `doc-8812#version-7#chunk-0`, or keep a durable mapping from each source version to its vector keys. Preserve the mapping until every `DeleteVectors` request succeeds. Each request accepts 1 to 500 explicit keys and no metadata filter. Processing the same delete more than once must be safe. For request syntax, see the [API reference for deleting vectors](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_DeleteVectors.html).

Amazon S3 Event Notifications are designed to be delivered at least once and can arrive more than once or out of order. Process duplicates safely. When an event has a `sequencer`, use it to order events for the same object key. Resolve each version independently, retry transient failures with backoff, and retain failed or deferred work for later processing.

Before deleting vectors, check the current retention and legal-hold state for the source version. If the version still exists, grant the worker `s3:GetObjectRetention` and `s3:GetObjectLegalHold` on the source objects, separately from the vector-bucket policy. If the version was permanently deleted, evaluate protection from the durable records that your application maintains. Defer deletion when protection applies or when you can't establish the current state.

S3 Object Lock protects only the source object version and doesn't prevent delete markers. Copied `retention_until` and `legal_hold` metadata can become stale; it doesn't replace S3 Object Lock or a current source check. Configure permissions for the event destination and application records separately. For more information, see [Overview of Amazon S3 Event Notifications](EventNotifications.md#notification-how-to-overview) and [How S3 Object Lock works](object-lock.md#object-lock-overview).

### Reconciling vectors with source documents
<a name="s3-vectors-source-document-reconciliation"></a>

Run a periodic reconciliation job to find vectors missed by event processing. Call `ListVectors` with `returnMetadata` set to `true`, process every response page, and compare `tenant_id`, `document_id`, and `object_version` with a current source inventory. Amazon S3 Inventory can list versions and delete markers, but its daily or weekly reports are snapshots. Confirm current source state before deleting an orphaned vector.

Reconciliation requires `s3vectors:ListVectors` and `s3vectors:GetVectors`. Deleting eligible orphaned vectors also requires `s3vectors:DeleteVectors`. Send no more than 500 keys in each delete request. For information about request syntax, see the [API reference for listing vectors](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_ListVectors.html). For more information about source inventory reports, see [Cataloging and analyzing your data with S3 Inventory](storage-inventory.md).