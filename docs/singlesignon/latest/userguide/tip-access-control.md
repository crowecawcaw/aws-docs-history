

# Control access with the identity context

You can control access based on the identity context in two ways. We recommend group-based access control where available, because group membership changes in your identity source apply automatically.

1. [Group-based access control (recommended)](#tip-access-group)

1. [IAM policy-based access control with the username](#tip-access-iam)

## Group-based access control (recommended)
<a name="tip-access-group"></a>

Services that have their own grant engines, such as AWS Lake Formation and Amazon S3 Access Grants, can grant access directly to IAM Identity Center groups. When a user's group membership changes in your identity source, their access changes with it, and you don't need to update policies when someone joins or leaves. For instructions, see [Using enhanced trusted identity propagation with IAM Identity Center](https://docs.aws.amazon.com/lake-formation/latest/dg/tip-enhanced-identity-center.html) in the *AWS Lake Formation Developer Guide* and [Use AWS IAM Identity Center](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-grants-directory-ids.html#access-grants-directory-ids-idc) in the *Amazon S3 User Guide*.

### Examples: grant access with Lake Formation
<a name="tip-access-group-examples"></a>

In Lake Formation, you identify an IAM Identity Center group by group name and an IAM Identity Center user by username. The following example grants the `DESCRIBE` permission on a table to an IAM Identity Center group:

```bash
aws lakeformation grant-permissions \
    --principal "DataLakePrincipalIdentifier=group:finance-analysts" \
    --permissions "DESCRIBE" \
    --resource '{"Table": {"DatabaseName": "finance", "Name": "payroll"}}'
```

To grant the same permission to an individual user, specify the username instead:

```bash
aws lakeformation grant-permissions \
    --principal "DataLakePrincipalIdentifier=user:example-user-1" \
    --permissions "DESCRIBE" \
    --resource '{"Table": {"DatabaseName": "finance", "Name": "payroll"}}'
```

For detailed instructions, see [Using enhanced trusted identity propagation with IAM Identity Center](https://docs.aws.amazon.com/lake-formation/latest/dg/tip-enhanced-identity-center.html) in the *AWS Lake Formation Developer Guide* or [Use AWS IAM Identity Center](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-grants-directory-ids.html#access-grants-directory-ids-idc) in the *Amazon S3 User Guide*.

## IAM policy-based access control with the username
<a name="tip-access-iam"></a>

IAM can evaluate the propagated username and other IAM Identity Center context keys in identity-based policies, resource-based policies, role trust policies, service control policies (SCPs), and resource control policies (RCPs). Because these policies name individual users, you must update them when someone joins, leaves, or is renamed. For examples, see [Use the identity context for IAM policies](simplified-tip-iam-policies.md).