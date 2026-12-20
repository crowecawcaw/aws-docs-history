

# Configuring IAM Identity Center for AWS Quick

With IAM Identity Center, people sign in to AWS Quick with the workforce identities that you create or connect in IAM Identity Center. You manage their access across your AWS accounts and applications in one place. We recommend IAM Identity Center for new accounts. Set up IAM Identity Center before you sign up, because you can't change the identity method after you create your Quick account.

Before you integrate your AWS Quick account with IAM Identity Center, set up IAM Identity Center in your AWS account. If you haven't set up IAM Identity Center in your AWS organization, see [Getting started](https://docs.aws.amazon.com/singlesignon/latest/userguide/getting-started.html) in the *AWS IAM Identity Center User Guide*.

If your organization uses an external identity provider, such as Okta or Microsoft Entra ID, connect it to IAM Identity Center as the identity source before you sign up for Quick. For the steps for each identity provider, see [IAM Identity Center identity source tutorials](https://docs.aws.amazon.com/singlesignon/latest/userguide/tutorials.html) in the *AWS IAM Identity Center User Guide*. For the full list, see [Supported identity providers](https://docs.aws.amazon.com/singlesignon/latest/userguide/supported-idps.html).

When you add a group to a Quick role, its members get access to Quick only. Assigning the Quick application doesn't give them access to your AWS account.

## Configure your AWS Quick account with IAM Identity Center
<a name="sec-identity-management-identity-center"></a>

IAM Identity Center helps you securely create or configure your existing workforce identities and manage their access across AWS accounts and applications. IAM Identity Center is the recommended approach for workforce authentication and authorization on AWS for organizations of any size and type. To learn more about IAM Identity Center, see [AWS IAM Identity Center](https://aws.amazon.com/iam/identity-center/).

Configure AWS Quick and IAM Identity Center so that you can sign up for a new AWS Quick account with an IAM Identity Center configured identity source. With IAM Identity Center, you can configure your external identity provider as an identity source. You can also use IAM Identity Center as an identity store if you don't want to use a third-party identity provider with AWS Quick. Identity methods can't be changed after your account is created.

When you integrate your AWS Quick account with IAM Identity Center, AWS Quick account administrators can create a new AWS Quick account that automatically has the identity provider's groups available. This simplifies asset sharing at scale in AWS Quick.

For more information about signing up for a AWS Quick account with IAM Identity Center, see [Signing up through the AWS Console](signing-up.md).

With IAM Identity Center, you can also pass each signed-in user's identity to supported AWS services, so those services can apply that user's own permissions and record the user in AWS CloudTrail. For more information, see [Trusted identity propagation in AWS Quick](trusted-identity-propagation.md).

### Set up AWS Quick with IAM Identity Center multi-Region
<a name="idc-multi-region"></a>

You can create an AWS Quick Enterprise subscription in a supported AWS Region that is configured as an additional Region for your IAM Identity Center instance. When you call `CreateAccountSubscription` against a target Region endpoint, that Region becomes the capacity Region for your Quick default namespace.

This procedure applies only to the IAM Identity Center authentication method. It does not create a second Quick subscription or replicate an existing one. Each AWS account supports one Quick account subscription.

#### Region concepts
<a name="idc-multi-region-concepts"></a>

The following Region types are relevant to this procedure:
+ **IAM Identity Center primary Region** – The Region where your IAM Identity Center instance was originally created.
+ **IAM Identity Center additional Region** – A Region to which your IAM Identity Center instance is replicated and active.
+ **Quick capacity Region** – The Region where your Quick default namespace is provisioned. This is determined by the endpoint Region where you call `CreateAccountSubscription`.

#### Prerequisites
<a name="idc-multi-region-prereqs"></a>

For detailed instructions, see [Multi-Region IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/multi-region-iam-identity-center.html) and [Replicate to an additional Region](https://docs.aws.amazon.com/singlesignon/latest/userguide/replicate-to-additional-region.html) in the *AWS IAM Identity Center User Guide*.

Before you create your Quick subscription in an additional Region, complete the following steps in the order shown:

1. Configure a multi-Region customer managed KMS key for your IAM Identity Center instance in the primary Region.

1. Create a replica of the customer managed KMS key in the target Region.

   Make sure that the key policy includes the `AllowOrgPrincipalsViaIdentityCenterAndIdentityStore` and `AllowManagedApps` statements from the [Baseline KMS key policy](https://docs.aws.amazon.com/singlesignon/latest/userguide/baseline-KMS-key-policy.html) in the *AWS IAM Identity Center User Guide*. Use the same key policy on the primary key and on the replica key in the target Region. Each replica key has its own key policy. AWS KMS doesn't synchronize key policy changes from the primary key to its replicas.

1. Add the target Region to IAM Identity Center and wait until the Region status is `ACTIVE`.

1. If your organization uses an external identity provider, add the target Region's Assertion Consumer Service (ACS) URL to your identity provider configuration. For more information, see [Multi-Region workforce access](https://docs.aws.amazon.com/singlesignon/latest/userguide/multi-region-workforce-access.html) in the *AWS IAM Identity Center User Guide*.

1. Confirm that the target Region is a supported Quick signup Region. For a list of supported Regions, see [URLs, endpoints, and IP addresses](regions-and-ip-ranges.md#regions-qs).

#### To create a subscription in an additional Region
<a name="idc-multi-region-create"></a>

Use the AWS Command Line Interface or an AWS SDK to create an AWS Quick Enterprise subscription in the target Region.

**To create the subscription (AWS CLI)**

1. Configure the AWS CLI to use the target Region. The configured Region determines the `CreateAccountSubscription` endpoint.

1. Run the following command. Replace the placeholder values with your own.

   ```bash
   aws quicksight create-account-subscription \
       --aws-account-id <ACCOUNT_ID> \
       --account-name "<ACCOUNT_NAME>" \
       --notification-email <EMAIL> \
       --edition ENTERPRISE \
       --authentication-method IAM_IDENTITY_CENTER \
       --iam-identity-center-instance-arn <IDC_INSTANCE_ARN> \
       --admin-group "<ADMIN_GROUP_NAME>" \
       --region <TARGET_REGION>
   ```

   The following list describes the required and recommended parameters:
   + `--aws-account-id` – Your 12-digit AWS account ID.
   + `--account-name` – A name for the Quick account.
   + `--notification-email` – The email address for service notifications.
   + `--edition ENTERPRISE` – IAM Identity Center authentication requires Enterprise edition.
   + `--authentication-method IAM_IDENTITY_CENTER` – Specifies IAM Identity Center as the authentication method.
   + `--iam-identity-center-instance-arn` – The ARN of your IAM Identity Center instance.
   + `--admin-group` or `--admin-pro-group` – The name of the IAM Identity Center group to assign as Quick administrators.
   + `--region` – The target Region for the Quick capacity Region. This must be an active IAM Identity Center additional Region and a supported Quick signup Region.

#### Verify the subscription
<a name="idc-multi-region-verify"></a>

After the command completes, confirm that the subscription exists and is active.

**To verify the subscription (AWS CLI)**

1. Run the following command to check the account status:

   ```bash
   aws quicksight describe-account-subscription \
       --aws-account-id <ACCOUNT_ID> \
       --region <TARGET_REGION>
   ```

   Confirm that `AccountSubscriptionStatus` is `ACCOUNT_CREATED`.

1. Run the following command to verify the namespace and capacity Region:

   ```bash
   aws quicksight list-namespaces \
       --aws-account-id <ACCOUNT_ID> \
       --region <TARGET_REGION>
   ```

   Confirm that `CreationStatus` is `CREATED` and that `CapacityRegion` matches the target Region.

#### Considerations
<a name="idc-multi-region-considerations"></a>

Review the following considerations:
+ You must use AWS Quick Enterprise edition for IAM Identity Center authentication.
+ You must specify either `--admin-group` or `--admin-pro-group` when you use IAM Identity Center authentication.
+ You must choose a target Region that is both an active IAM Identity Center additional Region and a supported Quick signup Region.
+ You can create only one Quick account subscription for each AWS account. If your account already has a subscription, `CreateAccountSubscription` returns a resource-exists error.
+ You cannot change the authentication method after the Quick account is created.

### Considerations
<a name="idc-considerations"></a>

**Irreversible actions**  
The following actions permanently prevent all users from signing in to your AWS Quick account. You cannot undo these actions.
+ Disabling or deleting the AWS Quick application in the IAM Identity Center console. If you want to delete your AWS Quick account, see [Deleting your AWS Quick subscription and closing your account](managing-account-settings.md#closing-account).
+ Migrating the AWS Quick account that contains your IAM Identity Center configuration to an AWS Organization that does not contain the IAM Identity Center instance that your AWS Quick account is configured to.
+ Deleting the IAM Identity Center instance that is configured to your AWS Quick account.
+ Editing IAM Identity Center application attributes, for example the **requires assignment** attribute.