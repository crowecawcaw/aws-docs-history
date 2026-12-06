

# Working with directory buckets

Amazon S3 directory buckets provide S3 storage that's optimized for high-performance and data residency workloads. Depending on the location, directory buckets support the S3 Express One Zone storage class for workloads that require consistent single-digit millisecond data access, or the S3 One Zone-Infrequent Access (S3 One Zone-IA) storage class for workloads that require data to remain in a specific location.

Each directory bucket stores data in a single Zone that you select when you create the bucket, either an Availability Zone or an AWS Local Zone. Directory buckets use a hierarchical namespace that organizes objects into directories and lets individual directories scale horizontally as your workload grows.

For more information about directory buckets, see the following topics.
+ [Choose a directory bucket location for your workload](#directory-buckets-use-cases)
+ [Inactive directory buckets in Availability Zones](#directory-buckets-inactive)
+ [Directory bucket naming format](#directory-buckets-name)
+ [Directory bucket structure](#directory-buckets-index)
+ [Object key names](#directory-buckets-key-names)
+ [Access management](#directory-buckets-access-management)
+ [Directory bucket quotas](#directory-buckets-quotas)
+ [Creating and using directory buckets](#directory-buckets-working)

## Choose a directory bucket location for your workload
<a name="directory-buckets-use-cases"></a>

Choose a bucket location based on the performance and data residency requirements of your workload. The location determines which storage classes are supported.
+ For high-performance use cases, create a directory bucket in an Availability Zone that supports the S3 Express One Zone storage class. You can co-locate storage with your compute resources in the same Availability Zone for the best performance. For more information, see [High performance workloads](directory-bucket-high-performance.md).
+ For data residency use cases, create a directory bucket in an AWS Local Zone or an AWS Dedicated Local Zone. Directory buckets in Local Zones support the S3 One Zone-Infrequent Access (S3 One Zone-IA) storage class. Directory buckets in Dedicated Local Zones can support S3 Express One Zone or S3 One Zone-IA based on your configuration. For more information, see [Data residency workloads](directory-bucket-data-residency.md).

## Inactive directory buckets in Availability Zones
<a name="directory-buckets-inactive"></a>

Directory buckets in Availability Zones that receive no requests for at least 90 days transition to an inactive state. While inactive, a directory bucket is temporarily unavailable for reads and writes but retains all storage, object metadata, and bucket metadata. Storage charges continue to apply. When you make a request to an inactive bucket, it typically returns to an active state within a few minutes. During this transition, reads and writes return an HTTP `503 (Service Unavailable)` error code. This behavior doesn't apply to directory buckets in Local Zones.

## Directory bucket naming format
<a name="directory-buckets-name"></a>

A directory bucket name consists of a base name that you provide and a suffix that contains the ID of the Zone (Availability Zone or Local Zone) where your bucket is located. Directory bucket names must use the following format and follow the naming rules for directory buckets:

```
{bucket-base-name}--{zone-id}--x-s3
```

The following directory bucket name contains the Availability Zone ID `usw2-az1`:

```
bucket-base-name--usw2-az1--x-s3
```

For more information, see [Directory bucket naming rules](directory-bucket-naming-rules.md).

## Directory bucket structure
<a name="directory-buckets-index"></a>

In a directory bucket, the forward slash (`/`) is the only supported delimiter and defines directory boundaries within an object key. For example, uploading an object with the key `dir1/dir2/file1.txt` creates the directories `dir1/` and `dir1/dir2/` if they don't already exist, then stores `file1.txt` in `dir1/dir2/`.

The directory bucket indexing model returns unsorted results for the `ListObjectsV2` API operation. If you need to limit your results to a subsection of your bucket, you can specify a subdirectory path in the `prefix` parameter, for example, `prefix=dir1/`.

## Object key names
<a name="directory-buckets-key-names"></a>

Object keys that share a directory path reuse the same subdirectories. For guidance about designing directory hierarchies for performance, see [Optimizing S3 Express One Zone performance](s3-express-optimizing-performance.md).

## Access management
<a name="directory-buckets-access-management"></a>

Access to directory buckets is controlled by IAM and uses the s3express namespace prefix. By default, users don't have permissions to S3 directory buckets. To grant permissions, use IAM to create users, groups, or roles and attach permissions to those identities. For more information, see [Authorizing Regional endpoint API operations with IAM](s3-express-security-iam.md).

Directory buckets have all S3 Block Public Access settings enabled by default. S3 Object Ownership is set to bucket owner enforced and access control lists (ACLs) are disabled. You can't modify these settings.

You can also control access to directory buckets through access points. Access points simplify managing data access at scale for shared datasets in Amazon S3. Access points are unique hostnames you create to enforce distinct permissions and network controls for all requests made through an access point. For more information, see [Managing access to shared datasets in directory buckets with access points](access-points-directory-buckets.md).

## Directory bucket quotas
<a name="directory-buckets-quotas"></a>

Quotas, also referred to as limits, are the maximum number of service resources or operations for your AWS account. For more information about quotas in Amazon S3, see [Amazon S3 quotas](https://docs.aws.amazon.com/general/latest/gr/s3.html#limits_s3).


| Name | Default | Adjustable | Description | 
| --- | --- | --- | --- | 
| Directory buckets | Each Account: 100 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/s3/quotas/L-775A314D) | The number of Amazon S3 directory buckets that you can create in an account. | 
| Read TPS per directory bucket | Each directory bucket: up to 200,000 read TPS | To request a quota increase, contact [Support](https://support.console.aws.amazon.com/support/home#/case/create?issueType=service-limit-increase). | The number of GET/HEAD requests per second per directory bucket. | 
| Write TPS per directory bucket | Each directory bucket: up to 100,000 write TPS | To request a quota increase, contact [Support](https://support.console.aws.amazon.com/support/home#/case/create?issueType=service-limit-increase). | The number of PUT/DELETE requests per second per directory bucket. | 

## Creating and using directory buckets
<a name="directory-buckets-working"></a>

For more information about working with directory buckets, see the following topics.

### Understand and develop with directory buckets
<a name="directory-buckets-working-understand"></a>
+ To compare directory buckets with general purpose buckets, see [Differences for directory buckets](s3-express-differences.md).
+ To build applications that use directory buckets, see [Developing with directory buckets](s3-express-developing.md).
+ To improve application performance, see [Optimizing S3 Express One Zone performance](s3-express-optimizing-performance.md).

### Create and manage directory buckets
<a name="directory-buckets-working-manage"></a>
+ To name a directory bucket, see [Directory bucket naming rules](directory-bucket-naming-rules.md).
+ To inspect a bucket, see [Viewing directory bucket properties](directory-bucket-view.md).
+ To find your buckets, see [Listing directory buckets](directory-buckets-objects-ListExamples.md).
+ To remove the objects from a bucket, see [Emptying a directory bucket](directory-bucket-empty.md).
+ To remove a bucket, see [Deleting a directory bucket](directory-bucket-delete.md).
+ To categorize and manage buckets, see [Using tags with S3 directory buckets](directory-buckets-tagging.md).

### Configure access and networking
<a name="directory-buckets-working-access"></a>
+ To configure network connectivity, see [Networking for directory buckets](s3-express-networking.md).
+ To control bucket-level permissions, see [Managing directory bucket policies](directory-bucket-bucket-policy.md).
+ To verify access, see [Determining whether you can access a directory bucket](directory-buckets-objects-HeadExamples.md).
+ To understand security controls, see [Security for directory buckets](s3-express-security.md).
+ To manage access to shared datasets, see [Managing access to shared datasets in directory buckets with access points](access-points-directory-buckets.md).

### Work with objects and test resilience
<a name="directory-buckets-working-objects"></a>
+ To use object operations, see [Working with objects in a directory bucket](directory-buckets-objects.md).
+ To test how an application responds to an Availability Zone interruption, see [Resilience testing in S3 Express One Zone](s3-express-fis.md).