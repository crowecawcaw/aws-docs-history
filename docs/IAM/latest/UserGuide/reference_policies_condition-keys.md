

# AWS global condition context keys

When a [principal](https://docs.aws.amazon.com/glossary/latest/reference/glos-chap.html?icmpid=docs_homepage_addtlrcs#principal) makes a [request](intro-structure.md#intro-structure-request) to AWS, AWS gathers the request information into a [request context](intro-structure.md#intro-structure-request). You can use the `Condition` element of a JSON policy to compare keys in the request context with key values that you specify in your policy. Request information is provided by different sources, including the principal making the request, the resource the request is made against, and the metadata about the request itself.

**Global condition keys** can be used across all AWS services. While these condition keys can be used in all policies, the key is not available in every request context. For example, the `aws:SourceAccount` condition key is only available when the call to your resource is made directly by an [AWS service principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-services). To learn more about the circumstances under which a global key is included in the request context, see the **Availability** information for each key.

Some individual services create their own condition keys that are available in the request context for other services. **Cross-service condition keys** are a type of global condition key that include a prefix matching the name of the service, such as `ec2:` or `lambda:`, but are available across other services.

**Service-specific condition keys** are defined for use with an individual AWS service. For example, Amazon S3 lets you write a policy with the `s3:VersionId` condition key to limit access to a specific version of an Amazon S3 object. This condition key is unique to the service, meaning it only works with requests to the Amazon S3 service. For condition keys that are service-specific, see [Actions, Resources, and Condition Keys for AWS Services](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html) and choose the service whose keys you want to view. 

**Note**  
If you use condition keys that are available only in some circumstances, you can use the [IfExists](reference_policies_elements_condition_operators.md#Conditions_IfExists) versions of the condition operators. If the condition keys are missing from a request context, the policy can fail the evaluation. For example, use the following condition block with `...IfExists` operators to match when a request comes from a specific IP range or from a specific VPC. If either or both keys are not included in the request context, the condition still returns `true`. The values are only checked if the specified key is included in the request context. For more information about how a policy is evaluated when a key is not present for other operators, see [ Condition operators](reference_policies_elements_condition_operators.md).  

```json
"Condition": {
    "IpAddressIfExists": {"aws:SourceIp" : ["xxx"] },
    "StringEqualsIfExists" : {"aws:SourceVpc" : ["yyy"]} 
}
```

**Important**  
To compare your condition against a request context with multiple key values, you must use the `ForAllValues` or `ForAnyValue` set operators. Use set operators only with multivalued condition keys. Do not use set operators with single-valued condition keys. For more information, see [Set operators for multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys).


| Properties of the principal | Properties of a role session | Properties of the network | Properties of the resource | Properties of the request | Properties of the user, agent, or workload identity behind a role session | 
| --- | --- | --- | --- | --- | --- | 
| `aws:PrincipalArn`<br />`aws:PrincipalAccount`<br />`aws:PrincipalOrgPaths`<br />`aws:PrincipalOrgID`<br />`aws:PrincipalTag/*tag-key*`<br />`aws:PrincipalIsAWSService`<br />`aws:PrincipalServiceName`<br />`aws:PrincipalServiceNamesList`<br />`aws:PrincipalType`<br />`aws:userid`<br />`aws:username` | `aws:AssumedRoot`<br />`aws:FederatedProvider`<br />`aws:CrossPartitionSourceRegion`<br />`aws:TokenIssueTime`<br />`aws:SignInSessionArn`<br />`aws:MultiFactorAuthAge`<br />`aws:MultiFactorAuthPresent`<br />`aws:ChatbotSourceArn`<br />`aws:Ec2InstanceSourceVpc`<br />`aws:Ec2InstanceSourcePrivateIPv4`<br />`aws:SourceIdentity`<br />`aws:ViaCustomerDomain`<br />`aws:CodaOperatorEntity`<br />`aws:CodaOperatorDepartment`<br />`aws:CodaOperatorTeam`<br />`aws:CodaDelegationArn`<br />`aws:CodaOperator`<br />`ec2:RoleDelivery`<br />`ec2:SourceInstanceArn`<br />`glue:RoleAssumedBy`<br />`glue:CredentialIssuingService`<br />`codebuild:BuildArn`<br />`codebuild:ProjectArn`<br />`lambda:SourceFunctionArn`<br />`ssm:SourceInstanceArn`<br />`identitystore:UserId` | `aws:SourceIp`<br />`aws:SourceVpc`<br />`aws:SourceVpcArn`<br />`aws:SourceVpce`<br />`aws:VpceAccount`<br />`aws:VpceOrgID`<br />`aws:VpceOrgPaths`<br />`aws:VpcSourceIp` | `aws:ResourceAccount`<br />`aws:ResourceOrgID`<br />`aws:ResourceOrgPaths`<br />`aws:ResourceTag/*tag-key*` | `aws:CalledVia`<br />`aws:CalledViaFirst`<br />`aws:CalledViaLast`<br />`aws:CalledViaAWSMCP`<br />`aws:ViaAWSService`<br />`aws:ViaAWSMCPService`<br />`aws:CurrentTime`<br />`aws:EpochTime`<br />`aws:referer`<br />`aws:RequestedRegion`<br />`aws:RequestTag/*tag-key*`<br />`aws:TagKeys`<br />`aws:SecureTransport`<br />`aws:SourceAccount`<br />`aws:SourceArn`<br />`aws:SourceOrgID`<br />`aws:SourceOrgPaths`<br />`aws:UserAgent`<br />`aws:IsMcpServiceAction`<br />`aws:BackgroundJobResource` | `aws:OriginIdentity/Subject`<br />`aws:OriginIdentity/SubjectType`<br />`aws:OriginIdentity/Issuer`<br />`aws:OriginIdentity/FederatedProviderArn`<br />`aws:OriginIdentity/IdentityProviderAccount`<br />`aws:OriginIdentity/IdentityProviderOrgID`<br />`aws:OriginIdentity/InitialAWSSessionIssueTime`<br />`aws:OriginIdentity/InitialAWSSessionAge`<br />`aws:TransactionContext/IdentityProvider/<TargetKey>`<br />`aws:IdentityCenterInstanceArn`<br />`aws:IdentityStoreArn`<br />`aws:OriginIdentity/WorkloadIdentityTemplateArn`<br />`aws:OriginIdentity/IssuedFor`<br />`aws:WorkloadAttestation/<tier>/<provider>/<key>` | 

## Sensitive condition keys
<a name="condition-keys-sensitive"></a>

The following condition keys are considered sensitive. The use of wildcards in these condition keys does not have any valid use cases, even with a substring of the key value with a wildcard. This is because the wildcard might match the condition key to any value, which could pose a security risk.
+ `aws:PrincipalAccount`
+ `aws:PrincipalOrgID`
+ `aws:ResourceAccount`
+ `aws:ResourceOrgID`
+ `aws:SourceAccount`
+ `aws:SourceOrgID`
+ `aws:SourceVpc`
+ `aws:SourceVpce`
+ `aws:VpceAccount`
+ `aws:VpceOrgID`

## Properties of the principal
<a name="condition-keys-principal-properties"></a>

Use the following condition keys to compare details about the principal making the request with the principal properties that you specify in the policy. For a list of principals that can make requests, see [How to specify a principal](reference_policies_elements_principal.md#Principal_specifying).

### aws:PrincipalArn
<a name="condition-keys-principalarn"></a>

Use this key to compare the [Amazon Resource Name](reference_identifiers.md#identifiers-arns) (ARN) of the principal that made the request with the ARN that you specify in the policy. For IAM roles, the request context returns the ARN of the role, not the ARN of the user that assumed the role. 
+ **Availability** – This key is included in the request context for all signed requests. Anonymous requests do not include this key. You can specify the following types of principals in this condition key: 
  + IAM role
  + IAM user
  + AWS STS federated user principal
  + AWS account root user
+ **Data type** – ARN

  AWS recommends that you use [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN) instead of [string operators](reference_policies_elements_condition_operators.md#Conditions_String) when comparing ARNs.
+ **Value type** – Single-valued
+ **Example values** The following list shows the request context value returned for different types of principals that you can specify in the `aws:PrincipalArn` condition key:
  + **IAM role** – The request context contains the following value for condition key `aws:PrincipalArn`. Do not specify the assumed role session ARN as a value for this condition key. For more information about the assumed role session principal, see [Role session principals](reference_policies_elements_principal.md#principal-role-session).

    ```
    arn:aws:iam::123456789012:role/role-name
    ```
  + **IAM user** – The request context contains the following value for condition key `aws:PrincipalArn`.

    ```
    arn:aws:iam::123456789012:user/{{user-name}}
    ```
  + **AWS STS federated user principals** – The request context contains the following value for condition key `aws:PrincipalArn`.

    ```
    arn:aws:sts::123456789012:federated-user/{{user-name}}
    ```
  + **AWS account root user** – The request context contains the following value for condition key `aws:PrincipalArn`. When you specify the root user ARN as the value for the `aws:PrincipalArn` condition key, it limits permissions only for the root user of the AWS account. This is different from specifying the root user ARN in the principal element of a resource-based policy, which delegates authority to the AWS account. For more information about specifying the root user ARN in the principal element of a resource-based policy, see [AWS account principals](reference_policies_elements_principal.md#principal-accounts). 

    ```
    arn:aws:iam::123456789012:root
    ```

You can specify the root user ARN as a value for condition key `aws:PrincipalArn` in AWS Organizations service control policies (SCPs). SCPs are a type of organization policy used to manage permissions in your organization and affect only member accounts in the organization. An SCP restricts permissions for IAM users and roles in member accounts, including the member account's root user. For more information about the effect of SCPs on permissions, see [SCP effects on permissions](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html#scp-effects-on-permissions) in the *AWS Organizations User Guide*.

### aws:PrincipalAccount
<a name="condition-keys-principalaccount"></a>

Use this key to compare the account to which the requesting principal belongs with the account identifier that you specify in the policy. For anonymous requests, the request context returns `anonymous`.
+ **Availability** – This key is included in the request context for all requests, including anonymous requests.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

In the following example, access is denied except to principals with the account number `123456789012`.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "DenyAccessFromPrincipalNotInSpecificAccount",
      "Action": "{{service}}:*",
      "Effect": "Deny",
      "Resource": [
        "arn:aws:{{service:us-east-1:111122223333:resource}}"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:PrincipalAccount": [
            "123456789012"
          ]
        }
      }
    }
  ]
}
```

------

### aws:PrincipalOrgPaths
<a name="condition-keys-principalorgpaths"></a>

Use this key to compare the AWS Organizations path for the principal who is making the request to the path in the policy. That principal can be an IAM user, IAM role, AWS STS federated user principal, or AWS account root user. In a policy, this condition key ensures that the requester is an account member within the specified organization root or organizational units (OUs) in AWS Organizations. An AWS Organizations path is a text representation of the structure of an AWS Organizations entity. For more information about using and understanding paths, see [Understand the AWS Organizations entity path](access_policies_last-accessed-view-data-orgs.md#access_policies_last-accessed-viewing-orgs-entity-path).
+ **Availability** – This key is included in the request context only if the principal is a member of an organization. Anonymous requests do not include this key.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String) (list)
+ **Value type** – Multivalued

**Note**  
Organization IDs are globally unique but OU IDs and root IDs are unique only within an organization. This means that no two organizations share the same organization ID. However, another organization might have an OU or root with the same ID as yours. We recommend that you always include the organization ID when you specify an OU or root.

For example, the following condition returns `true` for principals in accounts that are attached directly to the `ou-ab12-22222222` OU, but not in its child OUs.

```json
"Condition" : { "ForAnyValue:StringEquals" : {
     "aws:PrincipalOrgPaths":["o-a1b2c3d4e5/r-ab12/ou-ab12-11111111/ou-ab12-22222222/"]
}}
```

The following condition returns `true` for principals in an account that is attached directly to the OU or any of its child OUs. When you include a wildcard, you must use the `StringLike` condition operator.

```json
"Condition" : { "ForAnyValue:StringLike" : {
     "aws:PrincipalOrgPaths":["o-a1b2c3d4e5/r-ab12/ou-ab12-11111111/ou-ab12-22222222/*"]
}}
```

The following condition returns `true` for principals in an account that is attached directly to any of the child OUs, but not directly to the parent OU. The previous condition is for the OU or any children. The following condition is for only the children (and any children of those children).

```json
"Condition" : { "ForAnyValue:StringLike" : {
     "aws:PrincipalOrgPaths":["o-a1b2c3d4e5/r-ab12/ou-ab12-11111111/ou-ab12-22222222/ou-*"]
}}
```

The following condition allows access for every principal in the `o-a1b2c3d4e5` organization, regardless of their parent OU.

```json
"Condition" : { "ForAnyValue:StringLike" : {
     "aws:PrincipalOrgPaths":["o-a1b2c3d4e5/*"]
}}
```

`aws:PrincipalOrgPaths` is a multivalued condition key. Multivalued keys can have multiple values in the request context. When you use multiple values with the `ForAnyValue` condition operator, the principal's path must match one of the paths listed in the policy. For more information about multivalued condition keys, see [Set operators for multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys).

```json
    "Condition": {
        "ForAnyValue:StringLike": {
            "aws:PrincipalOrgPaths": [
                "o-a1b2c3d4e5/r-ab12/ou-ab12-33333333/*",
                "o-a1b2c3d4e5/r-ab12/ou-ab12-22222222/*"
            ]
        }
    }
```

### aws:PrincipalOrgID
<a name="condition-keys-principalorgid"></a>

Use this key to compare the identifier of the organization in AWS Organizations to which the requesting principal belongs with the identifier specified in the policy.
+ **Availability** – This key is included in the request context only if the principal is a member of an organization. Anonymous requests do not include this key.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

This global key provides an alternative to listing all the account IDs for all AWS accounts in an organization. You can use this condition key to simplify specifying the `Principal` element in a [resource-based policy](access_policies_identity-vs-resource.md). You can specify the [organization ID](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_org_details.html) in the condition element. When you add and remove accounts, policies that include the `aws:PrincipalOrgID` key automatically include the correct accounts and don't require manual updating.

For example, the following Amazon S3 bucket policy allows members of any account in the `o-xxxxxxxxxxx` organization to add an object into the `amzn-s3-demo-bucket` bucket. 

------
#### [ JSON ]

****  

```json
 {
  "Version":"2012-10-17",		 	 	 
  "Statement": {
    "Sid": "AllowPutObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/*",
    "Condition": {"StringEquals":
      {"aws:PrincipalOrgID":"o-xxxxxxxxxxx"}
    }
  }
}
```

------

**Note**  
This global condition also applies to the management account of an AWS organization. This policy prevents all principals outside of the specified organization from accessing the Amazon S3 bucket. This includes any AWS services that interact with your internal resources, such as AWS CloudTrail sending log data to your Amazon S3 buckets. To learn how you can safely grant access for AWS services, see [aws:PrincipalIsAWSService](#condition-keys-principalisawsservice).

For more information about AWS Organizations, see [What Is AWS Organizations?](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html) in the *AWS Organizations User Guide*.

### aws:PrincipalTag/*tag-key*
<a name="condition-keys-principaltag"></a>

Use this key to compare the tag attached to the principal making the request with the tag that you specify in the policy. If the principal has more than one tag attached, the request context includes one `aws:PrincipalTag` key for each attached tag key.
+ **Availability** – This key is included in the request context if the principal is using an IAM user with attached tags. It is included for a principal using an IAM role with attached tags or [session tags](id_session-tags.md). Anonymous requests do not include this key.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

You can add custom attributes to a user or role in the form of a key-value pair. For more information about IAM tags, see [Tags for AWS Identity and Access Management resources](id_tags.md). You can use `aws:PrincipalTag` to [control access](access_iam-tags.md#access_iam-tags_control-principals) for AWS principals.

This example shows how you might create an identity-based policy that allows users with the **department=hr** tag to manage IAM users, groups, or roles. To use this policy, replace the {{italicized placeholder text}} in the example policy with your own information. Then, follow the directions in [create a policy](access_policies_create.md) or [edit a policy](access_policies_manage-edit.md).

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:Get*",
        "iam:List*",
        "iam:Generate*"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalTag/{{department}}": "{{hr}}"
        }
      }
    }
  ]
}
```

------

### aws:PrincipalIsAWSService
<a name="condition-keys-principalisawsservice"></a>

Use this key to check whether the call to your resource is being made directly by an AWS [service principal](reference_policies_elements_principal.md#principal-services). For example, AWS CloudTrail uses the service principal `cloudtrail.amazonaws.com` to write logs to your Amazon S3 bucket. The request context key is set to true when a service uses a service principal to perform a direct action on your resources. The context key is set to false if the service uses the credentials of an IAM principal to make a request on the principal's behalf. It is also set to false if the service uses a [service role or service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#id_roles_terms-and-concepts) to make a call on the principal's behalf.
+ **Availability** – This key is present in the request context for all signed API requests that use AWS credentials. Anonymous requests do not include this key.
+ **Data type** – [Boolean](reference_policies_elements_condition_operators.md#Conditions_Boolean)
+ **Value type** – Single-valued

You can use this condition key to limit access to your trusted identities and expected network locations while safely granting access to AWS services.

In the following Amazon S3 bucket policy example, access to the bucket is restricted unless the request originates from `vpc-111bbb22` or is from a service principal, such as CloudTrail.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "ExpectedNetworkServicePrincipal",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::{{amzn-s3-demo-bucket1}}/AWSLogs/{{AccountNumber}}/*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:SourceVpc": "vpc-111bbb22"
        },
        "BoolIfExists": {
          "aws:PrincipalIsAWSService": "false"
        }
      }
    }
  ]
}
```

------

In the following video, learn more about how you might use the `aws:PrincipalIsAWSService` condition key in a policy.

[![AWS Videos](https://img.youtube.com/vi/gv-_H8a42G4/0.jpg)](https://www.youtube.com/watch?v=gv-_H8a42G4)


### aws:PrincipalServiceName
<a name="condition-keys-principalservicename"></a>

Use this key to compare the [service principal](reference_policies_elements_principal.md#principal-services) name in the policy with the service principal that is making requests to your resources. You can use this key to check whether this call is made by a specific service principal. When a service principal makes a direct request to your resource, the `aws:PrincipalServiceName` key contains the name of the service principal. For example, the AWS CloudTrail service principal name is `cloudtrail.amazonaws.com`.
+ **Availability** – This key is present in the request when the call is made by an AWS service principal. This key is not present in any other situation, including the following:
  + If the service uses a [service role or service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#id_roles_terms-and-concepts) to make a call on the principal's behalf.
  + If the service uses the credentials of an IAM principal to make a request on the principal's behalf.
  + If the call is made directly by an IAM principal.
  + If the call is made by an anonymous requester.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

You can use this condition key to limit access to your trusted identities and expected network locations while safely granting access to an AWS service.

In the following Amazon S3 bucket policy example, access to the bucket is restricted unless the request originates from `vpc-111bbb22` or is from a service principal, such as CloudTrail.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "ExpectedNetworkServicePrincipal",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::{{amzn-s3-demo-bucket1}}/AWSLogs/{{AccountNumber}}/*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:SourceVpc": "vpc-111bbb22",
          "aws:PrincipalServiceName": "cloudtrail.amazonaws.com"
        }
      }
    }
  ]
}
```

------

### aws:PrincipalServiceNamesList
<a name="condition-keys-principalservicenameslist"></a>

This key provides a list of all [service principal](reference_policies_elements_principal.md#principal-services) names that belong to the service. This is an advanced condition key. You can use it to restrict the service from accessing your resource from a specific Region only. Some services might create Regional service principals to indicate a particular instance of the service within a specific Region. You can limit access to a resource to a particular instance of the service. When a service principal makes a direct request to your resource, the `aws:PrincipalServiceNamesList` contains an unordered list of all service principal names associated with the Regional instance of the service.
+ **Availability** – This key is present in the request when the call is made by an AWS service principal. This key is not present in any other situation, including the following:
  + If the service uses a [service role or service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#id_roles_terms-and-concepts) to make a call on the principal's behalf.
  + If the service uses the credentials of an IAM principal to make a request on the principal's behalf.
  + If the call is made directly by an IAM principal.
  + If the call is made by an anonymous requester.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String) (list)
+ **Value type** – Multivalued

`aws:PrincipalServiceNamesList` is a multivalued condition key. Multivalued keys can have multiple values in the request context. You must use the `ForAnyValue` or `ForAllValues` set operators with [string condition operators](reference_policies_elements_condition_operators.md#Conditions_String) for this key. For more information about multivalued condition keys, see [Set operators for multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys).

### aws:PrincipalType
<a name="condition-keys-principaltype"></a>

Use this key to compare the type of principal making the request with the principal type that you specify in the policy. For more information, see [How to specify a principal](reference_policies_elements_principal.md#Principal_specifying). For specific examples of `principal` key values, see [Principal key values](reference_policies_variables.md#principaltable).
+ **Availability** – This key is included in the request context for all requests, including anonymous requests.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

### aws:userid
<a name="condition-keys-userid"></a>

Use this key to compare the requester's principal identifier with the ID that you specify in the policy. For IAM users, the request context value is the user ID. For IAM roles, this value format can vary. For details about how the information appears for different principals, see [How to specify a principal](reference_policies_elements_principal.md#Principal_specifying). For specific examples of `principal` key values, see [Principal key values](reference_policies_variables.md#principaltable).
+ **Availability** – This key is included in the request context for all requests, including anonymous requests.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

### aws:username
<a name="condition-keys-username"></a>

Use this key to compare the requester's user name with the user name that you specify in the policy. For details about how the information appears for different principals, see [How to specify a principal](reference_policies_elements_principal.md#Principal_specifying). For specific examples of `principal` key values, see [Principal key values](reference_policies_variables.md#principaltable).
+ **Availability** – This key is always included in the request context for IAM users. Anonymous requests and requests that are made using the AWS account root user or IAM roles do not include this key. Requests made using IAM Identity Center credentials do not include this key in the context.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

## Properties of a role session
<a name="condition-keys-role-session-properties"></a>

Use the following condition keys to compare properties of the role session at the time the session was generated. These condition keys are only available when a request is made by a principal with role session or federated user principal credentials. The values for these condition keys are embedded in the role’s session token.

A [role](reference_policies_elements_principal.md#principal-roles) is a type of principal. You can also use the condition keys from the [Properties of the principal](#condition-keys-principal-properties) section to evaluate the properties of a role when a role is making a request.

### aws:AssumedRoot
<a name="condition-keys-assumedroot"></a>

Use this key to check whether the request was made using [AssumeRoot](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoot.html). `AssumeRoot` returns short term credentials for a privileged root user session you can use to take privileged actions on member accounts in your organization. For more information, see [Centrally manage root access for member accounts](id_root-user.md#id_root-user-access-management).
+ **Availability** – This key is included in the request context only when the principal uses credentials from [AssumeRoot](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoot.html) to make the request.
+ **Data type** – [Boolean](reference_policies_elements_condition_operators.md#Conditions_Boolean)
+ **Value type** – Single-valued

In the following example, when used as a service control policy, denies the usage of the long term credentials of a root user in an AWS Organizations member account. The policy does not deny `AssumeRoot` sessions from taking the actions allowed by an `AssumeRoot` session.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement":[
       {
          "Effect":"Deny",
          "Action":"*",
          "Resource": "*",
          "Condition":{
             "ArnLike":{
                "aws:PrincipalArn":[
                   "arn:aws:iam::*:root"
                ]
             },
             "Null":{
                "aws:AssumedRoot":"true"
             }
          }
       }
    ]
 }
```

------

### aws:FederatedProvider
<a name="condition-keys-federatedprovider"></a>

Use this key to compare the principal's issuing identity provider (IdP) with the IdP that you specify in the policy. This key applies to an IAM role assumed using the [AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html) AWS STS operation. When the resulting role session's temporary credentials are used to make a request, the request context identifies the IdP that authenticated the original federated identity.
+ **Availability** – This key is present in the role-session of a role that was assumed using OpenID Connect (OIDC) provider, and in the role-trust policy when an OIDC provider is used to call `AssumeRoleWithWebIdentity`.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)\*
+ **Value type** – Single-valued

\* The data type depends on your IdP:
+ If you're using a built-in AWS IdP, like [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/iam-roles.html), the key value will be a **string**. The key value might look like: `cognito-identity.amazonaws.com`.
+ If you're using an IdP that is not built-in to AWS, like [GitHub](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) or [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/associate-service-account-role.html), the key value will be **ARN**. The key value might look like: `arn:aws:iam::{{111122223333}}:oidc-provider/oidc.eks.{{region}}.amazonaws.com/id/{{OIDC_Provider_ID}}`.
+ If you're using [cross-partition identity federation](id_roles_providers_outbound_cross_partition.md), the key value is the **ARN** of the OIDC identity provider in the destination account that trusts the source account's issuer URL. The key value might look like: `arn:aws-cn:iam::{{111122223333}}:oidc-provider/{{issuer-id}}.tokens.sts.global.api.aws`.

For more information on external IdPs and `AssumeRoleWithWebIdentity`, see [Common scenarios](id_federation_common_scenarios.md). For more information, see [Role session principals](reference_policies_elements_principal.md#principal-role-session).

### aws:CrossPartitionSourceRegion
<a name="condition-keys-crosspartitionsourceregion"></a>

Use this key to compare the AWS Region where AWS STS issued a web identity token with the AWS Region that you specify in the policy. When you assume a role across an AWS partition boundary using a token from the [GetWebIdentityToken](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetWebIdentityToken.html) operation, this key holds the source AWS Region where the token was issued. After a policy change propagates, an explicit deny using this key blocks matching requests from existing sessions without waiting for their temporary credentials to expire.
+ **Availability** – This key is present in the request context only for role sessions created through [cross-partition identity federation](id_roles_providers_outbound_cross_partition.md) by calling [AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html) with a token issued by `GetWebIdentityToken`. It is not present for sessions created with tokens from other OpenID Connect (OIDC) identity providers.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued
+ **Policy types** – Use this key in policies that are evaluated for requests made with the role session, including SCPs, RCPs for supported resources, identity-based policies, and resource-based policies. It is not available when the role trust policy is evaluated for the `AssumeRoleWithWebIdentity` call. To restrict the source AWS Region before credentials are returned, use the `{{issuer-host}}:source_region` condition key in the role trust policy.
+ **Role chaining** – This key is not transitive. It is not present in sessions created when the role session assumes another role.

The following example SCP denies every request made with credentials whose token was issued in `us-east-1`.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenySourceRegion",
            "Effect": "Deny",
            "Action": "*",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws:CrossPartitionSourceRegion": "us-east-1"
                }
            }
        }
    ]
}
```

### aws:TokenIssueTime
<a name="condition-keys-tokenissuetime"></a>

Use this key to compare the date and time that temporary security credentials were issued with the date and time that you specify in the policy. 
+ **Availability** – This key is included in the request context only when the principal uses temporary credentials to make the request. The key is not present in AWS CLI, AWS API, or AWS SDK requests that are made using access keys.
+ **Data type** – [Date](reference_policies_elements_condition_operators.md#Conditions_Date)
+ **Value type** – Single-valued

To learn which services support using temporary credentials, see [AWS services that work with IAM](reference_aws-services-that-work-with-iam.md).

### aws:SignInSessionArn
<a name="condition-keys-signinsessionarn"></a>

Use this key to compare your AWS Sign-In OAuth session with the session that you specify in the policy.

When you use an OAuth-based flow such as AWS CLI login (`aws login`) or AWS MCP Server, AWS Sign-In includes a sign-in session ARN in the issued credentials. AWS Sign-In propagates that ARN to subsequent requests made using OAuth access tokens. With this key, you can correlate API activity with the originating sign-in session and apply IAM policies to individual sessions.

For interactive OAuth flows, the refresh token determines the sign-in session ARN lifecycle. A new access token issued during a refresh continues to carry the same sign-in session ARN.

For non-interactive OAuth flows, the access token determines the sign-in session ARN lifecycle. Each new access token contains a new sign-in session ARN.
+ **Availability** – This key is included in the request context when the request originates from an AWS Sign-In OAuth session. This key is not available for console sessions.
+ **Data type** – [ARN](reference_policies_elements_condition_operators.md#Conditions_ARN)
+ **Value type** – Single-valued

Use ARN operators instead of string operators when you compare ARNs.

The following policy denies all actions associated with a specific AWS Sign-In session, although requests from other active sessions continue:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenySpecificSignInSession",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "ArnEquals": {
          "aws:SignInSessionArn": "arn:aws:signin:us-east-1:111122223333:session/session-id"
        }
      }
    }
  ]
}
```

### aws:MultiFactorAuthAge
<a name="condition-keys-multifactorauthage"></a>

Use this key to compare the number of seconds since the requesting principal was authorized using MFA with the number that you specify in the policy. For more information about MFA, see [AWS Multi-factor authentication in IAM](id_credentials_mfa.md).

**Important**  
This condition key is not present for federated identities or requests made using access keys to sign AWS CLI, AWS API, or AWS SDK requests. To learn more about adding MFA protection to API operations with temporary security credentials, see [Secure API access with MFA](id_credentials_mfa_configure-api-require.md).  
To check whether MFA is used to validate IAM federated identities, you can pass the authentication method from your identity provider to AWS as a session tag. For details, see [Pass session tags in AWS STS](id_session-tags.md). To enforce MFA for IAM Identity Center identities, you can [ enable attributes for access control](https://docs.aws.amazon.com/singlesignon/latest/userguide/configure-abac.html) to pass a SAML assertion claim with the authentication method from your identity provider to IAM Identity Center.
+ **Availability** – This key is included in the request context only when the principal uses [temporary security credentials](id_credentials_temp.md) to make the request. Policies with MFA conditions can be attached to:
  + An IAM user or group
  + A resource such as an Amazon S3 bucket, Amazon SQS queue, or Amazon SNS topic
  + The trust policy of an IAM role that can be assumed by a user
+ **Data type** – [Numeric](reference_policies_elements_condition_operators.md#Conditions_Numeric)
+ **Value type** – Single-valued

### aws:MultiFactorAuthPresent
<a name="condition-keys-multifactorauthpresent"></a>

Use this key to check whether multi-factor authentication (MFA) was used to validate the [temporary security credentials](id_credentials_temp.md) that made the request.

**Important**  
This condition key is not present for federated identities or requests made using access keys to sign AWS CLI, AWS API, or AWS SDK requests. To learn more about adding MFA protection to API operations with temporary security credentials, see [Secure API access with MFA](id_credentials_mfa_configure-api-require.md).  
To check whether MFA is used to validate IAM federated identities, you can pass the authentication method from your identity provider to AWS as a session tag. For details, see [Pass session tags in AWS STS](id_session-tags.md). To enforce MFA for IAM Identity Center identities, you can [ enable attributes for access control](https://docs.aws.amazon.com/singlesignon/latest/userguide/configure-abac.html) to pass a SAML assertion claim with the authentication method from your identity provider to IAM Identity Center.
+ **Availability** – This key is included in the request context only when the principal uses temporary credentials to make the request. Policies with MFA conditions can be attached to:
  + An IAM user or group
  + A resource such as an Amazon S3 bucket, Amazon SQS queue, or Amazon SNS topic
  + The trust policy of an IAM role that can be assumed by a user
+ **Data type** – [Boolean](reference_policies_elements_condition_operators.md#Conditions_Boolean)
+ **Value type** – Single-valued

Temporary credentials are used to authenticate IAM roles and IAM users with temporary tokens from [AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) or [GetSessionToken](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetSessionToken.html), and users of the AWS Management Console.

IAM user access keys are long-term credentials, but in some cases, AWS creates temporary credentials on behalf of IAM users to perform operations. In these cases, the `aws:MultiFactorAuthPresent` key is present in the request and set to a value of `false`. There are two common cases where this can happen:
+ IAM users in the AWS Management Console unknowingly use temporary credentials. Users sign into the console using their user name and password, which are long-term credentials. However, in the background, the console generates temporary credentials on behalf of the user. 
+ If an IAM user makes a call to an AWS service, the service re-uses the user's credentials to make another request to a different service. For example, when calling Athena to access an Amazon S3 bucket, or when using CloudFormation to create an Amazon EC2 instance. For the subsequent request, AWS uses temporary credentials.

To learn which services support using temporary credentials, see [AWS services that work with IAM](reference_aws-services-that-work-with-iam.md).

The `aws:MultiFactorAuthPresent` key is not present when an API or CLI command is called with long-term credentials, such as user access key pairs. Therefore we recommend that when you check for this key that you use the `...IfExists` versions of the condition operators.

It is important to understand that the following `Condition` element is ***not*** a reliable way to check whether a request is authenticated using MFA.

```json
#####   WARNING: NOT RECOMMENDED   #####
"Effect" : "Deny",
"Condition" : { "Bool" : { "aws:MultiFactorAuthPresent" : "false" } }
```

This combination of the `Deny` effect, `Bool` element, and `false` value denies requests that can be authenticated using MFA, but were not. This applies only to temporary credentials that support using MFA. This statement does not deny access to requests that are made using long-term credentials, or to requests that are authenticated using MFA. Use this example with caution because its logic is complicated and it does not test whether MFA-authentication was actually used. 

Also do not use the combination of the `Deny` effect, `Null` element, and `true` because it behaves the same way and the logic is even more complicated.

**Recommended Combination**  
We recommend that you use the [`BoolIfExists`](reference_policies_elements_condition_operators.md#Conditions_IfExists) operator to check whether a request is authenticated using MFA.

```json
"Effect" : "Deny",
"Condition" : { "BoolIfExists" : { "aws:MultiFactorAuthPresent" : "false" } }
```

This combination of `Deny`, `BoolIfExists`, and `false` denies requests that are not authenticated using MFA. Specifically, it denies requests from temporary credentials that do not include MFA. It also denies requests that are made using long-term credentials, such as AWS CLI or AWS API operations made using access keys. The `*IfExists` operator checks for the presence of the `aws:MultiFactorAuthPresent` key and whether or not it could be present, as indicated by its existence. Use this when you want to deny any request that is not authenticated using MFA. This is more secure, but can break any code or scripts that use access keys to access the AWS CLI or AWS API. 

**Alternative Combinations**  
You can also use the [`BoolIfExists`](reference_policies_elements_condition_operators.md#Conditions_IfExists) operator to allow MFA-authenticated requests and AWS CLI or AWS API requests that are made using long-term credentials.

```json
"Effect" : "Allow",
"Condition" : { "BoolIfExists" : { "aws:MultiFactorAuthPresent" : "true" } }
```

This condition matches either if the key exists and is present **or** if the key does not exist. This combination of `Allow`, `BoolIfExists`, and `true` allows requests that are authenticated using MFA, or requests that cannot be authenticated using MFA. This means that AWS CLI, AWS API, and AWS SDK operations are allowed when the requester uses their long-term access keys. This combination does not allow requests from temporary credentials that could, but do not include MFA. 

When you create a policy using the IAM console visual editor and choose **MFA required**, this combination is applied. This setting requires MFA for console access, but allows programmatic access with no MFA. 

Alternatively, you can use the `Bool` operator to allow programmatic and console requests only when authenticated using MFA.

```json
"Effect" : "Allow",
"Condition" : { "Bool" : { "aws:MultiFactorAuthPresent" : "true" } }
```

This combination of the `Allow`, `Bool`, and `true` allows only MFA-authenticated requests. This applies only to temporary credentials that support using MFA. This statement does not allow access to requests that were made using long-term access keys, or to requests made using temporary credentials without MFA. 

***Do not*** use a policy construct similar to the following to check whether the MFA key is present:

```json
#####   WARNING: USE WITH CAUTION   #####

"Effect" : "Allow",
"Condition" : { "Null" : { "aws:MultiFactorAuthPresent" : "false" } }
```

This combination of the `Allow` effect, `Null` element, and `false` value allows only requests that can be authenticated using MFA, regardless of whether the request is actually authenticated. This allows all requests that are made using temporary credentials, and denies access for long-term credentials. Use this example with caution because it does not test whether MFA-authentication was actually used. 

### aws:ChatbotSourceArn
<a name="condition-keys-chatbotsourcearn"></a>

Use this key to compare the source chat configuration ARN set by the principal to the chat configuration ARN you specify in the policy of the IAM role associated with your channel configuration. You can authorize requests based on the assume role session initiated by Amazon Q Developer in chat applications.
+ **Availability** – This key is included in the request context by the Amazon Q Developer in chat applications service whenever a role session is assumed. The key value is the chat configuration ARN, such as when you [run an AWS CLI command from a chat channel](https://docs.aws.amazon.com/chatbot/latest/adminguide/chatbot-cli-commands.html).
+ **Data type** – [ARN](reference_policies_elements_condition_operators.md#Conditions_ARN)
+ **Value type** – Single-valued
+ **Example value** – `arn:aws::chatbot::123456789021:chat-configuration/slack-channel/private_channel`

The following policy denies Amazon S3 put requests on the specified bucket for all requests originating from a Slack channel.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "ExampleS3Deny",
            "Effect": "Deny",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/*",
            "Condition": {
                "ArnLike": {
                      "aws:ChatbotSourceArn": "arn:aws:chatbot::*:chat-configuration/slack-channel/*"
                }
            }
        }
    ]
}
```

------

### aws:Ec2InstanceSourceVpc
<a name="condition-keys-ec2instancesourcevpc"></a>

This key identifies the VPC to which Amazon EC2 IAM role credentials were delivered to. You can use this key in a policy with the [`aws:SourceVPC`](#condition-keys-sourcevpc) global key to check if a call is made from a VPC (`aws:SourceVPC`) that matches the VPC where a credential was delivered to (`aws:Ec2InstanceSourceVpc`).
+ **Availability** – This key is included in the request context whenever the requester is signing requests with an Amazon EC2 role credential. It can be used in IAM policies, service control policies, VPC endpoint policies, and resource policies.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

This key can be used with VPC identifier values, but is most useful when used as a variable combined with the `aws:SourceVpc` context key. The `aws:SourceVpc` context key is included in the request context only if the requester uses a VPC endpoint to make the request. Using `aws:Ec2InstanceSourceVpc` with `aws:SourceVpc` allows you to use `aws:Ec2InstanceSourceVpc` more broadly since it compares values that typically change together.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "RequireSameVPC",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
            "aws:SourceVpc": "${aws:Ec2InstanceSourceVpc}"
        },
        "Null": {
          "ec2:SourceInstanceARN": "false"
        },
        "BoolIfExists": {
          "aws:ViaAWSService": "false"
        }
      }
    }
  ]
}
```

------

In the example above, access is denied if the `aws:SourceVpc` value isn’t equal to the `aws:Ec2InstanceSourceVpc` value. The policy statement is limited to only roles used as Amazon EC2 instance roles by testing for the existence of the `ec2:SourceInstanceARN` condition key.

The policy uses `aws:ViaAWSService` to allow AWS to authorize requests when requests are made on behalf of your Amazon EC2 instance roles. For example, when you make a request from an Amazon EC2 instance to an encrypted Amazon S3 bucket, Amazon S3 makes a call to AWS KMS on your behalf. Some of the keys are not present when the request is made to AWS KMS.

### aws:Ec2InstanceSourcePrivateIPv4
<a name="condition-keys-ec2instancesourceprivateip4"></a>

This key identifies the private IPv4 address of the primary elastic network interface to which Amazon EC2 IAM role credentials were delivered. You must use this condition key with its companion key `aws:Ec2InstanceSourceVpc` to make sure that you have a globally unique combination of VPC ID and source private IP. Use this key with `aws:Ec2InstanceSourceVpc` to make sure that a request was made from the same private IP address that the credentials were delivered to.
+ **Availability** – This key is included in the request context whenever the requester is signing requests with an Amazon EC2 role credential. It can be used in IAM policies, service control policies, VPC endpoint policies, and resource policies.
+ **Data type** – [IP address](reference_policies_elements_condition_operators.md#Conditions_IPAddress)
+ **Value type** – Single-valued

**Important**  
This key should not be used alone in an `Allow` statement. Private IP addresses are by definition not globally unique. You should use the `aws:Ec2InstanceSourceVpc` key every time you use the `aws:Ec2InstanceSourcePrivateIPv4` key to specify the VPC your Amazon EC2 instance credentials can be used from.

The following example is a service control policy (SCP) that denies access to all resources unless the request arrives through a VPC Endpoint in the same VPC as the as the role credentials. In this example, `aws:Ec2InstanceSourcePrivateIPv4` limits the credential source to a particular instance based on the source IP.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Deny",
            "Action":  "*",
            "Resource": "*",
            "Condition": {
                "StringNotEquals": {
                    "aws:Ec2InstanceSourceVpc": "${aws:SourceVpc}"
                },                
                "Null": {
                    "ec2:SourceInstanceARN": "false"
                },
                "BoolIfExists": {
                    "aws:ViaAWSService": "false"
                }
            }
        },
        {
            "Effect": "Deny",
            "Action":  "*",
            "Resource": "*",
            "Condition": {
                "StringNotEquals": {
                    "aws:Ec2InstanceSourcePrivateIPv4": "${aws:VpcSourceIp}"
                },                               
                "Null": {
                    "ec2:SourceInstanceARN": "false"
                },
                "BoolIfExists": {
                    "aws:ViaAWSService": "false"
                }
            }
        }
    ]
}
```

------

### aws:SourceIdentity
<a name="condition-keys-sourceidentity"></a>

Use this key to compare the source identity that was set by the principal with the source identity that you specify in the policy. 
+ **Availability** – This key is included in the request context after a source identity has been set when a role is assumed using any AWS STS assume-role CLI command, or AWS STS `AssumeRole` API operation.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

You can use this key in a policy to allow actions in AWS by principals that have set a source identity when assuming a role. Activity for the role's specified source identity appears in [AWS CloudTrail](cloudtrail-integration.md#cloudtrail-integration_signin-tempcreds). This makes it easier for administrators to determine who or what performed actions with a role in AWS.

Unlike [`sts:RoleSessionName`](reference_policies_iam-condition-keys.md#ck_rolesessionname), after the source identity is set, the value cannot be changed. It is present in the request context for all actions taken by the role. The value persists into subsequent role sessions when you use the session credentials to assume another role. Assuming one role from another is called [role chaining](id_roles.md#iam-term-role-chaining). 

The [`sts:SourceIdentity`](reference_policies_iam-condition-keys.md#ck_sourceidentity) key is present in the request when the principal initially sets a source identity while assuming a role using any AWS STS assume-role CLI command, or AWS STS `AssumeRole` API operation. The `aws:SourceIdentity` key is present in the request for any actions that are taken with a role session that has a source identity set.

The following role trust policy for `CriticalRole` in account `111122223333` contains a condition for `aws:SourceIdentity` that prevents a principal without a source identity that is set to Saanvi or Diego from assuming the role.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "AssumeRoleIfSourceIdentity",
            "Effect": "Allow",
            "Principal": {"AWS": "arn:aws:iam::123456789012:role/CriticalRole"},
            "Action": [
                "sts:AssumeRole",
                "sts:SetSourceIdentity"
            ],
            "Condition": {
                "StringLike": {
                    "aws:SourceIdentity": ["Saanvi","Diego"]
                }
            }
        }
    ]
}
```

------

To learn more about using source identity information, see [Monitor and control actions taken with assumed roles](id_credentials_temp_control-access_monitor.md).

### aws:CodaOperatorEntity
<a name="condition-keys-codaoperatorentity"></a>

Use this key to compare the entity or company name of the AWS IAM Cross Organization Delegation and Access (CODA) service provider operator who obtained the session with the entity that you specify in the policy. The value comes from the service provider and is not an identity that AWS has verified.
+ **Availability** – This key is included in the request context for every session obtained by redeeming a CODA context assertion.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

### aws:CodaOperatorDepartment
<a name="condition-keys-codaoperatordepartment"></a>

Use this key to compare the department of the CODA service provider operator who obtained the session with the department that you specify in the policy. The value comes from the service provider and is not an identity that AWS has verified.
+ **Availability** – This key is included in the request context only if the service provider has mapped this attribute. Sessions obtained without it do not include this key.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

### aws:CodaOperatorTeam
<a name="condition-keys-codaoperatorteam"></a>

Use this key to compare the team of the CODA service provider operator who obtained the session with the team that you specify in the policy. The value comes from the service provider and is not an identity that AWS has verified.
+ **Availability** – This key is included in the request context only if the service provider has mapped this attribute. Sessions obtained without it do not include this key.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

### aws:CodaDelegationArn
<a name="condition-keys-codadelegationarn"></a>

Use this key to compare the ARN of the CODA delegation that authorized the session with the ARN that you specify in the policy.
+ **Availability** – This key is included in the request context for every session obtained by redeeming a CODA context assertion.
+ **Data type** – [ARN](reference_policies_elements_condition_operators.md#Conditions_ARN)
+ **Value type** – Single-valued

### aws:CodaOperator
<a name="condition-keys-codaoperator"></a>

Use this key to compare the identifier of the CODA service provider operator who obtained the session with the identifier that you specify in the policy. The value comes from the service provider and is not an identity that AWS has verified.
+ **Availability** – This key is included in the request context for every session obtained by redeeming a CODA context assertion.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

### ec2:RoleDelivery
<a name="condition-keys-ec2-role-delivery"></a>

Use this key to compare the version of the instance metadata service in the signed request with the IAM role credentials for Amazon EC2. The instance metadata service distinguishes between IMDSv1 and IMDSv2 requests based on whether, for any given request, either the `PUT` or `GET` headers, which are unique to IMDSv2, are present in that request.
+ **Availability** – This key is included in the request context whenever the role session is created by an Amazon EC2 instance.
+ **Data type** – [Numeric](reference_policies_elements_condition_operators.md#Conditions_Numeric)
+ **Value type** – Single-valued
+ **Example values** – 1.0, 2.0

You can configure the Instance Metadata Service (IMDS) on each instance so that local code or users must use IMDSv2. When you specify that IMDSv2 must be used, IMDSv1 no longer works.
+ Instance Metadata Service Version 1 (IMDSv1) – A request/response method 
+ Instance Metadata Service Version 2 (IMDSv2) – a session-oriented method

For information about how to configure your instance to use IMDSv2, see [Configure the instance metadata options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html).

In the following example, access is denied if the ec2:RoleDelivery value in the request context is 1.0 (IMDSv1). This policy statement can be applied generally because, if the request is not signed by Amazon EC2 role credentials, it has no effect.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
               {
            "Sid": "RequireAllEc2RolesToUseV2",
            "Effect": "Deny",
            "Action": "*",
            "Resource": "*",
            "Condition": {
                "NumericLessThan": {
                    "ec2:RoleDelivery": "2.0"
                }
            }
        }
    ]
}
```

------

For more information, see [Example policies for working with instance metadata](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ExamplePolicies_EC2.html#iam-example-instance-metadata).

### ec2:SourceInstanceArn
<a name="condition-keys-ec2-source-instance-arn"></a>

Use this key to compare the ARN of the instance from which the role’s session was generated.
+ **Availability** – This key is included in the request context whenever the role session is created by an Amazon EC2 instance.
+ **Data type** – [ARN](reference_policies_elements_condition_operators.md#Conditions_ARN)
+ **Value type** – Single-valued
+ **Example value** – arn:aws:ec2:us-west-2:111111111111:instance/instance-id

For policy examples, see [Allow a specific instance to view resources in other AWS services](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ExamplePolicies_EC2.html#iam-example-source-instance).

### glue:RoleAssumedBy
<a name="condition-keys-glue-role-assumed-by"></a>

The AWS Glue service sets this condition key for each AWS API request where AWS Glue makes a request using a service role on the customer's behalf (not by a job or developer endpoint, but directly by the AWS Glue service). Use this key to verify whether a call to an AWS resource came from the AWS Glue service.
+ **Availability** – This key is included in the request context when AWS Glue makes a request using a service role on the customer's behalf.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued
+ **Example value** – This key is always set to `glue.amazonaws.com`.

The following example adds a condition to allow the AWS Glue service to get an object from an Amazon S3 bucket.

```json
{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/*",
    "Condition": {
        "StringEquals": {
            "glue:RoleAssumedBy": "glue.amazonaws.com"
        }
    }
}
```

### glue:CredentialIssuingService
<a name="condition-keys-glue-credential-issuing"></a>

The AWS Glue service sets this key for each AWS API request using a service role that comes from a job or developer endpoint. Use this key to verify whether a call to an AWS resource came from an AWS Glue job or developer endpoint.
+ **Availability** – This key is included in the request context when AWS Glue makes a request that comes from a job or developer endpoint.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued
+ **Example value** – This key is always set to `glue.amazonaws.com`.

The following example adds a condition that is attached to an IAM role that is used by an AWS Glue job. This ensures certain actions are allowed/denied based on whether the role session is used for an AWS Glue job runtime environment.

```json
{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/*",
    "Condition": {
        "StringEquals": {
            "glue:CredentialIssuingService": "glue.amazonaws.com"
        }
    }
}
```

### codebuild:BuildArn
<a name="condition-keys-codebuild-build-arn"></a>

This key identifies the CodeBuild build ARN that IAM role credentials were delivered to. Use this key to verify whether a call to an AWS resource came from a specific CodeBuild build.

**Note**  
The full value of `codebuild:BuildArn` is not known in advance because it contains the dynamically generated build ID.
+ **Availability** – This key is included in the request context whenever a request is made by a role assumed by CodeBuild.
+ **Data type** – [ARN](reference_policies_elements_condition_operators.md#Conditions_ARN)
+ **Value type** – Single-valued
+ **Example value** – arn:aws:codebuild:us-east-1:123456789012:build/MyBuildProject:12345678-1234-1234-1234-123456789012

The following example allows a specific CodeBuild build to have `s3:GetObject` access to the specified bucket.

```json
{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/*",
    "Condition": {
        "ArnLike": {
            "codebuild:BuildArn": "arn:aws:codebuild:us-east-1:123456789012:build/MyBuildProject:*"
        }
    }
}
```

### codebuild:ProjectArn
<a name="condition-keys-codebuild-project-arn"></a>

This key identifies the CodeBuild project ARN that IAM role credentials were delivered to an CodeBuild build. Use this key to verify whether a call to an AWS resource came from a specific CodeBuild project.
+ **Availability** – This key is included in the request context whenever a request is made by a role assumed by CodeBuild.
+ **Data type** – [ARN](reference_policies_elements_condition_operators.md#Conditions_ARN)
+ **Value type** – Single-valued
+ **Example value** – arn:aws:codebuild:us-east-1:123456789012:project/MyBuildProject

The following example allows any build from a specific CodeBuild project to have `s3:GetObject` access to the specified bucket.

```json
{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/*",
    "Condition": {
        "ArnEquals": {
            "codebuild:ProjectArn": "arn:aws:codebuild:us-east-1:123456789012:project/MyBuildProject"
        }
    }
}
```

### lambda:SourceFunctionArn
<a name="condition-keys-lambda-source-function-arn"></a>

Use this key to identify the Lambda function ARN that IAM role credentials were delivered to. The Lambda service sets this key for each AWS API request that comes from your function's execution environment. Use this key to verify whether a call to an AWS resource came from a specific Lambda function’s code. Lambda also sets this key for some requests that come from outside the execution environment, such as writing logs to CloudWatch and sending traces to X-Ray.
+ **Availability** – This key is included in the request context whenever Lambda function code is invoked.
+ **Data type** – [ARN](reference_policies_elements_condition_operators.md#Conditions_ARN)
+ **Value type** – Single-valued
+ **Example value** – arn:aws:lambda:us-east-1:123456789012:function:TestFunction

The following example allows one specific Lambda function to have `s3:PutObject` access the specified bucket.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "ExampleSourceFunctionArn",
            "Effect": "Allow",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/*",
            "Condition": {
                "ArnEquals": {
                    "lambda:SourceFunctionArn": "arn:aws:lambda:us-east-1:123456789012:function:source_lambda"
                }
            }
        }
    ]
}
```

------

For more information, see [Working with Lambda execution environment credentials](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html#permissions-executionrole-source-function-arn) in the *AWS Lambda Developer Guide*.

### ssm:SourceInstanceArn
<a name="condition-keys-ssm-source-instance-arn"></a>

Use this key to identify the AWS Systems Manager managed instance ARN that IAM role credentials were delivered to. This condition key is not present when the request comes from a managed instance with an IAM role associated with an Amazon EC2 instance profile.
+ **Availability** – This key is included in the request context whenever role credentials are delivered to an AWS Systems Manager managed instance.
+ **Data type** – [ARN](reference_policies_elements_condition_operators.md#Conditions_ARN)
+ **Value type** – Single-valued
+ **Example value** – arn:aws:ec2:us-west-2:111111111111:instance/instance-id

### identitystore:UserId
<a name="condition-keys-identity-store-user-id"></a>

Use this key to compare IAM Identity Center workforce identity in the signed request with the identity specified in the policy. 
+ **Availability** – This key is included when the caller of the request is a user in IAM Identity Center.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued
+ **Example value** – 94482488-3041-7026-18f3-be45837cd0e4

You can find the UserId of a user in IAM Identity Center by making a request to the [GetUserId](https://docs.aws.amazon.com/singlesignon/latest/IdentityStoreAPIReference/API_GetUserId.html) API using the AWS CLI, AWS API, or AWS SDK.

## Properties of the user, agent, or workload identity behind a role session
<a name="condition-keys-agent-workload-identity-properties"></a>

Use the following condition keys to compare identity, session, and attestation details with the values that you specify in the policy. The keys apply to trusted identity propagation (TIP) context established through IAM federation, IAM Identity Center, or IAM Roles Anywhere, and to agent and workload identity context. For details, see [Trusted identity propagation with IAM](id_roles_providers_tip.md) and [Condition keys for agent and workload identity](workload-identity-condition-keys.md).

### aws:OriginIdentity/Subject
<a name="condition-keys-originidentity-subject"></a>

Use this key to compare the identifier of the identity that started the call chain with the identifier that you specify in the policy. Always use it together with `aws:OriginIdentity/Issuer`.
+ **Availability** – Present when the role session carries TIP context from IAM federation, IAM Roles Anywhere, or IAM Identity Center with the [simplified experience for trusted identity propagation](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html), or carries an agent or workload identity.
+ **Data type** – String
+ **Value type** – Single-valued
+ **Example value** – `spiffe://corp.example.com/retail-payments/eks/prod-cluster-1/ns/payments/sa/checkout`

The value depends on how the identity was established. For IAM federation, it is the SAML NameID or assertion attribute, or the OIDC token claim, that identifies the end user, workload, or agent. For IAM Identity Center, it is the user's username. For IAM Roles Anywhere, it is the certificate field that the profile uses. For agent and workload identity, it is the workload identifier.

### aws:OriginIdentity/SubjectType
<a name="condition-keys-originidentity-subjecttype"></a>

Use this key to check whether the origin identity is a workload or a user.
+ **Availability** – The value depends on how the identity was established. For IAM Identity Center sessions that use the [simplified experience for trusted identity propagation](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html), the key is always present with the value `user`. For IAM federation and IAM Roles Anywhere, the value is `user` or `workload`, depending on whether the TIP configuration identifies the end entity as a user or a workload. IAM federation takes the value from a fixed setting or from a SAML assertion attribute or OIDC token claim. IAM Roles Anywhere takes it from the profile. When the configuration doesn't set a subject type, the key is absent. For agent and workload identity, the key is always present with the value `workload`.
+ **Data type** – String
+ **Value type** – Single-valued
+ **Values** – `workload` \| `user`

### aws:OriginIdentity/Issuer
<a name="condition-keys-originidentity-issuer"></a>

Use this key to compare the source that verified the identity with the value that you specify in the policy. A Subject value is unique only within the source that issued it, and two sources can issue the same Subject value. To allow or deny one specific identity, match this key together with `aws:OriginIdentity/Subject`. The value depends on the source:
+ IAM federation with OIDC: the `iss` claim without the `https://` prefix.
+ IAM federation with SAML: the lowercase hexadecimal SHA-384 hash of the DER-encoded public key that AWS STS used to verify the assertion's signature. It isn't the assertion's `<Issuer>` entity ID.
+ IAM Roles Anywhere: the lowercase hexadecimal SHA-384 hash of the DER-encoded CA certificate in the trust anchor.
+ IAM Identity Center: the ARN of the IAM Identity Center instance.
+ Agent and workload identity: the ARN of the workload identity provider.

Use string condition operators, such as `StringEquals` or `StringLike`, with this key, including for workload identity provider ARNs. The value isn't always an ARN, and a statement that uses an ARN condition operator might not take effect when it isn't.
+ **Availability** – Present when `aws:OriginIdentity/Subject` is present. Also present when AWS STS evaluates the role trust policy for an `AssumeRoleWithSAML` request, or for an `AssumeRoleWithWebIdentity` request from an OIDC identity provider, even when TIP isn't configured. Absent for Login with Amazon and Facebook tokens.
+ **Data type** – String
+ **Value type** – Single-valued
+ **Example value** – `arn:aws:iam::o-a1b2c3d4e5:workload-identity-provider/corp-example-prod`

### aws:OriginIdentity/FederatedProviderArn
<a name="condition-keys-originidentity-federatedproviderarn"></a>

Use this key to compare the ARN of the IAM identity provider or IAM Roles Anywhere trust anchor that the TIP context originated from with the ARN that you specify in the policy.
+ **Availability** – Present when the role session carries TIP context from IAM federation or IAM Roles Anywhere. Absent for IAM Identity Center sessions and for agent and workload identity sessions, which carry `aws:OriginIdentity/WorkloadIdentityTemplateArn` instead.
+ **Data type** – ARN
+ **Value type** – Single-valued
+ **Example value** – `arn:aws:iam::111122223333:saml-provider/ExampleProvider`

For more information, see [TIP context keys and runtime claims for IAM federation](id_roles_providers_tip_federation_context_keys.md).

### aws:OriginIdentity/IdentityProviderAccount
<a name="condition-keys-originidentity-idpaccount"></a>

The AWS account where the identity provider that issued the origin identity is configured. Use this key to anchor a policy on the account that configured the provider, instead of the account of the calling role, which role chaining changes.
+ **Availability** – Present when the role session carries TIP context from IAM federation, IAM Roles Anywhere, or IAM Identity Center, or carries an agent or workload identity issued under an account-level template. For IAM Identity Center, the value is the account that owns the instance, whether it's an account instance or an organization instance. Absent for organization-level templates.
+ **Data type** – String
+ **Value type** – Single-valued
+ **Example value** – `111122223333`

AWS STS uses this key and `aws:OriginIdentity/IdentityProviderOrgID` to decide whether TIP context propagates when the session assumes another role. For details, see [Understand where TIP context propagates](id_roles_providers_tip.md#id_roles_providers_tip_propagation).

### aws:OriginIdentity/IdentityProviderOrgID
<a name="condition-keys-originidentity-idporgid"></a>

The organization of the account in `aws:OriginIdentity/IdentityProviderAccount`, or the organization that owns an organization-level workload identity template. Use this key to trust every account in that organization, which `aws:OriginIdentity/IdentityProviderAccount` alone can't express. When this key is absent, `StringEquals` evaluates as false and `StringNotEquals` as true, so an Allow on `StringEquals` doesn't admit the session and a Deny on `StringNotEquals` refuses it. Add `"Null": { "aws:OriginIdentity/IdentityProviderOrgID": "false" }` to keep such a Deny off sessions that don't carry the key.
+ **Availability** – Present when `aws:OriginIdentity/IdentityProviderAccount` is present and that account is in an organization. For an agent or workload identity issued under an organization-level template, this key is present without `aws:OriginIdentity/IdentityProviderAccount` and names the organization that owns the template. Absent, never blank, otherwise.
+ **Data type** – String
+ **Value type** – Single-valued
+ **Example value** – `o-a1b2c3d4e5`

### aws:OriginIdentity/InitialAWSSessionIssueTime
<a name="condition-keys-originidentity-initialawssessionissuetime"></a>

Use this key to compare when AWS STS created the initial IAM federation session with the date and time that you specify in the policy. Use date condition operators with this key.
+ **Availability** – Present on every role session with TIP context from IAM federation, including sessions created by role chaining or by an AWS service on the user's behalf. AWS STS doesn't reset the value when the session assumes another role. Absent for TIP context from IAM Identity Center or IAM Roles Anywhere, and for agent and workload identity sessions.
+ **Data type** – Date
+ **Value type** – Single-valued
+ **Example value** – `1790000000` (whole epoch seconds)

For more information, see [Evaluate the age of the initial IAM federation session](id_roles_providers_tip_federation_context_keys.md#id_roles_providers_tip_federation_context_keys_evaluate_initial_session_age).

### aws:OriginIdentity/InitialAWSSessionAge
<a name="condition-keys-originidentity-initialawssessionage"></a>

Use this key to compare how many seconds have passed since AWS STS created the initial IAM federation session with the number that you specify in the policy. Use numeric condition operators with this key.
+ **Availability** – AWS derives this key for each request made with a session that carries `aws:OriginIdentity/InitialAWSSessionIssueTime`. The key is absent when AWS STS evaluates the role trust policy for the initial `AssumeRoleWithSAML` or `AssumeRoleWithWebIdentity` request, and when an AWS service assumes a role with an extracted context assertion. AWS doesn't store the value in the role session.
+ **Data type** – Numeric
+ **Value type** – Single-valued
+ **Example value** – `3600`

For more information, see [Evaluate the age of the initial IAM federation session](id_roles_providers_tip_federation_context_keys.md#id_roles_providers_tip_federation_context_keys_evaluate_initial_session_age).

### aws:TransactionContext/IdentityProvider/<TargetKey>
<a name="condition-keys-transactioncontext-identityprovider"></a>

Use this key to compare an identity provider claim that you mapped into TIP context with the value that you specify in the policy. Replace `<TargetKey>` with the target key that you configured. If the mapping omits the target key, AWS uses the source key.
+ **Availability** – Present when the role session carries TIP context from IAM federation that includes the mapped claim. There is one key for each mapped claim. When a target key ends with `IssueTime`, AWS also derives a matching key that ends with `Age`, such as `loginAge` for `loginIssueTime`. The suffix is case-sensitive, and the claim must contain an integer number of epoch seconds. Otherwise, the federation request fails. A federation request fails if a mapped target key matches, without regard to case, an `Age` key derived from another target key ending in `IssueTime`. For example, `loginIssueTime` reserves the derived key `loginAge`. The value of the `Age` key is the number of seconds since the issue time. AWS derives the `Age` key for policy evaluation and doesn't store or propagate it.
+ **Data type** – String. The `Age` keys that AWS derives are Numeric. Use numeric condition operators with them.
+ **Value type** – Single-valued

For more information, see [Map identity provider runtime claims](id_roles_providers_tip_federation_context_keys.md#id_roles_providers_tip_federation_context_keys_map_identity_provider_runtime_claims).

### aws:IdentityCenterInstanceArn
<a name="condition-keys-identitycenterinstancearn"></a>

Use this key to compare the ARN of the IAM Identity Center instance associated with the end user or workload with the ARN that you specify in the policy.
+ **Availability** – Present when the role session carries TIP context from IAM Identity Center, or TIP context from IAM federation when group-based access is configured for the IAM identity provider.
+ **Data type** – ARN
+ **Value type** – Single-valued
+ **Example value** – `arn:aws:sso:::instance/ssoins-1111111111111111`

For more information, see [Use the identity context for IAM policies](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-iam-policies.html) in the *IAM Identity Center User Guide* and [Configure group-based access for TIP](id_roles_providers_tip_federation_configure_group_access.md).

### aws:IdentityStoreArn
<a name="condition-keys-identitystorearn"></a>

Use this key to compare the ARN of the identity store associated with the end user or workload with the ARN that you specify in the policy.
+ **Availability** – Present when the role session carries TIP context from IAM Identity Center, or TIP context from IAM federation when group-based access is configured for the IAM identity provider.
+ **Data type** – ARN
+ **Value type** – Single-valued
+ **Example value** – `arn:aws:identitystore::111122223333:identitystore/d-1111111111`

IAM Identity Center sessions also carry `identitystore:IdentityStoreArn` with the same value. Use `aws:IdentityStoreArn` in new policies, because it is the same key on the IAM Identity Center and IAM federation paths.

### aws:OriginIdentity/WorkloadIdentityTemplateArn
<a name="condition-keys-originidentity-templatearn"></a>

**Preview release**  
Agent and workload identity is in preview release for AWS Identity and Access Management (IAM) and is subject to change.

The ARN of the template that built the identity of a workload origin. Agent and workload identity sessions carry this key instead of `aws:OriginIdentity/FederatedProviderArn`.
+ **Availability** – Present when the role session carries an agent or workload identity. Absent for a propagated user identity.
+ **Data type** – ARN
+ **Value type** – Single-valued

### aws:OriginIdentity/IssuedFor
<a name="condition-keys-originidentity-issuedfor"></a>

**Preview release**  
Agent and workload identity is in preview release for AWS Identity and Access Management (IAM) and is subject to change.

The member account that used an organization-level template. Use this key to tell one member account's use of a shared template from another's.
+ **Availability** – Present when the role session carries an agent or workload identity that was created from an organization-level template. Absent for an account-level template.
+ **Data type** – String
+ **Value type** – Single-valued
+ **Example value** – `111122223333`

### aws:WorkloadAttestation/<tier>/<provider>/<key>
<a name="condition-keys-workloadattestation"></a>

**Preview release**  
Agent and workload identity is in preview release for AWS Identity and Access Management (IAM) and is subject to change.

A fact about the workload reported by the service that attested it. Available in attestation policies and role trust policies. For the keys available, see [Condition keys for agent and workload identity](workload-identity-condition-keys.md).
+ **Data type** – String
+ **Value type** – Single-valued
+ **Example key** – `aws:WorkloadAttestation/aws/eks/Namespace`

## Properties of the network
<a name="condition-keys-network-properties"></a>

Use the following condition keys to compare details about the network that the request originated from or passed through with the network properties that you specify in the policy.

### aws:SourceIp
<a name="condition-keys-sourceip"></a>

Use this key to compare the requester's IP address with the IP address that you specify in the policy. The `aws:SourceIp` condition key can only be used for public IP address ranges.
+ **Availability** – This key is included in the request context, except when the requester uses a VPC endpoint to make the request.
+ **Data type** – [IP address](reference_policies_elements_condition_operators.md#Conditions_IPAddress)
+ **Value type** – Single-valued

The `aws:SourceIp` condition key can be used in a policy to allow principals to make requests only from within a specified IP range.

**Note**  
`aws:SourceIp` supports both IPv4 and IPv6 address or range of IP addresses. For a list of AWS services that support IPv6, see [AWS services that support IPv6](https://docs.aws.amazon.com/vpc/latest/userguide/aws-ipv6-support.html) in the *Amazon VPC User Guide*.

For example, you can attach the following identity-based policy to an IAM role. This policy allows the user to put objects into the `amzn-s3-demo-bucket3` Amazon S3 bucket if they make the call from the specified IPv4 address range. This policy also allows an AWS service that uses [Forward access sessions](access_forward_access_sessions.md) to perform this operation on your behalf.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "PrincipalPutObjectIfIpAddress",
            "Effect": "Allow",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::amzn-s3-demo-bucket3/*",
            "Condition": {
                "IpAddress": {
                    "aws:SourceIp": "{{203.0.113.0/24}}"
                }
            }
        }
    ]
}
```

------

If you need to restrict access from networks that support both IPv4 and IPv6 addressing, you can include the IPv4 and IPv6 address or ranges of IP addresses in the IAM policy condition. The following identity-based policy will allow the user to put objects into the `amzn-s3-demo-bucket3` Amazon S3 bucket if the user makes the call from either specified IPv4 or IPv6 address ranges. Before you include IPv6 address ranges in your IAM policy, verify that the AWS service you are working with supports IPv6. For a list of AWS services that support IPv6, see [AWS services that support IPv6](https://docs.aws.amazon.com/vpc/latest/userguide/aws-ipv6-support.html) in the *Amazon VPC User Guide*.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "PrincipalPutObjectIfIpAddress",
            "Effect": "Allow",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::amzn-s3-demo-bucket3/*",
            "Condition": {
                "IpAddress": {
                    "aws:SourceIp": [
                        "{{203.0.113.0/24}}",
                        "{{2001:DB8:1234:5678::/64}}"
                    ]
                }
            }
        }
    ]
}
```

------

If the request comes from a host that uses an Amazon VPC endpoint, then the `aws:SourceIp` key is not available. You should instead use a VPC-specific key such as [aws:VpcSourceIp](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-vpcsourceip). For more information about using VPC endpoints, see [Identity and access management for VPC endpoints and VPC endpoint services](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-iam.html) in the *AWS PrivateLink Guide*.

**Note**  
When AWS services make calls to other AWS services on your behalf (service-to-service calls), certain network-specific authorization context is redacted. If your policy uses this condition key with `Deny` statements, AWS service principals might be unintentionally blocked. To allow AWS services to work properly while maintaining your security requirements, exclude service principals from your `Deny` statements by adding the `aws:PrincipalIsAWSService` condition key with a value of `false`.

### aws:SourceVpc
<a name="condition-keys-sourcevpc"></a>

Use this key to check whether the request travels through the VPC that the VPC endpoint is attached to. In a policy, you can use this key to allow access to only a specific VPC. For more information, see [Restricting Access to a Specific VPC](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies-vpc-endpoint.html#example-bucket-policies-restrict-access-vpc) in the *Amazon Simple Storage Service User Guide*. 
+ **Availability** – This key is included in the request context only if the requester uses a VPC endpoint to make the request.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

In a policy, you can use this key to allow or restrict access to a specific VPC.

For example, you can attach the following identity-based policy to an IAM role to deny `PutObject` to the `amzn-s3-demo-bucket3` Amazon S3 bucket, unless the request is made from the specified VPC ID or by AWS services that use [forward access sessions (FAS)](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html) to make requests on behalf of the role. Unlike with [aws:SourceIp](#condition-keys-sourceip), you must use [aws:ViaAWSService](#condition-keys-viaawsservice) or [aws:CalledVia](#condition-keys-calledvia) to allow FAS requests, because the source VPC of the initial request is not preserved. To allow FAS requests from any AWS MCP server, use [aws:ViaAWSMCPService](#condition-keys-viaawsmcpservice). To allow FAS requests from a specific AWS MCP server, use [aws:CalledViaAWSMCP](#condition-keys-calledviaawsmcp).

**Note**  
This policy does not allow any actions. Use this policy in combination with other policies that allow specific actions.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "PutObjectIfNotVPCID",
      "Effect": "Deny",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::amzn-s3-demo-bucket3/*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:SourceVpc": "vpc-1234567890abcdef0"
        },
        "Bool": {
          "aws:ViaAWSService": "false"
        }
      }
    }
  ]
}
```

------

**Note**  
AWS recommends to use `aws:SourceVpcArn` instead of `aws:SourceVpc` if `aws:SourceVpcArn` is supported by the service you are targeting. Please refer to [aws:SourceVpcArn](#condition-keys-sourcevpcarn) for the list of supported services.

**Note**  
When AWS services make calls to other AWS services on your behalf (service-to-service calls), certain network-specific authorization context is redacted. If your policy uses this condition key with `Deny` statements, AWS service principals might be unintentionally blocked. To allow AWS services to work properly while maintaining your security requirements, exclude service principals from your `Deny` statements by adding the `aws:PrincipalIsAWSService` condition key with a value of `false`.

### aws:SourceVpcArn
<a name="condition-keys-sourcevpcarn"></a>

Use this key to verify the ARN of the VPC that a request passed through using a VPC endpoint. This key returns the ARN of the VPC to which the VPC endpoint is attached.
+ **Availability** – This key is included in the request context for supported services when a request is made through a VPC endpoint. The key is not included for requests made through public service endpoints. The following services support this key:
  + AWS Amplify (prefix: [`amplify`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amplify.html))
  + Amazon API Gateway (prefix: [`apigateway`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_apigateway.html))
  + AWS App Runner (prefix: [`apprunner`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_apprunner.html))
  + AWS AppConfig (prefix: [`appconfig`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appconfig.html))
  + Application Auto Scaling (prefix: [`application-autoscaling`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-autoscaling.html))
  + AWS Application Discovery Service (prefix: [`discovery`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_discovery.html))
  + Amazon AppStream (prefix: [`appstream`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appstream.html))
  + AWS AppSync (prefix: [`appsync`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appsync.html))
  + AWS ARC - Zonal Shift (prefix: [`arc-zonal-shift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_arc-zonal-shift.html))
  + Amazon Athena (prefix: [`athena`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_athena.html))
  + AWS Auto Scaling (prefix: [`autoscaling-plans`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_autoscaling-plans.html))
  + AWS B2B Data Interchange (prefix: [`b2bi`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_b2bi.html))
  + AWS Backup (prefix: [`backup`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_backup.html))
  + AWS Batch (prefix: [`batch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_batch.html))
  + Amazon Bedrock AgentCore (prefix: [`bedrock-agentcore`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_bedrock-agentcore.html))
  + Amazon Braket (prefix: [`braket`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_braket.html))
  + AWS Clean Rooms (prefix: [`cleanrooms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cleanrooms.html))
  + AWS Clean Rooms ML (prefix: [`cleanrooms-ml`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cleanroomsml.html))
  + AWS Cloud Map (prefix: [`servicediscovery`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_servicediscovery.html))
  + AWS CloudHSM (prefix: [`cloudhsmv2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudhsm.html))
  + AWS CloudTrail (prefix: [`cloudtrail`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudtrail.html))
  + Amazon CloudWatch (prefix: [`cloudwatch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudwatch.html))
  + Amazon CloudWatch Application Insights (prefix: [`applicationinsights`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-insights.html))
  + AWS CloudFormation (prefix: [`cloudformation`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudformation.html))
  + Amazon CloudWatch Application Signals (prefix: [`application-signals`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-signals.html))
  + Amazon CloudWatch Internet Monitor (prefix: [`internetmonitor`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_internetmonitor.html))
  + Amazon CloudWatch Logs (prefix: [`logs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_logs.html))
  + Amazon CloudWatch Observability Access Manager (prefix: [`oam`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_oam.html))
  + Amazon CloudWatch Synthetics (prefix: [`synthetics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_synthetics.html))
  + AWS CodeArtifact (prefix: [`codeartifact`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codeartifact.html))
  + AWS CodeBuild (prefix: [`codebuild`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codebuild.html))
  + AWS CodeCommit (prefix: [`codecommit`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codecommit.html))
  + AWS CodeDeploy (prefix: [`codedeploy`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codedeploy.html))
  + Amazon CodeGuru Profiler (prefix: [`codeguru-profiler`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codeguruprofiler.html))
  + AWS CodePipeline (prefix: [`codepipeline`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codepipeline.html))
  + Amazon Cognito (prefix: [`cognito-identity`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cognito-identity.html))
  + Amazon Comprehend (prefix: [`comprehend`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_comprehend.html))
  + Amazon Comprehend Medical (prefix: [`comprehendmedical`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_comprehendmedical.html))
  + AWS Compute Optimizer (prefix: [`compute-optimizer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_compute-optimizer.html))
  + AWS Config (prefix: [`config`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_config.html))
  + AWS Control Catalog (prefix: [`controlcatalog`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_controlcatalog.html))
  + AWS Cost Explorer (prefix: [`ce`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ce.html))
  + AWS Cost Optimization Hub (prefix: [`cost-optimization-hub`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cost-optimization-hub.html))
  + AWS Data Exchange (prefix: [`dataexchange`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dataexchange.html))
  + Amazon Data Lifecycle Manager (prefix: [`dlm`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dlm.html))
  + AWS Database Migration Service (prefix: [`dms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dms.html))
  + AWS Deadline Cloud (prefix: [`deadline`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_deadline.html))
  + Amazon Detective (prefix: [`detective`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_detective.html))
  + AWS Directory Service (prefix: [`ds`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ds.html))
  + AWS Directory Service Data (prefix: [`ds-data`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ds-data.html))
  + Amazon DynamoDB (prefix: [`dynamodb`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dynamodb.html))
  + Amazon EC2 Auto Scaling (prefix: [`autoscaling`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_autoscaling.html))
  + Amazon EC2 Image Builder (prefix: [`imagebuilder`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_imagebuilder.html))
  + Amazon Elastic Compute Cloud (prefix: [`ec2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ec2.html))
  + Amazon Elastic Container Registry (prefix: [`ecr`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ecr.html))
  + Amazon Elastic Container Service (prefix: [`ecs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ecs.html))
  + AWS Elastic Disaster Recovery (prefix: [`drs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_drs.html))
  + Amazon Elastic File System (prefix: [`elasticfilesystem`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_efs.html))
  + Amazon Elastic Kubernetes Service (prefix: [`eks`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_eks.html))
  + Elastic Load Balancing (prefix: [`elasticloadbalancing`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_elb.html))
  + Amazon Elastic VMware Service (prefix: [`evs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_evs.html))
  + Amazon ElastiCache (prefix: [`elasticache`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_elasticache.html))
  + AWS Elemental MediaConnect (prefix: [`mediaconnect`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_mediaconnect.html))
  + Amazon EMR (prefix: [`elasticmapreduce`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr.html))
  + Amazon EMR on EKS (prefix: [`emr-containers`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr-containers.html))
  + Amazon EMR Serverless (prefix: [`emr-serverless`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr-serverless.html))
  + AWS Entity Resolution (prefix: [`entityresolution`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_entityresolution.html))
  + Amazon EventBridge (prefix: [`events`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_eventbridge.html))
  + Amazon EventBridge Pipes (prefix: [`pipes`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pipes.html))
  + Amazon EventBridge Schemas (prefix: [`schemas`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_schemas.html))
  + AWS Fault Injection Service (prefix: [`fis`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_fis.html))
  + Amazon FSx (prefix: [`fsx`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_fsx.html))
  + AWS Glue DataBrew (prefix: [`databrew`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_databrew.html))
  + Amazon GuardDuty (prefix: [`guardduty`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_guardduty.html))
  + IAM Access Analyzer (prefix: [`access-analyzer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_accessanalyzer.html))
  + IAM Roles Anywhere (prefix: [`rolesanywhere`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rolesanywhere.html))
  + Amazon Inspector (prefix: [`inspector2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_inspector2.html))
  + Amazon Inspector Scan (prefix: [`inspector-scan`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_inspector-scan.html))
  + AWS IoT SiteWise (prefix: [`iotsitewise`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotsitewise.html))
  + Amazon Kinesis Data Streams (prefix: [`kinesis`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kinesis.html))
  + Amazon Kinesis Analytics (prefix: [`kinesisanalytics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kinesisanalytics.html))
  + AWS Lake Formation (prefix: [`lakeformation`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_lakeformation.html))
  + AWS Launch Wizard (prefix: [`launchwizard`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_launch-wizard.html))
  + Amazon Location (prefix: [`geo`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_location.html))
  + Amazon Macie (prefix: [`macie2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_macie2.html))
  + Amazon Managed Grafana (prefix: [`grafana`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_grafana.html))
  + Amazon Managed Service for Prometheus (prefix: [`aps`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amp.html))
  + Amazon Managed Streaming for Apache Kafka Connect (prefix: [`kafkaconnect`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kafkaconnect.html))
  + Amazon OpenSearch (prefix: [`opensearch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_opensearch.html))
  + Amazon OpenSearch Serverless (prefix: [`aoss`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_opensearchserverless.html))
  + Amazon OpenSearch Service (prefix: [`es`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_es.html))
  + AWS Parallel Computing Service (prefix: [`pcs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pcs.html))
  + Amazon Personalize (prefix: [`personalize`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_personalize.html))
  + AWS Proton (prefix: [`proton`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_proton.html))
  + Amazon Q Business (prefix: [`qbusiness`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_qbusiness.html))
  + Amazon Redshift (prefix: [`redshift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_redshift.html))
  + Amazon Relational Database Service (prefix: [`rds`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rds.html))
  + Amazon Relational Database Service Data API (prefix: [`rds-data`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rds-data.html))
  + AWS Resource Access Manager (prefix: [`ram`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ram.html))
  + AWS Resource Explorer (prefix: [`resource-explorer-2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_resource-explorer-2.html))
  + AWS Resource Groups (prefix: [`resource-groups`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_resource-groups.html))
  + Amazon Route 53 (prefix: [`route53`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_route53.html))
  + AWS DataSync (prefix: [`datasync`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_datasync.html))
  + Amazon Elastic Block Store (prefix: [`ebs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ebs.html))
  + Amazon EventBridge Scheduler (prefix: [`scheduler`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_scheduler.html))
  + Amazon Data Firehose (prefix: [`firehose`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_firehose.html))
  + Amazon GameLift (prefix: [`gamelift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_gamelift.html))
  + AWS HealthImaging (prefix: [`medical-imaging`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_medical-imaging.html))
  + AWS HealthLake (prefix: [`healthlake`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_healthlake.html))
  + AWS HealthOmics (prefix: [`omics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_omics.html))
  + AWS Identity and Access Management (except for the `iam:PassRole` action) (prefix: [`iam`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iam.html))
  + AWS Identity Store (prefix: [`identitystore`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_identitystore.html))
  + AWS IoT FleetWise (prefix: [`iotfleetwise`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotfleetwise.html))
  + AWS IoT TwinMaker (prefix: [`iottwinmaker`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iottwinmaker.html))
  + AWS IoT Wireless (prefix: [`iotwireless`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotwireless.html))
  + Amazon Keyspaces (for Apache Cassandra) (prefix: [`cassandra`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_keyspaces.html))
  + AWS Key Management Service (prefix: [`kms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kms.html))
  + AWS Lambda (prefix: [`lambda`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_lambda.html))
  + AWS Network Firewall (prefix: [`network-firewall`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_network-firewall.html))
  + AWS Payment Cryptography (prefix: [`payment-cryptography`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_payment-cryptography.html))
  + Amazon Pinpoint SMS and Voice Service (prefix: [`sms-voice`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pinpoint-sms-voice.html))
  + Amazon Polly (prefix: [`polly`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_polly.html))
  + AWS Price List (prefix: [`pricing`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pricing.html))
  + AWS Private Certificate Authority (prefix: [`acm-pca`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_acm-pca.html))
  + AWS Recycle Bin (prefix: [`rbin`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rbin.html))
  + Amazon Rekognition (prefix: [`rekognition`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rekognition.html))
  + Amazon Route 53 Resolver (prefix: [`route53resolver`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_route53resolver.html))
  + Amazon S3 Tables (prefix: [`s3tables`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_s3tables.html))
  + Amazon SageMaker AI (prefix: [`sagemaker`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sagemaker.html))
  + AWS Secrets Manager (prefix: [`secretsmanager`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_secretsmanager.html))
  + AWS Security Hub CSPM (prefix: [`securityhub`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_securityhub.html))
  + Amazon Security Lake (prefix: [`securitylake`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_securitylake.html))
  + AWS Security Token Service (prefix: [`sts`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sts.html))
  + AWS Serverless Application Repository (prefix: [`serverlessrepo`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_serverlessrepo.html))
  + Service Quotas (prefix: [`servicequotas`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_service-quotas.html))
  + Amazon Simple Email Service (prefix: [`ses`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ses.html))
  + AWS Shield (prefix: [`shield`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_shield.html))
  + Amazon Simple Notification Service (prefix: [`sns`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sns.html))
  + Amazon Simple Storage Service (prefix: [`s3`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_s3.html))
  + Amazon Simple Queue Service (prefix: [`sqs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sqs.html))
  + Amazon Simple Workflow Service (prefix: [`swf`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_swf.html))
  + AWS Step Functions (prefix: [`states`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_stepfunctions.html))
  + AWS Storage Gateway (prefix: [`storagegateway`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_storagegateway.html))
  + AWS Systems Manager (prefix: [`ssm`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm.html))
  + AWS Systems Manager Incident Manager Contacts (prefix: [`ssm-contacts`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm-contacts.html))
  + AWS Systems Manager Quick Setup (prefix: [`ssm-quicksetup`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm-quicksetup.html))
  + Amazon Textract (prefix: [`textract`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_textract.html))
  + Amazon Transcribe (prefix: [`transcribe`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_transcribe.html))
  + AWS Transfer Family (prefix: [`transfer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_transfer.html))
  + AWS Trusted Advisor (prefix: [`trustedadvisor`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_trustedadvisor.html))
  + Amazon Verified Permissions (prefix: [`verifiedpermissions`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_verifiedpermissions.html))
  + Amazon VPC Lattice (prefix: [`vpc-lattice`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_vpc-lattice.html))
  + AWS WAF (prefix: [`wafv2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wafv2.html))
  + AWS Well-Architected Tool (prefix: [`wellarchitected`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wellarchitected.html))
  + Amazon WorkMail (prefix: [`workmail`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workmail.html))
  + Amazon WorkSpaces (prefix: [`workspaces`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces.html))
  + AWS WorkSpaces Managed Instances (prefix: [`workspaces-instances`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces-instances.html))
  + Amazon WorkSpaces Secure Browser (prefix: [`workspaces-web`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces-web.html))
  + AWS X-Ray (prefix: [`xray`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_xray.html))
+ **Data type** – ARN

  AWS recommends that you use [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN) instead of [string operators](reference_policies_elements_condition_operators.md#Conditions_String) when comparing ARNs.
+ **Value type** – Single-valued
+ **Example value** – `arn:aws:ec2:us-east-1:123456789012:vpc/vpc-0e9801d129EXAMPLE`

The following is an example of a bucket policy that denies access to `amzn-s3-demo-bucket` and its objects from anywhere outside VPC `vpc-1a2b3c4d`.

```json
{
   "Version":"2012-10-17",		 	 	 
   "Statement": [
     {
       "Sid": "Access-to-specific-VPC-only",
       "Principal": "*",
       "Action": "s3:*",
       "Effect": "Deny",
       "Resource": ["arn:aws:s3:::amzn-s3-demo-bucket",
                    "arn:aws:s3:::amzn-s3-demo-bucket/*"],
       "Condition": {
         "ArnNotEquals": {
           "aws:SourceVpcArn": "arn:aws:ec2:us-east-1:*:vpc/vpc-1a2b3c4d"
         }
       }
     }
   ]
}
```

**Note**  
When AWS services make calls to other AWS services on your behalf (service-to-service calls), certain network-specific authorization context is redacted. If your policy uses this condition key with `Deny` statements, AWS service principals might be unintentionally blocked. To allow AWS services to work properly while maintaining your security requirements, exclude service principals from your `Deny` statements by adding the `aws:PrincipalIsAWSService` condition key with a value of `false`.

### aws:SourceVpce
<a name="condition-keys-sourcevpce"></a>

Use this key to compare the VPC endpoint identifier of the request with the endpoint ID that you specify in the policy.
+ **Availability** – This key is included in the request context only if the requester uses a VPC endpoint to make the request.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

In a policy, you can use this key to restrict access to a specific VPC endpoint. For more information, see [Restricting access to a specific VPC](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies-vpc-endpoint.html#example-bucket-policies-restrict-access-vpc) in the *Amazon Simple Storage Service User Guide*. Similarly to using [aws:SourceVpc](#condition-keys-sourcevpc), you must use [aws:ViaAWSService](#condition-keys-viaawsservice) or [aws:CalledVia](#condition-keys-calledvia) to allow requests made by AWS services using [forward access sessions (FAS)](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html). This is because the source VPC endpoint of the initial request is not preserved. To allow FAS requests from any AWS MCP server, use [aws:ViaAWSMCPService](#condition-keys-viaawsmcpservice). To allow FAS requests from a specific AWS MCP server, use [aws:CalledViaAWSMCP](#condition-keys-calledviaawsmcp).

**Note**  
When AWS services make calls to other AWS services on your behalf (service-to-service calls), certain network-specific authorization context is redacted. If your policy uses this condition key with `Deny` statements, AWS service principals might be unintentionally blocked. To allow AWS services to work properly while maintaining your security requirements, exclude service principals from your `Deny` statements by adding the `aws:PrincipalIsAWSService` condition key with a value of `false`.

### aws:VpceAccount
<a name="condition-keys-vpceaccount"></a>

Use this key to compare the AWS account ID that owns the VPC endpoint through which the request was made with the account ID that you specify in the policy. This condition key helps you establish network perimeter controls by ensuring requests come through VPC endpoints owned by specific accounts.
+ **Availability** – This key is included in the request context when a request is made through a VPC endpoint. The key is not included for requests made through public service endpoints.

  The following services support this key:
  + AWS Amplify (prefix: [`amplify`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amplify.html))
  + Amazon API Gateway (prefix: [`apigateway`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_apigateway.html))
  + AWS App Runner (prefix: [`apprunner`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_apprunner.html))
  + AWS AppConfig (prefix: [`appconfig`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appconfig.html))
  + Application Auto Scaling (prefix: [`application-autoscaling`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-autoscaling.html))
  + AWS Application Discovery Service (prefix: [`discovery`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_discovery.html))
  + Amazon AppStream (prefix: [`appstream`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appstream.html))
  + AWS AppSync (prefix: [`appsync`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appsync.html))
  + AWS ARC - Zonal Shift (prefix: [`arc-zonal-shift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_arc-zonal-shift.html))
  + Amazon Athena (prefix: [`athena`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_athena.html))
  + AWS Auto Scaling (prefix: [`autoscaling-plans`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_autoscaling-plans.html))
  + AWS B2B Data Interchange (prefix: [`b2bi`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_b2bi.html))
  + AWS Backup (prefix: [`backup`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_backup.html))
  + AWS Batch (prefix: [`batch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_batch.html))
  + Amazon Bedrock AgentCore (prefix: [`bedrock-agentcore`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_bedrock-agentcore.html))
  + Amazon Braket (prefix: [`braket`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_braket.html))
  + AWS Clean Rooms (prefix: [`cleanrooms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cleanrooms.html))
  + AWS Clean Rooms ML (prefix: [`cleanrooms-ml`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cleanroomsml.html))
  + AWS Cloud Map (prefix: [`servicediscovery`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_servicediscovery.html))
  + AWS CloudHSM (prefix: [`cloudhsmv2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudhsm.html))
  + AWS CloudTrail (prefix: [`cloudtrail`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudtrail.html))
  + Amazon CloudWatch (prefix: [`cloudwatch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudwatch.html))
  + Amazon CloudWatch Application Insights (prefix: [`applicationinsights`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-insights.html))
  + AWS CloudFormation (prefix: [`cloudformation`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudformation.html))
  + Amazon CloudWatch Application Signals (prefix: [`application-signals`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-signals.html))
  + Amazon CloudWatch Internet Monitor (prefix: [`internetmonitor`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_internetmonitor.html))
  + Amazon CloudWatch Logs (prefix: [`logs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_logs.html))
  + Amazon CloudWatch Observability Access Manager (prefix: [`oam`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_oam.html))
  + Amazon CloudWatch Synthetics (prefix: [`synthetics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_synthetics.html))
  + AWS CodeArtifact (prefix: [`codeartifact`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codeartifact.html))
  + AWS CodeBuild (prefix: [`codebuild`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codebuild.html))
  + AWS CodeCommit (prefix: [`codecommit`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codecommit.html))
  + AWS CodeDeploy (prefix: [`codedeploy`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codedeploy.html))
  + Amazon CodeGuru Profiler (prefix: [`codeguru-profiler`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codeguruprofiler.html))
  + AWS CodePipeline (prefix: [`codepipeline`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codepipeline.html))
  + Amazon Cognito (prefix: [`cognito-identity`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cognito-identity.html))
  + Amazon Comprehend (prefix: [`comprehend`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_comprehend.html))
  + Amazon Comprehend Medical (prefix: [`comprehendmedical`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_comprehendmedical.html))
  + AWS Compute Optimizer (prefix: [`compute-optimizer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_compute-optimizer.html))
  + AWS Config (prefix: [`config`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_config.html))
  + AWS Control Catalog (prefix: [`controlcatalog`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_controlcatalog.html))
  + AWS Cost Explorer (prefix: [`ce`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ce.html))
  + AWS Cost Optimization Hub (prefix: [`cost-optimization-hub`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cost-optimization-hub.html))
  + AWS Data Exchange (prefix: [`dataexchange`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dataexchange.html))
  + Amazon Data Lifecycle Manager (prefix: [`dlm`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dlm.html))
  + AWS Database Migration Service (prefix: [`dms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dms.html))
  + AWS Deadline Cloud (prefix: [`deadline`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_deadline.html))
  + Amazon Detective (prefix: [`detective`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_detective.html))
  + AWS Directory Service (prefix: [`ds`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ds.html))
  + AWS Directory Service Data (prefix: [`ds-data`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ds-data.html))
  + Amazon DynamoDB (prefix: [`dynamodb`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dynamodb.html))
  + Amazon EC2 Auto Scaling (prefix: [`autoscaling`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_autoscaling.html))
  + Amazon EC2 Image Builder (prefix: [`imagebuilder`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_imagebuilder.html))
  + Amazon Elastic Compute Cloud (prefix: [`ec2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ec2.html))
  + Amazon Elastic Container Registry (prefix: [`ecr`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ecr.html))
  + Amazon Elastic Container Service (prefix: [`ecs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ecs.html))
  + AWS Elastic Disaster Recovery (prefix: [`drs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_drs.html))
  + Amazon Elastic File System (prefix: [`elasticfilesystem`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_efs.html))
  + Amazon Elastic Kubernetes Service (prefix: [`eks`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_eks.html))
  + Elastic Load Balancing (prefix: [`elasticloadbalancing`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_elb.html))
  + Amazon Elastic VMware Service (prefix: [`evs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_evs.html))
  + Amazon ElastiCache (prefix: [`elasticache`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_elasticache.html))
  + AWS Elemental MediaConnect (prefix: [`mediaconnect`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_mediaconnect.html))
  + Amazon EMR (prefix: [`elasticmapreduce`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr.html))
  + Amazon EMR on EKS (prefix: [`emr-containers`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr-containers.html))
  + Amazon EMR Serverless (prefix: [`emr-serverless`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr-serverless.html))
  + AWS Entity Resolution (prefix: [`entityresolution`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_entityresolution.html))
  + Amazon EventBridge (prefix: [`events`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_eventbridge.html))
  + Amazon EventBridge Pipes (prefix: [`pipes`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pipes.html))
  + Amazon EventBridge Schemas (prefix: [`schemas`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_schemas.html))
  + AWS Fault Injection Service (prefix: [`fis`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_fis.html))
  + Amazon FSx (prefix: [`fsx`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_fsx.html))
  + AWS Glue DataBrew (prefix: [`databrew`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_databrew.html))
  + Amazon GuardDuty (prefix: [`guardduty`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_guardduty.html))
  + IAM Access Analyzer (prefix: [`access-analyzer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_accessanalyzer.html))
  + IAM Roles Anywhere (prefix: [`rolesanywhere`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rolesanywhere.html))
  + Amazon Inspector (prefix: [`inspector2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_inspector2.html))
  + Amazon Inspector Scan (prefix: [`inspector-scan`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_inspector-scan.html))
  + AWS IoT SiteWise (prefix: [`iotsitewise`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotsitewise.html))
  + Amazon Kinesis Data Streams (prefix: [`kinesis`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kinesis.html))
  + Amazon Kinesis Analytics (prefix: [`kinesisanalytics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kinesisanalytics.html))
  + AWS Lake Formation (prefix: [`lakeformation`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_lakeformation.html))
  + AWS Launch Wizard (prefix: [`launchwizard`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_launch-wizard.html))
  + Amazon Location (prefix: [`geo`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_location.html))
  + Amazon Macie (prefix: [`macie2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_macie2.html))
  + Amazon Managed Grafana (prefix: [`grafana`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_grafana.html))
  + Amazon Managed Service for Prometheus (prefix: [`aps`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amp.html))
  + Amazon Managed Streaming for Apache Kafka Connect (prefix: [`kafkaconnect`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kafkaconnect.html))
  + Amazon OpenSearch (prefix: [`opensearch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_opensearch.html))
  + Amazon OpenSearch Serverless (prefix: [`aoss`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_opensearchserverless.html))
  + Amazon OpenSearch Service (prefix: [`es`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_es.html))
  + AWS Parallel Computing Service (prefix: [`pcs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pcs.html))
  + Amazon Personalize (prefix: [`personalize`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_personalize.html))
  + AWS Proton (prefix: [`proton`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_proton.html))
  + Amazon Q Business (prefix: [`qbusiness`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_qbusiness.html))
  + Amazon Redshift (prefix: [`redshift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_redshift.html))
  + Amazon Relational Database Service (prefix: [`rds`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rds.html))
  + Amazon Relational Database Service Data API (prefix: [`rds-data`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rds-data.html))
  + AWS Resource Access Manager (prefix: [`ram`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ram.html))
  + AWS Resource Explorer (prefix: [`resource-explorer-2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_resource-explorer-2.html))
  + AWS Resource Groups (prefix: [`resource-groups`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_resource-groups.html))
  + Amazon Route 53 (prefix: [`route53`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_route53.html))
  + AWS DataSync (prefix: [`datasync`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_datasync.html))
  + Amazon Elastic Block Store (prefix: [`ebs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ebs.html))
  + Amazon EventBridge Scheduler (prefix: [`scheduler`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_scheduler.html))
  + Amazon Data Firehose (prefix: [`firehose`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_firehose.html))
  + Amazon GameLift (prefix: [`gamelift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_gamelift.html))
  + AWS HealthImaging (prefix: [`medical-imaging`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_medical-imaging.html))
  + AWS HealthLake (prefix: [`healthlake`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_healthlake.html))
  + AWS HealthOmics (prefix: [`omics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_omics.html))
  + AWS Identity and Access Management (except for the `iam:PassRole` action) (prefix: [`iam`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iam.html))
  + AWS Identity Store (prefix: [`identitystore`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_identitystore.html))
  + AWS IoT FleetWise (prefix: [`iotfleetwise`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotfleetwise.html))
  + AWS IoT TwinMaker (prefix: [`iottwinmaker`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iottwinmaker.html))
  + AWS IoT Wireless (prefix: [`iotwireless`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotwireless.html))
  + Amazon Keyspaces (for Apache Cassandra) (prefix: [`cassandra`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_keyspaces.html))
  + AWS Key Management Service (prefix: [`kms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kms.html))
  + AWS Lambda (prefix: [`lambda`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_lambda.html))
  + AWS Network Firewall (prefix: [`network-firewall`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_network-firewall.html))
  + AWS Payment Cryptography (prefix: [`payment-cryptography`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_payment-cryptography.html))
  + Amazon Pinpoint SMS and Voice Service (prefix: [`sms-voice`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pinpoint-sms-voice.html))
  + Amazon Polly (prefix: [`polly`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_polly.html))
  + AWS Price List (prefix: [`pricing`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pricing.html))
  + AWS Private Certificate Authority (prefix: [`acm-pca`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_acm-pca.html))
  + AWS Recycle Bin (prefix: [`rbin`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rbin.html))
  + Amazon Rekognition (prefix: [`rekognition`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rekognition.html))
  + Amazon Route 53 Resolver (prefix: [`route53resolver`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_route53resolver.html))
  + Amazon S3 Tables (prefix: [`s3tables`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_s3tables.html))
  + Amazon SageMaker AI (prefix: [`sagemaker`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sagemaker.html))
  + AWS Secrets Manager (prefix: [`secretsmanager`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_secretsmanager.html))
  + AWS Security Hub CSPM (prefix: [`securityhub`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_securityhub.html))
  + Amazon Security Lake (prefix: [`securitylake`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_securitylake.html))
  + AWS Security Token Service (prefix: [`sts`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sts.html))
  + AWS Serverless Application Repository (prefix: [`serverlessrepo`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_serverlessrepo.html))
  + Service Quotas (prefix: [`servicequotas`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_service-quotas.html))
  + Amazon Simple Email Service (prefix: [`ses`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ses.html))
  + AWS Shield (prefix: [`shield`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_shield.html))
  + Amazon Simple Notification Service (prefix: [`sns`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sns.html))
  + Amazon Simple Storage Service (prefix: [`s3`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_s3.html))
  + Amazon Simple Queue Service (prefix: [`sqs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sqs.html))
  + Amazon Simple Workflow Service (prefix: [`swf`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_swf.html))
  + AWS Step Functions (prefix: [`states`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_stepfunctions.html))
  + AWS Storage Gateway (prefix: [`storagegateway`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_storagegateway.html))
  + AWS Systems Manager (prefix: [`ssm`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm.html))
  + AWS Systems Manager Incident Manager Contacts (prefix: [`ssm-contacts`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm-contacts.html))
  + AWS Systems Manager Quick Setup (prefix: [`ssm-quicksetup`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm-quicksetup.html))
  + Amazon Textract (prefix: [`textract`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_textract.html))
  + Amazon Transcribe (prefix: [`transcribe`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_transcribe.html))
  + AWS Transfer Family (prefix: [`transfer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_transfer.html))
  + AWS Trusted Advisor (prefix: [`trustedadvisor`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_trustedadvisor.html))
  + Amazon Verified Permissions (prefix: [`verifiedpermissions`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_verifiedpermissions.html))
  + Amazon VPC Lattice (prefix: [`vpc-lattice`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_vpc-lattice.html))
  + AWS WAF (prefix: [`wafv2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wafv2.html))
  + AWS Well-Architected Tool (prefix: [`wellarchitected`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wellarchitected.html))
  + Amazon WorkMail (prefix: [`workmail`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workmail.html))
  + Amazon WorkSpaces (prefix: [`workspaces`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces.html))
  + AWS WorkSpaces Managed Instances (prefix: [`workspaces-instances`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces-instances.html))
  + Amazon WorkSpaces Secure Browser (prefix: [`workspaces-web`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces-web.html))
  + AWS X-Ray (prefix: [`xray`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_xray.html))
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued
+ **Example value** – `123456789012`

You can use this condition key to restrict access to resources so that requests must come through VPC endpoints owned by your account. The following Amazon S3 bucket policy example allows access when the request comes through a VPC endpoint owned by the specified account:

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "AccessToSpecificVpceAccountOnly",
            "Principal": {
                "AWS": "arn:aws:iam::{{111122223333}}:role/{{RoleName}}"
            },
            "Action": "s3:GetObject",
            "Effect": "Allow",
            "Resource": "arn:aws:s3:::{{amzn-s3-demo-bucket1}}/*",
            "Condition": {
                "StringEquals": {
                    "aws:VpceAccount": "111122223333"
                }
            }
        }
    ]
}
```

------

**Note**  
This condition key is currently supported for a select set of AWS services. Using this key with unsupported services can lead to unintended authorization results. Always scope the condition key to supported services in your policies.

Some AWS services access your resources from their networks when they act on your behalf. If you use such services, you will need to edit the above policy example to allow AWS services access your resources from outside your network. For more information on access patterns that need to be accounted for when enforcing access controls based on the request origin, see [Establish permissions guardrails using data perimeters](access_policies_data-perimeters.md).

### aws:VpceOrgID
<a name="condition-keys-vpceorgid"></a>

Use this key to compare the identifier of the organization in AWS Organizations that owns the VPC endpoint from which the request was made with the identifier that you specify in the policy. This condition key provides the most scalable approach to network perimeter controls, automatically including all VPC endpoints owned by accounts within your organization.
+ **Availability** – This key is included in the request context when a request is made through a VPC endpoint and the VPC endpoint owner account is a member of an AWS organization. The key is not included for requests made through other network paths or when the VPC endpoint owner account is not part of an organization.

  The following services support this key:
  + AWS Amplify (prefix: [`amplify`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amplify.html))
  + Amazon API Gateway (prefix: [`apigateway`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_apigateway.html))
  + AWS App Runner (prefix: [`apprunner`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_apprunner.html))
  + AWS AppConfig (prefix: [`appconfig`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appconfig.html))
  + Application Auto Scaling (prefix: [`application-autoscaling`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-autoscaling.html))
  + AWS Application Discovery Service (prefix: [`discovery`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_discovery.html))
  + Amazon AppStream (prefix: [`appstream`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appstream.html))
  + AWS AppSync (prefix: [`appsync`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appsync.html))
  + AWS ARC - Zonal Shift (prefix: [`arc-zonal-shift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_arc-zonal-shift.html))
  + Amazon Athena (prefix: [`athena`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_athena.html))
  + AWS Auto Scaling (prefix: [`autoscaling-plans`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_autoscaling-plans.html))
  + AWS B2B Data Interchange (prefix: [`b2bi`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_b2bi.html))
  + AWS Backup (prefix: [`backup`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_backup.html))
  + AWS Batch (prefix: [`batch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_batch.html))
  + Amazon Bedrock AgentCore (prefix: [`bedrock-agentcore`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_bedrock-agentcore.html))
  + Amazon Braket (prefix: [`braket`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_braket.html))
  + AWS Clean Rooms (prefix: [`cleanrooms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cleanrooms.html))
  + AWS Clean Rooms ML (prefix: [`cleanrooms-ml`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cleanroomsml.html))
  + AWS Cloud Map (prefix: [`servicediscovery`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_servicediscovery.html))
  + AWS CloudHSM (prefix: [`cloudhsmv2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudhsm.html))
  + AWS CloudTrail (prefix: [`cloudtrail`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudtrail.html))
  + Amazon CloudWatch (prefix: [`cloudwatch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudwatch.html))
  + Amazon CloudWatch Application Insights (prefix: [`applicationinsights`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-insights.html))
  + AWS CloudFormation (prefix: [`cloudformation`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudformation.html))
  + Amazon CloudWatch Application Signals (prefix: [`application-signals`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-signals.html))
  + Amazon CloudWatch Internet Monitor (prefix: [`internetmonitor`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_internetmonitor.html))
  + Amazon CloudWatch Logs (prefix: [`logs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_logs.html))
  + Amazon CloudWatch Observability Access Manager (prefix: [`oam`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_oam.html))
  + Amazon CloudWatch Synthetics (prefix: [`synthetics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_synthetics.html))
  + AWS CodeArtifact (prefix: [`codeartifact`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codeartifact.html))
  + AWS CodeBuild (prefix: [`codebuild`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codebuild.html))
  + AWS CodeCommit (prefix: [`codecommit`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codecommit.html))
  + AWS CodeDeploy (prefix: [`codedeploy`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codedeploy.html))
  + Amazon CodeGuru Profiler (prefix: [`codeguru-profiler`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codeguruprofiler.html))
  + AWS CodePipeline (prefix: [`codepipeline`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codepipeline.html))
  + Amazon Cognito (prefix: [`cognito-identity`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cognito-identity.html))
  + Amazon Comprehend (prefix: [`comprehend`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_comprehend.html))
  + Amazon Comprehend Medical (prefix: [`comprehendmedical`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_comprehendmedical.html))
  + AWS Compute Optimizer (prefix: [`compute-optimizer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_compute-optimizer.html))
  + AWS Config (prefix: [`config`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_config.html))
  + AWS Control Catalog (prefix: [`controlcatalog`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_controlcatalog.html))
  + AWS Cost Explorer (prefix: [`ce`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ce.html))
  + AWS Cost Optimization Hub (prefix: [`cost-optimization-hub`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cost-optimization-hub.html))
  + AWS Data Exchange (prefix: [`dataexchange`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dataexchange.html))
  + Amazon Data Lifecycle Manager (prefix: [`dlm`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dlm.html))
  + AWS Database Migration Service (prefix: [`dms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dms.html))
  + AWS Deadline Cloud (prefix: [`deadline`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_deadline.html))
  + Amazon Detective (prefix: [`detective`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_detective.html))
  + AWS Directory Service (prefix: [`ds`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ds.html))
  + AWS Directory Service Data (prefix: [`ds-data`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ds-data.html))
  + Amazon DynamoDB (prefix: [`dynamodb`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dynamodb.html))
  + Amazon EC2 Auto Scaling (prefix: [`autoscaling`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_autoscaling.html))
  + Amazon EC2 Image Builder (prefix: [`imagebuilder`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_imagebuilder.html))
  + Amazon Elastic Compute Cloud (prefix: [`ec2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ec2.html))
  + Amazon Elastic Container Registry (prefix: [`ecr`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ecr.html))
  + Amazon Elastic Container Service (prefix: [`ecs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ecs.html))
  + AWS Elastic Disaster Recovery (prefix: [`drs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_drs.html))
  + Amazon Elastic File System (prefix: [`elasticfilesystem`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_efs.html))
  + Amazon Elastic Kubernetes Service (prefix: [`eks`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_eks.html))
  + Elastic Load Balancing (prefix: [`elasticloadbalancing`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_elb.html))
  + Amazon Elastic VMware Service (prefix: [`evs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_evs.html))
  + Amazon ElastiCache (prefix: [`elasticache`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_elasticache.html))
  + AWS Elemental MediaConnect (prefix: [`mediaconnect`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_mediaconnect.html))
  + Amazon EMR (prefix: [`elasticmapreduce`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr.html))
  + Amazon EMR on EKS (prefix: [`emr-containers`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr-containers.html))
  + Amazon EMR Serverless (prefix: [`emr-serverless`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr-serverless.html))
  + AWS Entity Resolution (prefix: [`entityresolution`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_entityresolution.html))
  + Amazon EventBridge (prefix: [`events`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_eventbridge.html))
  + Amazon EventBridge Pipes (prefix: [`pipes`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pipes.html))
  + Amazon EventBridge Schemas (prefix: [`schemas`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_schemas.html))
  + AWS Fault Injection Service (prefix: [`fis`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_fis.html))
  + Amazon FSx (prefix: [`fsx`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_fsx.html))
  + AWS Glue DataBrew (prefix: [`databrew`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_databrew.html))
  + Amazon GuardDuty (prefix: [`guardduty`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_guardduty.html))
  + IAM Access Analyzer (prefix: [`access-analyzer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_accessanalyzer.html))
  + IAM Roles Anywhere (prefix: [`rolesanywhere`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rolesanywhere.html))
  + Amazon Inspector (prefix: [`inspector2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_inspector2.html))
  + Amazon Inspector Scan (prefix: [`inspector-scan`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_inspector-scan.html))
  + AWS IoT SiteWise (prefix: [`iotsitewise`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotsitewise.html))
  + Amazon Kinesis Data Streams (prefix: [`kinesis`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kinesis.html))
  + Amazon Kinesis Analytics (prefix: [`kinesisanalytics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kinesisanalytics.html))
  + AWS Lake Formation (prefix: [`lakeformation`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_lakeformation.html))
  + AWS Launch Wizard (prefix: [`launchwizard`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_launch-wizard.html))
  + Amazon Location (prefix: [`geo`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_location.html))
  + Amazon Macie (prefix: [`macie2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_macie2.html))
  + Amazon Managed Grafana (prefix: [`grafana`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_grafana.html))
  + Amazon Managed Service for Prometheus (prefix: [`aps`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amp.html))
  + Amazon Managed Streaming for Apache Kafka Connect (prefix: [`kafkaconnect`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kafkaconnect.html))
  + Amazon OpenSearch (prefix: [`opensearch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_opensearch.html))
  + Amazon OpenSearch Serverless (prefix: [`aoss`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_opensearchserverless.html))
  + Amazon OpenSearch Service (prefix: [`es`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_es.html))
  + AWS Parallel Computing Service (prefix: [`pcs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pcs.html))
  + Amazon Personalize (prefix: [`personalize`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_personalize.html))
  + AWS Proton (prefix: [`proton`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_proton.html))
  + Amazon Q Business (prefix: [`qbusiness`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_qbusiness.html))
  + Amazon Redshift (prefix: [`redshift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_redshift.html))
  + Amazon Relational Database Service (prefix: [`rds`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rds.html))
  + Amazon Relational Database Service Data API (prefix: [`rds-data`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rds-data.html))
  + AWS Resource Access Manager (prefix: [`ram`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ram.html))
  + AWS Resource Explorer (prefix: [`resource-explorer-2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_resource-explorer-2.html))
  + AWS Resource Groups (prefix: [`resource-groups`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_resource-groups.html))
  + Amazon Route 53 (prefix: [`route53`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_route53.html))
  + AWS DataSync (prefix: [`datasync`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_datasync.html))
  + Amazon Elastic Block Store (prefix: [`ebs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ebs.html))
  + Amazon EventBridge Scheduler (prefix: [`scheduler`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_scheduler.html))
  + Amazon Data Firehose (prefix: [`firehose`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_firehose.html))
  + Amazon GameLift (prefix: [`gamelift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_gamelift.html))
  + AWS HealthImaging (prefix: [`medical-imaging`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_medical-imaging.html))
  + AWS HealthLake (prefix: [`healthlake`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_healthlake.html))
  + AWS HealthOmics (prefix: [`omics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_omics.html))
  + AWS Identity and Access Management (except for the `iam:PassRole` action) (prefix: [`iam`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iam.html))
  + AWS Identity Store (prefix: [`identitystore`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_identitystore.html))
  + AWS IoT FleetWise (prefix: [`iotfleetwise`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotfleetwise.html))
  + AWS IoT TwinMaker (prefix: [`iottwinmaker`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iottwinmaker.html))
  + AWS IoT Wireless (prefix: [`iotwireless`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotwireless.html))
  + Amazon Keyspaces (for Apache Cassandra) (prefix: [`cassandra`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_keyspaces.html))
  + AWS Key Management Service (prefix: [`kms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kms.html))
  + AWS Lambda (prefix: [`lambda`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_lambda.html))
  + AWS Network Firewall (prefix: [`network-firewall`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_network-firewall.html))
  + AWS Payment Cryptography (prefix: [`payment-cryptography`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_payment-cryptography.html))
  + Amazon Pinpoint SMS and Voice Service (prefix: [`sms-voice`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pinpoint-sms-voice.html))
  + Amazon Polly (prefix: [`polly`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_polly.html))
  + AWS Price List (prefix: [`pricing`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pricing.html))
  + AWS Private Certificate Authority (prefix: [`acm-pca`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_acm-pca.html))
  + AWS Recycle Bin (prefix: [`rbin`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rbin.html))
  + Amazon Rekognition (prefix: [`rekognition`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rekognition.html))
  + Amazon Route 53 Resolver (prefix: [`route53resolver`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_route53resolver.html))
  + Amazon S3 Tables (prefix: [`s3tables`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_s3tables.html))
  + Amazon SageMaker AI (prefix: [`sagemaker`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sagemaker.html))
  + AWS Secrets Manager (prefix: [`secretsmanager`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_secretsmanager.html))
  + AWS Security Hub CSPM (prefix: [`securityhub`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_securityhub.html))
  + Amazon Security Lake (prefix: [`securitylake`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_securitylake.html))
  + AWS Security Token Service (prefix: [`sts`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sts.html))
  + AWS Serverless Application Repository (prefix: [`serverlessrepo`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_serverlessrepo.html))
  + Service Quotas (prefix: [`servicequotas`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_service-quotas.html))
  + Amazon Simple Email Service (prefix: [`ses`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ses.html))
  + AWS Shield (prefix: [`shield`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_shield.html))
  + Amazon Simple Notification Service (prefix: [`sns`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sns.html))
  + Amazon Simple Storage Service (prefix: [`s3`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_s3.html))
  + Amazon Simple Queue Service (prefix: [`sqs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sqs.html))
  + Amazon Simple Workflow Service (prefix: [`swf`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_swf.html))
  + AWS Step Functions (prefix: [`states`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_stepfunctions.html))
  + AWS Storage Gateway (prefix: [`storagegateway`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_storagegateway.html))
  + AWS Systems Manager (prefix: [`ssm`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm.html))
  + AWS Systems Manager Incident Manager Contacts (prefix: [`ssm-contacts`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm-contacts.html))
  + AWS Systems Manager Quick Setup (prefix: [`ssm-quicksetup`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm-quicksetup.html))
  + Amazon Textract (prefix: [`textract`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_textract.html))
  + Amazon Transcribe (prefix: [`transcribe`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_transcribe.html))
  + AWS Transfer Family (prefix: [`transfer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_transfer.html))
  + AWS Trusted Advisor (prefix: [`trustedadvisor`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_trustedadvisor.html))
  + Amazon Verified Permissions (prefix: [`verifiedpermissions`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_verifiedpermissions.html))
  + Amazon VPC Lattice (prefix: [`vpc-lattice`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_vpc-lattice.html))
  + AWS WAF (prefix: [`wafv2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wafv2.html))
  + AWS Well-Architected Tool (prefix: [`wellarchitected`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wellarchitected.html))
  + Amazon WorkMail (prefix: [`workmail`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workmail.html))
  + Amazon WorkSpaces (prefix: [`workspaces`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces.html))
  + AWS WorkSpaces Managed Instances (prefix: [`workspaces-instances`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces-instances.html))
  + Amazon WorkSpaces Secure Browser (prefix: [`workspaces-web`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces-web.html))
  + AWS X-Ray (prefix: [`xray`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_xray.html))
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued
+ **Example values** – `o-a1b2c3d4e5`

The following resource control policy example denies access to your Amazon S3 and AWS Key Management Service resources unless the request comes through VPC endpoints owned by the specified organization or from networks of AWS services that act on your behalf. Some organizations might need to further edit this policy to meet the needs of their organization, for example, allow third-party partner access. For more information on access patterns that need to be accounted for when enforcing access controls based on the request origin, see [Establish permissions guardrails using data perimeters](access_policies_data-perimeters.md).

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "EnforceNetworkPerimeterVpceOrgID",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "s3:*",
        "kms:*"
      ],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": {
          "aws:PrincipalIsAWSService": "false",
          "aws:ViaAWSService": "false"
        },
        "StringNotEqualsIfExists": {
            "aws:VpceOrgID": "{{o-abcdef0123}}",
            "aws:PrincipalTag/{{network-perimeter-exception}}": "true"
        }
      }
    }
  ]
}
```

------

**Note**  
This condition key is currently supported for a select set of AWS services. Using this key with unsupported services can lead to unintended authorization results. Always scope the condition key to supported services in your policies.

**Note**  
When AWS services make calls to other AWS services on your behalf (service-to-service calls), certain network-specific authorization context is redacted. If your policy uses this condition key with `Deny` statements, AWS service principals might be unintentionally blocked. To allow AWS services to work properly while maintaining your security requirements, exclude service principals from your `Deny` statements by adding the `aws:PrincipalIsAWSService` condition key with a value of `false`.

### aws:VpceOrgPaths
<a name="condition-keys-vpceorgpaths"></a>

Use this key to compare the AWS Organizations path for the VPC endpoint from which the request was made with the path that you specify in the policy. This condition key enables you to implement network perimeter controls at the organizational unit (OU) level, automatically scaling with your VPC endpoint usage as you add new endpoints within the specified OUs.
+ **Availability** – This key is included in the request context when a request is made through a VPC endpoint and the VPC endpoint owner account is a member of an organization. The key is not included for requests made through other network paths or when the VPC endpoint owner account is not part of an organization.

  The following services support this key:
  + AWS Amplify (prefix: [`amplify`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amplify.html))
  + Amazon API Gateway (prefix: [`apigateway`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_apigateway.html))
  + AWS App Runner (prefix: [`apprunner`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_apprunner.html))
  + AWS AppConfig (prefix: [`appconfig`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appconfig.html))
  + Application Auto Scaling (prefix: [`application-autoscaling`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-autoscaling.html))
  + AWS Application Discovery Service (prefix: [`discovery`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_discovery.html))
  + Amazon AppStream (prefix: [`appstream`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appstream.html))
  + AWS AppSync (prefix: [`appsync`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_appsync.html))
  + AWS ARC - Zonal Shift (prefix: [`arc-zonal-shift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_arc-zonal-shift.html))
  + Amazon Athena (prefix: [`athena`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_athena.html))
  + AWS Auto Scaling (prefix: [`autoscaling-plans`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_autoscaling-plans.html))
  + AWS B2B Data Interchange (prefix: [`b2bi`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_b2bi.html))
  + AWS Backup (prefix: [`backup`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_backup.html))
  + AWS Batch (prefix: [`batch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_batch.html))
  + Amazon Bedrock AgentCore (prefix: [`bedrock-agentcore`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_bedrock-agentcore.html))
  + Amazon Braket (prefix: [`braket`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_braket.html))
  + AWS Clean Rooms (prefix: [`cleanrooms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cleanrooms.html))
  + AWS Clean Rooms ML (prefix: [`cleanrooms-ml`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cleanroomsml.html))
  + AWS Cloud Map (prefix: [`servicediscovery`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_servicediscovery.html))
  + AWS CloudHSM (prefix: [`cloudhsmv2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudhsm.html))
  + AWS CloudTrail (prefix: [`cloudtrail`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudtrail.html))
  + Amazon CloudWatch (prefix: [`cloudwatch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudwatch.html))
  + Amazon CloudWatch Application Insights (prefix: [`applicationinsights`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-insights.html))
  + AWS CloudFormation (prefix: [`cloudformation`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cloudformation.html))
  + Amazon CloudWatch Application Signals (prefix: [`application-signals`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_application-signals.html))
  + Amazon CloudWatch Internet Monitor (prefix: [`internetmonitor`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_internetmonitor.html))
  + Amazon CloudWatch Logs (prefix: [`logs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_logs.html))
  + Amazon CloudWatch Observability Access Manager (prefix: [`oam`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_oam.html))
  + Amazon CloudWatch Synthetics (prefix: [`synthetics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_synthetics.html))
  + AWS CodeArtifact (prefix: [`codeartifact`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codeartifact.html))
  + AWS CodeBuild (prefix: [`codebuild`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codebuild.html))
  + AWS CodeCommit (prefix: [`codecommit`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codecommit.html))
  + AWS CodeDeploy (prefix: [`codedeploy`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codedeploy.html))
  + Amazon CodeGuru Profiler (prefix: [`codeguru-profiler`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codeguruprofiler.html))
  + AWS CodePipeline (prefix: [`codepipeline`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_codepipeline.html))
  + Amazon Cognito (prefix: [`cognito-identity`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cognito-identity.html))
  + Amazon Comprehend (prefix: [`comprehend`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_comprehend.html))
  + Amazon Comprehend Medical (prefix: [`comprehendmedical`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_comprehendmedical.html))
  + AWS Compute Optimizer (prefix: [`compute-optimizer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_compute-optimizer.html))
  + AWS Config (prefix: [`config`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_config.html))
  + AWS Control Catalog (prefix: [`controlcatalog`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_controlcatalog.html))
  + AWS Cost Explorer (prefix: [`ce`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ce.html))
  + AWS Cost Optimization Hub (prefix: [`cost-optimization-hub`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_cost-optimization-hub.html))
  + AWS Data Exchange (prefix: [`dataexchange`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dataexchange.html))
  + Amazon Data Lifecycle Manager (prefix: [`dlm`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dlm.html))
  + AWS Database Migration Service (prefix: [`dms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dms.html))
  + AWS Deadline Cloud (prefix: [`deadline`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_deadline.html))
  + Amazon Detective (prefix: [`detective`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_detective.html))
  + AWS Directory Service (prefix: [`ds`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ds.html))
  + AWS Directory Service Data (prefix: [`ds-data`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ds-data.html))
  + Amazon DynamoDB (prefix: [`dynamodb`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dynamodb.html))
  + Amazon EC2 Auto Scaling (prefix: [`autoscaling`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_autoscaling.html))
  + Amazon EC2 Image Builder (prefix: [`imagebuilder`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_imagebuilder.html))
  + Amazon Elastic Compute Cloud (prefix: [`ec2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ec2.html))
  + Amazon Elastic Container Registry (prefix: [`ecr`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ecr.html))
  + Amazon Elastic Container Service (prefix: [`ecs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ecs.html))
  + AWS Elastic Disaster Recovery (prefix: [`drs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_drs.html))
  + Amazon Elastic File System (prefix: [`elasticfilesystem`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_efs.html))
  + Amazon Elastic Kubernetes Service (prefix: [`eks`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_eks.html))
  + Elastic Load Balancing (prefix: [`elasticloadbalancing`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_elb.html))
  + Amazon Elastic VMware Service (prefix: [`evs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_evs.html))
  + Amazon ElastiCache (prefix: [`elasticache`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_elasticache.html))
  + AWS Elemental MediaConnect (prefix: [`mediaconnect`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_mediaconnect.html))
  + Amazon EMR (prefix: [`elasticmapreduce`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr.html))
  + Amazon EMR on EKS (prefix: [`emr-containers`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr-containers.html))
  + Amazon EMR Serverless (prefix: [`emr-serverless`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_emr-serverless.html))
  + AWS Entity Resolution (prefix: [`entityresolution`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_entityresolution.html))
  + Amazon EventBridge (prefix: [`events`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_eventbridge.html))
  + Amazon EventBridge Pipes (prefix: [`pipes`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pipes.html))
  + Amazon EventBridge Schemas (prefix: [`schemas`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_schemas.html))
  + AWS Fault Injection Service (prefix: [`fis`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_fis.html))
  + Amazon FSx (prefix: [`fsx`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_fsx.html))
  + AWS Glue DataBrew (prefix: [`databrew`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_databrew.html))
  + Amazon GuardDuty (prefix: [`guardduty`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_guardduty.html))
  + IAM Access Analyzer (prefix: [`access-analyzer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_accessanalyzer.html))
  + IAM Roles Anywhere (prefix: [`rolesanywhere`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rolesanywhere.html))
  + Amazon Inspector (prefix: [`inspector2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_inspector2.html))
  + Amazon Inspector Scan (prefix: [`inspector-scan`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_inspector-scan.html))
  + AWS IoT SiteWise (prefix: [`iotsitewise`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotsitewise.html))
  + Amazon Kinesis Data Streams (prefix: [`kinesis`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kinesis.html))
  + Amazon Kinesis Analytics (prefix: [`kinesisanalytics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kinesisanalytics.html))
  + AWS Lake Formation (prefix: [`lakeformation`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_lakeformation.html))
  + AWS Launch Wizard (prefix: [`launchwizard`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_launch-wizard.html))
  + Amazon Location (prefix: [`geo`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_location.html))
  + Amazon Macie (prefix: [`macie2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_macie2.html))
  + Amazon Managed Grafana (prefix: [`grafana`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_grafana.html))
  + Amazon Managed Service for Prometheus (prefix: [`aps`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amp.html))
  + Amazon Managed Streaming for Apache Kafka Connect (prefix: [`kafkaconnect`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kafkaconnect.html))
  + Amazon OpenSearch (prefix: [`opensearch`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_opensearch.html))
  + Amazon OpenSearch Serverless (prefix: [`aoss`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_opensearchserverless.html))
  + Amazon OpenSearch Service (prefix: [`es`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_es.html))
  + AWS Parallel Computing Service (prefix: [`pcs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pcs.html))
  + Amazon Personalize (prefix: [`personalize`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_personalize.html))
  + AWS Proton (prefix: [`proton`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_proton.html))
  + Amazon Q Business (prefix: [`qbusiness`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_qbusiness.html))
  + Amazon Redshift (prefix: [`redshift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_redshift.html))
  + Amazon Relational Database Service (prefix: [`rds`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rds.html))
  + Amazon Relational Database Service Data API (prefix: [`rds-data`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rds-data.html))
  + AWS Resource Access Manager (prefix: [`ram`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ram.html))
  + AWS Resource Explorer (prefix: [`resource-explorer-2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_resource-explorer-2.html))
  + AWS Resource Groups (prefix: [`resource-groups`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_resource-groups.html))
  + Amazon Route 53 (prefix: [`route53`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_route53.html))
  + AWS DataSync (prefix: [`datasync`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_datasync.html))
  + Amazon Elastic Block Store (prefix: [`ebs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ebs.html))
  + Amazon EventBridge Scheduler (prefix: [`scheduler`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_scheduler.html))
  + Amazon Data Firehose (prefix: [`firehose`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_firehose.html))
  + Amazon GameLift (prefix: [`gamelift`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_gamelift.html))
  + AWS HealthImaging (prefix: [`medical-imaging`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_medical-imaging.html))
  + AWS HealthLake (prefix: [`healthlake`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_healthlake.html))
  + AWS HealthOmics (prefix: [`omics`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_omics.html))
  + AWS Identity and Access Management (except for the `iam:PassRole` action) (prefix: [`iam`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iam.html))
  + AWS Identity Store (prefix: [`identitystore`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_identitystore.html))
  + AWS IoT FleetWise (prefix: [`iotfleetwise`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotfleetwise.html))
  + AWS IoT TwinMaker (prefix: [`iottwinmaker`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iottwinmaker.html))
  + AWS IoT Wireless (prefix: [`iotwireless`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_iotwireless.html))
  + Amazon Keyspaces (for Apache Cassandra) (prefix: [`cassandra`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_keyspaces.html))
  + AWS Key Management Service (prefix: [`kms`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_kms.html))
  + AWS Lambda (prefix: [`lambda`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_lambda.html))
  + AWS Network Firewall (prefix: [`network-firewall`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_network-firewall.html))
  + AWS Payment Cryptography (prefix: [`payment-cryptography`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_payment-cryptography.html))
  + Amazon Pinpoint SMS and Voice Service (prefix: [`sms-voice`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pinpoint-sms-voice.html))
  + Amazon Polly (prefix: [`polly`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_polly.html))
  + AWS Price List (prefix: [`pricing`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_pricing.html))
  + AWS Private Certificate Authority (prefix: [`acm-pca`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_acm-pca.html))
  + AWS Recycle Bin (prefix: [`rbin`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rbin.html))
  + Amazon Rekognition (prefix: [`rekognition`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rekognition.html))
  + Amazon Route 53 Resolver (prefix: [`route53resolver`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_route53resolver.html))
  + Amazon S3 Tables (prefix: [`s3tables`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_s3tables.html))
  + Amazon SageMaker AI (prefix: [`sagemaker`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sagemaker.html))
  + AWS Secrets Manager (prefix: [`secretsmanager`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_secretsmanager.html))
  + AWS Security Hub CSPM (prefix: [`securityhub`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_securityhub.html))
  + Amazon Security Lake (prefix: [`securitylake`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_securitylake.html))
  + AWS Security Token Service (prefix: [`sts`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sts.html))
  + AWS Serverless Application Repository (prefix: [`serverlessrepo`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_serverlessrepo.html))
  + Service Quotas (prefix: [`servicequotas`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_service-quotas.html))
  + Amazon Simple Email Service (prefix: [`ses`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ses.html))
  + AWS Shield (prefix: [`shield`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_shield.html))
  + Amazon Simple Notification Service (prefix: [`sns`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sns.html))
  + Amazon Simple Storage Service (prefix: [`s3`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_s3.html))
  + Amazon Simple Queue Service (prefix: [`sqs`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sqs.html))
  + Amazon Simple Workflow Service (prefix: [`swf`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_swf.html))
  + AWS Step Functions (prefix: [`states`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_stepfunctions.html))
  + AWS Storage Gateway (prefix: [`storagegateway`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_storagegateway.html))
  + AWS Systems Manager (prefix: [`ssm`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm.html))
  + AWS Systems Manager Incident Manager Contacts (prefix: [`ssm-contacts`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm-contacts.html))
  + AWS Systems Manager Quick Setup (prefix: [`ssm-quicksetup`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ssm-quicksetup.html))
  + Amazon Textract (prefix: [`textract`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_textract.html))
  + Amazon Transcribe (prefix: [`transcribe`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_transcribe.html))
  + AWS Transfer Family (prefix: [`transfer`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_transfer.html))
  + AWS Trusted Advisor (prefix: [`trustedadvisor`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_trustedadvisor.html))
  + Amazon Verified Permissions (prefix: [`verifiedpermissions`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_verifiedpermissions.html))
  + Amazon VPC Lattice (prefix: [`vpc-lattice`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_vpc-lattice.html))
  + AWS WAF (prefix: [`wafv2`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wafv2.html))
  + AWS Well-Architected Tool (prefix: [`wellarchitected`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wellarchitected.html))
  + Amazon WorkMail (prefix: [`workmail`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workmail.html))
  + Amazon WorkSpaces (prefix: [`workspaces`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces.html))
  + AWS WorkSpaces Managed Instances (prefix: [`workspaces-instances`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces-instances.html))
  + Amazon WorkSpaces Secure Browser (prefix: [`workspaces-web`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_workspaces-web.html))
  + AWS X-Ray (prefix: [`xray`](https://docs.aws.amazon.com/service-authorization/latest/reference/list_xray.html))
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String) (list)
+ **Value type** – Multivalued
+ **Example values** – `o-a1b2c3d4e5/r-ab12/ou-ab12-11111111/ou-ab12-22222222/`

Since `aws:VpceOrgPaths` is a multivalued condition key, you must use the `ForAnyValue` or `ForAllValues` set operators with [string condition operators](reference_policies_elements_condition_operators.md#Conditions_String) for this key. The following Amazon S3 bucket policy example allows access only when requests come through VPC endpoints owned by accounts in specific organizational units:

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "AllowAccessFromSpecificOrgPaths",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::{{111122223333}}:role/RoleName"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::{{amzn-s3-demo-bucket1}}/*",
      "Condition": {
        "ForAnyValue:StringLike": {
          "aws:VpceOrgPaths": [
            "{{o-a1b2c3d4e5}}/{{r-ab12}}/{{ou-ab12-11111111}}/{{ou-ab12-22222222}}/*",
            "{{o-a1b2c3d4e5}}/{{r-ab12}}/{{ou-ab12-11111111}}/{{ou-ab12-33333333}}/*"
          ]
        }
      }
    }
  ]
}
```

------

**Note**  
This condition key is currently supported for a select set of AWS services. Using this key with unsupported services can lead to unintended authorization results. Always scope the condition key to supported services in your policies.

Some AWS services access your resources from their networks when they act on your behalf. If you use such services, you will need to edit the above policy example to allow AWS services access your resources from outside your network. For more information on access patterns that need to be accounted for when enforcing access controls based on the request origin, see [Establish permissions guardrails using data perimeters](access_policies_data-perimeters.md).

### aws:VpcSourceIp
<a name="condition-keys-vpcsourceip"></a>

Use this key to compare the IP address from which a request was made with the IP address that you specify in the policy. In a policy, the key matches only if the request originates from the specified IP address and it goes through a VPC endpoint.
+ **Availability** – This key is included in the request context only if the request is made using a VPC endpoint.
+ **Data type** – [IP address](reference_policies_elements_condition_operators.md#Conditions_IPAddress)
+ **Value type** – Single-valued

For more information, see [Control access to VPC endpoints using endpoint policies](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-endpoints-access.html) in the *Amazon VPC User Guide*. Similarly to using [aws:SourceVpc](#condition-keys-sourcevpc), you must use [aws:ViaAWSService](#condition-keys-viaawsservice) or [aws:CalledVia](#condition-keys-calledvia) to allow requests made by AWS services using [forward access sessions (FAS)](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html). This is because the source IP of the initial request made using a VPC endpoint is not preserved in FAS requests. To allow FAS requests from any AWS MCP server, use [aws:ViaAWSMCPService](#condition-keys-viaawsmcpservice). To allow FAS requests from a specific AWS MCP server, use [aws:CalledViaAWSMCP](#condition-keys-calledviaawsmcp).

**Note**  
`aws:VpcSourceIp` supports both IPv4 and IPv6 address or range of IP addresses. For a list of AWS services that support IPv6, see [AWS services that support IPv6](https://docs.aws.amazon.com/vpc/latest/userguide/aws-ipv6-support.html) in the *Amazon VPC User Guide*.  
Always use the `aws:VpcSourceIp` condition key with the `aws:SourceVpc`, `aws:SourceVpce`, or `aws:SourceVpcArn` condition keys. If you don't, a policy might permit API calls from an unexpected VPC that uses the same or overlapping IP CIDR. This can happen because IP CIDRs from two unrelated VPCs can be the same or overlap.

**Note**  
When AWS services make calls to other AWS services on your behalf (service-to-service calls), certain network-specific authorization context is redacted. If your policy uses this condition key with `Deny` statements, AWS service principals might be unintentionally blocked. To allow AWS services to work properly while maintaining your security requirements, exclude service principals from your `Deny` statements by adding the `aws:PrincipalIsAWSService` condition key with a value of `false`.

## Properties of the resource
<a name="condition-keys-resource-properties"></a>

Use the following condition keys to compare details about the resource that is the target of the request with the resource properties that you specify in the policy.

### aws:ResourceAccount
<a name="condition-keys-resourceaccount"></a>

Use this key to compare the requested resource owner's [AWS account ID](https://docs.aws.amazon.com/general/latest/gr/acct-identifiers.html) with the resource account in the policy. You can then allow or deny access to that resource based on the account that owns the resource.
+ **Availability** – This key is always included in the request context for most service actions. The following actions don't support this key:
  + AWS Audit Manager
    + `auditmanager:UpdateAssessmentFrameworkShare`
  + Amazon Detective
    + `detective:AcceptInvitation`
  + AWS Directory Service
    + `ds:AcceptSharedDirectory`
  + Amazon Elastic Block Store – All actions
  + Amazon EC2
    + `ec2:AcceptTransitGatewayPeeringAttachment`
    + `ec2:AcceptVpcEndpointConnections`
    + `ec2:AcceptVpcPeeringConnection`
    + `ec2:CreateTransitGatewayPeeringAttachment`
    + `ec2:CreateVpcEndpoint`
    + `ec2:CreateVpcPeeringConnection`
  + Amazon EventBridge
    + `events:PutEvents` – EventBridge `PutEvents` calls on an event bus in another account, if that event bus was configured as a cross-account EventBridge target before March 2, 2023. For more information, see [Grant permissions to allow events from other AWS accounts](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cross-account.html#eb-receiving-events-from-another-account) in the *Amazon EventBridge User Guide*.
  + Amazon GuardDuty
    + `guardduty:AcceptAdministratorInvitation`
  + Amazon Macie
    + `macie2:AcceptInvitation`
  + Amazon OpenSearch Service
    + `es:AcceptInboundConnection`
  + Amazon Route 53
    + `route53:AssociateVpcWithHostedZone`
    + `route53:CreateVPCAssociationAuthorization`
  + AWS Security Hub CSPM
    + `securityhub:AcceptAdministratorInvitation`
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

**Note**  
For additional considerations for the above unsupported actions, see the [Data Perimeter Policy Examples](https://github.com/aws-samples/data-perimeter-policy-examples) repository.

This key is equal to the AWS account ID for the account with the resources evaluated in the request.

For most resources in your account, the [ARN](reference_policies_elements_condition_operators.md#Conditions_ARN) contains the owner account ID for that resource. For certain resources, such as Amazon S3 buckets, the resource ARN does not include the account ID. The following two examples show the difference between a resource with an account ID in the ARN, and an Amazon S3 ARN without an account ID:
+ `arn:aws:iam::123456789012:role/AWSExampleRole` – IAM role created and owned within the account 123456789012. 
+ `arn:aws:s3:::amzn-s3-demo-bucket2` – Amazon S3 bucket created and owned within the account `111122223333`, not displayed in the ARN.

Use the AWS console, or API, or CLI, to find all of your resources and corresponding ARNs.

You write a policy that denies permissions to resources based on the resource owner's account ID. For example, the following identity-based policy denies access to the *specified resource* if the resource does not belong to the *specified account*.

To use this policy, replace the *italicized placeholder text* with your account information. 

**Important**  
This policy does not allow any actions. Instead, it uses the `Deny` effect which explicitly denies access to all of the resources listed in the statement that do not belong to the listed account. Use this policy in combination with other policies that allow access to specific resources.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "DenyInteractionWithResourcesNotInSpecificAccount",
      "Action": "{{service}}:*",
      "Effect": "Deny",
      "Resource": [
        "arn:aws:{{service}}:{{us-east-1}}:{{111122223333}}:{{*}}"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:ResourceAccount": [
            "{{111122223333}}"
          ]
        }
      }
    }
  ]
}
```

------

This policy denies access to all resources for a specific AWS service unless the specified AWS account owns the resource. 

**Note**  
Some AWS services require access to AWS owned resources that are hosted in another AWS account. Using `aws:ResourceAccount` in your identity-based policies might impact your identity's ability to access these resources.

Certain AWS services, such as AWS Data Exchange, rely on access to resources outside of your AWS accounts for normal operations. If you use the element `aws:ResourceAccount` in your policies, include additional statements to create exemptions for those services. The example policy [AWS: Deny access to Amazon S3 resources outside your account except AWS Data Exchange](reference_policies_examples_resource_account_data_exch.md) demonstrates how to deny access based on the resource account while defining exceptions for service-owned resources.

Use this policy example as a template for creating your own custom policies. Refer to your service [documentation](https://docs.aws.amazon.com/index.html) for more information.

### aws:ResourceOrgPaths
<a name="condition-keys-resourceorgpaths"></a>

Use this key to compare the AWS Organizations path for the accessed resource to the path in the policy. In a policy, this condition key ensures that the resource belongs to an account member within the specified organization root or organizational units (OUs) in AWS Organizations. An AWS Organizations path is a text representation of the structure of an Organizations entity. For more information about using and understanding paths, see [Understand the AWS Organizations entity path](access_policies_last-accessed-view-data-orgs.md#access_policies_last-accessed-viewing-orgs-entity-path) 
+ **Availability** – This key is included in the request context only if the account that owns the resource is a member of an organization. This global condition key does not support the following actions:
  + AWS Audit Manager
    + `auditmanager:UpdateAssessmentFrameworkShare`
  + Amazon Detective
    + `detective:AcceptInvitation`
  + AWS Directory Service
    + `ds:AcceptSharedDirectory`
  + Amazon Elastic Block Store – All actions
  + Amazon EC2
    + `ec2:AcceptTransitGatewayPeeringAttachment`
    + `ec2:AcceptVpcEndpointConnections`
    + `ec2:AcceptVpcPeeringConnection`
    + `ec2:CreateTransitGatewayPeeringAttachment`
    + `ec2:CreateVpcEndpoint`
    + `ec2:CreateVpcPeeringConnection`
  + Amazon EventBridge
    + `events:PutEvents` – EventBridge `PutEvents` calls on an event bus in another account, if that event bus was configured as a cross-account EventBridge target before March 2, 2023. For more information, see [Grant permissions to allow events from other AWS accounts](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cross-account.html#eb-receiving-events-from-another-account) in the *Amazon EventBridge User Guide*.
  + Amazon GuardDuty
    + `guardduty:AcceptAdministratorInvitation`
  + Amazon Macie
    + `macie2:AcceptInvitation`
  + Amazon OpenSearch Service
    + `es:AcceptInboundConnection`
  + Amazon Route 53
    + `route53:AssociateVpcWithHostedZone`
    + `route53:CreateVPCAssociationAuthorization`
  + AWS Security Hub CSPM
    + `securityhub:AcceptAdministratorInvitation`
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String) (list)
+ **Value type** – Multivalued

**Note**  
For additional considerations for the above unsupported actions, see the [Data Perimeter Policy Examples](https://github.com/aws-samples/data-perimeter-policy-examples) repository.

`aws:ResourceOrgPaths` is a multivalued condition key. Multivalued keys can have multiple values in the request context. You must use the `ForAnyValue` or `ForAllValues` set operators with [string condition operators](reference_policies_elements_condition_operators.md#Conditions_String) for this key. For more information about multivalued condition keys, see [Set operators for multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys).

For example, the following condition returns `True` for resources that belong to the organization `o-a1b2c3d4e5`. When you include a wildcard, you must use the [StringLike](reference_policies_elements_condition_operators.md) condition operator.

```json
"Condition": { 
      "ForAnyValue:StringLike": {
             "aws:ResourceOrgPaths":["o-a1b2c3d4e5/*"]
   }
}
```

The following condition returns `True` for resources with the OU ID `ou-ab12-11111111`. It will match resources owned by accounts attached to the OU ou-ab12-11111111 or any of the child OUs.

```json
"Condition": { "ForAnyValue:StringLike" : {
     "aws:ResourceOrgPaths":["o-a1b2c3d4e5/r-ab12/ou-ab12-11111111/*"]
}}
```

The following condition returns `True` for resources owned by accounts attached directly to the OU ID `ou-ab12-22222222`, but not the child OUs. The following example uses the [StringEquals](reference_policies_elements_condition_operators.md) condition operator to specify the exact match requirement for the OU ID and not a wildcard match.

```json
"Condition": { "ForAnyValue:StringEquals" : {
     "aws:ResourceOrgPaths":["o-a1b2c3d4e5/r-ab12/ou-ab12-11111111/ou-ab12-22222222/"]
}}
```

**Note**  
Some AWS services require access to AWS owned resources that are hosted in another AWS account. Using `aws:ResourceOrgPaths` in your identity-based policies might impact your identity's ability to access these resources.

Certain AWS services, such as AWS Data Exchange, rely on access to resources outside of your AWS accounts for normal operations. If you use the `aws:ResourceOrgPaths` key in your policies, include additional statements to create exemptions for those services. The example policy [AWS: Deny access to Amazon S3 resources outside your account except AWS Data Exchange](reference_policies_examples_resource_account_data_exch.md) demonstrates how to deny access based on the resource account while defining exceptions for service-owned resources. You can create a similar policy to restrict access to resources within an organizational unit (OU) using the `aws:ResourceOrgPaths` key, while accounting for service-owned resources.

Use this policy example as a template for creating your own custom policies. Refer to your service [documentation](https://docs.aws.amazon.com/index.html) for more information.

### aws:ResourceOrgID
<a name="condition-keys-resourceorgid"></a>

Use this key to compare the identifier of the organization in AWS Organizations to which the requested resource belongs with the identifier specified in the policy.
+ **Availability** – This key is included in the request context only if the account that owns the resource is a member of an organization. This global condition key does not support the following actions:
  + AWS Audit Manager
    + `auditmanager:UpdateAssessmentFrameworkShare`
  + Amazon Detective
    + `detective:AcceptInvitation`
  + AWS Directory Service
    + `ds:AcceptSharedDirectory`
  + Amazon Elastic Block Store – All actions
  + Amazon EC2
    + `ec2:AcceptTransitGatewayPeeringAttachment`
    + `ec2:AcceptVpcEndpointConnections`
    + `ec2:AcceptVpcPeeringConnection`
    + `ec2:CreateTransitGatewayPeeringAttachment`
    + `ec2:CreateVpcEndpoint`
    + `ec2:CreateVpcPeeringConnection`
  + Amazon EventBridge
    + `events:PutEvents` – EventBridge `PutEvents` calls on an event bus in another account, if that event bus was configured as a cross-account EventBridge target before March 2, 2023. For more information, see [Grant permissions to allow events from other AWS accounts](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cross-account.html#eb-receiving-events-from-another-account) in the *Amazon EventBridge User Guide*.
  + Amazon GuardDuty
    + `guardduty:AcceptAdministratorInvitation`
  + Amazon Macie
    + `macie2:AcceptInvitation`
  + Amazon OpenSearch Service
    + `es:AcceptInboundConnection`
  + Amazon Route 53
    + `route53:AssociateVpcWithHostedZone`
    + `route53:CreateVPCAssociationAuthorization`
  + AWS Security Hub CSPM
    + `securityhub:AcceptAdministratorInvitation`
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

**Note**  
For additional considerations for the above unsupported actions, see the [Data Perimeter Policy Examples](https://github.com/aws-samples/data-perimeter-policy-examples) repository.

This global key returns the resource organization ID for a given request. It allows you to create rules that apply to all resources in an organization that are specified in the `Resource` element of an [identity-based policy](access_policies_identity-vs-resource.md). You can specify the [organization ID](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_org_details.html) in the condition element. When you add and remove accounts, policies that include the `aws:ResourceOrgID` key automatically include the correct accounts and you don't have to manually update it.

For example, the following policy prevents the principal from adding objects to the `policy-genius-dev` resource unless the Amazon S3 resource belongs to the same organization as the principal making the request.

**Important**  
This policy does not allow any actions. Instead, it uses the `Deny` effect which explicitly denies access to all of the resources listed in the statement that do not belong to the listed account. Use this policy in combination with other policies that allow access to specific resources.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": {
        "Sid": "DenyPutObjectToS3ResourcesOutsideMyOrganization",
        "Effect": "Deny",
        "Action": "s3:PutObject",
        "Resource": "arn:aws:s3:::policy-genius-dev/*",
        "Condition": {
            "StringNotEquals": {
                "aws:ResourceOrgID": "${aws:PrincipalOrgID}"
            }
        }
    }
}
```

------

**Note**  
Some AWS services require access to AWS owned resources that are hosted in another AWS account. Using `aws:ResourceOrgID` in your identity-based policies might impact your identity's ability to access these resources.

Certain AWS services, such as AWS Data Exchange, rely on access to resources outside of your AWS accounts for normal operations. If you use the `aws:ResourceOrgID` key in your policies, include additional statements to create exemptions for those services. The example policy [AWS: Deny access to Amazon S3 resources outside your account except AWS Data Exchange](reference_policies_examples_resource_account_data_exch.md) demonstrates how to deny access based on the resource account while defining exceptions for service-owned resources. You can create a similar policy to restrict access to resources within your organization using the `aws:ResourceOrgID` key, while accounting for service-owned resources.

Use this policy example as a template for creating your own custom policies. Refer to your service [documentation](https://docs.aws.amazon.com/index.html) for more information.

In the following video, learn more about how you might use the `aws:ResourceOrgID` condition key in a policy.

[![AWS Videos](https://img.youtube.com/vi/cWVW0xAiWwc/0.jpg)](https://www.youtube.com/watch?v=cWVW0xAiWwc)


### aws:ResourceTag/*tag-key*
<a name="condition-keys-resourcetag"></a>

Use this key to compare the tag key-value pair that you specify in the policy with the key-value pair attached to the resource. For example, you could require that access to a resource is allowed only if the resource has the attached tag key `"Dept"` with the value `"Marketing"`. For more information, see [Controlling access to AWS resources](access_tags.md#access_tags_control-resources).
+ **Availability** – This key is included in the request context when the requested resource already has attached tags or in requests that create a resource with an attached tag. This key is returned only for resources that [support authorization based on tags](reference_aws-services-that-work-with-iam.md). There is one context key for each tag key-value pair.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

This context key is formatted `"aws:ResourceTag/{{tag-key}}":"{{tag-value}}"` where {{tag-key}} and {{tag-value}} are a tag key and value pair. Tag keys are not case-sensitive. This means that if you specify `"aws:ResourceTag/TagKey1": "Value1"` in the condition element of your policy, then the condition matches a resource tag key named either `TagKey1` or `tagkey1`, but not both. Values in these tag key/value pairs are case-sensitive. This means that if you specify `"aws:ResourceTag/TagKey1": "Production"` in the condition element of your policy, then the condition matches a resource tag value named `Production` but it would not match `production` or `PRODUCTION`.

For examples of using the `aws:ResourceTag` key to control access to IAM resources, see [Controlling access to AWS resources](access_tags.md#access_tags_control-resources).

For examples of using the `aws:ResourceTag` key to control access to other AWS resources, see [Controlling access to AWS resources using tags](access_tags.md).

For a tutorial on using the `aws:ResourceTag` condition key for attribute based access control (ABAC), see [IAM tutorial: Define permissions to access AWS resources based on tags](tutorial_attribute-based-access-control.md).

## Properties of the request
<a name="condition-keys-request-properties"></a>

Use the following condition keys to compare details about the request itself and the contents of the request with the request properties that you specify in the policy. 

### aws:CalledVia
<a name="condition-keys-calledvia"></a>

Use this key to compare the services in the policy with the services that made requests on behalf of the IAM principal (user or role). When a principal makes a request to an AWS service, that service might use the principal's credentials to make subsequent requests to other services. When the request is made using forward access sessions (FAS), this key is set with the value of the service principal. The `aws:CalledVia` key contains an ordered list of each service in the chain that made requests on the principal's behalf.

For more information, see [Forward access sessions](access_forward_access_sessions.md).
+ **Availability** – This key is present in the request when a service that supports `aws:CalledVia` uses the credentials of an IAM principal to make a request to another service. This key is not present if the service uses a [service role or service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#id_roles_terms-and-concepts) to make a call on the principal's behalf. This key is also not present when the principal makes the call directly.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String) (list)
+ **Value type** – Multivalued

To use the `aws:CalledVia` condition key in a policy, you must provide the service principals to allow or deny AWS service requests. For example, you can use AWS CloudFormation to read and write from an Amazon DynamoDB table. DynamoDB then uses encryption supplied by AWS Key Management Service (AWS KMS).

To allow or deny access when *any* service makes a request using the principal's credentials, use the `aws:ViaAWSService` condition key. That condition key supports AWS services.

The `aws:CalledVia` key is a [multivalued key](reference_policies_condition-single-vs-multi-valued-context-keys.md). However, you can't enforce order using this key in a condition. Using the example above, **User 1** makes a request to CloudFormation, which calls DynamoDB, which calls AWS KMS. These are three separate requests. The final call to AWS KMS is performed by User 1 through CloudFormation and then DynamoDB. 

![Example using aws:CalledVia.](https://docs.aws.amazon.com/IAM/latest/UserGuide/images/condition-key-calledvia-example-diagram.png)


In this case, the `aws:CalledVia` key in the request context includes `cloudformation.amazonaws.com` and `dynamodb.amazonaws.com`, in that order. If you care only that the call was made through DynamoDB somewhere in the chain of requests, you can use this condition key in your policy. 

For example, the following policy allows managing the AWS KMS key named `my-example-key`, but only if DynamoDB is one of the requesting services. The `ForAnyValue:StringEquals` condition operator ensures that DynamoDB is one of the calling services. If the principal makes the call to AWS KMS directly, the condition returns `false` and the request is not allowed by this policy.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "KmsActionsIfCalledViaDynamodb",
            "Effect": "Allow",
            "Action": [
                "kms:Encrypt",
                "kms:Decrypt",
                "kms:ReEncrypt*",
                "kms:GenerateDataKey",
                "kms:DescribeKey"
            ],
            "Resource": "arn:aws:kms:{{us-east-1}}:{{111122223333}}:key/{{my-example-key}}",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": [
                        "dynamodb.amazonaws.com"
                    ]
                }
            }
        }
    ]
}
```

------

If you want to enforce which service makes the first or last call in the chain, you can use the `aws:CalledViaFirst` and `aws:CalledViaLast` keys. For example, the following policy allows managing the key named `my-example-key` in AWS KMS. These AWS KMS operations are allowed only if multiple requests were included in the chain. The first request must be made through CloudFormation and the last through DynamoDB. If other services make requests in the middle of the chain, the operation is still allowed.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "KmsActionsIfCalledViaChain",
            "Effect": "Allow",
            "Action": [
                "kms:Encrypt",
                "kms:Decrypt",
                "kms:ReEncrypt*",
                "kms:GenerateDataKey",
                "kms:DescribeKey"
            ],
            "Resource": "arn:aws:kms:{{us-east-1}}:{{111122223333}}:key/{{my-example-key}}",
            "Condition": {
                "StringEquals": {
                    "aws:CalledViaFirst": "cloudformation.amazonaws.com",
                    "aws:CalledViaLast": "dynamodb.amazonaws.com"
                }
            }
        }
    ]
}
```

------

The `aws:CalledViaFirst` and `aws:CalledViaLast` keys are present in the request when a service uses an IAM principal's credentials to call another service. They indicate the first and last services that made calls in the chain of requests. For example, assume that CloudFormation calls another service named `X Service`, which calls DynamoDB, which then calls AWS KMS. The final call to AWS KMS is performed by `User 1` through CloudFormation, then `X Service`, and then DynamoDB. It was first called through CloudFormation and last called through DynamoDB. 

![Example using aws:CalledViaFirst and aws:CalledViaLast.](https://docs.aws.amazon.com/IAM/latest/UserGuide/images/condition-key-calledviafirstlast-example-diagram.png)


### aws:CalledViaFirst
<a name="condition-keys-calledviafirst"></a>

Use this key to compare the services in the policy with the ***first service*** that made a request on behalf of the IAM principal (user or role). For more information, see `aws:CalledVia`.
+ **Availability** – This key is present in the request when a service uses the credentials of an IAM principal to make at least one other request to a different service. This key is not present if the service uses a [service role or service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#id_roles_terms-and-concepts) to make a call on the principal's behalf. This key is also not present when the principal makes the call directly.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

### aws:CalledViaLast
<a name="condition-keys-calledvialast"></a>

Use this key to compare the services in the policy with the *last service* that made a request on behalf of the IAM principal (user or role). For more information, see `aws:CalledVia`.
+ **Availability** – This key is present in the request when a service uses the credentials of an IAM principal to make at least one other request to a different service. This key is not present if the service uses a [service role or service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#id_roles_terms-and-concepts) to make a call on the principal's behalf. This key is also not present when the principal makes the call directly.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

### aws:ViaAWSService
<a name="condition-keys-viaawsservice"></a>

Use this key to check whether an AWS service makes a request to another service on your behalf using [forward access sessions (FAS)](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html).

The request context key returns `true` when a service uses forward access sessions to make a request on behalf of the original IAM principal. The request context key also returns `false` when the principal makes the call directly.
+ **Availability** – This key is always included in the request context.
+ **Data type** – [Boolean](reference_policies_elements_condition_operators.md#Conditions_Boolean)
+ **Value type** – Single-valued

### aws:ViaCustomerDomain
<a name="condition-keys-viacustomerdomain"></a>

Use this key to check whether a principal made a request by using credentials obtained from Temporary Access Delegation (TAD). When a partner or vendor obtains temporary credentials through a TAD token exchange, we set this key to the account identifier of the requesting partner.

Use this condition key in AWS Identity and Access Management (IAM) policies to scope access controls specifically to sessions that temporary access delegation established, without affecting your own sessions. For example, you can use this key to revoke only delegation-based sessions while preserving direct console access.
+ **Availability** – This key is present in the request context when a principal uses credentials obtained through a TAD token exchange.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

The following example shows a deny policy for sessions obtained through temporary access delegation from a specific partner account. The policy applies only to sessions issued before a specified time. This example uses a wildcard (`*`) for `Action` and `Resource` in the `Deny` statement, which is the standard pattern for revoking all access from a specific session. To revoke only specific actions, replace the wildcard with the appropriate action list.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Deny",
            "Action": "*",
            "Resource": "*",
            "Condition": {
                "DateLessThan": {
                    "aws:TokenIssueTime": "2026-07-30T01:00:37.819Z"
                },
                "StringEquals": {
                    "aws:ViaCustomerDomain": "123456789012"
                }
            }
        }
    ]
}
```

### aws:CalledViaAWSMCP
<a name="condition-keys-calledviaawsmcp"></a>

Use this key to compare the services in the policy with the AWS MCP services that made requests on behalf of the IAM principal (user or role). When a principal makes a request to an AWS MCP service, that service uses the principal's credentials to make subsequent requests to other services. When the request is made using an AWS MCP service, this key is set with the value of the service principal. The `aws:CalledViaAWSMCP` key contains the service principal name of the MCP service that made requests on the principal's behalf.
+ **Availability** – This key is present in the request when an AWS MCP service uses the credentials of an IAM principal to make a request to an AWS service. This key is also not present when the principal makes the call directly.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

You can use this condition key to allow or deny access based on which specific MCP server initiated the request. For example, the following policy denies sensitive delete operations when they are initiated through a specific MCP server:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "DenySensitiveActionsViaSpecificMCP",
            "Effect": "Deny",
            "Action": [
                "s3:DeleteBucket",
                "s3:DeleteObject",
                "dynamodb:DeleteTable"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws:CalledViaAWSMCP": "aws-mcp.amazonaws.com"
                }
            }
        }
    ]
}
```

### aws:ViaAWSMCPService
<a name="condition-keys-viaawsmcpservice"></a>

Use this key to check whether an AWS MCP service makes a request to another AWS service on your behalf using forward access sessions (FAS). The request context key returns `true` when an AWS MCP service forwards a request to an AWS service on behalf of the original IAM principal. The request context key also returns `false` when the principal makes the call directly.
+ **Availability** – This key is included in the request context when an AWS MCP server makes a request to a downstream AWS service on behalf of an IAM principal.
+ **Data type** – [Boolean](reference_policies_elements_condition_operators.md#Conditions_Boolean)
+ **Value type** – Single-valued

You can use this key to restrict specific actions when they come through MCP servers. For example, the following policy denies sensitive delete operations when initiated through any AWS MCP server:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "DenySensitiveActionsViaMCP",
            "Effect": "Deny",
            "Action": [
                "s3:DeleteBucket",
                "s3:DeleteObject",
                "dynamodb:DeleteTable"
            ],
            "Resource": "*",
            "Condition": {
                "Bool": {
                    "aws:ViaAWSMCPService": "true"
                }
            }
        }
    ]
}
```

### aws:CurrentTime
<a name="condition-keys-currenttime"></a>

Use this key to compare the date and time of the request with the date and time that you specify in the policy. To view an example policy that uses this condition key, see [AWS: Allows access based on date and time](reference_policies_examples_aws-dates.md).
+ **Availability** – This key is always included in the request context.
+ **Data type** – [Date](reference_policies_elements_condition_operators.md#Conditions_Date)
+ **Value type** – Single-valued

### aws:EpochTime
<a name="condition-keys-epochtime"></a>

Use this key to compare the date and time of the request in epoch or Unix time with the value that you specify in the policy. This key also accepts the number of seconds since January 1, 1970. 
+ **Availability** – This key is always included in the request context.
+ **Data type** – [Date](reference_policies_elements_condition_operators.md#Conditions_Date), [Numeric](reference_policies_elements_condition_operators.md#Conditions_Numeric)
+ **Value type** – Single-valued

### aws:referer
<a name="condition-keys-referer"></a>

Use this key to compare who referred the request in the client browser with the referer that you specify in the policy. The `aws:referer` request context value is provided by the caller in an HTTP header. The `Referer` header is included in a web browser request when you select a link on a web page. The `Referer` header contains the URL of the web page where the link was selected.
+ **Availability** – This key is included in the request context only if the request to the AWS resource was invoked by linking from a web page URL in the browser. This key is not included for programmatic requests because it doesn't use a browser link to access the AWS resource.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

For example, you can access an Amazon S3 object directly using a URL or using direct API invocation. For more information, see [Amazon S3 API operations directly using a web browser](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html#example-bucket-policies-use-case-4). When you access an Amazon S3 object from a URL that exists in a webpage, the URL of the source web page is in used in `aws:referer`. When you access an Amazon S3 object by typing the URL into your browser, `aws:referer` is not present. When you invoke the API directly, `aws:referer` is also not present. You can use the `aws:referer` condition key in a policy to allow requests made from a specific referer, such as a link on a web page in your company's domain. 

**Warning**  
This key should be used carefully. It is dangerous to include a publicly known referer header value. Unauthorized parties can use modified or custom browsers to provide any `aws:referer` value that they choose. As a result, `aws:referer` should not be used to prevent unauthorized parties from making direct AWS requests. It is offered only to allow customers to protect their digital content, such as content stored in Amazon S3, from being referenced on unauthorized third-party sites.

### aws:RequestedRegion
<a name="condition-keys-requestedregion"></a>

Use this key to compare the AWS Region that was called in the request with the Region that you specify in the policy. You can use this global condition key to control which Regions can be requested. To view the AWS Regions for each service, see [Service endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/aws-service-information.html) in the *Amazon Web Services General Reference*.
+ **Availability** – This key is always included in the request context.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

Some global services, such as IAM, have a single endpoint. Because this endpoint is physically located in the US East (N. Virginia) Region, IAM calls are always made to the us-east-1 Region. For example, if you create a policy that denies access to all services if the requested Region is not us-west-2, then IAM calls always fail. To view an example of how to work around this, see [NotAction with Deny](reference_policies_elements_notaction.md). 

**Note**  
The `aws:RequestedRegion` condition key allows you to control which endpoint of a service is invoked but does not control the impact of the operation. Some services have cross-Region impacts.  
For example, Amazon S3 has API operations that extend across regions.  
You can invoke `s3:PutBucketReplication` in one Region (which is affected by the `aws:RequestedRegion` condition key), but other Regions are affected based on the replications configuration settings.
You can invoke `s3:CreateBucket` to create a bucket in another region, and use the `s3:LocationConstraint` condition key to control the applicable regions.

You can use this context key to limit access to AWS services within a given set of Regions. For example, the following policy allows a user to view all of the Amazon EC2 instances in the AWS Management Console. However it only allows them to make changes to instances in Ireland (eu-west-1), London (eu-west-2), or Paris (eu-west-3).

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "InstanceConsoleReadOnly",
            "Effect": "Allow",
            "Action": [
                "ec2:Describe*",
                "ec2:Export*",
                "ec2:Get*",
                "ec2:Search*"
            ],
            "Resource": "*"
        },
        {
            "Sid": "InstanceWriteRegionRestricted",
            "Effect": "Allow",
            "Action": [
                "ec2:Associate*",
                "ec2:Import*",
                "ec2:Modify*",
                "ec2:Monitor*",
                "ec2:Reset*",
                "ec2:Run*",
                "ec2:Start*",
                "ec2:Stop*",
                "ec2:Terminate*"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws:RequestedRegion": [
                        "eu-west-1",
                        "eu-west-2",
                        "eu-west-3"
                    ]
                }
            }
        }
    ]
}
```

------

### aws:RequestTag/*tag-key*
<a name="condition-keys-requesttag"></a>

Use this key to compare the tag key-value pair that was passed in the request with the tag pair that you specify in the policy. For example, you could check whether the request includes the tag key `"Dept"` and that it has the value `"Accounting"`. For more information, see [Controlling access during AWS requests](access_tags.md#access_tags_control-requests).
+ **Availability** – This key is included in the request context when tag key-value pairs are passed in the request. When multiple tags are passed in the request, there is one context key for each tag key-value pair.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

This context key is formatted `"aws:RequestTag/{{tag-key}}":"{{tag-value}}"` where {{tag-key}} and {{tag-value}} are a tag key and value pair. Tag keys are not case-sensitive. This means that if you specify `"aws:RequestTag/TagKey1": "Value1"` in the condition element of your policy, then the condition matches a request tag key named either `TagKey1` or `tagkey1`, but not both. Values in these tag key/value pairs are case-sensitive. This means that if you specify `"aws:RequestTag/TagKey1": "Production"` in the condition element of your policy, then the condition matches a request tag value named `Production` but it would not match `production` or `PRODUCTION`.

This example shows that while the key is single-valued, you can still use multiple key-value pairs in a request if the keys are different.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": {
    "Effect": "Allow",
    "Action": "ec2:CreateTags",
    "Resource": "arn:aws:ec2::{{111122223333}}:instance/*",
    "Condition": {
      "StringEquals": {
        "aws:RequestTag/environment": [
          "preprod",
          "production"
        ],
        "aws:RequestTag/team": [
          "engineering"
        ]
      }
    }
  }
}
```

------

### aws:TagKeys
<a name="condition-keys-tagkeys"></a>

Use this key to compare the tag keys in a request with the keys that you specify in the policy. We recommend that when you use policies to control access using tags, use the `aws:TagKeys` condition key to define what tag keys are allowed. For example policies and more information, see [Controlling access based on tag keys](access_tags.md#access_tags_control-tag-keys).
+ **Availability** – This key is included in the request context if the operation supports passing tags in the request.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String) (list)
+ **Value type** – Multivalued

This context key is formatted `"aws:TagKeys":"{{tag-key}}"` where {{tag-key}} is a list of tag keys without values (for example, `["Dept","Cost-Center"]`).

Because you can include multiple tag key-value pairs in a request, the request content could be a [multivalued](reference_policies_condition-single-vs-multi-valued-context-keys.md) request. In this case, you must use the `ForAllValues` or `ForAnyValue` set operators. For more information, see [Set operators for multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys).

Some services support tagging with resource operations, such as creating, modifying, or deleting a resource. To allow tagging and operations as a single call, you must create a policy that includes both the tagging action and the resource-modifying action. You can then use the `aws:TagKeys` condition key to enforce using specific tag keys in the request. For example, to limit tags when someone creates an Amazon EC2 snapshot, you must include the `ec2:CreateSnapshot` creation action ***and*** the `ec2:CreateTags` tagging action in the policy. To view a policy for this scenario that uses `aws:TagKeys`, see [Creating a Snapshot with Tags](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ExamplePolicies_EC2.html#iam-creating-snapshot-with-tags) in the *Amazon EC2 User Guide*. 

### aws:SecureTransport
<a name="condition-keys-securetransport"></a>

Use this key to check whether the request was sent using TLS. The request context returns `true` or `false`. In a policy, you can allow specific actions only if the request is sent using TLS.
+ **Availability** – This key is always included in the request context.
+ **Data type** – [Boolean](reference_policies_elements_condition_operators.md#Conditions_Boolean)
+ **Value type** – Single-valued

### aws:SourceAccount
<a name="condition-keys-sourceaccount"></a>

Use this key to compare the account ID of the resource making a service-to-service request with the account ID that you specify in the policy, but only when the request is made by an AWS service principal.
+ **Availability** – This key is included in the request context only when the call to your resource is being made directly by an [AWS service principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-services) on behalf of a resource for which the configuration triggered the service-to-service request. The calling service passes the account ID of the original resource to the called service.
**Note**  
This key provides a uniform mechanism for enforcing cross-service confused deputy control across AWS services. However, not all service integrations require the use of this global condition key. See the documentation of the AWS services you use for more information about service-specific mechanisms for mitigating cross-service confused deputy risks.  
![aws:SourceAccount.](https://docs.aws.amazon.com/IAM/latest/UserGuide/images/sourceAccount.png)
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

You can use this condition key to help make sure that a calling service can access your resource only when the request originates from a specific account. For example, you can attach the following resource control policy (RCP) to deny requests by service principals against Amazon S3 buckets, unless they were triggered by a resource in the specified account. This policy applies the control only on requests by service principals (`"Bool": {"aws:PrincipalIsAWSService": "true"}`) that have the `aws:SourceAccount` key present (`"Null": {"aws:SourceAccount": "false"}`), so that service integrations that don't require the use of this key and calls by your principals aren't impacted. If the `aws:SourceAccount` key is present in the request context, the `Null` condition will evaluate to `true`, causing the `aws:SourceAccount` key to be enforced.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "RCPEnforceConfusedDeputyProtection",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "s3:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:SourceAccount": "111122223333"
        },
        "Null": {
          "aws:SourceAccount": "false"
        },
        "Bool": {
          "aws:PrincipalIsAWSService": "true"
        }
      }
    }
  ]
}
```

------

In resource-based policies where the principal is an AWS service principal, use the key to limit permissions granted to the service. For example, when an Amazon S3 bucket is configured to send notifications to an Amazon SNS topic, the Amazon S3 service invokes the `sns:Publish` API operation for all configured events. In the topic policy that allows the `sns:Publish` operation, set the value of the condition key to the account ID of the Amazon S3 bucket.

### aws:SourceArn
<a name="condition-keys-sourcearn"></a>

Use this key to compare the [Amazon Resource Name (ARN)](reference_identifiers.md#identifiers-arns) of the resource making a service-to-service request with the ARN that you specify in the policy, but only when the request is made by an AWS service principal. When the source's ARN includes the account ID, it is not necessary to use `aws:SourceAccount` with `aws:SourceArn`.

This key does not work with the ARN of the principal making the request. Instead, use `aws:PrincipalArn`.
+ **Availability** – This key is included in the request context only when the call to your resource is being made directly by an [AWS service principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-services) on behalf of a resource for which the configuration triggered the service-to-service request. The calling service passes the ARN of the original resource to the called service.
**Note**  
This key provides a uniform mechanism for enforcing cross-service confused deputy control across AWS services. However, not all service integrations require the use of this global condition key. See the documentation of the AWS services you use for more information about service-specific mechanisms for mitigating cross-service confused deputy risks.  
![aws:SourceArn.](https://docs.aws.amazon.com/IAM/latest/UserGuide/images/sourceArn.png)
+ **Data type** – ARN

  AWS recommends that you use [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN) instead of [string operators](reference_policies_elements_condition_operators.md#Conditions_String) when comparing ARNs.
+ **Value type** – Single-valued

You can use this condition key to help make sure that a calling service can access your resource only when the request originates from a specific resource. When using a resource-based policy with an AWS service principal as the `Principal`, set this condition key's value to the ARN of the resource you want to restrict access to. For example, when an Amazon S3 bucket is configured to send notifications to an Amazon SNS topic, the Amazon S3 service invokes the `sns:Publish` API operation for all configured events. In the topic policy that allows the `sns:Publish` operation, set the value of the condition key to the ARN of the Amazon S3 bucket. For recommendations on when to use this condition key in resource-based policies, see the documentation for the AWS services you are using.

### aws:SourceOrgID
<a name="condition-keys-sourceorgid"></a>

Use this key to compare the [organization ID](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_org_details.html) of the resource making a service-to-service request with the organization ID that you specify in the policy, but only when the request is made by an AWS service principal. When you add and remove accounts to an organization in AWS Organizations, policies that include the `aws:SourceOrgID` key automatically include the correct accounts and you don't have to manually update the policies.
+ **Availability** – This key is included in the request context only when the call to your resource is being made directly by an [AWS service principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-services) on behalf of a resource owned by an account which is a member of an organization. The calling service passes the organization ID of the original resource to the called service.
**Note**  
This key provides a uniform mechanism for enforcing cross-service confused deputy control across AWS services. However, not all service integrations require the use of this global condition key. See the documentation of the AWS services you use for more information about service-specific mechanisms for mitigating cross-service confused deputy risks.  
![aws:SourceOrgID.](https://docs.aws.amazon.com/IAM/latest/UserGuide/images/sourceOrgID.png)
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

You can use this condition key to help make sure that a calling service can access your resource only when the request originates from a specific organization. For example, you can attach the following resource control policy (RCP) to deny requests by service principals against Amazon S3 buckets, unless they were triggered by a resource in the specified AWS organization. This policy applies the control only on requests by service principals (`"Bool": {"aws:PrincipalIsAWSService": "true"}`) that have the `aws:SourceAccount` key present (`"Null": {"aws:SourceAccount": "false"}`), so that service integrations that don't require the use of the key and calls by your principals aren't impacted. If the `aws:SourceAccount` key is present in the request context, the `Null` condition will evaluate to `true`, causing the `aws:SourceOrgID` key to be enforced. We use `aws:SourceAccount` instead of `aws:SourceOrgID` in the `Null` condition operator so that the control still applies if the request originates from an account that doesn’t belong to an organization.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "RCPEnforceConfusedDeputyProtection",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "s3:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:SourceOrgID": "o-xxxxxxxxxx"
        },
        "Null": {
          "aws:SourceAccount": "false"
        },
        "Bool": {
          "aws:PrincipalIsAWSService": "true"
        }
      }
    }
  ]
}
```

------

### aws:SourceOrgPaths
<a name="condition-keys-sourceorgpaths"></a>

Use this key to compare the AWS Organizations path of the resource making a service-to-service request with the organizations path that you specify in the policy, but only when the request is made by an AWS service principal. An AWS Organizations path is a text representation of the structure of an AWS Organizations entity. For more information about using and understanding paths, see [Understand the AWS Organizations entity path](access_policies_last-accessed-view-data-orgs.md#access_policies_last-accessed-viewing-orgs-entity-path).
+ **Availability** – This key is included in the request context only when the call to your resource is being made directly by an [AWS service principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-services) on behalf of a resource owned by an account which is a member of an organization. The calling service passes the organization path of the original resource to the called service.
**Note**  
This key provides a uniform mechanism for enforcing cross-service confused deputy control across AWS services. However, not all service integrations require the use of this global condition key. See the documentation of the AWS services you use for more information about service-specific mechanisms for mitigating cross-service confused deputy risks.  
![aws:SourceOrgPaths.](https://docs.aws.amazon.com/IAM/latest/UserGuide/images/sourceOrgPaths.png)
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String) (list)
+ **Value type** – Multivalued

Use this condition key to help make sure that a calling service can access your resource only when the request originates from a specific organizational unit (OU) in AWS Organizations.

Similarly to `aws:SourceOrgID`, to help prevent impact on service integrations that don't require the use of this key, use the `Null` condition operator with the `aws:SourceAccount` condition key so that the control still applies if the request originates from an account that doesn’t belong to an organization.

```JSON
{
      "Condition": {
        "ForAllValues:StringNotLikeIfExists": {
            "aws:SourceOrgPaths": "o-a1b2c3d4e5/r-ab12/ou-ab12-11111111/ou-ab12-22222222/"
        },
        "Null": {
          "aws:SourceAccount": "false"
        },
        "Bool": {
          "aws:PrincipalIsAWSService": "true"
        }
      }
}
```

`aws:SourceOrgPaths` is a multivalued condition key. Multivalued keys can have multiple values in the request context. You must use the `ForAnyValue` or `ForAllValues` set operators with [string condition operators](reference_policies_elements_condition_operators.md#Conditions_String) for this key. For more information about multivalued condition keys, see [Set operators for multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys).

### aws:UserAgent
<a name="condition-keys-useragent"></a>

Use this key to compare the requester's client application with the application that you specify in the policy.
+ **Availability** – This key is always included in the request context.
+ **Data type** – [String](reference_policies_elements_condition_operators.md#Conditions_String)
+ **Value type** – Single-valued

**Warning**  
This key should be used carefully. Since the `aws:UserAgent` value is provided by the caller in an HTTP header, unauthorized parties can use modified or custom browsers to provide any `aws:UserAgent` value that they choose. As a result, `aws:UserAgent` should not be used to prevent unauthorized parties from making direct AWS requests. You can use it to allow only specific client applications, and only after testing your policy.

### aws:IsMcpServiceAction
<a name="condition-keys-ismcpserviceaction"></a>

Use this key to verify that the action being authorized is an MCP Service action. This key does not refer to actions taken by the MCP service to other AWS services.
+ **Availability** – This key is included in the request context and set to True only when the MCP service is authorizing an MCP service action.
+ **Data type** – [Boolean](reference_policies_elements_condition_operators.md#Conditions_Boolean)
+ **Value type** – Single-valued

### aws:BackgroundJobResource
<a name="condition-keys-backgroundjobresource"></a>

Use this key to compare the job resource that a context assertion is bound to with the value that you specify in the policy. A supported AWS service binds a context assertion to a job resource when it runs work for a user or workload after the initiating session would normally expire.
+ **Availability** – Present only when an AWS service assumes a role with a context assertion that is bound to a background job. For TIP context from IAM federation or IAM Roles Anywhere, and for IAM Identity Center context that carries `aws:OriginIdentity/Subject`, the key is present only when AWS STS attaches the assertion's TIP context within the TIP propagation boundary. The key is absent when AWS STS drops that context outside the boundary. For IAM Identity Center context that identifies the user only by `identitystore:UserId`, the key remains present outside the boundary. AWS STS doesn't add this key to the resulting role session.
+ **Data type** – String
+ **Value type** – Single-valued

For more information, see [Control background role sessions](id_roles_providers_tip.md#id_roles_providers_tip_background).

## Other cross-service condition keys
<a name="condition-keys-other"></a>

AWS STS supports [SAML-based federation condition keys](reference_policies_iam-condition-keys.md#condition-keys-saml) and cross-service condition keys for [OIDC federation](reference_policies_iam-condition-keys.md#condition-keys-wif). These keys are available when a user who was federated using OIDC or SAML performs AWS operations in other services.