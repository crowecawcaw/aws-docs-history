

# Global Resiliency for Customer Profiles

Global Resiliency is a capability of Customer Profiles that lets you replicate a domain across a pair of AWS Regions. If one Region is impaired, your contact center can keep reading and writing customer profiles from the paired Region. This reduces the risk of downtime and data loss during a Region-level event. You manage the domain in a source Region, and Customer Profiles keeps a replica in a paired Region.

Global Resiliency for Customer Profiles works with Global Resiliency for Connect Customer. For more information about setting up Global Resiliency for Connect Customer, see [Set up Connect Customer Global Resiliency](setup-connect-global-resiliency.md).

**Important**  
Global Resiliency for Customer Profiles is available by request. To use it, contact AWS Support to add your account to the allowlist.

**Topics**
+ [Overview](#customer-profiles-global-resiliency-overview)
+ [How replication works](#customer-profiles-global-resiliency-how-replication-works)
+ [Prerequisites and considerations](#customer-profiles-global-resiliency-prerequisites)
+ [Related resources](#customer-profiles-global-resiliency-related)
+ [Set up Global Resiliency for Customer Profiles](customer-profiles-global-resiliency-setup.md)
+ [Global Resiliency behavior and limitations](customer-profiles-global-resiliency-considerations.md)

## Overview
<a name="customer-profiles-global-resiliency-overview"></a>

Global Resiliency copies your domain configuration and your profile data from a source Region to a replica Region. If the source Region becomes impaired, you can continue to read and write profile data in the replica Region.

Global Resiliency provides the following key capabilities:
+ Cross-Region replication of your domain configuration and profile data.
+ Automatic profile merging when the same customer is written in both Regions, with the source Region's profile ID taking precedence.
+ One-way replication of domain configuration from the source Region to the read-only replica Region.
+ Two-way replication of profile data, so you can read and write profiles in either Region.

Global Resiliency uses two Regions:

*Source Region*  
The Region where you create the domain and call `CreateDomainReplicaDefinition`.

*Replica Region*  
The paired Region that Customer Profiles keeps in sync with the source Region.

In the current release, the supported Region pair is US East (N. Virginia) (`us-east-1`) and US West (Oregon) (`us-west-2`). You can create the domain in either Region, and it replicates to the other. Replication is symmetric.

The following domain configuration resources replicate automatically from the source Region to the replica Region:
+ `Domain`
+ `ObjectType`
+ `CalculatedAttributeDefinition`
+ `Layout`

The following resources are regional. They do not replicate, so you create and manage them separately in each Region:
+ `EventStream` and `EventTrigger` resources
+ Third-party integrations, such as Salesforce, Amazon S3, and Amazon AppFlow
+ Segment definitions

**Note**  
Data store replication is not supported. Data store is available only in the source Region. Identity resolution (machine learning matching) and rule-based matching settings and results do not replicate. For more information about identity resolution and rule-based matching, see [Identity resolution and matching limitations](customer-profiles-global-resiliency-considerations.md#customer-profiles-global-resiliency-matching).

## How replication works
<a name="customer-profiles-global-resiliency-how-replication-works"></a>

Global Resiliency replicates your domain configuration and your profile data differently.
+ Your domain configuration replicates one way. You create and change your domain, object types, calculated attribute definitions, and layouts in the source Region. Customer Profiles copies them to the replica Region, where they are read-only.
+ Your profile data replicates both ways. You can create, update, and read profiles in either Region. Customer Profiles copies each change to the other Region automatically. Data you write in one Region appears in the other after a short replication delay.

When the same customer is written in both Regions, Customer Profiles merges the profiles automatically. The source Region's profile ID always wins, and Customer Profiles never merges away an existing source-Region profile ID.

## Prerequisites and considerations
<a name="customer-profiles-global-resiliency-prerequisites"></a>

Before you set up Global Resiliency for a domain, make sure you have an AWS account, an Connect Customer instance, and permissions to manage Customer Profiles domains and the Connect Customer service-linked role. Review the following requirements and considerations.

### One domain to one instance
<a name="customer-profiles-global-resiliency-one-to-one"></a>

A domain that uses Global Resiliency must map to a single Connect Customer instance. You cannot add a second integration to a domain that has Global Resiliency enabled. Global Resiliency for Customer Profiles is not available on Connect Customer Customer Basic instances.

### Enable Global Resiliency before you ingest data
<a name="customer-profiles-global-resiliency-enable-before-ingest"></a>

Enable Global Resiliency on a new domain before you ingest any profile data. This release doesn't support backfill: Customer Profiles doesn't replicate data that a domain already contains to the replica Region, and `CreateDomainReplicaDefinition` fails if the domain already contains profiles.

Don't ingest profile data in either Region until the domain and all object types you plan to use are present in the replica Region. To confirm, call the `GetDomain` and `ListProfileObjectTypes` operations in the replica Region.

**Note**  
When you add an object type later, call `PutProfileObjectType` in the source Region, and then confirm that the object type exists in the replica Region before you ingest data of that type.

### Encryption and AWS KMS keys
<a name="customer-profiles-global-resiliency-encryption"></a>
+ The source Region keeps its existing AWS KMS key.
+ The replica Region uses the `KmsKey` that you supply to `CreateDomainReplicaDefinition`. This must be an AWS KMS key or a multi-Region key that resides in the replica Region.
+ Each Region uses its own local key. A multi-Region key is allowed but not required.
+ If the replica key is disabled, replication to the replica Region fails.

**Note**  
Don't attach a customer managed key to individual object types.

### Quotas and performance
<a name="customer-profiles-global-resiliency-quotas-performance"></a>
+ A standalone domain that you create in the replica Region counts against the per-Region domain quota for your account.
+ `SearchProfiles` latency might increase in the replica Region.

## Related resources
<a name="customer-profiles-global-resiliency-related"></a>

For more information, see the following resources:
+ [Set up Connect Customer Global Resiliency](setup-connect-global-resiliency.md)
+ [Connect Customer pricing](https://aws.amazon.com/connect/pricing/) on the AWS website