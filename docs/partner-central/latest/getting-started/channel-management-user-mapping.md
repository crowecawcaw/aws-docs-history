

# Mapping AWS Identity and Access Management roles to a channel management user

This section explains how to map AWS Identity and Access Management roles to your channel management users in AWS Partner Central. This AWS Identity and Access Management role mapping is required to enable Partner Central users to access Partner Central Channel Management features. Mapping enables Partner Central Channel Management users to perform actions on the AWS account linked to AWS Partner Central. Selecting an AWS Identity and Access Management role to access AWS Partner Central Channel application programming interfaces by Partner Central users enables features such as channel program management account and relationship management.

Before mapping, you must first complete the following:
+ [Link your AWS Partner Central account to a Partner Central linked AWS account.](linking-apc-aws-marketplace.md)
+ [Create AWS Identity and Access Management roles in the AWS Partner Central linked AWS account.](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-custom.html)
+ While creating AWS Identity and Access Management roles, add the `AWSPartnerCentralChannelManagement` managed policy to the role to grant AWS Partner Central users permissions to perform channel management actions. For more information, refer to [Managed policies for AWS Partner Central users.](https://docs.aws.amazon.com/partner-central/latest/getting-started/managed-policies.html)
+ Add the following custom trust policy to the AWS Identity and Access Management roles, to allow AWS Partner Central to map the AWS Identity and Access Management roles.

  ```
  {
    "Version": "2012-10-17",
                  		 	 	 
    "Statement": [
      {
              "Effect": "Allow",
              "Principal": {
                  "Service": "partnercentral-account-management.amazonaws.com"
              },
              "Action": "sts:AssumeRole"
          }
    ]
  }
  ```

**To map an AWS Identity and Access Management role to a non-cloud admin Partner Central user**

1. Sign in to [AWS Partner Central](https://partnercentral.awspartner.com/APNLogin) as a user with the alliance lead or cloud admin role.

1. In the **AWS account linking** section of the AWS Partner Central homepage, choose **Manage Linked Account**.

1. On the **AWS account linking** page, select **Manage IAM roles** (the AWS Identity and Access Management roles).

1. In the non-cloud admin user section, select the partner users you wish to grant access, then choose **Map IAM role**.

1. Choose the AWS Identity and Access Management role created containing the above channel policy from the dropdown list.

1. Choose **Map role**.

**To unmap an AWS Identity and Access Management role from a non-cloud admin Partner Central user**

1. Complete steps 1 through 3 of the preceding procedure to open the roles page.

1. In the non-cloud admin user section, select the partner users you wish to revoke access, then choose **Unmap IAM role**.

1. Choose the AWS Identity and Access Management role from the dropdown list.

1. Choose **Unmap role**.

**Important**  
AWS Partner Central channel management features require AWS Identity and Access Management roles in both the Partner Central linked AWS account and your program management account. For the account requirements, see [Channel Management](channel-management.md).