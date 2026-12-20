

# Managing authorized users for seller verification

After KYC verification is complete, the AWS account root user has access to financial functions such as processing refunds, changing bank account details, and managing disbursement frequency options. However, as a security best practice, we strongly recommend that you do not use the root user for everyday tasks. The root user has unrestricted access to all resources in your account and its credentials should be safeguarded for only the tasks that require them. Instead, create administrative users with appropriate permissions for day-to-day operations. For more information, see [Root user best practices for your AWS account](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html).

Authorized users are people you nominate to manage your KYC and financial details, such as refunds, bank account details, and disbursement settings. Each authorized user completes their own verification, signed in with their own credentials, before they get access. Authorized users are subject to the same ongoing screening controls as the root account owner. Authorized user verification was previously called secondary user verification.

An authorized user is identified by how they sign in to AWS Marketplace, so they must sign in the same way each time to keep their verification:
+ If they sign in through IAM Identity Center, they're identified by their Identity Center user, whichever permission set they use.
+ If they sign in as an IAM user, they're identified by that IAM user.
+ If they sign in by assuming an IAM role, they're identified by the role name together with the role session name. Signing in with the same role but a different session name counts as a different person and needs its own verification.
+ If your company signs in through a federated identity provider, the provider usually sets the session name, often to your email address.

The AWS account root user can't be an authorized user.

**Note**  
Users are required to enable multi-factor authentication (MFA) to update disbursement information. For more information about MFA, see [Multi-Factor Authentication (MFA) for IAM](https://aws.amazon.com/iam/features/mfa/).

**To complete authorized user verification**

1. Ask the user to sign in to AWS Partner Central at [https://us-east-1.console.aws.amazon.com/partnercentral/home](https://us-east-1.console.aws.amazon.com/partnercentral/home) with their own credentials.

1. In the left navigation pane, under **Settings**, choose **Seller verification**.

1. In the **Governed jurisdictions** table, choose **EMEA**.

1. On the **EMEA KYC verification** page, choose the **Authorized user verification** tab, and then choose **Start verification**.

1. Under **Authorized user information**, enter the personal details.

1. Under **Residential address**, enter the address, choose the **Proof of address document type**, and upload a document dated within the last 180 days that shows the authorized user's name and residential address.

1. Under **Identity document**, upload a valid identity document. The identity document is required for verification.

1. Choose **Submit verification**.

The authorized user receives a confirmation that the verification was submitted for review. If the reviewer needs more information, the status shows **Action required**. Update the details, and then choose **Resubmit**. You can't update the verification of a verified authorized user.