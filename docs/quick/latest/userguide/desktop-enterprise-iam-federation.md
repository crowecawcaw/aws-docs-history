

# Setting up role-based sign-in for an IAM-federated account


|  | 
| --- |
|  Applies to:  Enterprise Edition  | 


|  | 
| --- |
|    Intended audience:  System administrators  | 

With this option, AWS Quick uses each user's ID token from your identity provider to assume an IAM role in your account, and issues the desktop session from that role. To also pass each user's identity to supported AWS services, configure trusted identity propagation on your OIDC identity provider in Step 6.

You don't need this setup if your account uses IAM Identity Center, or if your desktop connector uses **Use Quick's existing configured sign-in method**.

## Before you begin
<a name="desktop-enterprise-iam-federation-before"></a>

Create the OIDC application in your identity provider, as described on the page for your identity provider. Then confirm that the ID token's `email` claim exactly matches the user's email address in Quick (case-sensitive), that `email_verified` is `true`, and that `aud` equals the client ID. Note the **issuer URL**, exactly as it appears in the `iss` claim, and the **client ID**.

## Step 1: Create an IAM OIDC identity provider
<a name="desktop-enterprise-iam-federation-oidc-provider"></a>

1. In the IAM console for the account that owns Quick, choose **Identity providers**, and then choose **Add provider**.

1. For **Provider type**, choose **OpenID Connect**.

1. For **Provider URL**, enter the issuer URL. Keep `https://`, and don't add a trailing slash.

1. For **Audience**, enter the client ID, and then choose **Add provider**.

IAM allows one provider for each issuer. If one already exists, add the client ID to its **Audiences** instead of creating a second provider. For more information, see [Create an OpenID Connect (OIDC) identity provider in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) in the *IAM User Guide*.

## Step 2: Create the IAM role
<a name="desktop-enterprise-iam-federation-role"></a>

1. In the IAM console, choose **Roles**, **Create role**, and then **Web identity**.

1. Choose the provider from Step 1 and your client ID as the audience. Don't add a managed policy.

1. Name the role, check that its trust policy matches the following example, and create it.

1. Add the permissions policy that follows as an inline policy.

**Trust policy.** `<issuer-host-and-path>` is the issuer URL without `https://`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "OidcFederation",
      "Effect": "Allow",
      "Principal": { "Federated": "arn:aws:iam::<account-id>:oidc-provider/<issuer-host-and-path>" },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": { "StringEquals": { "<issuer-host-and-path>:aud": "<client-id>" } }
    }
  ]
}
```

**Permissions policy.**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "sts",
      "Effect": "Allow",
      "Action": ["sts:SetContext", "sts:AssumeRole", "sts:TagSession"],
      "Resource": "arn:aws:iam::<account-id>:role/<role-path-and-name>"
    },
    {
      "Sid": "signin",
      "Effect": "Allow",
      "Action": ["signin:CreateOAuth2Token"],
      "Resource": ["arn:aws:signin:*:<account-id>:*", "arn:aws:signin:::console/*"]
    }
  ]
}
```

If your account uses a customer managed AWS Key Management Service (AWS KMS) key for Quick, add the following statement to the permissions policy. Keep `StringLike`. With `StringEquals`, the `*` is treated as a literal character and never matches.

```json
{
  "Sid": "kms",
  "Effect": "Allow",
  "Action": ["kms:Decrypt"],
  "Resource": ["arn:aws:kms:<region>:<account-id>:key/<key-id>"],
  "Condition": {
    "StringLike": {
      "kms:ViaService": "quicksight.*.amazonaws.com",
      "kms:EncryptionContext:aws:quicksight:arn": "arn:aws:quicksight:*:<account-id>:access-control-application/*"
    }
  }
}
```

If you reuse an existing `AWSQuickSightInboundAccess` role, add only the `OidcFederation` statement to its trust policy, and keep the existing `quicksight.amazonaws.com` statement.

## Step 3: Test the role
<a name="desktop-enterprise-iam-federation-test"></a>

Get an ID token for a test user from your identity provider, and then run the following command. The command doesn't need AWS credentials.

```bash
aws sts assume-role-with-web-identity \
  --role-arn arn:aws:iam::<account-id>:role/<role-name> \
  --role-session-name desktop-check \
  --web-identity-token file://id_token.txt
```
+ **Credentials returned:** Steps 1 and 2 are correct.
+ **`InvalidIdentityToken`:** the provider URL doesn't match the token's `iss` claim, or the client ID isn't in the provider's audiences.
+ **`AccessDenied` or `IDPRejectedClaim`:** the trust policy doesn't name the provider, or its `aud` condition doesn't match.

## Step 4: Add the role to the desktop connector
<a name="desktop-enterprise-iam-federation-connector"></a>

In the AWS Quick console, go to **Inbound connectors** > **Quick Desktop** > **Add desktop connector**, and choose **Configure Identity Provider**. Enter the client ID, the OIDC endpoints, and the role ARN from Step 2.

## Step 5: Sign in
<a name="desktop-enterprise-iam-federation-sign-in"></a>

Open AWS Quick on desktop, and choose **Continue with SSO**. The first time, the browser needs an active Quick web session. If sign-in fails, note the time in UTC, export diagnostics (**Settings** > **Advanced** > **Export logs**), and send both to AWS Support.

## Step 6 (recommended): Configure trusted identity propagation
<a name="desktop-enterprise-iam-federation-tip"></a>

Without trusted identity propagation, every user's desktop session uses only the shared IAM role, so AWS services can't tell users apart, and data sources and knowledge bases that have trusted identity propagation turned on don't work. You configure it on the OIDC identity provider from Step 1. You don't change the role.

1. In the IAM console, choose **Identity providers**, choose the provider from Step 1, and then choose the **Identity propagation** tab. Choose **Configure**.

1. For **Start from a template**, choose your identity provider's template, or **Custom**.

1. For **Subject**, choose a claim whose value is stable and unique to each user. Use the same value that you use as the Subject for web sign-in. The claim must be in every token. Otherwise, federation fails with `InvalidIdentityToken`. AWS CloudTrail records the Subject, so review the Subject guidance in [Step 6 (recommended): Configure trusted identity propagation](external-identity-providers-setting-up-saml.md#external-identity-providers-tip).

1. For **Subject type**, keep **Include in the session context** selected, and choose **user**.

1. Leave **Runtime claims mapping** empty, unless a service you use needs it.

1. Choose **Configure**, and confirm that **Propagation status** reads **Configured**.

Then turn on trusted identity propagation for each data source or knowledge base, and verify in AWS CloudTrail, as described in [Step 6 (recommended): Configure trusted identity propagation](external-identity-providers-setting-up-saml.md#external-identity-providers-tip). For more information, see [Configure TIP for an OIDC provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_federation_configure_oidc.html) in the *IAM User Guide*.

**Note**  
Web and desktop sign in through different identity providers, so the same person has a different `Issuer` on each. Include both issuers in your IAM policies.