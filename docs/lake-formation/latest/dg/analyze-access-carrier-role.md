

# Analyzing IAM Identity Center users with a carrier role

When an IAM Identity Center user queries data through trusted identity propagation, the query engine's session runs on an IAM role, the carrier role. Lake Formation evaluates the user's access together with the carrier role's access. Grants to the user, to its groups, and to the carrier role all apply. The carrier role's IAM principal tags also apply.

To analyze a user's session as it runs on a carrier role, pass the role's ARN in `Groups`. The following AWS CLI command analyzes a user's session on the carrier role `athena-tip-role`.

```bash
aws lakeformation analyze-access \
    --principal DataLakePrincipalIdentifier=user:{{mary_major@example.com}} \
    --groups arn:aws:iam::111122223333:role/athena-tip-role \
    --resource '{"Table": {"CatalogId": "111122223333", "DatabaseName": "sales_db", "Name": "orders"}}'
```

Keep the following in mind when you use `Groups`:
+ `Groups` is supported only for IAM Identity Center principals.
+ Pass exactly one IAM role ARN, in the caller's account. Assumed-role session ARNs (`arn:aws:sts::...:assumed-role/...`) aren't accepted.
+ Without `Groups`, Lake Formation analyzes the user on its own, with only its own grants and its groups' grants.