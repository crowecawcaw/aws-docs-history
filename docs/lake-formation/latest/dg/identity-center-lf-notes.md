

# Trusted identity propagation considerations and limitations

The following considerations and limitations apply when you grant permissions to users and groups with trusted identity propagation. For more information, see [Granting permissions to users and groups](identity-center-integration.md).

**Enhanced trusted identity propagation**  
The following apply to enhanced trusted identity propagation.
+ Lake Formation combines a user's permissions with the carrier role's permissions. If a carrier role has a Lake Formation grant, every user who uses that role receives that grant. For more information, see [How Lake Formation combines user and carrier role permissions](tip-how-it-works.md#tip-grant-union).
+ By default, Lake Formation accepts requests that carry a user's identity only when the carrier role is in the account that owns the Data Catalog. To allow other accounts, see [Allowing access from other accounts](tip-idp-settings.md#tip-idp-settings-cross-account).
+ A `user:` or `group:` grant must match the identity in the session exactly. Lake Formation doesn't validate the subject or group name when you grant permissions.
+ You can't designate `user:`, `group:`, or `IdpUsers` principals as data lake administrators.
+ User attributes are available only for users who sign in through IAM federation. They aren't available for IAM Identity Center users.
+ Grants to `IdpUsers` with a condition don't support the grant option, and a grant on a table doesn't give `DESCRIBE` on its database.
+ Workload identities aren't supported. Only human user identities are propagated.

**Legacy trusted identity propagation**  
The following apply to legacy trusted identity propagation.
+ You can't assign IAM Identity Center users and groups as data lake administrators or read-only administrators in Lake Formation.

  IAM Identity Center users and groups can query encrypted Data Catalog resources if you are using an IAM role that AWS Glue can assume on your behalf for encrypting and decrypting the Data Catalog. AWS managed keys don't support trusted identity propagation.
+ IAM Identity Center users and groups can only invoke API operations listed in the `AWSIAMIdentityCenterAllowListForIdentityContext` policy provided by IAM Identity Center.
+  Lake Formation permits IAM roles from external accounts to act as carrier roles on behalf of IAM Identity Center users and groups for accessing Data Catalog resources, but permissions can only be granted on Data Catalog resources within the owning account. If you try to grant permissions to IAM Identity Center users and groups on Data Catalog resources in an external account, Lake Formation throws the following error - "Cross-account grants are not supported for the principal." 
+ When using Lake Formation with IAM Identity Center, the application assignment configuration is set to `false` by default. If you modify this configuration directly through the [IAM Identity Center API](https://docs.aws.amazon.com/singlesignon/latest/APIReference/API_PutApplicationAssignmentConfiguration.html), you must then manage all application assignments manually using the API. Lake Formation does not automatically synchronize or manage assignment changes made outside of its standard workflows, which may impact access patterns and authorization flows within your data lake environment. 