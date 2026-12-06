

# Analyzing access with different attributes

Lake Formation evaluates attribute-based access control (ABAC) grants and RLS attachment conditions against the principal's attributes. To see how access would change with different attributes, without changing the principal, pass `ContextAttributes`. Each attribute has a `ProviderType`, a `Key`, and a `Value`.

The following table describes the provider types that you can use.


| ProviderType | Overrides | Applies to | 
| --- | --- | --- | 
| IAM | IAM principal tags | For an IAM user or role, the principal's own tags. For an IAM Identity Center user, the tags of the carrier role. Pass the carrier role in Groups; otherwise these attributes have no effect for IAM Identity Center users. | 
| IDP | Identity provider claims | IAM Identity Center users only. | 

The following AWS CLI command analyzes Mary's session on the carrier role as if the role were tagged `dept=finance`:

```bash
aws lakeformation analyze-access \
    --principal DataLakePrincipalIdentifier=user:{{mary_major@example.com}} \
    --groups arn:aws:iam::111122223333:role/athena-tip-role \
    --context-attributes ProviderType=IAM,Key=dept,Value=finance \
    --resource '{"Table": {"CatalogId": "111122223333", "DatabaseName": "sales_db", "Name": "orders"}}'
```

Keep the following in mind when you use `ContextAttributes`:
+ Lake Formation combines context attributes with the principal's actual attributes. When a key is in both, Lake Formation uses the value in the request and keeps the other attributes.
+ `ProviderType`, `Key`, and `Value` are all required. A key can appear only once per provider type.
+ Context attributes change only the principal's attributes, not the grants. To check a grant's attribute condition, look at `Condition` in `ContributingGrants` and `ContributingRLSPolicies`.