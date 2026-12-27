

# Set up Global Resiliency for Customer Profiles

## To set up Global Resiliency for a domain
<a name="customer-profiles-global-resiliency-setup-details"></a>

This procedure requires administrator access, because updating the service-linked role needs the `iam:PutRolePolicy` permission.

To enable Global Resiliency for a domain, perform the following one-time steps in the source Region:

1. In the source Region, create your Connect Customer instance by calling the `CreateInstance` API.

1. In the source Region, create your domain by calling the `CreateDomain` API. We recommend that you name the domain with the `amazon-connect-` prefix. Don't ingest any profile data yet.

1. In the source Region, grant the Connect Customer service-linked role permissions for Customer Profiles. For a domain name that begins with `amazon-connect-`, this happens automatically in both Regions. For a custom domain name, update the service-linked role in both the source and replica Regions by using the permission-update banner in the Customer Profiles console or by calling the `AssociateCustomerProfileDomain` API with a role that has the `iam:PutRolePolicy` permission. Do this in the replica Region before your business requires a Region switchover.

1. In the source Region, associate the domain with your instance by calling the `PutIntegration` API. A domain that uses Global Resiliency associates with only one instance.

1. In the source Region, create the replica definition by calling the `CreateDomainReplicaDefinition` API with the replica `Region`, the `KmsKey`, and an optional `DLQUrl`. If this call fails because the domain already contains profiles, remove the profile data or start with a new domain, because this release doesn't support backfill.

1. In the source Region, replicate your instance by calling the `ReplicateInstance` API. Customer Profiles creates the domain and its resources in the replica Region. For more information about replicating an Connect Customer instance, see [Set up Connect Customer Global Resiliency](setup-connect-global-resiliency.md).

   In the replica Region, confirm that the domain and its object types are present by calling the Get and List operations, such as `GetDomain` and `ListProfileObjectTypes`. The resources have the same IDs as in the source Region. Wait until the domain and its object types appear in the replica Region before you ingest any profile data.

After you replicate the instance, the Customer Profiles console shows a **Read-only replica domain** banner on the replicated domain in the replica Region. The banner indicates that the domain is a read-only replica that Connect Customer Global Resiliency keeps in sync with your source domain. For a custom domain name, choose **Grant access** on the banner to let your Connect Customer instance in the replica Region use the domain.

You now have Global Resiliency configured for your Customer Profiles domain. You can read and write profiles in either Region, and your domain configuration stays in sync from the source Region. For information about how your data behaves across Regions, see [How profile data behaves across Regions](customer-profiles-global-resiliency-considerations.md#customer-profiles-global-resiliency-profile-data).

**Note**  
If your Connect Customer instance already uses Global Resiliency and you haven't created a Customer Profiles domain yet, create a Customer Profiles domain in the source Region, link it to your Global Resiliency-enabled instance by calling the `PutIntegration` API, and then call the `CreateDomainReplicaDefinition` API.

## Manage the replica definition
<a name="customer-profiles-global-resiliency-replica-definition"></a>

After you create the replica definition, you can read and update it with the following operations.
+ `GetDomainReplicaDefinition` and `ListDomainReplicaDefinitions` return the configuration.
+ `UpdateDomainReplicaDefinition` can change only the `DLQUrl`. The `Region` and the `KmsKey` are immutable.

**Note**  
This release has no operation to delete a replica definition. It does not expose replication progress. You can create one replica definition per Region.

## Work with a read-only replica
<a name="customer-profiles-global-resiliency-read-only-replica"></a>

In the source Region, you create, update, and delete `Domain`, `ObjectType`, `CalculatedAttributeDefinition`, and `Layout` resources as usual. Customer Profiles replicates these changes to the replica Region in near real time.

In the replica Region, these resources are read-only:
+ `Get` and `List` operations work and return the same content as the source Region.
+ Customer Profiles rejects create, update, delete, tag, and untag operations in the replica Region with `AccessDeniedException` and the message: `This resource is a read-only replica managed by cross-region replication and cannot be modified in this region.`

To change these resources, make the change in the source Region. You can still create and manage regional resources in the replica Region, such as event streams, event triggers, and third-party integrations, along with unrelated standalone domains.

**Note**  
During a source-Region outage, you can't change your domain configuration until the source Region recovers. Existing object types stay usable for ingestion.