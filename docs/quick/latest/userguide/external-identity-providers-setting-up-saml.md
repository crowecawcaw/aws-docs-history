

# Setting up IdP federation using IAM and AWS Quick


|  | 
| --- |
|    Applies to: Enterprise Edition and Standard Edition  | 


|  | 
| --- |
|    Intended audience:  System administrators  | 

**Note**  
IAM identity federation doesn't support syncing identity provider groups with AWS Quick.

You can use an AWS Identity and Access Management (IAM) role and a relay state URL to configure an identity provider (IdP) that is compliant with SAML 2.0. The role grants users permissions to access AWS Quick. The relay state is the portal that the user is forwarded to, after successful authentication by AWS.

**Topics**
+ [Prerequisites](#external-identity-providers-setting-up-prerequisites)
+ [Step 1: Create a SAML provider in AWS](#external-identity-providers-create-saml-provider)
+ [Step 2: Configure permissions in AWS for your federated users](#external-identity-providers-grantperms)
+ [Step 3: Configure the SAML IdP](#external-identity-providers-config-idp)
+ [Step 4: Create assertions for the SAML authentication response](#external-identity-providers-create-assertions)
+ [Step 5: Configure the relay state of your federation](#external-identity-providers-relay-state)
+ [Step 6 (recommended): Configure trusted identity propagation](#external-identity-providers-tip)
+ [Considerations for trusted identity propagation](#external-identity-providers-tip-considerations)
+ [Troubleshooting trusted identity propagation](#external-identity-providers-tip-troubleshooting)

## Prerequisites
<a name="external-identity-providers-setting-up-prerequisites"></a>

Before configuring your SAML 2.0 connection, do the following:
+ Configure your IdP to establish a trust relationship with AWS: 
  + Inside your organization's network, configure your identity store, such as Windows Active Directory, to work with a SAML-based IdP. SAML-based IdPs include Active Directory Federation Services, Shibboleth, and so on.
  + Using your IdP, generate a metadata document that describes your organization as an identity provider.
  + Set up SAML 2.0 authentication, using the same steps as for the AWS Management Console. When this process is complete, you can configure your relay state to match the relay state of Quick. For more information, see [Configure the relay state of your federation](https://docs.aws.amazon.com/quicksight/latest/user/external-identity-providers-setting-up-saml.html#external-identity-providers-relay-state).
+ Create an AWS Quick account and note the name to use when you configure your IAM policy and IdP. For more information on creating an AWS Quick account, see [Signing up for an AWS Quick subscription](https://docs.aws.amazon.com/quicksight/latest/user/signing-up.html).
+ If you plan to use trusted identity propagation and a VPC endpoint policy for AWS Security Token Service (AWS STS) uses an Allow list, make sure that it allows both `sts:SetContext` and `sts:AssumeRoleWithSAML`. Otherwise, users can't sign in after you turn on trusted identity propagation. For more information, see [Control TIP for IAM federation with IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_federation_policies.html) in the *IAM User Guide*.

After you create the setup to federate to the AWS Management Console as outlined in the tutorial, you can edit the relay state provided in the tutorial. You do so with the relay state of AWS Quick, described in step 5 following. 

For more information, see the following resources:
+ [Integrating Third-Party SAML Solution Providers with AWS](https://docs.aws.amazon.com/singlesignon/latest/userguide/) in the *IAM User Guide*.
+  [Troubleshooting SAML 2.0 federation with AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_saml.html), also in the *IAM User Guide*.
+ [Setting up trust between ADFS and AWS and using Active Directory credentials to connect to Amazon Athena with ODBC driver](https://aws.amazon.com/blogs/big-data/setting-up-trust-between-adfs-and-aws-and-using-active-directory-credentials-to-connect-to-amazon-athena-with-odbc-driver/) – This walkthrough article is helpful, although you don't need to set up Athena in order to use AWS Quick.

## Step 1: Create a SAML provider in AWS
<a name="external-identity-providers-create-saml-provider"></a>

Your SAML identity provider defines your organization's IdP to AWS. It does so by using the metadata document that you previously generated using your IdP. 

**To create a SAML provider in AWS**

1. Sign in to the AWS Management Console and open the IAM console at [https://console.aws.amazon.com/iam/](https://console.aws.amazon.com/iam/).

1. Create a new SAML provider, which is an entity in IAM that holds information about your organization's identity provider. For more information, see [Creating SAML Identity Providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_saml.html) in the *IAM User Guide*. 

1. As part of this process, upload the metadata document produced by the IdP software in your organization noted in the previous section. 

## Step 2: Configure permissions in AWS for your federated users
<a name="external-identity-providers-grantperms"></a>

Next, create an IAM role that establishes a trust relationship between IAM and your organization's IdP. This role identifies your IdP as a principal (trusted entity) for the purposes of federation. The role also defines which users authenticated by your organization's IdP are allowed to access AWS Quick. For more information about creating a role for a SAML IdP, see [Creating a Role for SAML 2.0 Federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_saml.html) in the *IAM User Guide*.

After you have created the role, you can limit the role to have permissions only to AWS Quick by attaching an inline policy to the role. The following sample policy document provides access to AWS Quick. This policy allows the user access to AWS Quick and allows them to create both author accounts and reader accounts.

**Note**  
In the following example, replace {{<YOUR\_AWS\_ACCOUNT\_ID>}} with your 12-digit AWS account ID (with no hyphens ‘‐’).

```json
    {
    "Statement": [
        {
            "Action": [
                "quicksight:CreateUser"
            ],
            "Effect": "Allow",
            "Resource": [
                "arn:aws:quicksight::{{<YOUR_AWS_ACCOUNT_ID>}}:user/${aws:userid}"
            ]
        }
    ],
    "Version": "2012-10-17"		 	 	 
    }
```

If you want to provide access to AWS Quick and also the ability to create AWS Quick admins, authors (standard users), and readers, you can use the following policy example. 

```json
    {
    "Statement": [
        {
            "Action": [
                "quicksight:CreateAdmin"
            ],
            "Effect": "Allow",
            "Resource": [
                "arn:aws:quicksight::{{<YOUR_AWS_ACCOUNT_ID>}}:user/${aws:userid}"
            ]
        }
    ],
    "Version": "2012-10-17"		 	 	 
    }
```

You can view account details in the AWS Management Console.

After you have set up SAML and the IAM policy or policies, you don't need to invite users manually. The first time that users open AWS Quick, they are provisioned automatically, using the highest level permissions in the policy. For example, if they have permissions to both `quicksight:CreateUser` and `quicksight:CreateReader`, they are provisioned as authors. If they also have permissions to `quicksight:CreateAdmin`, they are provisioned as admins. Each permission level includes the ability to create the same level user and below. For example, an author can add other authors or readers. 

Users who are invited manually are created in the role assigned by the person who invited them. They don't need to have policies that grant them permissions.

If you plan to use trusted identity propagation, you don't need to change this role.

## Step 3: Configure the SAML IdP
<a name="external-identity-providers-config-idp"></a>

After you create the IAM role, update your SAML IdP about AWS as a service provider. To do so, install the `saml-metadata.xml` file found at [https://signin.aws.amazon.com/static/saml-metadata.xml](https://signin.aws.amazon.com/static/saml-metadata.xml). 

To update the IdP metadata, see the instructions provided by your IdP. Some providers give you the option to type the URL, after which the IdP gets and installs the file for you. Others require you to download the file from the URL and then provide it as a local file. 

For more information, see your IdP documentation. 

## Step 4: Create assertions for the SAML authentication response
<a name="external-identity-providers-create-assertions"></a>

Next, configure the information that the IdP passes as SAML attributes to AWS as part of the authentication response. For more information, see [Configuring SAML Assertions for the Authentication Response](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_saml_assertions.html) in the *IAM User Guide*.

If you plan to use trusted identity propagation, make sure that every user's assertion includes the attribute that you choose as the Subject in Step 6. Choose an attribute whose value is stable and unique to each user.

## Step 5: Configure the relay state of your federation
<a name="external-identity-providers-relay-state"></a>

Finally, configure the relay state of your federation to point to the AWS Quick relay state URL. After successful authentication by AWS, the user is directed to AWS Quick, defined as the relay state in the SAML authentication response.

The relay state URL for AWS Quick is as follows.

```
https://quicksight.aws.amazon.com
```

## Step 6 (recommended): Configure trusted identity propagation
<a name="external-identity-providers-tip"></a>

Trusted identity propagation passes each signed-in user's identity to supported AWS services, so those services can apply that user's own permissions and record the user in AWS CloudTrail.

If you skip this step, users still sign in, but AWS services see only the role. Data sources and knowledge bases that have trusted identity propagation turned on don't work.

An IAM administrator configures this setting. It applies to everything that signs in through the SAML provider, not only Quick. Test it on a separate test identity provider and role first, not the one your users sign in with.

**To configure trusted identity propagation on your SAML provider**

1. In the IAM console, open the SAML provider that you created in Step 1.

1. Configure trusted identity propagation. For detailed steps, see [Configure TIP for a SAML provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_federation_configure_saml.html) in the *IAM User Guide*.

1. For **Subject**, choose the SAML assertion attribute from Step 4 whose value is stable and unique to each user. Use the same value that you use as the Subject for AWS Quick on desktop, so each user has the same Subject on both.

1. For **Subject type**, choose **user**. Quick supports user subjects only.

**Important**  
AWS CloudTrail records the Subject, and the Subject travels with requests to the AWS accounts and Regions that users access. We recommend that you don't include personally identifying, confidential, or sensitive information in the Subject. Consider selecting an opaque, immutable identifier as the Subject. For more information, see [TIP for IAM federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_federation.html) in the *IAM User Guide*.  
If the Subject attribute is missing from a user's SAML assertion, AWS STS rejects the sign-in with `InvalidIdentityToken`, and the user can't sign in to Quick.

**Turning on trusted identity propagation for data sources and knowledge bases**  
Trusted identity propagation is off by default for each data source and knowledge base. Turn it on for the ones that need per-user access. For steps, see the page for each data source or knowledge base. To also carry the user's identity from AWS Quick on desktop, see [Trusted identity propagation in AWS Quick](trusted-identity-propagation.md).

**To verify trusted identity propagation**

1. Sign in to Quick as a test user.

1. Open a dashboard or dataset that uses a data source with trusted identity propagation turned on.

1. In AWS CloudTrail, find the event at that AWS service, for example, an Amazon Athena `StartQueryExecution` event.

1. Confirm that `userIdentity.onBehalfOf` contains the test user's Subject.

For more information about these CloudTrail events, see [Logging TIP activity with AWS CloudTrail](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_cloudtrail.html) in the *IAM User Guide*.

After you configure trusted identity propagation, you can write IAM policies that allow or deny access based on the user's identity, using condition keys such as `aws:OriginIdentity/Subject` and `aws:OriginIdentity/Issuer`. You can also audit each user's activity in AWS CloudTrail. For more information, see [Control TIP for IAM federation with IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_federation_policies.html) and [Logging TIP activity with AWS CloudTrail](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_cloudtrail.html) in the *IAM User Guide*.

## Considerations for trusted identity propagation
<a name="external-identity-providers-tip-considerations"></a>
+ **Session length.** The user's identity lasts as long as the user's Quick session. Sessions that use the Quick web sign-in, on the web or on desktop, last up to 12 hours. On desktop with **Configure Identity Provider**, Quick refreshes the user's token while the desktop session is active, up to a maximum of 30 days. For more information, see [Session limits](desktop-enterprise-advanced-idp.md#desktop-enterprise-session-limits) in [Using a dedicated identity provider configuration (advanced)](desktop-enterprise-advanced-idp.md).
+ **Disabling a user.** If you disable a user in your identity provider, Quick keeps presenting that user's identity until their session ends. To cut off access sooner, remove the user from Quick, or write an IAM policy that denies requests with that user's `aws:OriginIdentity/Subject`. For more information, see [Control TIP for IAM federation with IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_federation_policies.html) in the *IAM User Guide*.

## Troubleshooting trusted identity propagation
<a name="external-identity-providers-tip-troubleshooting"></a>
+ **Users can't sign in after you turn on trusted identity propagation.** The Subject attribute is missing from the SAML assertion or OIDC token, so sign-in fails with `InvalidIdentityToken`, or a VPC endpoint policy for AWS STS doesn't allow `sts:SetContext` together with `sts:AssumeRoleWithSAML` (web) or `sts:AssumeRoleWithWebIdentity` (desktop). Add the attribute in your identity provider, or allow these actions in the VPC endpoint policy.
+ **Users sign in, but the AWS service sees only the role.** Trusted identity propagation isn't configured on the IAM identity provider, or isn't turned on for the data source or knowledge base. Complete Step 6.
+ **All users appear as the same user.** The Subject attribute has the same value for every user. Choose an attribute whose value is unique to each user.
+ **A policy works on the web but not on desktop.** The desktop connector uses **Configure Identity Provider**, so web and desktop sign in through different identity providers and each user has a different `Issuer` on each. The policy lists only one. Include both issuers in the policy.
+ **A SAML-based policy stops working.** Your identity provider rotated its signing key, which changed the `Issuer` value. Add the new signing-key hash to the policy.
+ **A query fails with a sign-in or permissions error.** The user's identity is missing, expired, or not allowed. Sign in again.

For more causes, see the Troubleshoot TIP configuration section of [Getting started with TIP for IAM federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_federation_getting_started.html) in the *IAM User Guide*.