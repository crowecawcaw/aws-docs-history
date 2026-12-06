

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# List metadata about SQL statements

To list metadata about SQL statements, use the `aws redshift-data list-statements` AWS CLI command. Authorization to run this command is based on the caller's IAM permissions.

**Note**  
Authorization is by IAM permissions, so IdP users who share an IAM role can list and describe each other's statements, including statements run through trusted identity propagation for IAM. Set `--no-role-level` to return only statements created in the current IAM session. This filter helps narrow the list but isn't an authorization boundary. An IdP user using the same role and Data API permissions can still access another statement by its identifier. Use separate IAM roles when IdP users must be isolated. A distinct `RoleSessionName` helps identify activity but doesn't prevent access. You can also use `--cluster-identifier` or `--workgroup-name` to narrow the list to one resource. Pass the service-generated `DbUser` value through unchanged. For details, see [Using Data API with trusted identity propagation](data-api-trusted-identity-propagation.md).

The following AWS CLI command lists SQL statements that ran.

```
aws redshift-data list-statements 
    --status ALL
```

The following is an example of the response.

```json
{
    "Statements": [
        {
            "CreatedAt": 1598306924.632,
            "Id": "d9b6c0c9-0747-4bf4-b142-e8883122f766",
            "QueryString": "select * from stl_query limit 1",
            "Status": "FINISHED",
            "UpdatedAt": 1598306926.667
        },
        {
            "CreatedAt": 1598311717.437,
            "Id": "e0ebd578-58b3-46cc-8e52-8163fd7e01aa",
            "QueryString": "select * from stl_query limit 1",
            "Status": "FAILED",
            "UpdatedAt": 1598311719.008
        },
        {
            "CreatedAt": 1598313683.65,
            "Id": "c361d4f7-8c53-4343-8c45-6b2b1166330c",
            "QueryString": "select * from stl_query limit 1",
            "Status": "ABORTED",
            "UpdatedAt": 1598313685.495
        },
        {
            "CreatedAt": 1598306653.333,
            "Id": "a512b7bd-98c7-45d5-985b-a715f3cfde7f",
            "QueryString": "select 1",
            "Status": "FINISHED",
            "UpdatedAt": 1598306653.992
        }
    ]
}
```