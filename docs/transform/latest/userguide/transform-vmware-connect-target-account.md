

# Connect target AWS accounts and regions

Connect AWS Transform to your target AWS environment so the agent can deploy infrastructure, migrate networks, and rehost servers on your behalf. This involves three steps: select your migration type, provide your MAP agreement details (if applicable), and set up the connector. These settings apply across all migration stages, including network migration, landing zone, and server rehost.

## Step 1: Migration type selection
<a name="transform-vmware-cta-migration-type"></a>

AWS Transform supports both single-account and multi-account migrations. Choose the option that matches your target environment:
+ **Single-account migration** – All workloads migrate to one target AWS account. The connector target account and the target account are the same.
+ **Multi-account migration** – Migrate workloads across multiple accounts in your organization from a single workspace. The connector must be connected to the organization management account or a Delegated Administrator (DA) account registered for both AWS Transform MGN and CloudFormation StackSets.

## Step 2: MAP agreement
<a name="transform-vmware-cta-map-tag"></a>

If your migration is part of the **AWS Migration Acceleration Program (MAP 2.0)**, provide your Migration Program Engagement (MPE) ID. This is a 10-character code using uppercase letters and digits (for example, ABCDE12345). When you provide your MPE ID, the MAP tag is applied to all resources created across network migration, landing zone, and server rehost stages. The tag format is:
+ **Key:** `map-migrated` **Value:** `mig{{MPE_ID}}`

You must apply MAP tags to receive MAP credit. For more information about MAP, see [AWS Migration Acceleration Program](https://aws.amazon.com/migration-acceleration-program/).

## Step 3: Connector configuration
<a name="transform-vmware-cta-connector"></a>

You use the target account connector to connect your migration job to the AWS environment where your workloads reside after migration. Before you begin, verify that your target AWS account has the necessary permissions, quotas, and configurations to support your migrated infrastructure.

If you migrate to an AWS Local Zone or an Outpost, configure the connector to connect to the parent AWS Region of the Local Zone or Outpost.

When you approve the connector request, you grant AWS Transform permissions to:
+ Manage Amazon S3 bucket operations (read/write) for VMware migration, along with access to AWS Migration Hub and AWS Application Migration Service (MGN). This includes permissions for the following items, all restricted to resources within the target account that are tagged with `CreatedBy:AWSTransform` or `CreatedFor:AWSTransform`:
  + Manage migration waves.
  + Manage network configurations (Amazon EC2, VPC, Transit Gateway, Direct Connect, Load Balancers, Network Firewall).
  + Manage CloudFormation stack deployments.
  + Perform automated agent installations through Systems Manager.
+ Migrate your on-premises workloads to the target AWS account and Region by using the information stored in the discovery Region.
+ Provision and manage landing zone infrastructure in the target AWS account and Region. This includes permissions for the following items, restricted to resources that are tagged with `CreatedBy:AWSTransform` where applicable:
  + Perform Amazon S3 bucket operations (create, read, write, delete) for buckets that start with `transform-vmware-landing-zone-`.
  + Manage CloudFormation stack deployments and change sets for landing zone stacks.
  + Perform AWS Control Tower operations. You can manage landing zones, enable baselines, and enable controls.
  + Manage AWS Organizations. You can create and manage organizational units, create accounts, and move accounts.
  + Manage service control policies (SCPs) through AWS Control Tower.
  + Manage AWS Service Catalog provisioning artifacts.

**Note**  
Connector types might be updated when new features require permission changes. The current version for the target account connector type is 5. When you create a new connector, it uses the latest version.

Before you set up the connector, understand the account roles involved in your migration:


| Account | Description | 
| --- | --- | 
| AWS Transform account | Any member account in your AWS Organization where you set up AWS Transform. This is where your AWS Transform workspace runs. It does not need to be the management account. | 
| Connector target account | The account your AWS Transform connector is configured to. This depends on your migration type:<br />+  **Single-account migration** – Connect to the account you are migrating workloads to. The connector target account and the target account are the same. <br />+  **Multi-account migration** – Connect to the organization management account or a Delegated Administrator (DA) account. The DA account must be registered as delegated administrator for both MGN and CloudFormation StackSets in your AWS Organization. AWS Transform checks whether the connected account is the management account or a DA account and adjusts its behavior accordingly.  | 
| Target account | The AWS account where your workloads are migrated to. In a single-account migration, this is the same as the connector target account. In a multi-account migration, these are the individual member accounts receiving the migrated workloads. | 

### Using a delegated administrator account
<a name="transform-vmware-cta-delegated-admin"></a>

For multi-account migrations, you can also use a Delegated Administrator (DA) account instead of the organization management account. A DA account follows the principle of least privilege by limiting the scope of permissions required for migration operations.

**For building landing zone:**

To make an account a delegated administrator for AWS Organizations, save the following policy as `organizations-delegation-policy.json` and run the following command from the management account. Replace {{connector-account-id}} with the account that you intend to connect.

```json
{
  "Version": "2012-10-17", 		 	 	 
  "Statement": [
    {
      "Sid": "AllowAWSTransformOrganizationsRead",
      "Effect": "Allow",
      "Principal": {
        "AWS": "<connector-account-id>"
      },
      "Action": [
        "organizations:ListRoots",
        "organizations:DescribeOrganization",
        "organizations:DescribeAccount",
        "organizations:DescribeOrganizationalUnit",
        "organizations:DescribePolicy",
        "organizations:ListAccountsForParent",
        "organizations:ListOrganizationalUnitsForParent",
        "organizations:ListParents",
        "organizations:ListTagsForResource"
      ],
      "Resource": "*"
    }
  ]
}
```

```
aws organizations put-resource-policy --content file://organizations-delegation-policy.json
```

**Important**  
This command replaces any existing delegation policy. If your organization already has a delegation policy, add this statement to it instead. To view the current policy, run `aws organizations describe-resource-policy`.

#### For network and server migration using a delegated administrator
<a name="transform-vmware-cta-delegated-admin-migration"></a>

If your plan also includes network migration and server migration, and you use a DA account rather than the management account, you must also register the DA account as a delegated administrator for MGN and CloudFormation StackSets. Run the following commands from the management account. Replace {{DA-account-id}} with your DA account ID.

```
aws organizations register-delegated-administrator \
  --account-id <DA-account-id> \
  --service-principal mgn.amazonaws.com

aws organizations register-delegated-administrator \
  --account-id <DA-account-id> \
  --service-principal member.org.stacksets.cloudformation.amazonaws.com
```

**Note**  
You can enable trusted access for MGN and CloudFormation StackSets only from the management account. You can register up to five accounts as delegated administrators.

The key difference between the two options is:
+ **Management account** – Can enable trusted access for MGN and CloudFormation StackSets across the organization. AWS Transform calls CloudFormation StackSets APIs with `CallAs: SELF`.
+ **Delegated Administrator account** – Can manage MGN source servers, launch instances, and deploy CloudFormation StackSets across member accounts. AWS Transform calls CloudFormation StackSets APIs with `CallAs: DELEGATED_ADMIN`.

For more information, see [Delegated administrator for MGN](https://docs.aws.amazon.com/mgn/latest/ug/mgn-delegated-admin.html) in the *MGN User Guide*.

### IAM roles created during connector setup
<a name="transform-vmware-cta-iam-roles"></a>

During connector setup, AWS Transform creates the following IAM role in your target account:
+ `AWSTransform-Connector-role-` – Created when you set up the target account connector, in the management account or the delegated administrator account of your AWS Organization. This role allows AWS Transform to connect to your target account and act on your behalf to run migration operations.

AWS Transform attaches the following AWS managed policies to the connector role. The role has no inline policy.
+ [AWS managed policy: AWSTransformLandingZoneAgentPolicy](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSTransformLandingZoneAgentPolicy) – Grants permissions to build a landing zone, including account provisioning, organizational governance, and AWS Control Tower configuration.
+ [AWS managed policy: AWSTransformNetworkMigrationAgentPolicy](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSTransformNetworkMigrationAgentPolicy) – Grants permissions to deploy and configure network infrastructure, including VPCs, transit gateways, and route tables.
+ [AWS managed policy: AWSTransformServerMigrationAgentPolicy](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSTransformServerMigrationAgentPolicy) – Grants permissions to replicate, test, and cut over servers by using MGN.

AWS updates these policies when new features require permission changes, so the connector role receives the updates without any action from you. For the full list of permissions in each policy, see [AWS managed policies for AWS Transform](security-iam-awsmanpol.md).

### Target account connector setup
<a name="transform-vmware-cta-connector-setup"></a>

**Important**  
During connector setup, an Amazon S3 bucket is created in your target AWS account. This bucket won't enforce HTTPS-only access (`SecureTransport`) by default. If you want the bucket policy to include secure transport, you must update the policy yourself. For more information, see [Security best practices for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html).

**To use an existing target account connector**

1. In the **Job Plan** pane, expand **Choose target account**, and then choose **Create or select connectors**.

1. In the **Collaboration** tab, select an existing connector and then choose **Use connector**. If a connector is unavailable, its version isn't compatible with the job type you selected.
**Important**  
If you specify a connector with a target AWS Region that is different from the AWS Transform Region, AWS Transform will transfer your data across AWS Regions.

1. Choose **Continue**.

**To create a new connector**

1. In the **Job Plan** pane, expand **Connect target account**, and then choose **Create or select connectors**.

1. Specify the AWS account and AWS Region for your target, and then choose **Next**.
**Important**  
If the target AWS Region differs from the discovery AWS Region, AWS Transform will transfer your data across AWS Regions.

1. Choose whether to use Amazon S3 managed keys for encryption. If you specify your own KMS key, you can use the default key policy or a less permissive one. For information about creating a KMS key, see [Create a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html) in the *AWS Key Management Service Developer Guide*.

   AWS Transform uses the `kms:DescribeKey` permission to verify the key exists, and `kms:GenerateDataKey` and `kms:Decrypt` to encrypt and decrypt job data in the Amazon S3 bucket. For more information, see [Reducing the cost of SSE-KMS with Amazon S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html).

1. Choose **Continue**.

1. Copy the verification link, share it with an administrator of the target AWS account, and ask them to approve the connection request.

1. After the administrator approves the request, select the newly created connector from the list and choose **Use connector**.

1. Choose **Send to AWS Transform**.

If you plan to modify the AWS Transform MGN template to enable post-launch actions, add the following permission to the target connector role. This JSON policy statement grants the `iam:PassRole` permission for the post-launch actions role. You can find the role name in the **Collaboration** tab after the connector is created. For information about adding permissions to a role, see [Update permissions for a role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_update-role-permissions.html) in the *IAM User Guide*.

```json
{
      "Sid": "MGNPostLaunchActions",
      "Effect": "Allow",
      "Action": [
        "iam:PassRole"
      ],
      "Resource": "arn:aws:iam::{{target-account-ID}}:role/service-role/AWSApplicationMigrationLaunchInstanceWithSsmRole"
}
```

## Supported target Regions
<a name="transform-vmware-cta-supported-regions"></a>

A migration target region is the AWS Region where migrated resources are deployed, including landing zones, network infrastructure, and server rehosting. When you create the connector, specify a target AWS Region. You can use any of the following AWS Regions:
+ US East (N. Virginia)
+ US East (Ohio)
+ US West (N. California)
+ US West (Oregon)
+ AWS GovCloud (US-East)
+ AWS GovCloud (US-West)
+ Africa (Cape Town)
+ Asia Pacific (Hong Kong)
+ Asia Pacific (Taipei)
+ Asia Pacific (Mumbai)
+ Asia Pacific (Hyderabad)
+ Asia Pacific (Tokyo)
+ Asia Pacific (Seoul)
+ Asia Pacific (Osaka)
+ Asia Pacific (Singapore)
+ Asia Pacific (Sydney)
+ Asia Pacific (Jakarta)
+ Asia Pacific (Melbourne)
+ Asia Pacific (Malaysia)
+ Asia Pacific (New Zealand)
+ Asia Pacific (Thailand)
+ Canada (Central)
+ Canada West (Calgary)
+ Europe (Frankfurt)
+ Europe (Zurich)
+ Europe (Ireland)
+ Europe (London)
+ Europe (Paris)
+ Europe (Stockholm)
+ Europe (Milan)
+ Europe (Spain)
+ Israel (Tel Aviv)
+ Mexico (Central)
+ South America (São Paulo)

You can also [migrate servers](transform-vmware-migrate-servers.md#transform-vmware-ms-target-locations) to AWS Local Zones and AWS Outposts. In both cases, create the connector in the parent AWS Region of the Local Zone or Outpost.

**Important**  
If you specify a target AWS Region that differs from the AWS Transform AWS Region, some of your data is transferred across AWS Regions.  
Note that your server replication data goes directly from your source environment to your target account and Region.  
You can specify AWS GovCloud (US-East) and AWS GovCloud (US-West) as migration targets only when you use AWS Transform in the AWS GovCloud (US) partition. These Regions aren't available as targets for workspaces in commercial [AWS Regions](https://docs.aws.amazon.com/glossary/latest/reference/glos-chap.html#region).