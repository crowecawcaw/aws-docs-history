

# IAM Identity Center for workforce users

To pass the identities of AWS IAM Identity Center users to AWS Context, first set up trusted identity propagation (TIP) in IAM Identity Center. Then prepare AWS Context to use those identities.

## Set up trusted identity propagation
<a name="idc-set-up-tip"></a>

Turn on IAM Identity Center, connect your source of identities to it, and provision your users. AWS Context calls IAM Identity Center in the Region of the Agent Context. If your organization instance is in another Region, replicate the instance to the Agent Context’s Region. After you add a Region, your users sign in again so that their new tokens work there. For details, see [Using IAM Identity Center across multiple AWS Regions](https://docs.aws.amazon.com/singlesignon/latest/userguide/multi-region-iam-identity-center.html). If you use an account instance of IAM Identity Center, create the Agent Context in the account and Region of the instance, because account instances do not support cross-Region trusted identity propagation.

With TIP, a user’s AWS credentials carry the user’s identity. The credentials carry an IAM Identity Center user in the following cases:
+ The user signs in to the AWS access portal and uses a permission set. Permission sets require an organization instance of IAM Identity Center.
+ An application creates an identity-enhanced IAM role session for the user. The application calls the IAM Identity Center `CreateTokenWithIAM` operation to get an ID token for the user. An application that signs users in with another identity provider exchanges that provider’s token through a trusted token issuer. The application then calls `AssumeRole`, and passes the `sts:identity_context` claim from the ID token in `ProvidedContexts` with the provider ARN `arn:aws:iam::aws:contextProvider/IdentityCenter`.

If your instance uses the legacy experience of trusted identity propagation, the trust policy of each role that receives the identity context must allow `sts:SetContext`. In the legacy experience, an `AssumeRole` call without `ProvidedContexts` does not carry the user’s identity to the new role session. If your application chains roles, pass the identity context on each `AssumeRole` call.

For more information about trusted identity propagation in IAM Identity Center, see the following topics:
+  [Trusted identity propagation overview](https://docs.aws.amazon.com/singlesignon/latest/userguide/trustedidentitypropagation-overview.html) 
+  [Using applications with a trusted token issuer](https://docs.aws.amazon.com/singlesignon/latest/userguide/using-apps-with-trusted-token-issuer.html) 
+  [Identity-enhanced IAM role sessions](https://docs.aws.amazon.com/singlesignon/latest/userguide/trustedidentitypropagation-identity-enhanced-iam-role-sessions.html) 

## Prepare AWS Context for IAM Identity Center users
<a name="idc-prepare-context"></a>

To prepare AWS Context for IAM Identity Center users, complete the following steps:

1. If your identity store is in a different account from the Agent Context, add the identity store ARN to the Agent Context’s trusted identity sources. The trusted identity sources are identity stores and identity providers in other accounts whose users the Agent Context accepts. An organization instance of IAM Identity Center belongs to the management account of your organization. To find the identity store ARN, call the IAM Identity Center `DescribeInstance` operation and read `IdentityStoreArn`. To add the ARN, see [Trust identity sources in other accounts](identity-user-level-access.md#user-access-trust-other-accounts).

1. If your instance uses the legacy experience of trusted identity propagation, add `sts:SetContext` to the trust policy of each connection’s data access role. For details, see [Allow data access roles to receive user identities](identity-user-level-access.md#user-access-data-access-roles).

1. If you use Amazon Bedrock Managed Knowledge Bases connections, make sure that each user has an email address in IAM Identity Center. AWS Context filters documents by their access control lists (ACLs) with the user’s primary email address. If no email address is marked primary, AWS Context uses the first email address listed for the user. If a user has more than one email address, mark the address that your ACLs use as primary.

If you use AWS Glue Data Catalog connections, also set up Lake Formation for your users. Connect Lake Formation to the IAM Identity Center instance that your users sign in through, and grant Lake Formation permissions to the users or their groups. For details, see [Integrating IAM Identity Center](https://docs.aws.amazon.com/lake-formation/latest/dg/identity-center-integration.html) and [Granting permissions to users and groups](https://docs.aws.amazon.com/lake-formation/latest/dg/grant-permissions-sso.html).

If your instance uses the legacy experience, also do the following:
+ Give the IAM Identity Center application that issues your users' tokens the `lakeformation:query` access scope.
+ Register each table’s Amazon S3 location with a custom IAM role whose trust policy allows `sts:SetContext`, not with the Lake Formation service-linked role. For the role requirements, see [Requirements for roles used to register locations](https://docs.aws.amazon.com/lake-formation/latest/dg/registration-role.html).
+ Call AWS Context with an identity-enhanced role session. With a session from a permission set, `AgenticRetrieve` does not read AWS Glue Data Catalog connections, and `ExecuteSql` and `StartEvaluation` return an access denied error. If the Agent Context has no other connections, `AgenticRetrieve` also returns this error.

After you complete these steps, call AWS Context with a session that carries the user’s identity. Each connection can then return only the data that the user is authorized to access. For what each connection requires, see [Identity requirements by connection type](identity-user-level-access.md#user-access-requirements).