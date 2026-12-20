

# Signing up through the AWS Console

**Note**  
This section covers signing up for AWS Quick through the AWS Management Console for organizations that already use AWS. If you want to sign up without an AWS account, see [Signing up at aws.com/quick](https://docs.aws.amazon.com/quicksuite/latest/userguide/standalone-signup.html) for a faster setup process using email or social login. For a comparison of features available with each account type, see [Pricing and availability](https://docs.aws.amazon.com/quicksuite/latest/userguide/what-is.html#pricing).

When you first sign up for AWS Quick, you get a free trial subscription for twenty-five users for 30 days. During the process of signing up, you may set options for your identity provider.

Before you begin, make sure that you can connect to an existing AWS account. If you don't have an AWS account, see [Complete initial configuration tasks](https://docs.aws.amazon.com/quicksuite/latest/userguide/setting-up). The person who signs up for Quick needs to have the correct AWS Identity and Access Management (IAM) permissions. For more information, see [IAM policy examples for Quick](https://docs.aws.amazon.com/quicksight/latest/user/iam-policy-examples.html). 

To test your permissions, you can use the IAM policy simulator; for more information, see [Testing IAM policies with the IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html). Also, check whether your AWS account is part of an organization based on the AWS Organizations service. If so and you sign in as an IAM user, make sure that you didn't inherit any IAM permissions that deny access to the required permissions. For more information on Organizations, see [What is AWS Organizations?](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)

**Note**  
Your data is encrypted by default using AWS-managed keys. Admins can adjust settings for custom encryption in the admin portal after signing up.

## Before you sign up
<a name="signing-up-before-you-begin"></a>

You choose your identity method when you sign up, and you can't change it after you create the account. To switch methods later, you must delete the account and sign up again. Before you start, complete the following:
+ Choose your identity method. We recommend AWS IAM Identity Center for new accounts. For the differences between the methods, see [Choosing an identity method in AWS Quick](choosing-an-identity-method.md).
+ If you use IAM Identity Center, set it up first. If your organization uses an external identity provider, such as Okta or Microsoft Entra ID, connect it to IAM Identity Center as the identity source before you sign up. For the steps for each identity provider, see [IAM Identity Center identity source tutorials](https://docs.aws.amazon.com/singlesignon/latest/userguide/tutorials.html) in the *AWS IAM Identity Center User Guide*. Quick is created in the AWS Region of your IAM Identity Center instance.
+ Create the groups that you will map to Quick roles, in IAM Identity Center or in your identity provider. During sign-up, you must add at least one group to the Admin Pro (Enterprise) or Admin role. For the roles, see [User roles and subscription types in AWS Quick](user-roles-and-subscription-types.md).

**To subscribe to Quick**

1. Sign in to your AWS account and open Quick from the AWS Management Console. You can find it under **Analytics** or by searching for *Quick*.

   Your AWS account number is displayed for verification purposes. 

1. Enter a unique account name for Quick.
   + Enter a notification email address for the Quick account owner or group. This email address receives service and usage notifications.

1. Choose the AWS Region that you want to use for your initial data storage capacity, called SPICE.

1. Choose the identity method that you planned for. You can't change it after you create the account.
   + **IAM Identity Center** – People sign in with the identities in IAM Identity Center, including those from a connected identity provider. Choose the IAM Identity Center application name, and then add your groups to the Quick roles. For setup, see [Configuring IAM Identity Center for AWS Quick](configuring-iam-identity-center.md).
   + **Password-based or Single-Sign On** – You manage users in Quick, or federate users through SAML or OpenID Connect with IAM federation. For setup, see [Configuring IAM federation for AWS Quick](configuring-iam-federation.md) and [Managing access for AWS Quick and IAM users](managing-access-for-aws-quick-and-iam-users.md).
   + **Single-Sign On Only** – Only users who federate through SAML or OpenID Connect with IAM federation can sign in. For setup, see [Configuring IAM federation for AWS Quick](configuring-iam-federation.md).
   + **Active Directory** – People sign in with their Active Directory credentials. For setup, see [Connecting Microsoft Active Directory to AWS Quick](connecting-microsoft-active-directory.md).

1. Review the choices that you made, then choose **Create account**.

1. Upon completion, your Quick account is created. To open Quick, choose **Go to Quick**.