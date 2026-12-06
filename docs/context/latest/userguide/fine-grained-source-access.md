

# Fine-grained access for structured and unstructured sources

For structured sources that enforce their own permissions, AWS Context honors those permissions at query time rather than reimplementing them. This means the access controls your data teams already maintain on the source continue to apply to the context AWS Context returns. For documents from Amazon Bedrock Managed Knowledge Bases, AWS Context applies the documents' ACLs. For setup, see [Amazon Bedrock Managed Knowledge Bases ACLs](mkb-acls.md). For AWS Lake Formation grants, see [Granting permissions to users and groups](https://docs.aws.amazon.com/lake-formation/latest/dg/grant-permissions-sso.html) in the * AWS Lake Formation Developer Guide*.

**Topics**
+ [Source-native permissions applied at query time](source-native-permissions.md)
+ [Configure identity mapping per source](source-identity-mapping.md)
+ [Verify what a user can see](verify-user-access.md)
+ [Amazon Bedrock Managed Knowledge Bases ACLs](mkb-acls.md)