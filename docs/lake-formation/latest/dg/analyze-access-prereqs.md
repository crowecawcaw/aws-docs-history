

# Prerequisites for analyzing access

The caller must be in the AWS account that owns the resource. The caller must also be one of the following:
+ A data lake administrator or a read-only administrator.
+ A principal that has the `ALL` permission with the grant option on the resource.

Attach a policy like the following to the caller. In the example, the account ID, AWS Region, and key ARN are placeholders for the values in your environment. The `ReadAnalyzedResources` statement uses wildcards for databases and tables, because Lake Formation permissions still control what the caller can analyze.

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "AnalyzeAccess",
            "Effect": "Allow",
            "Action": "lakeformation:AnalyzeAccess",
            "Resource": "*"
        },
        {
            "Sid": "ReadAnalyzedResources",
            "Effect": "Allow",
            "Action": ["glue:GetTable", "glue:GetDatabase"],
            "Resource": [
                "arn:aws:glue:{{us-east-1}}:{{111122223333}}:catalog",
                "arn:aws:glue:{{us-east-1}}:{{111122223333}}:database/*",
                "arn:aws:glue:{{us-east-1}}:{{111122223333}}:table/*/*"
            ]
        },
        {
            "Sid": "ResolveIdentityCenterGroups",
            "Effect": "Allow",
            "Action": [
                "sso:ListInstances",
                "identitystore:GetUserId",
                "identitystore:ListGroupMembershipsForMember",
                "identitystore:DescribeGroup"
            ],
            "Resource": "*"
        },
        {
            "Sid": "DecryptIdentityCenterInstance",
            "Effect": "Allow",
            "Action": "kms:Decrypt",
            "Resource": "arn:aws:kms:{{us-east-1}}:{{111122223333}}:key/{{1234abcd-12ab-34cd-56ef-1234567890ab}}"
        }
    ]
}
```

The policy contains the following statements:

`AnalyzeAccess`  
Allows the caller to call `AnalyzeAccess`. Required.

`ReadAnalyzedResources`  
Allows `glue:GetTable` for tables and `glue:GetDatabase` for databases and catalogs. Required.

`ResolveIdentityCenterGroups`  
Lets Lake Formation include an IAM Identity Center user's groups in the analysis. Required only to analyze IAM Identity Center users.

`DecryptIdentityCenterInstance`  
Allows `kms:Decrypt` on the key for your IAM Identity Center instance. Required only if your instance uses a customer managed AWS KMS key.

If the IAM Identity Center permissions are missing, Lake Formation analyzes the user without the user's groups, so grants to those groups don't appear in the decision.

The AWS managed policy `AWSLakeFormationDataAdmin` includes all of these actions except `kms:Decrypt`. Data lake administrators that have this policy attached can call `AnalyzeAccess` without additional permissions. If your IAM Identity Center instance uses a customer managed key, also allow `kms:Decrypt` on that key.