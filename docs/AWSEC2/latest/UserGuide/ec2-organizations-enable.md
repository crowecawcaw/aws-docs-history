

# Set up the Amazon EC2 integration with AWS Organizations

The Amazon EC2 integration with AWS Organizations lets Amazon EC2 read the structure of your organization so that it can record the organization path on the AMIs that your accounts create. For more information, see [Organization path on AMIs](ami-organization-path.md). You enable trusted access one time for your organization, and then turn on the integration, with the `image-organization-path-stamping` feature, in each AWS Region where your accounts create AMIs.

<a name="ec2-organizations"></a>

**Concepts**
+ **Management account** – The account that owns the organization. You turn on the Amazon EC2 integration from the management account. For more information, see [Terminology and concepts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_getting-started_concepts.html) in the *AWS Organizations User Guide*.
+ **Delegated administrator** – A member account that the management account authorizes to manage image organization path stamping on its behalf. The management account or the delegated administrator can enable, disable, and check the feature. For more information, see [Delegated administrator for AWS services that work with AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_delegated_admin.html) in the *AWS Organizations User Guide*.
+ **Trusted access** – Access that you grant in AWS Organizations so that Amazon EC2 can read the structure of your organization. For more information, see [Using AWS Organizations with other AWS services](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_services.html) in the *AWS Organizations User Guide*. This integration uses the service principal `organizations.ec2.amazonaws.com`. Amazon EC2 features that integrate with AWS Organizations separately, such as Amazon VPC IP Address Manager (IPAM) and Capacity Manager, use their own service principals. For those, see the documentation for each feature.
+ **Service-linked role** – The role `AWSServiceRoleForEC2Organizations`, created in your management account when you turn on the integration, that lets Amazon EC2 read your organization's structure. For more information, see [Using service-linked roles for the Amazon EC2 integration with AWS Organizations](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-service-linked-roles-ec2-organizations.html).
+ **Feature** – The name by which the Amazon EC2 organization operations identify image organization path stamping: `image-organization-path-stamping`. You enable it per AWS Region.

## Turn on the integration
<a name="ec2-organizations-turn-on"></a>

**Required permissions**  
The IAM principal that calls [EnableAwsOrganizationsManagement](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_EnableAwsOrganizationsManagement.html) in the management account needs permission to call it and to create the `AWSServiceRoleForEC2Organizations` service-linked role. `EnableAwsOrganizationsManagement` creates the role by using the caller's credentials, so the call fails if the caller can't create it. The following example policy grants these permissions. Enabling trusted access (step 1) requires AWS Organizations permissions, which are described in the *AWS Organizations User Guide*.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ec2:EnableAwsOrganizationsManagement",
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "iam:CreateServiceLinkedRole",
            "Resource": "arn:aws:iam::*:role/aws-service-role/organizations.ec2.amazonaws.com/AWSServiceRoleForEC2Organizations",
            "Condition": {
                "StringEquals": {
                    "iam:AWSServiceName": "organizations.ec2.amazonaws.com"
                }
            }
        }
    ]
}
```

You turn on the integration from your organization's management account, in two steps:

1. Enable trusted access for Amazon EC2 in AWS Organizations, using the service principal `organizations.ec2.amazonaws.com`. You do this one time for your organization. For more information, see [Using AWS Organizations with other AWS services](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_services.html) in the *AWS Organizations User Guide*.

1. Call the Amazon EC2 `EnableAwsOrganizationsManagement` operation with the `image-organization-path-stamping` feature in each AWS Region where your accounts create AMIs. This call creates the service-linked role `AWSServiceRoleForEC2Organizations` in the management account if it doesn't exist yet. You don't need to enable the feature separately in that Region.

Enabling trusted access alone (step 1) is not sufficient. The `EnableAwsOrganizationsManagement` call in step 2 is what completes onboarding in a Region.

------
#### [ AWS CLI ]

**Step 1: Enable trusted access**  
Use the [enable-aws-service-access](https://docs.aws.amazon.com/cli/latest/reference/organizations/enable-aws-service-access.html) command.

```bash
aws organizations enable-aws-service-access \
    --service-principal organizations.ec2.amazonaws.com
```

**Step 2: Turn on the integration in Amazon EC2**  
Use the [enable-aws-organizations-management](https://docs.aws.amazon.com/cli/latest/reference/ec2/enable-aws-organizations-management.html) command, enabling the feature in the same call.

```bash
aws ec2 enable-aws-organizations-management \
    --features image-organization-path-stamping
```

------
#### [ PowerShell ]

**Step 1: Enable trusted access**  
Use the [Enable-ORGAWSServiceAccess](https://docs.aws.amazon.com/powershell/latest/reference/items/Enable-ORGAWSServiceAccess.html) cmdlet.

```powershell
Enable-ORGAWSServiceAccess -ServicePrincipal organizations.ec2.amazonaws.com
```

**Step 2: Turn on the integration in Amazon EC2**  
Use the [Enable-EC2AwsOrganizationsManagement](https://docs.aws.amazon.com/powershell/latest/reference/items/Enable-EC2AwsOrganizationsManagement.html) cmdlet, enabling the feature in the same call.

```powershell
Enable-EC2AwsOrganizationsManagement -Feature image-organization-path-stamping
```

------

## Manage image organization path stamping
<a name="ec2-organizations-manage-features"></a>

You enable image organization path stamping in a Region when you pass the `image-organization-path-stamping` feature to `EnableAwsOrganizationsManagement`. Use the following operations to enable the feature in a Region where you turned on the integration without it, to disable it, or to check its state. The state is per AWS Region. The management account or the delegated administrator can enable, disable, and check the feature. A member account that calls these operations receives an `OperationNotPermitted` error.

------
#### [ AWS CLI ]

**To enable image organization path stamping**  
Use the [enable-aws-organizations-feature](https://docs.aws.amazon.com/cli/latest/reference/ec2/enable-aws-organizations-feature.html) command.

```bash
aws ec2 enable-aws-organizations-feature \
    --feature image-organization-path-stamping
```

**To disable image organization path stamping**  
Use the [disable-aws-organizations-feature](https://docs.aws.amazon.com/cli/latest/reference/ec2/disable-aws-organizations-feature.html) command.

```bash
aws ec2 disable-aws-organizations-feature \
    --feature image-organization-path-stamping
```

**To check whether image organization path stamping is enabled**  
Use the [get-aws-organizations-feature-state](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-aws-organizations-feature-state.html) command.

```bash
aws ec2 get-aws-organizations-feature-state \
    --feature image-organization-path-stamping
```

The following is example output.

```json
{
    "Feature": "image-organization-path-stamping",
    "State": "enabled"
}
```

------
#### [ PowerShell ]

**To enable image organization path stamping**  
Use the [Enable-EC2AwsOrganizationsFeature](https://docs.aws.amazon.com/powershell/latest/reference/items/Enable-EC2AwsOrganizationsFeature.html) cmdlet.

```powershell
Enable-EC2AwsOrganizationsFeature -Feature image-organization-path-stamping
```

**To disable image organization path stamping**  
Use the [Disable-EC2AwsOrganizationsFeature](https://docs.aws.amazon.com/powershell/latest/reference/items/Disable-EC2AwsOrganizationsFeature.html) cmdlet.

```powershell
Disable-EC2AwsOrganizationsFeature -Feature image-organization-path-stamping
```

**To check whether image organization path stamping is enabled**  
Use the [Get-EC2AwsOrganizationsFeatureState](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-EC2AwsOrganizationsFeatureState.html) cmdlet.

```powershell
Get-EC2AwsOrganizationsFeatureState -Feature image-organization-path-stamping
```

------

## Turn off the integration
<a name="ec2-organizations-disable"></a>

Before you turn off the integration, disable the `image-organization-path-stamping` feature. While the feature is enabled, [DisableAwsOrganizationsManagement](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DisableAwsOrganizationsManagement.html) returns an `OperationNotPermitted` error. For more information, see [Manage image organization path stamping](#ec2-organizations-manage-features).

Disabling the feature stops Amazon EC2 from stamping new AMIs. Amazon EC2 keeps the organization path on existing AMIs and does not remove or backfill it. Disabling trusted access for Amazon EC2 in AWS Organizations also turns off the integration.

------
#### [ AWS CLI ]

**To turn off the integration**  
Use the [disable-aws-organizations-management](https://docs.aws.amazon.com/cli/latest/reference/ec2/disable-aws-organizations-management.html) command.

```bash
aws ec2 disable-aws-organizations-management
```

------
#### [ PowerShell ]

**To turn off the integration**  
Use the [Disable-EC2AwsOrganizationsManagement](https://docs.aws.amazon.com/powershell/latest/reference/items/Disable-EC2AwsOrganizationsManagement.html) cmdlet.

```powershell
Disable-EC2AwsOrganizationsManagement
```

------

## Troubleshooting
<a name="ec2-organizations-troubleshooting"></a>

The organization operations can return the following errors.


**Organization operation errors**  

| Error | Description | 
| --- | --- | 
| OrganizationsNotInUse | The account isn't a member of an organization in AWS Organizations. | 
| OrganizationTrustedAccessNotEnabled | Trusted access for organizations.ec2.amazonaws.com isn't enabled in AWS Organizations, or the integration isn't turned on. Complete the steps in [Turn on the integration](#ec2-organizations-turn-on). | 
| OperationNotPermitted | The caller isn't permitted to perform the operation. Turning the integration on or off requires the management account; feature operations require the management account or the delegated administrator. Try again with the management account or a delegated administrator. Turning off the integration also fails while the feature is enabled; disable the feature first. | 
| InvalidParameterValue | A parameter value is invalid, such as an unrecognized feature name. Check your input values for errors. | 