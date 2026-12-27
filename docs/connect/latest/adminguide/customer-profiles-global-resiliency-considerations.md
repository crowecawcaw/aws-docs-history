

# Global Resiliency behavior and limitations

## How profile data behaves across Regions
<a name="customer-profiles-global-resiliency-profile-data"></a>

Customer Profiles processes profile writes locally and replicates them to the peer Region asynchronously. Reads are served locally. Data written in the peer Region appears after a replication delay.

**Note**  
There is no defined service-level agreement (SLA) for replication. The time for data written in one Region to appear in the other can vary.

**Note**  
A profile write in the replica Region before the replica domain and the target object type are ready returns `ResourceNotFoundException`. Retry the write.

### Profile ID stability
<a name="customer-profiles-global-resiliency-profile-id"></a>

If only one Region ever wrote a customer, the profile ID does not change.

If both Regions wrote the same customer before replication caught up, the replica Region first creates a temporary profile. Customer Profiles then merges that profile into the source Region's profile and deletes the temporary one. Look up the profile again by key, and expect to see two profiles briefly until the merge completes.

### Field-level resolution
<a name="customer-profiles-global-resiliency-field-resolution"></a>

Customer Profiles resolves standard profile fields by their original ingestion time. An older value never overwrites a newer value. For example, if you update the first name in one Region and the last name in the other, Customer Profiles keeps both.

### Deletes, merges, and profile keys
<a name="customer-profiles-global-resiliency-deletes-merges-keys"></a>

The following data operations replicate across Regions:

*Deletes*  
Replicate and are idempotent. Customer Profiles records a deletion so that late-arriving data cannot restore a deleted profile.

*Merges*  
Replicate, both manual merges and rule-based merges.

*Profile keys*  
Work in either Region and replicate. You can call `AddProfileKey` and `DeleteProfileKey` in either Region.

### Known limitation: concurrent key reassignment
<a name="customer-profiles-global-resiliency-key-reassignment"></a>

If you reassign the same key value to different profiles in both Regions within the replication window, the key can end up on more than one profile. Subsequent objects that carry that key are then sent to your dead-letter queue in both Regions. To resolve this, find the affected profiles with `SearchProfiles` and remove the duplicate key with `DeleteProfileKey`.

## Identity resolution and matching limitations
<a name="customer-profiles-global-resiliency-matching"></a>

Matching configuration does not replicate. Because the replica domain is read-only, you can enable identity resolution and rule-based matching only in the source Region.
+ Merge results replicate, but match results do not.
+ In the replica Region, `GetMatches` and `GetSimilarProfiles` return empty results. Call these operations in the source Region.
+ During a Region switchover, Customer Profiles does not match profiles that you write in the replica Region.

## Regional outages and Region switchover
<a name="customer-profiles-global-resiliency-failover"></a>

Global Resiliency behaves as follows during Regional outages:

*Replica-Region outage*  
There is no impact on the source Region. Customer Profiles retries replication when the replica Region recovers.

*Source-Region outage (Region switchover)*  
You can read and write profile data in the replica Region, but you can't change your domain configuration. After the source Region recovers, both Regions catch up, and duplicate profiles converge onto the source Region's profile ID. Identity resolution and rule-based matching are not available in the replica Region during a Region switchover.

## Disable Global Resiliency and deletion behavior
<a name="customer-profiles-global-resiliency-disable"></a>

Customer actions in the source Region propagate to the replica Region.

There is no API to delete a replica definition. To stop replication, delete the integration or delete the domain in the source Region.
+ `DeleteIntegration` in the source Region deletes the replica domain. The data and child resources under the replica domain are removed after 7 days.
+ `DeleteDomain` in the source Region deletes the replica domain.
+ Deleting an `ObjectType`, `CalculatedAttributeDefinition`, or `Layout` in the source Region deletes it in the replica Region.

To turn off Global Resiliency without deleting your source data, delete the replica instance on the Connect Customer side.