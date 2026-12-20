

# Managing capabilities

In AWS IAM Cross Organization Delegation and Access (IAM CODA), a capability defines one service that you offer to customers and the access that it needs. A *Delegation and access* capability provisions an AWS Identity and Access Management (IAM) role in customer accounts, and a *Delegation only* capability records the customer's approval without provisioning a role. The capabilities that you create are service provider managed capabilities, which the console calls custom capabilities. You can also add AWS managed capabilities, which AWS defines, to your packages. For more information, see [Capabilities and packages](concepts-key-terms.md#concepts-key-terms-offering).

You can't change a capability after you create it, except for its tags. To make a change, create a new capability, and then add it to a new package. To change the tags, see [Tagging IAM CODA resources as a service provider](provider-tagging.md).

## Parameters and policy variables
<a name="provider-capabilities-parameters"></a>

A parameter is a named value. The console calls parameters *configuration parameters*. You define the parameter on the capability, and you specify its value in each delegation request. Customers can't set parameter values. With parameters, you can use one capability for customers that need different values, and you can use the values in the inline policy of a *Delegation and access* capability.

The following rules apply to parameters:

Number  
A capability can have up to five parameters.

Type  
The type of a parameter is string, number, or Boolean.

Name  
A parameter name can be up to 64 characters. Give each parameter in a capability a different name.

Description  
A parameter must have a description, which can be up to 1,024 characters.

Required or optional  
A required parameter must have a value in every delegation request that uses the capability. If the inline policy uses a parameter, make the parameter required.

Value  
A value can be up to 1,024 characters. It can contain only letters (A–Z and a–z), numbers, spaces, and the following characters: `_ . , @ / = + -`. The value of a number parameter must be a number, and the value of a Boolean parameter must be `true` or `false`.

The inline policy of a *Delegation and access* capability can contain variables. IAM CODA replaces each variable with a value when it provisions the role in a customer account. You can use the following variables:

`{{AccountId}}`  
The ID of the customer account where IAM CODA provisions the role.

`{{params.{{name}}}}`  
The value that the delegation request specifies for the parameter {{name}}.

For example, a capability has the parameter `BillingBucket`, and its inline policy contains `arn:aws:s3:::{{params.BillingBucket}}`. In each customer account, the inline policy of the role contains the Amazon Resource Name (ARN) of the bucket that you specified in the delegation request for that customer. The following inline policy uses this parameter. The `ReadBillingReports` statement allows the role to list the bucket and read its objects.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReadBillingReports",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::{{params.BillingBucket}}",
                "arn:aws:s3:::{{params.BillingBucket}}/*"
            ]
        }
    ]
}
```

The following rules apply to variables:
+ IAM CODA replaces variables only in the inline policy, not in the role name, the description, or the ARNs of AWS managed policies.
+ You can use `{{AccountId}}` only in a value, not in a JSON key.
+ Use a `{{params.{{name}}}}` variable for part of an action or of an ARN, such as a bucket name. A parameter value can't contain a colon or an asterisk, so a variable can't supply a whole action or a whole ARN.
+ If the inline policy uses a parameter that the capability doesn't define, or contains any other text in double braces, the request to create the capability fails.
+ IAM CODA leaves IAM policy variables, such as `${aws:userid}`, in the policy as they are. IAM evaluates them when the role is used.

## Create a capability
<a name="provider-capabilities-create"></a>

When you create a capability, you choose its type: *Delegation and access* (`DELEGATION_AND_ACCESS`) or *Delegation only* (`DELEGATION_ONLY`). Both types can have parameters.

A capability has a name, an optional description, and optional tags. The name can be up to 128 characters, and the description up to 1,024 characters. Two capabilities can have the same name, but we recommend that you give each capability a different name. In a delegation request, the customer sees the name and description of the capability.

You can add tags only with the AWS Command Line Interface (AWS CLI) or the API. A quota limits the number of capabilities that you can create. For more information, see [IAM CODA service quotas](quotas.md).

To offer a capability to customers, add it to a package. For more information, see [Create a package](provider-packages.md#provider-packages-create).

For a *Delegation and access* capability, IAM CODA sets the following on each role that it provisions:

Permissions boundary  
The `AWSCODAPermissionsBoundary` AWS managed policy. For more information, see [AWS managed policy: AWSCODAPermissionsBoundary](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSCODAPermissionsBoundary).

Trust policy  
Only principals in your account can assume the role, and only with a grant context that IAM CODA issued to that principal. To control which of your operators can get a grant context, use access groups. For more information, see [Managing access groups](provider-access-groups.md).

The following rules apply to a *Delegation and access* capability:

Role name  
The role name on the capability is the default. A role name in the delegation request overrides the default. A role name that the customer enters when they accept the request overrides both. If neither the capability nor the delegation request sets a role name, the customer must enter one. A role name can be up to 64 characters, and names that differ only in case are the same name. The default role name is required in the console and optional with the AWS CLI or the API.  
IAM CODA uses the same role name in every account that a delegation covers. If a role with that name already exists in a customer account, the role isn't created in that account, and the capability grants for that account have the status `FAILED`. Choose a default name that is unlikely to exist in customer accounts, for example a name that includes your company name. Give each *Delegation and access* capability a different default role name, because a customer can't accept a delegation request while two of its capabilities have the same role name.

Policies  
Specify an inline policy, AWS managed policies, or both. You can specify up to 20 AWS managed policies. Customer managed policies aren't supported. For more information about these policy types, see [Managed policies and inline policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html) in the *IAM User Guide*.  
The inline policy that you specify can be up to 20,480 characters, including white space. After IAM CODA replaces the variables, the policy can be up to 10,240 characters, excluding white space. The values that you specify in a delegation request count toward that limit, so leave room for the longest values that you expect.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Service offering**.

1. On the **My capabilities** tab, in the **Custom capabilities** section, choose **Create custom capability**.

1. Under **Basic information**, do the following:

   1. For **Capability name**, enter a name for the capability.

   1. (Optional) For **Description**, enter a description of the capability.

1. Under **Capability permissions**, for **Does this capability require access permissions and privileges?**, choose **Yes** to create a *Delegation and access* capability, or **No** to create a *Delegation only* capability.

1. If you chose **Yes**, do the following:

   1. For **Role name**, enter the default name of the IAM role.

   1. Under **Policies**, do one or both of the following:
      + For **Policy JSON**, enter the inline policy.
      + Under **AWS managed policy ARNs**, choose **Add policy**, and then for **Policy ARN**, enter the ARN of an AWS managed policy. Repeat for each policy.

1. (Optional) To define a parameter, under **Configuration parameters**, choose **Add parameter**, and then do the following:

   1. For **Parameter type**, choose **String**, **Number**, or **Boolean**.

   1. For **Parameter name**, enter a name that is unique within this capability.

   1. For **Parameter description**, explain what the value is used for.

   1. For **Is this parameter required?**, choose **Yes** or **No**. If the inline policy uses the parameter, choose **Yes**.

   1. Choose **Add parameter**.

   Repeat this step for each parameter.

1. Choose **Create capability**.

The capability appears in the **Custom capabilities** section of the **My capabilities** tab.

------
#### [ AWS CLI ]

1. If the capability has an inline policy, save it in a file named `capability-policy.json`. For an example policy, see [Parameters and policy variables](#provider-capabilities-parameters).

1. If the capability has parameters, save the parameter definitions in a file named `parameters.json`, as in the following example. For `Source`, specify `SERVICE_PROVIDER`, which is the only supported value. Set `IsRequired` to `true` for each parameter that the inline policy uses.

   ```json
   [
       {
           "Name": "BillingBucket",
           "Type": "STRING",
           "Description": "The name of the S3 bucket that contains the billing reports",
           "IsRequired": true,
           "Source": "SERVICE_PROVIDER"
       }
   ]
   ```

1. To create a *Delegation and access* capability, run the following command. Specify `--policy-document`, `--managed-policy-arns`, or both. All other options except `--name` and `--type` are optional.

   ```bash
   aws coda create-capability \
       --name "{{Billing read access}}" \
       --type DELEGATION_AND_ACCESS \
       --description "{{Read access to billing data and billing reports}}" \
       --default-role-name {{AnyCompanyBillingReadOnly}} \
       --managed-policy-arns {{arn:aws:iam::aws:policy/AWSBillingReadOnlyAccess}} \
       --policy-document file://capability-policy.json \
       --parameter-definitions file://parameters.json \
       --tags {{cost-center}}={{12345}}
   ```

   To create a *Delegation only* capability, specify `DELEGATION_ONLY` for `--type`, and omit `--default-role-name`, `--managed-policy-arns`, and `--policy-document`.

   ```bash
   aws coda create-capability \
       --name "{{Partner support entitlement}}" \
       --type DELEGATION_ONLY \
       --description "{{Entitles the customer to AnyCompany partner support}}"
   ```

1. In the output, note the value of `Capability.CapabilityArn`. You use this ARN to add the capability to a package.

------

## List capabilities
<a name="provider-capabilities-list"></a>

You can list the capabilities that you created and filter the list by name or by type. A name filter returns the capabilities whose names contain the value that you specify. The match is case sensitive. You can specify one value for each filter.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Service offering**.

1. On the **My capabilities** tab, view your capabilities in the **Custom capabilities** section.

1. (Optional) To filter the list, in the **Custom capabilities** section, choose **Find capabilities**, choose **Name** or **Type**, and then enter all or part of a name or choose a type.

1. (Optional) To view the policies of a *Delegation and access* capability, choose **View policies** in the **Policies** column.

------
#### [ AWS CLI ]

To list all of the capabilities that you created, run the following command. The `--owner-type` option is required. The output includes the Amazon Resource Name (ARN) of each capability (`CapabilityArn`). Use this ARN to add the capability to a package or to delete the capability.

```bash
aws coda list-capabilities \
    --owner-type SERVICE_PROVIDER
```

To list the capabilities whose names contain a value, run the following command.

```bash
aws coda list-capabilities \
    --owner-type SERVICE_PROVIDER \
    --name Comparison=CONTAINS,Value={{Billing}}
```

To list the capabilities of one type, run the following command.

```bash
aws coda list-capabilities \
    --owner-type SERVICE_PROVIDER \
    --type Comparison=EQUALS,Value=DELEGATION_AND_ACCESS
```

To view one capability, including its policies, parameter definitions, and tags, run the following command.

```bash
aws coda get-capability \
    --capability-arn {{arn:aws:coda::111122223333:capability/examplecapability1}}
```

------

## Delete a capability
<a name="provider-capabilities-delete"></a>

Deleting a capability is permanent. You can delete only the capabilities that you created, and only when both of the following are true:
+ No delegation in `REQUESTED`, `ACCEPTED`, or `SUSPENDED` status uses it. Cancel or revoke those delegations, or wait until they end.
+ No package includes it. You can't remove a capability from a package, so delete each package that includes it. To find and delete those packages, see [List packages](provider-packages.md#provider-packages-list) and [Delete a package](provider-packages.md#provider-packages-delete).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Service offering**.

1. On the **My capabilities** tab, in the **Custom capabilities** section, select the capability.

1. Choose **Delete**.

1. In the **Delete capability** dialog box, choose **Delete**.

The capability no longer appears in the **Custom capabilities** section.

------
#### [ AWS CLI ]

Run the following command.

```bash
aws coda delete-capability \
    --capability-arn {{arn:aws:coda::111122223333:capability/examplecapability1}}
```

There is no output for this command.

------