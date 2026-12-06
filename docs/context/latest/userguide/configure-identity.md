

# Configure identity

Configure the identities that administrators, applications, and agents use with AWS Context. Administrators manage AWS Context resources with IAM roles. Applications and agents call AWS Context with their own IAM credentials, or with credentials that carry a user’s identity. When the credentials carry a user’s identity, AWS Context passes the identity to your connections so that they can return only the data that the user is authorized to access. What each connection returns depends on the connection type and its setup. For details, see [User-level access with trusted identity propagation](identity-user-level-access.md).

For more information about how AWS Context enforces identity when it returns context, see [Source ACLs](source-acls.md).

**Topics**
+ [Choosing between IAM sessions and trusted identity propagation](identity-choosing-iam-vs-idc.md)
+ [IAM Identity Center for workforce users](identity-idc-registration.md)
+ [SSO federation through corporate IdPs](identity-sso-federation.md)
+ [User-level access with trusted identity propagation](identity-user-level-access.md)