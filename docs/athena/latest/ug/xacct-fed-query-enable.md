

# Enable cross-account federated queries

Federated query allows you to query data sources other than Amazon S3 using data source connectors deployed on AWS Lambda. The cross-account federated query feature allows the Lambda function and the data sources that are to be queried to be located in different accounts.

**Note**  
Use this method only if you have not registered your federated data source with the AWS Glue Data Catalog. If you have registered your data source with the AWS Glue Data Catalog, use the AWS Glue Data Catalog cross account features and permissions model. For more information, see [Granting cross-account access](https://docs.aws.amazon.com/glue/latest/dg/cross-account-access.html) in the *AWS Glue User Guide*.

As a data administrator, you can enable cross-account federated queries by sharing your data connector with a data analyst's account or, as a data analyst, by using a shared Lambda ARN from a data administrator to add to your account. When configuration changes are made to a connector in the originating account, the updated configuration is automatically applied to the shared instances of the connector in other user's accounts.

## Considerations and limitations
<a name="xacct-fed-query-enable-considerations-and-limitations"></a>
+ The cross-account federated query feature is available for non-Hive metastore data connectors that use a Lambda-based data source.
+ The feature is not available for the AWS Glue Data Catalog data source type. For information about cross-account access to AWS Glue Data Catalogs, see [Configure cross-account access to AWS Glue data catalogs](security-iam-cross-account-glue-catalog-access.md).
+ If the response from your connector's Lambda function exceeds the Lambda response size limit of 6MB, Athena automatically encrypts, batches, and spills the response to an Amazon S3 bucket that you configure. The entity running the Athena query must have access to the spill location in order for Athena to read the spilled data. We recommend that you set an Amazon S3 lifecycle policy to delete objects from the spill location since the data is not needed after the query completes. 
+ Using federated queries across AWS Regions is not supported. 

## Required permissions
<a name="xacct-fed-query-enable-required-permissions"></a>

To set up the required permissions, actions must be taken in both Account A ({{444455556666}}) and Account B ({{111122223333}}).

### Actions for Account A
<a name="xacct-fed-query-enable-required-permissions-account-a"></a>

For data administrator Account A to share a Lambda function with data analyst Account B, Account B requires Lambda invoke function and spill bucket access. Accordingly, Account A should add a [ resource-based policy](https://docs.aws.amazon.com/lambda/latest/dg/access-control-resource-based.html) to the Lambda function and [principal](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-policy-language-overview.html) access to its spill bucket in Amazon S3.

1. The following policy grants Lambda invoke function permissions to Account B on a Lambda function in Account A.

------
#### [ JSON ]

****  

   ```json
   {
       "Version":"2012-10-17",		 	 	 
       "Statement": [
           {
               "Sid": "CrossAccountInvocationStatement",
               "Effect": "Allow",
               "Principal": {
                   "AWS": [
                       "arn:aws:iam::{{111122223333}}:user/{{username}}"
                   ]
               },
               "Action": "lambda:InvokeFunction",
               "Resource": "arn:aws:lambda:{{us-east-1}}:{{444455556666}}:function:{{lambda-function-name}}"
           }
       ]
   }
   ```

------

1. The following policy allows spill bucket access to the principal in Account B.

------
#### [ JSON ]

****  

   ```json
   {
       "Version":"2012-10-17",		 	 	 
       "Statement": [
           {
               "Effect": "Allow",
               "Principal": {
               "AWS": ["arn:aws:iam::{{111122223333}}:user/{{username}}"]
               },
               "Action": [
                   "s3:GetObject",
                   "s3:ListBucket"
                ],
               "Resource": [
                   "arn:aws:s3:::{{spill-bucket}}",
                   "arn:aws:s3:::{{spill-bucket}}/*"
               ]
           }
        ]
    }
   ```

------

1. If the Lambda function is encrypting the spill bucket with a AWS KMS key instead of the default encryption offered by the federation SDK, the AWS KMS key policy in Account A must grant access to the user in Account B, as in the following example.

   ```json
   { 
       "Sid": "Allow use of the key", 
       "Effect": "Allow", 
       "Principal": 
       { 
          "AWS": ["arn:aws:iam::{{account-B-id}}:user/{{username}}"] 
       }, 
       "Action": [ "kms:Decrypt" ], 
       "Resource": "*" // Resource policy that gets placed on the KMS key. 
    }
   ```

### Actions for Account B
<a name="xacct-fed-query-enable-required-permissions-account-b"></a>

For Account A to share its connector with Account B, Account B must create a role called `AthenaCrossAccountCreate-{{account-A-id}}` that Account A assumes by calling the AWS Security Token Service [AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) API action.

1. Use the IAM console or the AWS CLI to create the `AthenaCrossAccountCreate-{{account-A-id}}` role in as a custom trust policy role. A custom trust policy delegates access and allows others to perform actions in your AWS account. For steps, see [Create a role using custom trust policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-custom.html) in the *IAM User Guide*.

   The trust relationship should have a principal object in which the key is `AWS` and the value is the ARN of Account A, as in the following example.

   ```json
   ...
   "Principal": 
   { 
      "AWS": ["arn:aws:iam::{{account-A-id}}:user/{{username}}"]
   }, 
   ...
   ```

1. Also in Account B, create a policy like the following that allows the `CreateDataCatalog` action. 

   ```json
   {
    "Effect": "Allow",
    "Action": "athena:CreateDataCatalog",
    "Resource": "arn:aws:athena:*:{{account-B-id}}:datacatalog/*"
   }
   ```

1. Add the policy that allows the `CreateDataCatalog` action to the `AthenaCrossAccountCreate-{{account-A-id}}` role that you created using Account B. 

### Restrict connector invocation to Athena with aws:CalledVia
<a name="xacct-fed-query-enable-required-permissions-calledvia"></a>

With the resource-based policy that you add in step 1, Account B can call `lambda:InvokeFunction` on your connector from anywhere, not just through Athena. Account B can then invoke your connector directly with the Lambda API or the AWS CLI. Direct calls skip the controls that you set in Athena, such as workgroup settings, catalog permissions, and query history.

When Athena runs a federated query, it calls the connector with the credentials of the user who runs the query and adds `athena.amazonaws.com` to the `aws:CalledVia` key in the request. A direct call to the connector doesn't carry that key. Add an `aws:CalledVia` condition so that the permission works only when the request comes through Athena.

The location of the condition depends on the location of the caller.


| Caller | Where to add the condition | Why | 
| --- | --- | --- | 
| Cross-account (Account B) | Lambda resource-based policy in Account A | A cross-account request needs an Allow in both policies: the caller's identity policy and the function's resource policy. Account A controls the resource policy. The condition applies regardless of Account B's identity policies. | 
| Same-account (Account A) | Identity-based policy of the calling principal | Within one account, an Allow in either policy is enough. An identity policy that grants lambda:InvokeFunction without the condition gets around a conditioned Allow in the resource policy. | 

#### Cross-account callers: resource-based policy (Account A)
<a name="xacct-fed-query-enable-required-permissions-calledvia-cross-account"></a>

With the following resource-based policy, a role in Account B can invoke the connector only when the request comes through Athena.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "CrossAccountInvocationViaAthenaOnly",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::{{111122223333}}:role/{{role-name}}"
                ]
            },
            "Action": "lambda:InvokeFunction",
            "Resource": "arn:aws:lambda:{{us-east-1}}:{{444455556666}}:function:{{lambda-function-name}}",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": "athena.amazonaws.com"
                }
            }
        }
    ]
}
```

In the policy, replace the following values.

{{role-name}}  
The name of the IAM role in Account B that runs the queries.

{{lambda-function-name}}  
The name of your connector function.
+ Apply it as a full JSON policy with the Lambda console's JSON editor, `put-resource-policy`, or `PutResourcePolicy`. `add-permission` only supports `aws:SourceArn`, `aws:SourceAccount`, and `aws:PrincipalOrgID`, so it can't express this condition.
+ `put-resource-policy` replaces the whole existing policy. For steps to update the policy without losing its existing statements, see [Updating the connector's resource-based policy with the AWS CLI](#xacct-fed-query-enable-required-permissions-calledvia-update-policy).
+ Name specific role ARNs as principals. Don't use the account root principal unless you mean to hand access decisions to every principal in Account B.
+ For more protection, ask the Account B administrator to add the same condition to the identity policies of the principals that run these queries. For an example, see [Same-account callers: identity-based policy (Account A)](#xacct-fed-query-enable-required-permissions-calledvia-same-account).

#### Updating the connector's resource-based policy with the AWS CLI
<a name="xacct-fed-query-enable-required-permissions-calledvia-update-policy"></a>

Because `put-resource-policy` replaces the whole existing policy, get the current policy first and merge your changes into it. In the following commands, replace {{lambda-function-name}} with the name of your connector function.

**To update the resource-based policy of a connector function**

1. Get the current policy and its revision ID.

   ```
   aws lambda get-resource-policy \
       --function-name {{lambda-function-name}}
   ```

1. From the output, copy the value of the `Policy` field. The AWS CLI returns the policy document as an escaped JSON string, so remove the escape characters and save the document to a file named `policy.json`. Add the `CrossAccountInvocationViaAthenaOnly` statement to the existing statements, and note the `RevisionId` value from the output.

1. Apply the merged policy. Replace {{RevisionId}} with the revision ID from step 1.

   ```
   aws lambda put-resource-policy \
       --function-name {{lambda-function-name}} \
       --policy file://policy.json \
       --revision-id {{RevisionId}}
   ```

#### Same-account callers: identity-based policy (Account A)
<a name="xacct-fed-query-enable-required-permissions-calledvia-same-account"></a>

With the following identity-based policy, the principal can invoke the connector through Athena and is denied direct invocation. In the policy, replace {{lambda-function-name}} with the name of your connector function.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowConnectorInvokeViaAthenaOnly",
            "Effect": "Allow",
            "Action": "lambda:InvokeFunction",
            "Resource": "arn:aws:lambda:{{us-east-1}}:{{444455556666}}:function:{{lambda-function-name}}",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": "athena.amazonaws.com"
                }
            }
        },
        {
            "Sid": "DenyDirectConnectorInvoke",
            "Effect": "Deny",
            "Action": "lambda:InvokeFunction",
            "Resource": "arn:aws:lambda:{{us-east-1}}:{{444455556666}}:function:{{lambda-function-name}}",
            "Condition": {
                "ForAllValues:StringNotEquals": {
                    "aws:CalledVia": "athena.amazonaws.com"
                }
            }
        }
    ]
}
```
+ The Allow alone isn't enough if another policy attached to the principal grants `lambda:InvokeFunction` with no condition, for example a broad managed policy. The Deny blocks direct calls even then. When `aws:CalledVia` is missing, which is the case for a direct call, the `ForAllValues` condition evaluates to true, so the Deny applies.
+ Leave the Deny off principals that need to invoke the connector directly, such as deployment or test roles.
+ A Deny statement in the function's resource-based policy also applies to principals in the same account. You can use one as an account-wide guardrail, but it also blocks legitimate direct calls, such as console tests.

#### Considerations
<a name="xacct-fed-query-enable-required-permissions-calledvia-considerations"></a>
+ `aws:CalledVia` doesn't work with trusted identity propagation in IAM Identity Center enabled workgroups.
+ To verify the setup, run a query in Athena that uses the connector. The query succeeds, and a direct `aws lambda invoke` on the connector by the same principal fails with `AccessDenied`.
+ For more information about `aws:CalledVia`, see [Use CalledVia context keys for Athena](security-iam-athena-calledvia.md) and [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) in the *IAM User Guide*.

## Sharing a data source in Account A with Account B
<a name="xacct-fed-query-enable-sharing-a-lambda-data-source-in-account-a-with-account-b"></a>

After permissions are in place, you can use the **Data sources and catalogs** page in the Athena console to share a data connector in your account (Account A) with another account (Account B). Account A retains full control and ownership of the connector. When Account A makes configuration changes to the connector, the updated configuration applies to the shared connector in Account B.

**Note**  
You can only share a Lambda type data source and cannot share data sources that use AWS Glue connections. For more information, see [Available data source connectors](connectors-available.md).

**To share a Lambda data source in Account A with Account B**

1. Open the Athena console at [https://console.aws.amazon.com/athena/](https://console.aws.amazon.com/athena/home).

1. If the console navigation pane is not visible, choose the expansion menu on the left.  
![Choose the expansion menu.](https://docs.aws.amazon.com/athena/latest/ug/images/nav-pane-expansion.png)

1. Choose **Data sources and catalogs**.

1. On the **Data sources and catalogs** page, choose the link of the connector that you want to share.

1. On the details page for a Lambda data source, from the **Actions** menu in the top right corner, choose **Share**.

1. In the **Share {{Lambda-name}} with another account?** dialog box, enter the required information.
   + For **Data source name**, enter the name of the copied data source as you want it to appear in the other account.
   + For **Account ID**, enter the ID of the account with which you want to share your data source (in this case, Account B).

1. Choose **Share**. The shared data connector that you specified is created in Account B. Configuration changes to the connector in Account A apply to the connector in Account B.

## Adding a shared data source from Account A to Account B
<a name="xacct-fed-query-enable-add-a-shared-lambda-function-arn-to-your-account"></a>

As a data analyst, you may be given the ARN of a connector to add to your account from a data administrator. You can use the **Data sources and catalogs** page of the Athena console to add the Lambda ARN provided by your administrator to your account.

**To add the Lambda ARN of a shared data connector to your account**

1. Open the Athena console at [https://console.aws.amazon.com/athena/](https://console.aws.amazon.com/athena/home).

1. If the navigation pane is not visible, choose the expansion menu on the left.

1. Choose **Data sources and catalogs**.

1. On the **Data sources and catalogs** page, choose **Create data source**.

1. On the **Choose a data source** page, choose **Custom or shared connector**.

1. Choose **Next**.

1. On the **Enter data source details** page, in the **Connection details** section, for **Select or enter a Lambda function**, enter the Lambda ARN of Account A.

1. Choose **Next**.

1. On the **Review and create** page, choose **Create data source**.

## Troubleshooting
<a name="xacct-fed-query-enable-troubleshooting"></a>

If you receive an error message that Account A does not have the permissions to assume a role in Account B, make sure that the name of the role created in Account B is spelled correctly and that it has the proper policy attached.