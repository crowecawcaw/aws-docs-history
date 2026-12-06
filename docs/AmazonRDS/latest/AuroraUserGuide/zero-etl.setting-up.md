

# Getting started with Aurora zero-ETL integrations

Before you create a zero-ETL integration or an Aurora PostgreSQL integration with Amazon S3 Tables (Preview), configure your Aurora DB cluster and your target with the required parameters and permissions. During setup, you will complete the following steps:

1. [Create a custom DB cluster parameter group](#zero-etl.parameters).

1. [Create a source DB cluster](#zero-etl.create-cluster).

1. [Create a target data warehouse for Amazon Redshift](#zero-etl-setting-up.data-warehouse), [Create a target Amazon SageMaker Lakehouse](#zero-etl-setting-up.sagemaker), or [Create a target Amazon S3 Tables table bucket](#s3tables-integration.setting-up).

After you complete these tasks, continue to [Creating Aurora zero-ETL integrations with Amazon Redshift](zero-etl.creating.md), [Creating Aurora zero-ETL integrations with an Amazon SageMaker lakehouse](zero-etl.creating-smlh.md), or [Creating integrations with Amazon S3 Tables](s3tables-integration.creating.md).

You can use the AWS SDKs to automate the setup process for you. For more information, see [Set up an integration using the AWS SDKs](#zero-etl.setup-sdk).

**Tip**  
You can have RDS complete these setup steps for you while you are creating the integration, rather than performing them manually. To immediately start creating an integration, see the Creating topic for your target: [Creating Aurora zero-ETL integrations with Amazon Redshift](zero-etl.creating.md), [Creating Aurora zero-ETL integrations with an Amazon SageMaker lakehouse](zero-etl.creating-smlh.md), or [Creating integrations with Amazon S3 Tables](s3tables-integration.creating.md).

For Step 3, choose the target that fits your needs: a target data warehouse (Step 3a), a target lakehouse (Step 3b), or a target Amazon S3 Tables table bucket (Step 3c):
+ Choose a data warehouse if you need traditional data warehousing capabilities with SQL-based analytics.
+ Choose an Amazon SageMaker Lakehouse if you need machine learning capabilities and want to use lakehouse features for data science and ML workflows.
+ Choose an Amazon S3 Tables table bucket if you want to replicate Aurora PostgreSQL data to Apache Iceberg tables for analytics with AWS analytics services (Preview).

## Step 1: Create a custom DB cluster parameter group
<a name="zero-etl.parameters"></a>

Aurora zero-ETL integrations require specific values for the DB cluster parameters that control replication. Specifically, Aurora MySQL requires *enhanced binlog* (`aurora_enhanced_binlog`), and Aurora PostgreSQL requires *enhanced logical replication* (`aurora.enhanced_logical_replication`).

To configure binary logging or logical replication, you must first create a custom DB cluster parameter group, and then associate it with the source DB cluster.

**Aurora MySQL (aurora-mysql8.0 family)**:
+ `aurora_enhanced_binlog=1`
+ `binlog_backup=0`
+ `binlog_format=ROW`
+ `binlog_replication_globaldb=0`
+ `binlog_row_image=full`
+ `binlog_row_metadata=full`

In addition, make sure that the `binlog_transaction_compression` parameter is *not* set to `ON`, and that the `binlog_row_value_options` parameter is *not* set to `PARTIAL_JSON`.

For more information about Aurora MySQL enhanced binlog, see [Setting up enhanced binlog for Aurora MySQL](AuroraMySQL.Enhanced.binlog.md).

**Aurora PostgreSQL (for example, the aurora-postgresql16 family):**
+ `rds.logical_replication=1`
+ `aurora.enhanced_logical_replication=1`
+ `aurora.logical_replication_backup=0`
+ `aurora.logical_replication_globaldb=0`

Use the parameter group family that matches your DB engine major version, for example `aurora-postgresql17`.

When enhanced logical replication (`aurora.enhanced_logical_replication`) is enabled, Aurora PostgreSQL writes all column values to the write-ahead log (WAL), even if `REPLICA IDENTITY FULL` is not set. This can increase the I/O operations per second (IOPS) on the source DB cluster.

**Important**  
If you enable or disable the `aurora.enhanced_logical_replication` DB cluster parameter, the primary DB instance invalidates all logical replication slots. This stops replication from the source to the target, and you must recreate replication slots on the primary DB instance. To prevent interruptions, keep the parameter state consistent during replication.

## Step 2: Select or create a source DB cluster
<a name="zero-etl.create-cluster"></a>

After you create a custom DB cluster parameter group, choose or create an Aurora DB cluster. This cluster will be the source of data replication to your target data warehouse, lakehouse, or Amazon S3 Tables table bucket. You can specify a DB cluster that uses provisioned DB instances or Aurora serverless DB instances as the source. For instructions to create a DB cluster, see [Creating an Amazon Aurora DB cluster](Aurora.CreateInstance.md) or [Creating a DB cluster that uses Aurora serverless](aurora-serverless-v2.create.md). 

The database must be running a supported DB engine version. For a list of supported versions, see [Supported Regions and Aurora DB engines for zero-ETL integrations](Concepts.Aurora_Fea_Regions_DB-eng.Feature.Zero-ETL.md).

When you create the DB cluster, under **Additional configuration**, for **DB cluster parameter group**, choose the custom parameter group that you created in Step 1.

**Note**  
If you associate the parameter group with the DB cluster *after* the cluster is already created, you must reboot the primary DB instance in the cluster to apply the changes before you can create the integration. For instructions, see [Rebooting an Amazon Aurora DB cluster or Amazon Aurora DB instance](USER_RebootCluster.md).

## Step 3a: Create a target data warehouse
<a name="zero-etl-setting-up.data-warehouse"></a>

After you create your source DB cluster, you must create and configure a target data warehouse. The data warehouse must meet the following requirements:
+ Using an RA3 node type with at least two nodes, or Redshift Serverless.
+ Encrypted (if using a provisioned cluster). For more information, see [Amazon Redshift database encryption](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-db-encryption.html).

For instructions to create a data warehouse, see [Creating a cluster](https://docs.aws.amazon.com/redshift/latest/mgmt/create-cluster) for provisioned clusters, or [Creating a workgroup with a namespace](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-console-workgroups-create-workgroup-wizard.html) for Redshift Serverless.

### Enable case sensitivity on the data warehouse
<a name="zero-etl-setting-up.case-sensitivity"></a>

For the integration to be successful, the case sensitivity parameter ([`enable_case_sensitive_identifier`](https://docs.aws.amazon.com/redshift/latest/dg/r_enable_case_sensitive_identifier.html)) must be enabled for the data warehouse. By default, case sensitivity is disabled on all provisioned clusters and Redshift Serverless workgroups.

To enable case sensitivity, perform the following steps depending on your data warehouse type:
+ **Provisioned cluster** – To enable case sensitivity on a provisioned cluster, create a custom parameter group with the `enable_case_sensitive_identifier` parameter enabled. Then, associate the parameter group with the cluster. For instructions, see [Managing parameter groups using the console](https://docs.aws.amazon.com/redshift/latest/mgmt/managing-parameter-groups-console.html) or [Configuring parameter values using the AWS CLI](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-parameter-groups.html#configure-parameters-using-the-clil). 
**Note**  
Remember to reboot the cluster after you associate the custom parameter group with it.
+ **Serverless workgroup** – To enable case sensitivity on a Redshift Serverless workgroup, you must use the AWS CLI. The Amazon Redshift console does not currently support modifying Redshift Serverless parameter values. Send the following [update-workgroup](https://docs.aws.amazon.com/cli/latest/reference/redshift-serverless/update-workgroup.html) request:

  ```
  aws redshift-serverless update-workgroup \
    --workgroup-name {{target-workgroup}} \
    --config-parameters parameterKey=enable_case_sensitive_identifier,parameterValue=true
  ```

  You do not need to reboot a workgroup after you modify its parameter values.

### Configure authorization for the data warehouse
<a name="zero-etl.setup-auth"></a>

After you create a data warehouse, you must configure the source Aurora DB cluster as an authorized integration source. For instructions, see [Configure authorization for your Amazon Redshift data warehouse](https://docs.aws.amazon.com/redshift/latest/mgmt/zero-etl-using.setting-up.html#zero-etl-using.redshift-iam).

## Set up an integration using the AWS SDKs
<a name="zero-etl.setup-sdk"></a>

Rather than setting up each resource manually, you can run the following Python script to automatically set up the required resources for you. The code example uses the [AWS SDK for Python (Boto3)](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) to create a source Amazon Aurora DB cluster and target data warehouse, each with the required parameter values. It then waits for the databases to be available before creating a zero-ETL integration between them. You can comment out different functions depending on which resources you need to set up. 

To install the required dependencies, run the following commands:

```
pip install boto3
pip install time
```

Within the script, optionally modify the names of the source, target, and parameter groups. The final function creates an integration named `my-integration` after the resources are set up.

### Python code example
<a name="zero-etl.setup-sdk-python"></a>

------
#### [ Aurora MySQL ]

```python
import boto3
import time

# Build the client using the default credential configuration.
# You can use the CLI and run 'aws configure' to set access key, secret
# key, and default Region.

rds = boto3.client('rds')
redshift = boto3.client('redshift')
sts = boto3.client('sts')

source_cluster_name = 'my-source-cluster' # A name for the source cluster
source_param_group_name = 'my-source-param-group' # A name for the source parameter group
target_cluster_name = 'my-target-cluster' # A name for the target cluster
target_param_group_name = 'my-target-param-group' # A name for the target parameter group

def create_source_cluster(*args):
    """Creates a source Aurora MySQL DB cluster"""

    response = rds.create_db_cluster_parameter_group(
        DBClusterParameterGroupName=source_param_group_name,
        DBParameterGroupFamily='aurora-mysql8.0',
        Description='For Aurora MySQL binary logging'
    )
    print('Created source parameter group: ' + response['DBClusterParameterGroup']['DBClusterParameterGroupName'])

    response = rds.modify_db_cluster_parameter_group(
        DBClusterParameterGroupName=source_param_group_name,
        Parameters=[
            {
                'ParameterName': 'aurora_enhanced_binlog',
                'ParameterValue': '1',
                'ApplyMethod': 'pending-reboot'
            },
            {
                'ParameterName': 'binlog_backup',
                'ParameterValue': '0',
                'ApplyMethod': 'pending-reboot'
            },
            {
                'ParameterName': 'binlog_format',
                'ParameterValue': 'ROW',
                'ApplyMethod': 'pending-reboot'
            },
            {
                'ParameterName': 'binlog_replication_globaldb',
                'ParameterValue': '0',
                'ApplyMethod': 'pending-reboot'
            },
            {
                'ParameterName': 'binlog_row_image',
                'ParameterValue': 'full',
                'ApplyMethod': 'pending-reboot'
            },
            {
                'ParameterName': 'binlog_row_metadata',
                'ParameterValue': 'full',
                'ApplyMethod': 'pending-reboot'
            }
        ]
    )
    print('Modified source parameter group: ' + response['DBClusterParameterGroupName'])

    response = rds.create_db_cluster(
        DBClusterIdentifier=source_cluster_name,
        DBClusterParameterGroupName=source_param_group_name,
        Engine='aurora-mysql',
        EngineVersion='8.0.mysql_aurora.3.05.2',
        DatabaseName='myauroradb',
        MasterUsername='{{username}}',
        MasterUserPassword='{{Password01**}}'
    )
    print('Creating source cluster: ' + response['DBCluster']['DBClusterIdentifier'])
    source_arn = (response['DBCluster']['DBClusterArn'])
    create_target_cluster(target_cluster_name, source_arn, target_param_group_name)

    response = rds.create_db_instance(
        DBInstanceClass='db.r6g.2xlarge',
        DBClusterIdentifier=source_cluster_name,
        DBInstanceIdentifier=source_cluster_name + '-instance',
        Engine='aurora-mysql'
    )
    return(response)

def create_target_cluster(target_cluster_name, source_arn, target_param_group_name):
    """Creates a target Redshift cluster"""

    response = redshift.create_cluster_parameter_group(
        ParameterGroupName=target_param_group_name,
        ParameterGroupFamily='redshift-1.0',
        Description='For Aurora MySQL zero-ETL integrations'
    )
    print('Created target parameter group: ' + response['ClusterParameterGroup']['ParameterGroupName'])

    response = redshift.modify_cluster_parameter_group(
        ParameterGroupName=target_param_group_name,
        Parameters=[
            {
                'ParameterName': 'enable_case_sensitive_identifier',
                'ParameterValue': 'true'
            }
        ]
    )
    print('Modified target parameter group: ' + response['ParameterGroupName'])

    response = redshift.create_cluster(
        ClusterIdentifier=target_cluster_name,
        NodeType='ra3.4xlarge',
        NumberOfNodes=2,
        Encrypted=True,
        MasterUsername='{{username}}',
        MasterUserPassword='{{Password01**}}',
        ClusterParameterGroupName=target_param_group_name
    )
    print('Creating target cluster: ' + response['Cluster']['ClusterIdentifier'])
    
    # Retrieve the target cluster ARN
    response = redshift.describe_clusters(
        ClusterIdentifier=target_cluster_name
    )
    target_arn = response['Clusters'][0]['ClusterNamespaceArn']

    # Retrieve the current user's account ID
    response = sts.get_caller_identity()
    account_id = response['Account']

    # Create a resource policy specifying cluster ARN and account ID
    response = redshift.put_resource_policy(
        ResourceArn=target_arn,
        Policy='''
        {
            \"Version\":\"2012-10-17\",		 	 	 
            \"Statement\":[
                {\"Effect\":\"Allow\",
                \"Principal\":{
                    \"Service\":\"redshift.amazonaws.com\"
                },
                \"Action\":[\"redshift:AuthorizeInboundIntegration\"],
                \"Condition\":{
                    \"StringEquals\":{
                        \"aws:SourceArn\":\"%s\"}
                    }
                },
                {\"Effect\":\"Allow\",
                \"Principal\":{
                    \"AWS\":\"arn:aws:iam::%s:root\"},
                \"Action\":\"redshift:CreateInboundIntegration\"}
            ]
        }
        ''' % (source_arn, account_id)
    )
    return(response)

def wait_for_cluster_availability(*args):
    """Waits for both clusters to be available"""

    print('Waiting for clusters to be available...')

    response = rds.describe_db_clusters(
        DBClusterIdentifier=source_cluster_name
    )
    source_status = response['DBClusters'][0]['Status']
    source_arn = response['DBClusters'][0]['DBClusterArn']

    response = rds.describe_db_instances(
        DBInstanceIdentifier=source_cluster_name + '-instance'
    )
    source_instance_status = response['DBInstances'][0]['DBInstanceStatus']

    response = redshift.describe_clusters(
        ClusterIdentifier=target_cluster_name
    )
    target_status = response['Clusters'][0]['ClusterStatus']
    target_arn = response['Clusters'][0]['ClusterNamespaceArn']

    # Every 60 seconds, check whether the clusters are available.
    if source_status != 'available' or target_status != 'available' or  source_instance_status != 'available':
        time.sleep(60)
        response = wait_for_cluster_availability(
            source_cluster_name, target_cluster_name)
    else:
        print('Clusters available. Ready to create zero-ETL integration.')
        create_integration(source_arn, target_arn)
        return

def create_integration(source_arn, target_arn):
    """Creates a zero-ETL integration using the source and target clusters"""

    response = rds.create_integration(
        SourceArn=source_arn,
        TargetArn=target_arn,
        IntegrationName='{{my-integration}}'
    )
    print('Creating integration: ' + response['IntegrationName'])
    
def main():
    """main function"""
    create_source_cluster(source_cluster_name, source_param_group_name)
    wait_for_cluster_availability(source_cluster_name, target_cluster_name)

if __name__ == "__main__":
    main()
```

------
#### [ Aurora PostgreSQL ]

```python
import boto3
import time

# Build the client using the default credential configuration.
# You can use the CLI and run 'aws configure' to set access key, secret
# key, and default Region.

rds = boto3.client('rds')
redshift = boto3.client('redshift')
sts = boto3.client('sts')

source_cluster_name = 'my-source-cluster' # A name for the source cluster
source_param_group_name = 'my-source-param-group' # A name for the source parameter group
target_cluster_name = 'my-target-cluster' # A name for the target cluster
target_param_group_name = 'my-target-param-group' # A name for the target parameter group

def create_source_cluster(*args):
    """Creates a source Aurora PostgreSQL DB cluster"""

    response = rds.create_db_cluster_parameter_group(
        DBClusterParameterGroupName=source_param_group_name,
        DBParameterGroupFamily='aurora-postgresql16',
        Description='For Aurora PostgreSQL logical replication'
    )
    print('Created source parameter group: ' + response['DBClusterParameterGroup']['DBClusterParameterGroupName'])

    response = rds.modify_db_cluster_parameter_group(
        DBClusterParameterGroupName=source_param_group_name,
        Parameters=[
            {
                'ParameterName': 'rds.logical_replication',
                'ParameterValue': '1',
                'ApplyMethod': 'pending-reboot'
            },
            {
                'ParameterName': 'aurora.enhanced_logical_replication',
                'ParameterValue': '1',
                'ApplyMethod': 'pending-reboot'
            },
            {
                'ParameterName': 'aurora.logical_replication_backup',
                'ParameterValue': '0',
                'ApplyMethod': 'pending-reboot'
            },
            {
                'ParameterName': 'aurora.logical_replication_globaldb',
                'ParameterValue': '0',
                'ApplyMethod': 'pending-reboot'
            }
        ]
    )
    print('Modified source parameter group: ' + response['DBClusterParameterGroupName'])

    response = rds.create_db_cluster(
        DBClusterIdentifier=source_cluster_name,
        DBClusterParameterGroupName=source_param_group_name,
        Engine='aurora-postgresql',
        EngineVersion='16.4.aurora-postgresql',
        DatabaseName='mypostgresdb',
        MasterUsername='{{username}}',
        MasterUserPassword='{{Password01}}**'
    )
    print('Creating source cluster: ' + response['DBCluster']['DBClusterIdentifier'])
    source_arn = (response['DBCluster']['DBClusterArn'])
    create_target_cluster(target_cluster_name, source_arn, target_param_group_name)

    response = rds.create_db_instance(
        DBInstanceClass='db.r6g.2xlarge',
        DBClusterIdentifier=source_cluster_name,
        DBInstanceIdentifier=source_cluster_name + '-instance',
        Engine='aurora-postgresql'
    )
    return(response)

def create_target_cluster(target_cluster_name, source_arn, target_param_group_name):
    """Creates a target Redshift cluster"""

    response = redshift.create_cluster_parameter_group(
        ParameterGroupName=target_param_group_name,
        ParameterGroupFamily='redshift-1.0',
        Description='For Aurora PostgreSQL zero-ETL integrations'
    )
    print('Created target parameter group: ' + response['ClusterParameterGroup']['ParameterGroupName'])

    response = redshift.modify_cluster_parameter_group(
        ParameterGroupName=target_param_group_name,
        Parameters=[
            {
                'ParameterName': 'enable_case_sensitive_identifier',
                'ParameterValue': 'true'
            }
        ]
    )
    print('Modified target parameter group: ' + response['ParameterGroupName'])

    response = redshift.create_cluster(
        ClusterIdentifier=target_cluster_name,
        NodeType='ra3.4xlarge',
        NumberOfNodes=2,
        Encrypted=True,
        MasterUsername='{{username}}',
        MasterUserPassword='{{Password01**}}',
        ClusterParameterGroupName=target_param_group_name
    )
    print('Creating target cluster: ' + response['Cluster']['ClusterIdentifier'])
    
    # Retrieve the target cluster ARN
    response = redshift.describe_clusters(
        ClusterIdentifier=target_cluster_name
    )
    target_arn = response['Clusters'][0]['ClusterNamespaceArn']

    # Retrieve the current user's account ID
    response = sts.get_caller_identity()
    account_id = response['Account']

    # Create a resource policy specifying cluster ARN and account ID
    response = redshift.put_resource_policy(
        ResourceArn=target_arn,
        Policy='''
        {
            \"Version\":\"2012-10-17\",		 	 	 
            \"Statement\":[
                {\"Effect\":\"Allow\",
                \"Principal\":{
                    \"Service\":\"redshift.amazonaws.com\"
                },
                \"Action\":[\"redshift:AuthorizeInboundIntegration\"],
                \"Condition\":{
                    \"StringEquals\":{
                        \"aws:SourceArn\":\"%s\"}
                    }
                },
                {\"Effect\":\"Allow\",
                \"Principal\":{
                    \"AWS\":\"arn:aws:iam::%s:root\"},
                \"Action\":\"redshift:CreateInboundIntegration\"}
            ]
        }
        ''' % (source_arn, account_id)
    )
    return(response)

def wait_for_cluster_availability(*args):
    """Waits for both clusters to be available"""

    print('Waiting for clusters to be available...')

    response = rds.describe_db_clusters(
        DBClusterIdentifier=source_cluster_name
    )
    source_status = response['DBClusters'][0]['Status']
    source_arn = response['DBClusters'][0]['DBClusterArn']

    response = rds.describe_db_instances(
        DBInstanceIdentifier=source_cluster_name + '-instance'
    )
    source_instance_status = response['DBInstances'][0]['DBInstanceStatus']

    response = redshift.describe_clusters(
        ClusterIdentifier=target_cluster_name
    )
    target_status = response['Clusters'][0]['ClusterStatus']
    target_arn = response['Clusters'][0]['ClusterNamespaceArn']

    # Every 60 seconds, check whether the clusters are available.
    if source_status != 'available' or target_status != 'available' or  source_instance_status != 'available':
        time.sleep(60)
        response = wait_for_cluster_availability(
            source_cluster_name, target_cluster_name)
    else:
        print('Clusters available. Ready to create zero-ETL integration.')
        create_integration(source_arn, target_arn)
        return

def create_integration(source_arn, target_arn):
    """Creates a zero-ETL integration using the source and target clusters"""

    response = rds.create_integration(
        SourceArn=source_arn,
        TargetArn=target_arn,
        IntegrationName='{{my-integration}}'
    )
    print('Creating integration: ' + response['IntegrationName'])
    
def main():
    """main function"""
    create_source_cluster(source_cluster_name, source_param_group_name)
    wait_for_cluster_availability(source_cluster_name, target_cluster_name)

if __name__ == "__main__":
    main()
```

------

## Step 3b: Create an AWS Glue catalog for Amazon SageMaker Lakehouse zero-ETL integration
<a name="zero-etl-setting-up.sagemaker"></a>

When creating a zero-ETL integration with an Amazon SageMaker Lakehouse, you must create an AWS Glue managed catalog in AWS Lake Formation. The target catalog must be an Amazon Redshift managed catalog. To create an Amazon Redshift managed catalog, first create the `AWSServiceRoleForRedshift` service-linked role. In the Lake Formation console, add the `AWSServiceRoleForRedshift` as a read-only administrator.

For more information about the previous tasks, see the following topics.
+ For information about creating an Amazon Redshift managed catalog, see [Creating an Amazon Redshift managed catalog in the AWS Glue Data Catalog](https://docs.aws.amazon.com/lake-formation/latest/dg/create-rms-catalog.html) in the *AWS Lake Formation Developer Guide*.
+ For information about the service-linked role for Amazon Redshift, see [Using service-linked roles for Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/using-service-linked-roles.html) in the *Amazon Redshift Management Guide*.
+ For information about read-only administrator permissions for Lake Formation, see [Lake Formation personas and IAM permissions reference](https://docs.aws.amazon.com/lake-formation/latest/dg/permissions-reference.html) in the *AWS Lake Formation Developer Guide*.

### Configure permissions for the target AWS Glue catalog
<a name="zero-etl-setting-up.sagemaker-permissions"></a>

Before creating a target catalog for zero-ETL integration, you must create the Lake Formation target creation role and the AWS Glue data transfer role. Use the Lake Formation target creation role to create the target catalog. When creating the target catalog, enter the Glue data transfer role in the **IAM role** field in the **Access from engines section**.

#### Lake Formation target creation role
<a name="zero-etl-setting-up.target-creation-role"></a>

The target creation role must be a Lake Formation administrator and requires the following permissions.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "lakeformation:RegisterResource",
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": [
                "s3:PutEncryptionConfiguration",
                "iam:PassRole",
                "glue:CreateCatalog",
                "glue:GetCatalog",
                "s3:PutBucketTagging",
                "s3:PutLifecycleConfiguration",
                "s3:PutBucketPolicy",
                "s3:CreateBucket",
                "redshift-serverless:CreateNamespace",
                "s3:DeleteBucket",
                "s3:PutBucketVersioning",
                "redshift-serverless:CreateWorkgroup"
            ],
            "Resource": [
                "arn:aws:glue:*:{{111122223333}}:catalog",
                "arn:aws:glue:*:{{111122223333}}:catalog/*",
                "arn:aws:s3:::*",
                "arn:aws:redshift-serverless:*:{{111122223333}}:workgroup/*",
                "arn:aws:redshift-serverless:*:{{111122223333}}:namespace/*",
                "arn:aws:iam::{{111122223333}}:role/GlueDataCatalogDataTransferRole"
            ]
        }
    ]
}
```

------

The target creation role must have the following trust relationship.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "glue.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        },
        {
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::{{111122223333}}:user/Username"
          },
          "Action": "sts:AssumeRole"
        }
    ]
}
```

------

#### Glue data transfer role
<a name="zero-etl-setting-up.glue-data-transfer-role"></a>

The Glue data transfer role is required for MySQL catalog operations and must have the following permissions.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "DataTransferRolePolicy",
            "Effect": "Allow",
            "Action": [
                "kms:GenerateDataKey",
                "kms:Decrypt",
                "glue:GetCatalog",
                "glue:GetDatabase"
            ],
            "Resource": [
                "*"
            ]
        }
    ]
}
```

------

The Glue data transfer role must have the following trust relationship.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": [
                    "glue.amazonaws.com",
                    "redshift.amazonaws.com"
                ]
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

------

## Step 3c: Create a target Amazon S3 Tables table bucket
<a name="s3tables-integration.setting-up"></a>

**Important**  
This is preview documentation for the Aurora PostgreSQL integration with Amazon S3 Tables. Before using this capability, review the Betas and Previews terms in the [AWS Service Terms](https://aws.amazon.com/service-terms/).

Before you create an Aurora PostgreSQL integration with Amazon S3 Tables, complete the earlier steps on this page to set up the source DB cluster. For the DB cluster parameters that the integration requires, see [Step 1: Create a custom DB cluster parameter group](#zero-etl.parameters).

On this page, you create the target table bucket, authorize the integration to use it, and turn on integration with AWS analytics services.

In the RDS console, you can create a table bucket while you create the integration. For a table bucket in the same account, the console also sets up the resource policy for you. For a table bucket in another account, or when you use the AWS CLI, create the table bucket and its resource policy as described on this page.

**Topics**
+ [Required permissions](#s3tables-integration.setting-up.permissions)
+ [Creating the table bucket and resource policy](#s3tables-integration.setting-up.bucket-policy)
+ [Turning on integration with AWS analytics services](#s3tables-integration.setting-up.analytics)
+ [Using a table bucket in another account](#s3tables-integration.setting-up.cross-account)
+ [Next steps](#s3tables-integration.setting-up.next)

### Required permissions
<a name="s3tables-integration.setting-up.permissions"></a>

To set up the target table bucket, you need the following permissions:
+ Permission to create a table bucket and attach a resource policy to it, for example `s3tables:CreateTableBucket`, `s3tables:PutTableBucketPolicy`, and `s3tables:GetTableBucketPolicy`.
+ If the source DB cluster uses a customer managed AWS Key Management Service (AWS KMS) key, permission to update its key policy. You need it to add the statements in [Customer managed key for the source DB cluster](s3tables-integration.security.md#s3tables-integration.security.cluster-key).
+ If the target table bucket uses SSE-KMS with a customer managed key, permission to update that key's policy. You need it to add the statements in [Customer managed key for the target table bucket](s3tables-integration.security.md#s3tables-integration.security.bucket-key).

For the permissions to create the integration, see [Required permissions](s3tables-integration.creating.md#s3tables-integration.creating.permissions).

### Creating the table bucket and resource policy
<a name="s3tables-integration.setting-up.bucket-policy"></a>

Create the target table bucket, and then attach a resource policy that allows the integration to create namespaces and tables, and to read and write table data. The integration reaches your table bucket through one service principal, `export.rds.amazonaws.com`. The policy has two statements for it, one for the table bucket and one for its tables:
+ The bucket statement lets the integration locate the table bucket and create namespaces and tables. The integration uses it when it first creates the namespace and table layout, and again when a data definition language (DDL) change requires a new table. For more information, see [Data organization for integrations with Amazon S3 Tables](s3tables-integration.data-organization.md) and [Schema changes for integrations with Amazon S3 Tables](s3tables-integration.schema-changes.md).
+ The table statement lets the integration read and write table data and metadata, and delete or rename a table when you drop or rename the source table. The integration uses it during a full sync, during ongoing replication, and when a DDL change alters a table.

Both statements use the `aws:SourceAccount` and `aws:SourceArn` condition keys, so the integration can access the table bucket only on behalf of your source DB cluster. Set `aws:SourceArn` to your source DB cluster's Amazon Resource Name (ARN). This is the same ARN that you pass to `create-integration` as `--source-arn`.

Grant only the actions shown.

**To create the table bucket and attach its resource policy**

1. Create the table bucket with the `create-table-bucket` command.  
**Example**  

   For Linux, macOS, or Unix:

   ```
   aws s3tables create-table-bucket \
     --name {{my-table-bucket}} \
     --region {{us-east-1}}
   ```

   For Windows:

   ```
   aws s3tables create-table-bucket ^
     --name {{my-table-bucket}} ^
     --region {{us-east-1}}
   ```

1. Create a file named `s3t-bucket-policy.json` that contains the resource policy.

   Replace the Region, bucket name, and cluster name with your own values. In the `Resource` ARNs, use the ID of the account that owns the table bucket. In `aws:SourceArn` and `aws:SourceAccount`, use the ID of the account that owns the source DB cluster. These are the same account unless the table bucket is in another account. To let several DB clusters in the source account share the table bucket, use `ArnLike` with `arn:aws:rds:{{us-east-1}}:{{111122223333}}:cluster:*`.

1. Attach the policy to the table bucket with the `put-table-bucket-policy` command.  
**Example**  

   For Linux, macOS, or Unix:

   ```
   aws s3tables put-table-bucket-policy \
     --table-bucket-arn arn:aws:s3tables:{{us-east-1}}:{{111122223333}}:bucket/{{my-table-bucket}} \
     --resource-policy file://s3t-bucket-policy.json
   ```

   For Windows:

   ```
   aws s3tables put-table-bucket-policy ^
     --table-bucket-arn arn:aws:s3tables:{{us-east-1}}:{{111122223333}}:bucket/{{my-table-bucket}} ^
     --resource-policy file://s3t-bucket-policy.json
   ```

1. Confirm the policy.

   ```
   aws s3tables get-table-bucket-policy --table-bucket-arn arn:aws:s3tables:{{us-east-1}}:{{111122223333}}:bucket/{{my-table-bucket}}
   ```

   The output contains the policy that you attached.

### Turning on integration with AWS analytics services
<a name="s3tables-integration.setting-up.analytics"></a>

Before an engine such as Amazon Athena can read the target tables, you integrate the table bucket with AWS analytics services. You turn this on once for each Region, with the Amazon S3 console or the AWS CLI. The per-table status queries and querying with Athena both depend on it. For more information, see [Per-table status](s3tables-integration.monitoring.md#s3tables-integration.monitoring.per-table-status) and [Querying with Amazon Athena](s3tables-integration.querying.md#s3tables-integration.querying.athena).

For instructions, see [Integrating Amazon S3 Tables with AWS analytics services](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-aws.html) in the *Amazon Simple Storage Service User Guide*.

### Using a table bucket in another account
<a name="s3tables-integration.setting-up.cross-account"></a>

The source DB cluster and the target table bucket can be in different AWS accounts if both are in the same AWS Region. In that case, the following requirements apply:
+ The source DB cluster must be in the account that calls `create-integration`.
+ In the table bucket owner's account, the bucket resource policy must grant the integration access, as described in [Creating the table bucket and resource policy](#s3tables-integration.setting-up.bucket-policy). It must also grant the identity that calls `create-integration` the table bucket permissions in [Required permissions](s3tables-integration.creating.md#s3tables-integration.creating.permissions). In this policy, `aws:SourceAccount` and `aws:SourceArn` name the source account, not the table bucket owner's account.
+ In the source account, the identity that calls `create-integration` needs an identity-based policy that allows `s3tables:GetTableBucket`, `s3tables:CreateNamespace`, and `s3tables:DeleteNamespace` on the table bucket ARN. Cross-account access needs both this identity-based policy and the bucket resource policy.

The following procedure uses `111122223333` for the account that owns the source DB cluster, and `444455556666` for the account that owns the table bucket.

**To set up a table bucket in another account**

1. In the table bucket owner's account (`444455556666`), create the table bucket and attach its resource policy, as described in [Creating the table bucket and resource policy](#s3tables-integration.setting-up.bucket-policy). In the `Resource` ARNs, use `444455556666`. In `aws:SourceAccount` and `aws:SourceArn`, use `111122223333`.

   The policy also grants the identity in `111122223333` that calls `create-integration` the table bucket permissions in [Required permissions](s3tables-integration.creating.md#s3tables-integration.creating.permissions).

1. If the table bucket uses SSE-KMS with a customer managed key, add the statements in [Customer managed key for the target table bucket](s3tables-integration.security.md#s3tables-integration.security.bucket-key) to that key's policy.

1. In the account that owns the table bucket, turn on integration with AWS analytics services, as described in [Turning on integration with AWS analytics services](#s3tables-integration.setting-up.analytics).

1. In the source account (`111122223333`), attach an identity-based policy to the identity that calls `create-integration`. The policy allows `s3tables:GetTableBucket`, `s3tables:CreateNamespace`, and `s3tables:DeleteNamespace` on `arn:aws:s3tables:{{us-east-1}}:{{444455556666}}:bucket/{{my-table-bucket}}`.

1. In the source account, create the integration. For `--target-arn`, use the ARN of the table bucket in the owner's account. The file `data-rules.json` contains your data rules. For examples, see [Data rules for integrations with Amazon S3 Tables](s3tables-integration.data-rules.md).  
**Example**  

   For Linux, macOS, or Unix:

   ```
   aws rds create-integration \
     --integration-name {{my-s3tables-integration}} \
     --source-arn arn:aws:rds:{{us-east-1}}:{{111122223333}}:cluster:{{my-source-cluster}} \
     --target-arn arn:aws:s3tables:{{us-east-1}}:{{444455556666}}:bucket/{{my-table-bucket}} \
     --data-rules file://data-rules.json
   ```

   For Windows:

   ```
   aws rds create-integration ^
     --integration-name {{my-s3tables-integration}} ^
     --source-arn arn:aws:rds:{{us-east-1}}:{{111122223333}}:cluster:{{my-source-cluster}} ^
     --target-arn arn:aws:s3tables:{{us-east-1}}:{{444455556666}}:bucket/{{my-table-bucket}} ^
     --data-rules file://data-rules.json
   ```

### Next steps
<a name="s3tables-integration.setting-up.next"></a>

After you set up the source DB cluster and the target table bucket, create the integration. For instructions, see [Creating integrations with Amazon S3 Tables](s3tables-integration.creating.md).

## Next steps
<a name="zero-etl.setup-next"></a>

With a source Aurora DB cluster and a target data warehouse, lakehouse, or Amazon S3 Tables table bucket, you can create the integration and replicate data. For instructions, see [Creating Aurora zero-ETL integrations with Amazon Redshift](zero-etl.creating.md), [Creating Aurora zero-ETL integrations with an Amazon SageMaker lakehouse](zero-etl.creating-smlh.md), or [Creating integrations with Amazon S3 Tables](s3tables-integration.creating.md).