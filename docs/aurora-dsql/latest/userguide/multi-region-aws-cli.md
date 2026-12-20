

# Using AWS CLI

The AWS CLI provides a command-line interface for managing your multi-Region Aurora DSQL clusters. The following examples demonstrate how to create, configure, and delete multi-Region clusters.

## Connect to your multi-Region cluster
<a name="connecting-multi-region-clusters"></a>

A multi-Region cluster provides a regional endpoint in each peer AWS Region. Each endpoint presents a single logical database that supports concurrent read and write operations with strong data consistency. A cluster with two peer Regions also has a witness Region that stores a limited window of encrypted transaction logs to improve multi-Region durability and availability. Multi-Region witness Regions don't have endpoints. A three-Region cluster has three peer Regions and no witness Region.

## Create a two peer Region cluster
<a name="creating-multi-region-clusters"></a>

To create multi-Region clusters, you first create a cluster with a witness Region. Then you peer this cluster with a second cluster that shares the same witness Region as your first cluster. The following example shows how to create clusters in US East (N. Virginia) and US East (Ohio) with US West (Oregon) as the witness Region. You can select the two peer Regions and the witness Region from the Regions that support Aurora DSQL multi-Region clusters. The three Regions must be distinct. For the list of supported Regions, see [Multi-Region cluster availability](what-is-aurora-dsql.html#aurora-dsql-multi-region-availability).

### Step 1: Create cluster one in US East (N. Virginia)
<a name="create-first-cluster"></a>

To create a cluster in the US East (N. Virginia) AWS Region with multi-Region properties, use the command below. 

```sh
aws dsql create-cluster \
--region us-east-1 \
--multi-region-properties '{"witnessRegion":"us-west-2"}'
```

**Example Response:**  

```
{
    "identifier": "foo0bar1baz2quux3quuxquux4",
    "arn": "arn:aws:dsql:us-east-1:111122223333:cluster/foo0bar1baz2quux3quuxquux4",
    "status": "PENDING_SETUP",
    "encryptionDetails": {
        "encryptionType": "AWS_OWNED_KMS_KEY",
        "encryptionStatus": "ENABLED"
    },
    "creationTime": "2024-05-24T09:15:32.708000-07:00"
}
```

**Note**  
When the API operation succeeds, the cluster enters the `PENDING_SETUP` state. Cluster creation remains in the `PENDING_SETUP` until you update the cluster with the ARN of its peer cluster.

### Step 2: Create cluster two in US East (Ohio)
<a name="create-cluster-two"></a>

To create a cluster in the US East (Ohio) AWS Region with multi-Region properties, use the command below. 

```sh
aws dsql create-cluster \
--region us-east-2 \
--multi-region-properties '{"witnessRegion":"us-west-2"}'
```

**Example Response:**  

```
{
    "identifier": "bar9foo8quux0baz1zuquzuuz9",
    "arn": "arn:aws:dsql:us-east-2:111122223333:cluster/bar9foo8quux0baz1zuquzuuz9",
    "status": "PENDING_SETUP",
    "creationTime": "2025-05-06T06:51:16.145000-07:00",
    "deletionProtectionEnabled": true,
    "multiRegionProperties": {
        "witnessRegion": "us-west-2",
        "clusters": [
            "arn:aws:dsql:us-east-2:111122223333:cluster/bar9foo8quux0baz1zuquzuuz9"
        ]
    }
}
```

When the API operation succeeds, the cluster transitions to `PENDING_SETUP` state. The cluster creation remains in the `PENDING_SETUP` state until you update it with the ARN of another cluster for peering.

### Step 3: Peer cluster in US East (N. Virginia) with US East (Ohio)
<a name="peer-cluster-east1"></a>

To peer your US East (N. Virginia) cluster with your US East (Ohio) cluster, use the `update-cluster` command. Specify your US East (N. Virginia) cluster name and a JSON string with the ARN of the US East (Ohio) cluster. 

```sh
aws dsql update-cluster \
--region us-east-1 \
--identifier 'foo0bar1baz2quux3quuxquux4' \
--multi-region-properties '{"witnessRegion": "us-west-2","clusters": ["arn:aws:dsql:us-east-2:111122223333:cluster/bar9foo8quux0baz1zuquzuuz9"]}'
```

**Example Response**  

```
{
    "identifier": "foo0bar1baz2quux3quuxquux4",
    "arn": "arn:aws:dsql:us-east-1:111122223333:cluster/foo0bar1baz2quux3quuxquux4",
    "status": "UPDATING",
    "creationTime": "2025-05-06T06:46:10.745000-07:00"
}
```

### Step 4: Peer cluster in US East (Ohio) with US East (N. Virginia)
<a name="peer-cluster-east2"></a>

To peer your US East (Ohio) cluster with your US East (N. Virginia) cluster, use the `update-cluster` command. Specify your US East (Ohio) cluster name and a JSON string with the ARN of the US East (N. Virginia) cluster.

**Example**  

```shell
aws dsql update-cluster \
--region us-east-2 \
--identifier 'bar9foo8quux0baz1zuquzuuz9' \
--multi-region-properties '{"witnessRegion": "us-west-2", "clusters": ["arn:aws:dsql:us-east-1:111122223333:cluster/foo0bar1baz2quux3quuxquux4"]}'
```

**Example Response**  

```
{
    "identifier": "bar9foo8quux0baz1zuquzuuz9",
    "arn": "arn:aws:dsql:us-east-2:111122223333:cluster/bar9foo8quux0baz1zuquzuuz9",
    "status": "UPDATING",
    "creationTime": "2025-05-06T06:51:16.145000-07:00"
}
```

**Note**  
After successful peering, both clusters transition from `PENDING_SETUP` to `CREATING` and finally to `ACTIVE` status when ready for use.

#### View multi-Region cluster properties
<a name="describe-cluster-multiregion"></a>

When you describe a cluster, you can view multi-Region properties for clusters in different AWS Regions.

**Example**  

```shell
aws dsql get-cluster \
--region us-east-1 \
--identifier 'foo0bar1baz2quux3quuxquux4'
```

**Example Response**  

```
{
    "identifier": "foo0bar1baz2quux3quuxquux4",
    "arn": "arn:aws:dsql:us-east-1:111122223333:cluster/foo0bar1baz2quux3quuxquux4",
    "status": "PENDING_SETUP",
    "encryptionDetails": {
    "encryptionType": "AWS_OWNED_KMS_KEY",
    "encryptionStatus": "ENABLED"
},
    "creationTime": "2024-11-27T00:32:14.434000-08:00",
    "deletionProtectionEnabled": false,
    "multiRegionProperties": {
       "witnessRegion": "us-west-2",
       "clusters": [
          "arn:aws:dsql:us-east-1:111122223333:cluster/foo0bar1baz2quux3quuxquux4",
          "arn:aws:dsql:us-east-2:111122223333:cluster/bar9foo8quux0baz1zuquzuuz9"
       ]
    }
}
```

#### Peer clusters during creation
<a name="peer-during-creation"></a>

You can reduce the number of steps by including peering information during cluster creation. After creating your first cluster in US East (N. Virginia) (Step 1), you can create your second cluster in US East (Ohio) while simultaneously initiating the peering process by including the ARN of the first cluster.

**Example**  

```shell
aws dsql create-cluster \
--region us-east-2 \
--multi-region-properties '{"witnessRegion":"us-west-2","clusters": ["arn:aws:dsql:us-east-1:111122223333:cluster/foo0bar1baz2quux3quuxquux4"]}'
```

This combines Steps 2 and 4, but you still need to complete Step 3 (updating the first cluster with the ARN of the second cluster) to establish the peering relationship. After all steps are completed, both clusters will transition through the same states as in the standard process: from `PENDING_SETUP` to `CREATING`, and finally to `ACTIVE` when ready for use. 

## Create a three-Region cluster
<a name="creating-three-region-clusters"></a>

A three-Region cluster replicates your data across three peer Regions, each with its own endpoint and a full copy of the data. It has no witness Region. To create one, you first create a cluster in each AWS Region with multi-Region properties enabled and no peers. Each cluster enters the `PENDING_SETUP` state. You then peer the three clusters by updating each one with the list of all three cluster ARNs. The following procedure creates a three-Region cluster across US East (N. Virginia), US East (Ohio), and US West (Oregon). The cluster identifiers and ARNs in these examples are placeholders. Replace them with the identifiers and ARNs of your own clusters.

Before you begin, install and configure the AWS CLI, and choose three AWS Regions that support Aurora DSQL multi-Region clusters.

1. Create clusters in each Region. The following AWS CLI commands create a cluster in each AWS Region with the `multiRegionEnabled` property set to `true`. Don't specify a witness Region or any peers.

   ```sh
   aws dsql create-cluster \
       --region us-east-1 \
       --multi-region-properties multiRegionEnabled=true
   
   aws dsql create-cluster \
       --region us-east-2 \
       --multi-region-properties multiRegionEnabled=true
   
   aws dsql create-cluster \
       --region us-west-2 \
       --multi-region-properties multiRegionEnabled=true
   ```

   Each command returns a response similar to the following. The cluster in each AWS Region enters the `PENDING_SETUP` state.  
**Example – create-cluster response**  

   ```
   {
       "identifier": "abcd1234efgh5678ijkl9012mn",
       "arn": "arn:aws:dsql:us-east-1:111122223333:cluster/abcd1234efgh5678ijkl9012mn",
       "status": "PENDING_SETUP",
       "creationTime": "2024-05-24T09:15:32.708000-07:00"
   }
   ```
**Important**  
A cluster that you create with `multiRegionEnabled` but never peer stays in the `PENDING_SETUP` state and counts against your multi-Region cluster quota until you delete it.

1. Peer the three clusters. Run the `update-cluster` command in each AWS Region. In every command, pass the same list of all three cluster ARNs, including the ARN of the cluster you are updating.

   ```sh
   aws dsql update-cluster \
       --region us-east-1 \
       --identifier 'abcd1234efgh5678ijkl9012mn' \
       --multi-region-properties '{"clusters": ["arn:aws:dsql:us-east-1:111122223333:cluster/abcd1234efgh5678ijkl9012mn","arn:aws:dsql:us-east-2:111122223333:cluster/wxyz9876stuv5432pqrs1098op","arn:aws:dsql:us-west-2:111122223333:cluster/mnpq4567rstu8901vwxy2345zb"]}'
   
   aws dsql update-cluster \
       --region us-east-2 \
       --identifier 'wxyz9876stuv5432pqrs1098op' \
       --multi-region-properties '{"clusters": ["arn:aws:dsql:us-east-1:111122223333:cluster/abcd1234efgh5678ijkl9012mn","arn:aws:dsql:us-east-2:111122223333:cluster/wxyz9876stuv5432pqrs1098op","arn:aws:dsql:us-west-2:111122223333:cluster/mnpq4567rstu8901vwxy2345zb"]}'
   
   aws dsql update-cluster \
       --region us-west-2 \
       --identifier 'mnpq4567rstu8901vwxy2345zb' \
       --multi-region-properties '{"clusters": ["arn:aws:dsql:us-east-1:111122223333:cluster/abcd1234efgh5678ijkl9012mn","arn:aws:dsql:us-east-2:111122223333:cluster/wxyz9876stuv5432pqrs1098op","arn:aws:dsql:us-west-2:111122223333:cluster/mnpq4567rstu8901vwxy2345zb"]}'
   ```

   Each command returns a response similar to the following.  
**Example – update-cluster response**  

   ```
   {
       "identifier": "abcd1234efgh5678ijkl9012mn",
       "arn": "arn:aws:dsql:us-east-1:111122223333:cluster/abcd1234efgh5678ijkl9012mn",
       "status": "UPDATING",
       "creationTime": "2024-05-24T09:15:32.708000-07:00"
   }
   ```

   After you update all three clusters, they transition from `PENDING_SETUP` to `CREATING`, and then to `ACTIVE` when they are ready for use.

1. View the cluster properties. To confirm that the cluster is a three-Region cluster, use the `get-cluster` command. The response lists all three peer ARNs in `clusters` and has no `witnessRegion`.

   ```sh
   aws dsql get-cluster \
       --region us-east-1 \
       --identifier 'abcd1234efgh5678ijkl9012mn'
   ```  
**Example – get-cluster response**  

   ```
   {
       "identifier": "abcd1234efgh5678ijkl9012mn",
       "arn": "arn:aws:dsql:us-east-1:111122223333:cluster/abcd1234efgh5678ijkl9012mn",
       "status": "ACTIVE",
       "encryptionDetails": {
           "encryptionType": "AWS_OWNED_KMS_KEY",
           "encryptionStatus": "ENABLED"
       },
       "creationTime": "2024-05-24T09:15:32.708000-07:00",
       "deletionProtectionEnabled": true,
       "multiRegionProperties": {
           "clusters": [
               "arn:aws:dsql:us-east-1:111122223333:cluster/abcd1234efgh5678ijkl9012mn",
               "arn:aws:dsql:us-east-2:111122223333:cluster/wxyz9876stuv5432pqrs1098op",
               "arn:aws:dsql:us-west-2:111122223333:cluster/mnpq4567rstu8901vwxy2345zb"
           ]
       }
   }
   ```

When the `get-cluster` response shows a `status` of `ACTIVE`, lists all three peer ARNs in `clusters`, and has no `witnessRegion` field, your three-Region cluster is ready to use.

## Delete multi-Region clusters
<a name="delete-clusters"></a>

To delete a multi-Region cluster, you need to complete two steps.

1. Turn off deletion protection for each cluster.

1. Delete each peered cluster separately in their respective AWS Region

You delete a three-Region cluster the same way. Turn off deletion protection and run the `delete-cluster` command in each of its three peer AWS Regions. After you run `delete-cluster` in a Region, that cluster transitions to `PENDING_DELETE` and then `DELETING`, and it stays in `DELETING` until you delete the cluster in every peer Region.

### Update and delete cluster in US East (N. Virginia)
<a name="delete-cluster-us-east-1"></a>

1. Turn off deletion protection using the `update-cluster` command.

   ```shell
   aws dsql update-cluster \
     --region us-east-1 \
     --identifier 'foo0bar1baz2quux3quuxquux4' \
     --no-deletion-protection-enabled
   ```

1. Delete the cluster using the `delete-cluster` command.

   ```shell
   aws dsql delete-cluster \
     --region us-east-1 \
     --identifier 'foo0bar1baz2quux3quuxquux4'
   ```

   The command returns the following response.

   ```
   {
       "identifier": "foo0bar1baz2quux3quuxquux4",
       "arn": "arn:aws:dsql:us-east-1:111122223333:cluster/foo0bar1baz2quux3quuxquux4",
       "status": "PENDING_DELETE",
       "creationTime": "2025-05-06T06:46:10.745000-07:00"
   }
   ```
**Note**  
The cluster transitions to `PENDING_DELETE` status. The deletion isn't complete until you delete the clusters in all of its peer AWS Regions.

### Update and delete cluster in US East (Ohio)
<a name="delete-cluster-us-east-2"></a>

1. Turn off deletion protection using the `update-cluster` command.

   ```shell
   aws dsql update-cluster \
   --region us-east-2 \
   --identifier 'bar9foo8quux0baz1zuquzuuz9' \
   --no-deletion-protection-enabled
   ```

1. Delete the cluster using the `delete-cluster` command.

   ```shell
   aws dsql delete-cluster \
   --region us-east-2 \
   --identifier 'bar9foo8quux0baz1zuquzuuz9'
   ```

   The command returns the following response:

   ```
   {
       "identifier": "bar9foo8quux0baz1zuquzuuz9",
       "arn": "arn:aws:dsql:us-east-2:111122223333:cluster/bar9foo8quux0baz1zuquzuuz9",
       "status": "PENDING_DELETE",
       "creationTime": "2025-05-06T06:46:10.745000-07:00"
   }
   ```
**Note**  
The cluster transitions to `PENDING_DELETE` status. After a few seconds, the system automatically transitions the peered clusters to `DELETING` status after validation. Each cluster stays in the `DELETING` state until you delete all of its peers.