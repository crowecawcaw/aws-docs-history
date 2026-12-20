

# Managing the session context mapping

The session context mapping defines how your operators are identified in customer accounts. AWS IAM Cross Organization Delegation and Access (IAM CODA) adds the mapped values to each operator's session as session context keys.

Your account has one session context mapping, which applies to all of your operators. The mapping has the following fields.


| Field | Session context key | Required | Description | 
| --- | --- | --- | --- | 
| `OperatorEntity` | `aws:CodaOperatorEntity` | Yes | The organization that the operator belongs to, such as your company name. | 
| `Operator` | `aws:CodaOperator` | Yes | The individual operator, such as a user name or a service account ID. Use a value that is unique to each operator, so that customers can attribute actions to one operator. | 
| `OperatorDepartment` | `aws:CodaOperatorDepartment` | No | The operator's department, such as Engineering or Sales. | 
| `OperatorTeam` | `aws:CodaOperatorTeam` | No | The operator's team, such as Platform or Support. | 

You must define the mapping before your operators can access customer accounts. Customers can see the values, so don't map information that you don't want to share. For more information about the session context keys and where they appear in AWS CloudTrail, see [Context keys in customer CloudTrail logs](logging-using-cloudtrail.md#logging-using-cloudtrail-context-keys).

## Value expressions
<a name="provider-session-context-mapping-values"></a>

A value can be literal text, one or more variables, or a combination. Variables use the syntax of AWS Identity and Access Management (IAM) policy variables. For more information, see [IAM policy elements: Variables and tags](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_variables.html) in the *IAM User Guide*. The following table shows examples.


| To do this | Use | Example | 
| --- | --- | --- | 
| Set a fixed value | Literal text | `AnyCompany` | 
| Take a value from the operator's principal | A variable | `${aws:PrincipalTag/team}` | 
| Combine values | Variables and literal text | `${aws:PrincipalAccount}/${aws:userid}` | 
| Provide a fallback | A default value | `${aws:PrincipalTag/team, 'none'}` | 

The following rules apply to a value:

Variables  
You can use only these variables: `aws:PrincipalTag/{{tag-key}}`, `aws:PrincipalArn`, `aws:userid`, `aws:PrincipalAccount`, and `aws:PrincipalOrgID`. The tag key in a variable can't contain spaces. You can't use the special-character variables `${*}`, `${?}`, and `${$}`.

Length  
A value can be up to 256 characters, before and after IAM CODA resolves the variables. The resolved values together also have a limit, so keep them short. If they are too long, the operator can't get access.

Characters  
Literal text, default values, and resolved values can contain only letters, numbers, spaces, and the following characters: `_ . : / = + - @`

Values that don't resolve  
If a variable has no value and no default, the whole value doesn't resolve. IAM CODA omits an optional key that doesn't resolve. If a required field doesn't resolve, the operator can't get access: `IssueGrantContext` fails with `ValidationException`.

Resolved values that aren't valid  
If a resolved value is longer than 256 characters or contains a character that isn't allowed, the operator can't get access, even if the field is optional.

## Set the tags that the mapping uses
<a name="provider-session-context-mapping-tags"></a>

An expression such as `${aws:PrincipalTag/team}` takes its value from the tags of the operator's principal. You set these tags outside IAM CODA. How you set them depends on how your operators sign in:
+ **IAM users and roles** – Tag the user or role. For more information, see [Tags for AWS Identity and Access Management resources](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_tags.html) in the *IAM User Guide*.
+ **Federation through SAML or OpenID Connect (OIDC), or role assumption** – Pass session tags. For more information, see [Pass session tags in AWS STS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_session-tags.html) in the *IAM User Guide*.
+ **AWS IAM Identity Center** – Configure IAM Identity Center to pass user attributes as session tags. In IAM Identity Center, this setting is on the **Attributes for access control** page. For more information, see [Attributes for access control](https://docs.aws.amazon.com/singlesignon/latest/userguide/attributesforaccesscontrol.html) in the *AWS IAM Identity Center User Guide*. To get the attributes from your identity provider, see [Attribute mappings between IAM Identity Center and External Identity Providers directory](https://docs.aws.amazon.com/singlesignon/latest/userguide/attributemappingsconcept.html) in the *AWS IAM Identity Center User Guide*.

These tags determine how your operators are identified to customers, so control who can set and change them. For more information, see [Controlling access to and for IAM users and roles using tags](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_iam-tags.html) in the *IAM User Guide*.

If the mapping uses `${aws:userid}`, also control who can choose the role session name. For an operator who uses an IAM role, `${aws:userid}` includes the role session name.

## Define or change the mapping
<a name="provider-session-context-mapping-define"></a>

**Important**  
Changing the mapping changes how your operators are identified in every customer account. The change applies the next time that an operator gets a grant context. If customers use the session context keys in their policies, a change can also affect your operators' access. Tell those customers before you change the mapping.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Access management**.

1. In the **Session context map** section, choose **Edit**.

1. In the **Session context mapping** dialog box, do the following:

   1. For **Entity**, enter a value or an expression.

   1. (Optional) For **Department**, enter a value or an expression.

   1. (Optional) For **Team**, enter a value or an expression.

   1. For **Operator**, enter a value or an expression.

1. Choose **Save**.

The mapping appears in the **Session context map** section.

To change the mapping later, use the same procedure.

------
#### [ AWS CLI ]

1. Save the mapping in a file named `mapping.json`. The following example sets a fixed value, a value from a variable, a value with a default, and a value that combines two tags.

   ```json
   {
       "OperatorEntity": "AnyCompany",
       "Operator": "${aws:userid}",
       "OperatorDepartment": "${aws:PrincipalTag/department, 'unassigned'}",
       "OperatorTeam": "${aws:PrincipalTag/region}-${aws:PrincipalTag/team}"
   }
   ```

1. Run the following command.

   ```bash
   aws coda update-settings \
       --session-context-mapping file://mapping.json
   ```

In this example, an operator whose principal has the tags `region=emea` and `team=support`, and no `department` tag, gets the following values:
+ `aws:CodaOperatorEntity` – `AnyCompany`
+ `aws:CodaOperator` – The value of `aws:userid` for the operator's principal
+ `aws:CodaOperatorDepartment` – `unassigned`
+ `aws:CodaOperatorTeam` – `emea-support`

The command replaces the entire mapping. To change the mapping later, run the command again with all of the fields.

------

## View the mapping
<a name="provider-session-context-mapping-view"></a>

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Access management**.

1. View the mapping in the **Session context map** section.

------
#### [ AWS CLI ]

Run the following command.

```bash
aws coda get-settings
```

------