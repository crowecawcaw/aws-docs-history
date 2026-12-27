

# IAM and AWS STS condition context keys

You can use the `Condition` element in a JSON policy to test the value of keys that are included in the request context of all AWS requests. These keys provide information about the request itself or the resources that the request references. You can check that keys have specified values before allowing the action requested by the user. This gives you granular control over when your JSON policy statements match or don't match an incoming request. For information about how to use the `Condition` element in a JSON policy, see [IAM JSON policy elements: Condition](reference_policies_elements_condition.md).

This topic describes the keys defined and provided by the IAM service (with an `iam:` prefix) and the AWS Security Token Service (AWS STS) service (with an `sts:` prefix). Several other AWS services also provide service-specific keys that are relevant to the actions and resources defined by that service. For more information, see [Actions, Resources, and Condition Keys for AWS Services](https://docs.aws.amazon.com/reference_policies_actions-resources-contextkeys.html). The documentation for a service that supports condition keys often has additional information. For example, for information about keys that you can use in policies for Amazon S3 resources, see [Amazon S3 Policy Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/amazon-s3-policy-keys.html#AvailableKeys-iamV2) in the *Amazon Simple Storage Service User Guide*.

**Topics**
+ [Available keys for IAM](#available-keys-for-iam)
+ [Available keys for AWS OIDC federation](#condition-keys-wif)
+ [Available keys for SAML-based AWS STS federation](#condition-keys-saml)
+ [Cross-service SAML-based AWS STS federation context keys](#cross-condition-keys-saml)
+ [Available keys for AWS STS](#condition-keys-sts)

## Available keys for IAM
<a name="available-keys-for-iam"></a>

You can use the following condition keys in policies that control access to IAM resources: 

**iam:AccountPropertyNamespaces**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Specifies the account property namespaces being read or modified in the request. Account properties are organized into namespaces (for example, `RoleManager`). When you call `PutAccountProperties` or `GetAccountProperties`, use this condition key to restrict which property namespaces a principal can access.

**iam:AssociatedResourceArn**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Specifies the ARN of the resource to which this role will be associated at the destination service. The resource usually belongs to the service to which the principal is passing the role. Sometimes, the resource might belong to a third service. For example, you might pass a role to Amazon EC2 Auto Scaling that they use on an Amazon EC2 instance. In this case, the condition would match the ARN of the Amazon EC2 instance.   
This condition key applies to only the [PassRole](id_roles_use_passrole.md) action in a policy. It can't be used to limit any other action.   
When using the `iam:AssociatedResourceArn` condition in a policy to restrict the [PassRole](id_roles_use_passrole.md) action, special considerations apply if the policy is intended to define access for the [AddRoleToInstanceProfile](https://docs.aws.amazon.com/IAM/latest/APIReference/API_AddRoleToInstanceProfile.html) action. In this case, you cannot specify a Region or instance ID in the EC2 instance ARN. The ARN value must be `arn:aws:ec2:*:CallerAccountId:instance/*`. Using any other ARN value might lead to unexpected evaluation results.
Use this condition key in an identity-based policy to allow an entity to pass a role, but only if that role is associated with the specified resource. For example, you can allow an IAM user or role to pass any role to the Amazon EC2 service to be used with instances in the AWS account. The IAM user or role would not be allowed to pass roles to other services.  

```json
{
    "Effect": "Allow",
    "Action": "iam:PassRole",
    "Resource": "*",
    "Condition": {
        "StringEquals": {
            "iam:PassedToService": "ec2.amazonaws.com"
        },
        "ArnLike": {
            "iam:AssociatedResourceARN": [
                "arn:aws:ec2:*:111122223333:instance/*"
            ]
        }
    }
}
```
AWS services that support [iam:PassedToService](#ck_PassedToService) also support this condition key.

**iam:AWSServiceName**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Specifies the AWS service to which this role is attached.  
This condition key is supported by the [`CreateServiceLinkedRole`](https://docs.aws.amazon.com/IAM/latest/APIReference/API_CreateServiceLinkedRole.html) API operation.  
For information about which services support using service-linked roles, see [AWS services that work with IAM](reference_aws-services-that-work-with-iam.md) and look for the services that have **Yes **in the **Service-Linked Role** column. Choose a **Yes** with a link to view the service-linked role documentation for that service.
In this example, you allow an entity to create a service-linked role using the [`CreateServiceLinkedRole`](https://docs.aws.amazon.com/IAM/latest/APIReference/API_CreateServiceLinkedRole.html) API operation if the service name is *access-analyzer.amazonaws.com.*  

------
#### [ JSON ]  
****  

```json
{
   "Version":"2012-10-17",		 	 	 
   "Statement": [{
       "Effect": "Allow",
       "Action": "iam:CreateServiceLinkedRole",
       "Resource": "*",
       "Condition": {
         "StringLike": {
           "iam:AWSServiceName": "access-analyzer.amazonaws.com"
         }
       }
     }]
 }
```

------

**iam:FIDO-certification**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Checks the MFA device FIDO certification level at the time of registration of a FIDO security key. The device certification is retrieved from the [FIDO Alliance Metadata Service (MDS)](https://fidoalliance.org/metadata/). If the certification status or level of your FIDO security key changes, it will not be updated unless the device is unregistered and registered again to fetch the updated certification information.  
Possible values of L1, L1plus, L2, L2plus, L3, L3plus  
In this example, you register a security key and retrieve the FIDO Level 1 plus certification for your device.  

------
#### [ JSON ]  
****  

```json
{
      "Version":"2012-10-17",		 	 	 
      "Statement": [{
            "Effect": "Allow",
            "Action": "iam:EnableMFADevice",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:RegisterSecurityKey" : "Create"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": "iam:EnableMFADevice",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:RegisterSecurityKey" : "Activate",
                    "iam:FIDO-certification": "L1plus"
                }
            }
        }
    ]
                  
 }
```

------

**iam:FIDO-FIPS-140-2-certification**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Checks the MFA device FIPS-140-2 validation certification level at the time of registration of a FIDO security key. The device certification is retrieved from the [FIDO Alliance Metadata Service (MDS)](https://fidoalliance.org/metadata/). If the certification status or level of your FIDO security key changes, it will not be updated unless the device is unregistered and registered again to fetch the updated certification information.  
Possible values of L1, L2, L3, L4  
In this example, you register a security key and retrieve the FIPS-140-2 Level 2 certification for your device.  

------
#### [ JSON ]  
****  

```json
{
      "Version":"2012-10-17",		 	 	 
      "Statement": [{
            "Effect": "Allow",
            "Action": "iam:EnableMFADevice",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:RegisterSecurityKey" : "Create"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": "iam:EnableMFADevice",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:RegisterSecurityKey" : "Activate",
                    "iam:FIDO-FIPS-140-2-certification": "L2"
                }
            }
        }
    ]
                  
 }
```

------

**iam:FIDO-FIPS-140-3-certification**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Checks the MFA device FIPS-140-3 validation certification level at the time of registration of a FIDO security key. The device certification is retrieved from the [FIDO Alliance Metadata Service (MDS)](https://fidoalliance.org/metadata/). If the certification status or level of your FIDO security key changes, it will not be updated unless the device is unregistered and registered again to fetch the updated certification information.  
Possible values of L1, L2, L3, L4  
In this example, you register a security key and retrieve the FIPS-140-3 Level 3 certification for your device.  

------
#### [ JSON ]  
****  

```json
{
      "Version":"2012-10-17",		 	 	 
      "Statement": [{
            "Effect": "Allow",
            "Action": "iam:EnableMFADevice",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:RegisterSecurityKey" : "Create"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": "iam:EnableMFADevice",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:RegisterSecurityKey" : "Activate",
                    "iam:FIDO-FIPS-140-3-certification": "L3"
                }
            }
        }
    ]
                  
 }
```

------

**iam:OrganizationsPolicyId**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Checks that the policy with the specified AWS Organizations ID matches the policy used in the request. To view an example IAM policy that uses this condition key, see [IAM: View service last accessed information for an AWS Organizations policy](reference_policies_examples_iam_service-accessed-data-orgs.md).

**iam:PassedToService**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Specifies the service principal of the service to which a role can be passed. This condition key applies to only the [PassRole](id_roles_use_passrole.md) action in a policy. It can't be used to limit any other action.   
When you use this condition key in a policy, specify the service using a service principal. A service principal is the name of a service that can be specified in the `Principal` element of a policy. This is the usual format: `SERVICE_NAME_URL.amazonaws.com`.   
You can use `iam:PassedToService` to restrict your users so that they can pass roles only to specific services. For example, a user might create a [service role](id_roles.md#iam-term-service-role) that trusts CloudWatch to write log data to an Amazon S3 bucket on their behalf. Then the user must attach a permissions policy and a trust policy to the new service role. In this case, the trust policy must specify `cloudwatch.amazonaws.com` in the `Principal` element. To view a policy that allows the user to pass the role to CloudWatch, see [IAM: Pass an IAM role to a specific AWS service](reference_policies_examples_iam-passrole-service.md).  
By using this condition key, you can make sure that users create service roles only for the services that you specify. For example, if a user with the preceding policy attempts to create a service role for Amazon EC2, the operation will fail. The failure occurs because the user does not have permission to pass the role to Amazon EC2.   
Sometimes you pass a role to a service that then passes the role to a different service. `iam:PassedToService` includes only the final service that assumes the role, not the intermediate service that passes the role.  
Some services do not support this condition key.
This key is also available on `iam:PassWorkloadIdentityTemplate`, where its value is the service principal of the service that stores the template on its resource, such as `pods.eks.amazonaws.com` or `bedrock-agentcore.amazonaws.com`.

**iam:PermissionsBoundary**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Checks that the specified policy is attached as permissions boundary on the IAM principal resource. For more information, see [Permissions boundaries for IAM entities](access_policies_boundaries.md)

**iam:PolicyARN**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Checks the Amazon Resource Name (ARN) of a managed policy in requests that involve a managed policy. For more information, see [Controlling access to policies](access_controlling.md#access_controlling-policies). 

**iam:RoleTemplateARN**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Specifies the ARN of the role template used to create or manage a role. When an AWS service acquires a role from a role template, the role template ARN is included as a context key in the authorization checks for `CreateRole`, `TagRole`, `PutRolePolicy`, `AttachRolePolicy`, `PutRolePermissionsBoundary`, and `GetRole`.

**iam:RegisterSecurityKey**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Checks the current state of MFA device enablement.  
Possible values of `Create` or `Activate`.  
In this example, you register a security key and retrieve the FIPS-140-3 Level 1 certification for your device.  

------
#### [ JSON ]  
****  

```json
{
      "Version":"2012-10-17",		 	 	 
      "Statement": [{
            "Effect": "Allow",
            "Action": "iam:EnableMFADevice",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:RegisterSecurityKey" : "Create"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": "iam:EnableMFADevice",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:RegisterSecurityKey" : "Activate",
                    "iam:FIDO-FIPS-140-3-certification": "L1"
                }
            }
        }
    ]
                  
 }
```

------

**iam:RequestSigninSessionDuration**  
Works with [numeric operators](reference_policies_elements_condition_operators.md#Conditions_Numeric).  
To restrict the sign-in duration, in seconds, that administrators can request when creating or updating IAM roles or IAM user login profiles, use `iam:RequestSigninSessionDuration`. You can use this key in IAM policies or AWS Organizations service control policies (SCPs) to prevent configuring durations that exceed your organization's limit.  
The following SCP JSON policy document shows a Deny statement that blocks requests attempting to configure a sign-in duration greater than 5 days (432,000 seconds).  

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyConfiguredSignInDurationOverFiveDays",
      "Effect": "Deny",
      "Action": [
        "iam:CreateRole",
        "iam:UpdateRole",
        "iam:CreateLoginProfile",
        "iam:UpdateLoginProfile"
      ],
      "Resource": "*",
      "Condition": {
        "NumericGreaterThan": {
          "iam:RequestSigninSessionDuration": "432000"
        }
      }
    }
  ]
}
```
This condition key controls the requested configuration value. It does not independently limit the lifetime of an active OAuth session; for runtime enforcement, use `signin:MaxSigninSessionDuration`. For more information, see [AWS Sign-In OAuth condition keys](https://docs.aws.amazon.com/signin/latest/userguide/reference-signin-condition-keys.html#reference-signin-condition-keys-oauth-max-signin-session-duration).

**iam:ResourceTag/{{key-name}}**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Checks that the tag attached to the identity resource (user or role) matches the specified key name and value.  
IAM and AWS STS support both the `iam:ResourceTag` IAM condition key and the `aws:ResourceTag` global condition key.
You can add custom attributes to IAM resources in the form of a key-value pair. For more information about tags for IAM resources, see [Tags for AWS Identity and Access Management resources](id_tags.md). You can use `ResourceTag` to [control access](access_tags.md#access_tags_control-resources) to AWS resources, including IAM resources. However, because IAM does not support tags for groups, you cannot use tags to control access to groups.  
This example shows how you might create an identity-based policy that allows deleting users with the **status=terminated** tag. To use this policy, replace the {{italicized placeholder text}} in the example policy with your own information. Then, follow the directions in [create a policy](access_policies_create.md) or [edit a policy](access_policies_manage-edit.md).  

------
#### [ JSON ]  
****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [{
        "Effect": "Allow",
        "Action": "iam:DeleteUser",
        "Resource": "*",
        "Condition": {"StringEquals": {"iam:ResourceTag/{{status}}": "{{terminated}}"}}
    }]
}
```

------

**iam:ServiceSpecificCredentialAgeDays**  
Works with [numeric operators](reference_policies_elements_condition_operators.md#Conditions_Numeric).  
This condition key limits the creation of service-specific credentials based on their expiration settings. It allows you to control the maximum age, in days, of service-specific credentials that can be created.  
The valid range for days is 1 to 36600 (minimum 1 day, maximum 36600 days).  
This condition key is supported by the [`CreateServiceSpecificCredential`](https://docs.aws.amazon.com/IAM/latest/APIReference/API_CreateServiceSpecificCredential.html) API operation.  
In this example, you allow a user to create service-specific credentials for the Amazon Bedrock service only if they expire within 90 days.  

------
#### [ JSON ]  
****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "iam:CreateServiceSpecificCredential",
            "Resource": "arn:aws:iam::111122223333:user/{{username}}",
            "Condition": {
                "StringEquals": {
                    "iam:ServiceSpecificCredentialServiceName": "{{bedrock.amazonaws.com}}"
                },
                "NumericLessThanEquals": {
                    "iam:ServiceSpecificCredentialAgeDays": "{{90}}"
                }
            }
        }
    ]
}
```

------

**iam:ServiceSpecificCredentialServiceName**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Specifies which AWS services can be used when managing service-specific credentials. This condition key allows you to restrict which AWS services are permitted when managing service-specific credentials.  
This condition key is supported by the following API operations:  
+ [`CreateServiceSpecificCredential`](https://docs.aws.amazon.com/IAM/latest/APIReference/API_CreateServiceSpecificCredential.html)
+ [`DeleteServiceSpecificCredential`](https://docs.aws.amazon.com/IAM/latest/APIReference/API_DeleteServiceSpecificCredential.html)
+ [`ResetServiceSpecificCredential`](https://docs.aws.amazon.com/IAM/latest/APIReference/API_ResetServiceSpecificCredential.html)
+ [`UpdateServiceSpecificCredential`](https://docs.aws.amazon.com/IAM/latest/APIReference/API_UpdateServiceSpecificCredential.html)
The following services are supported for service-specific credentials with their exact value formatting:  
+ `bedrock.amazonaws.com`
+ `cassandra.amazonaws.com`
+ `codecommit.amazonaws.com`
In this example, you allow a user to create service-specific credentials using the [`CreateServiceSpecificCredential`](https://docs.aws.amazon.com/IAM/latest/APIReference/API_CreateServiceSpecificCredential.html) API operation only for the Amazon Bedrock service.  

------
#### [ JSON ]  
****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "iam:CreateServiceSpecificCredential",
            "Resource": "arn:aws:iam::111122223333:user/{{username}}",
            "Condition": {
                "StringEquals": {
                    "iam:ServiceSpecificCredentialServiceName": "{{bedrock.amazonaws.com}}"
                }
            }
        }
    ]
}
```

------

**iam:DelegationDuration**  
Works with [numeric operators](reference_policies_elements_condition_operators.md#Conditions_Numeric).  
Filters access based on the duration of temporary access requested in a delegation request.  
Product providers can use this condition key to control the maximum duration they allow in delegation requests sent to customers. The duration is specified in seconds and determines how long temporary credentials remain valid after the customer releases the exchange token. This helps product providers enforce internal policies around access duration limits based on their use case.  
This condition key is supported by the `CreateDelegationRequest` API operation.  
In this example, you allow creating delegation requests only if the requested duration is 7200 seconds (2 hours) or less.  

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "iam:CreateDelegationRequest",
            "Resource": "*",
            "Condition": {
                "NumericLessThanEquals": {
                    "iam:DelegationDuration": "7200"
                }
            }
        }
    ]
}
```

**iam:NotificationChannel**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Filters access based on the Amazon SNS topic ARN specified for receiving delegation request notifications.  
Product providers can use this condition key to restrict which SNS topics can be used for delegation request notifications in the CreateDelegationRequest API call. Product providers must specify an SNS topic to receive state change notifications and exchange tokens. This ensures that notifications are sent only to approved channels within the product provider's organization.  
This condition key is supported by the `CreateDelegationRequest` API operation.  
In this example, you allow creating delegation requests only if they use a specific SNS topic for notifications.  

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "iam:CreateDelegationRequest",
            "Resource": "*",
            "Condition": {
                "ArnEquals": {
                    "iam:NotificationChannel": "arn:aws:sns:us-east-1:123456789012:delegation-notifications"
                }
            }
        }
    ]
}
```

**iam:TemplateArn**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Filters access based on the policy template ARN used to define permissions in a delegation request.  
Product providers can use this condition key to control which policy templates can be used in the CreateDelegationRequest API call. Policy templates define the temporary permissions that product providers request in customer accounts. This allows product providers to restrict which registered policy templates can be used when creating delegation requests.  
This condition key is supported by the `CreateDelegationRequest` API operation.  
In this example, you allow creating delegation requests only if they use a policy template from a specific partner domain.  

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "iam:CreateDelegationRequest",
            "Resource": "*",
            "Condition": {
                "ArnLike": {
                    "iam:TemplateArn": "arn:aws:iam::*:delegation-template/partner_*"
                }
            }
        }
    ]
}
```

**iam:DelegationRequestOwner**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Filters access based on the AWS identity or principal that owns the delegation request.  
Customers can use this condition key to control who can perform actions on delegation requests based on ownership. The owner of a delegation request is the AWS identity or principal in the customer account that initiated or received the delegation request.  
This condition key is supported by the following API operations:  
+ `GetDelegationRequest`
+ `AcceptDelegationRequest`
+ `RejectDelegationRequest`
+ `SendDelegationToken`
+ `ListDelegationRequests`
+ `UpdateDelegationRequest`
In this example, you allow users to manage only delegation requests that they own.  

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "iam:GetDelegationRequest",
                "iam:AcceptDelegationRequest",
                "iam:RejectDelegationRequest",
                "iam:SendDelegationToken",
                "iam:UpdateDelegationRequest",
                "iam:ListDelegationRequests"
            ],
            "Resource": "*",
            "Condition": {
                "ArnEquals": {
                    "iam:DelegationRequestOwner": "${aws:PrincipalArn}"
                }
            }
        }
    ]
}
```

**iam:EnableIdentityPropagation**  
Works with [Boolean operators](reference_policies_elements_condition_operators.md#Conditions_Boolean).  
Filters access by whether the request enables or disables trusted identity propagation (TIP) for an identity provider. Enabling TIP means attaching a context provider to the identity provider; disabling TIP means removing it.  
This key is available only in requests to `CreateSAMLProvider`, `UpdateSAMLProvider`, `CreateOpenIDConnectProvider`, and `UpdateOpenIDConnectProvider`. The value is `true` when the request includes the `ContextProvider` parameter, which attaches or updates the context provider. This applies to all four actions. The value is `false` when the request sets `RemoveContextProvider` to `true`. This applies to `UpdateSAMLProvider` and `UpdateOpenIDConnectProvider`. The key is absent from requests that don't change the context provider. A Deny statement that checks for `true` or `false` affects only requests that attach, update, or remove the context provider. For more information about TIP, see [Trusted identity propagation for IAM federation](id_roles_providers_tip.html).  
The following example SCP prevents anyone from enabling TIP on, or updating the context provider of, any SAML or OIDC identity provider.  

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyEnablingTIP",
            "Effect": "Deny",
            "Action": [
                "iam:CreateSAMLProvider",
                "iam:UpdateSAMLProvider",
                "iam:CreateOpenIDConnectProvider",
                "iam:UpdateOpenIDConnectProvider"
            ],
            "Resource": "*",
            "Condition": {
                "Bool": {
                    "iam:EnableIdentityPropagation": "true"
                }
            }
        }
    ]
}
```
To prevent anyone from removing TIP, use `"iam:EnableIdentityPropagation": "false"` with the `UpdateSAMLProvider` and `UpdateOpenIDConnectProvider` actions.

**iam:RequestIdentityProviderIssuers**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Filters access by the issuer identifiers that the request supplies. An issuer identifier identifies the external identity provider (IdP) that issues the OIDC tokens or SAML assertions that the IAM identity provider trusts. This key is not supported for `UpdateOpenIDConnectProvider`, because that request doesn't supply a provider URL. It is also not supported for the `DeleteSAMLProvider` and `DeleteOpenIDConnectProvider` operations, which don't supply issuer values. The value depends on the identity provider type:  
OIDC identity providers. The value is the host and path of the provider URL in the request, without the `https://` prefix. For example, if the provider URL is `https://idp.example.com/oauth2/default`, the value is `idp.example.com/oauth2/default`. This is the same as the resource name in the provider ARN, the part after `oidc-provider/`. The value is not normalized: letter case and any trailing slash are kept exactly as they appear in the provider URL. The key has a single value for OIDC providers.  
SAML identity providers. The value is the list of key hashes of the signing certificates in the SAML metadata document in the request. A key hash uniquely identifies a certificate's signing public key. If the metadata document describes more than one identity provider, or has more than one signing certificate, the key contains one hash for each distinct signing public key.  
This key is multivalued. To use it in a policy, use the `ForAnyValue` or `ForAllValues` set operators. `ForAllValues` is true when the key is missing or empty, because there are no values to fail. An Allow statement that uses `ForAllValues` therefore also allows requests that carry no issuer. For more information, see [Set operators for multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys). For more information about TIP, see [Trusted identity propagation for IAM federation](id_roles_providers_tip.html).  
Use this key to control which issuers can be registered, either in a new identity provider or in a new SAML metadata document. The following example SCP denies creating an identity provider, or uploading SAML metadata, with an issuer that isn't in the approved list. `ForAnyValue:StringNotEquals` is true if any issuer in the request is not in the list. When the key is absent, as in an `UpdateSAMLProvider` request without a metadata document, the condition is false and the statement doesn't apply.  

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyUnapprovedRequestIssuers",
            "Effect": "Deny",
            "Action": [
                "iam:CreateSAMLProvider",
                "iam:UpdateSAMLProvider",
                "iam:CreateOpenIDConnectProvider"
            ],
            "Resource": "*",
            "Condition": {
                "ForAnyValue:StringNotEquals": {
                    "iam:RequestIdentityProviderIssuers": [
                        "idp.example.com/oauth2/default",
                        "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2cEXAMPLE"
                    ]
                }
            }
        }
    ]
}
```
This example applies to all SAML and OIDC identity providers in the accounts the SCP covers, not only providers that use TIP.

**iam:ResourceIdentityProviderIssuers**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Filters access by the issuer identifiers of the identity provider that the request acts on. An issuer identifier identifies the external identity provider (IdP) that issues the OIDC tokens or SAML assertions that the IAM identity provider trusts. The value depends on the identity provider type:  
OIDC identity providers. The value is the host and path of the provider URL, without the `https://` prefix. For example, if the provider URL is `https://idp.example.com/oauth2/default`, the value is `idp.example.com/oauth2/default`. This is the same as the resource name in the provider ARN, the part after `oidc-provider/`. The value is not normalized: letter case and any trailing slash are kept exactly as they appear in the provider URL. The key has a single value for OIDC providers.  
SAML identity providers. The value is the list of key hashes of the signing certificates in the provider's SAML metadata document. If the metadata document describes more than one identity provider, or has more than one signing certificate, the key contains one hash for each distinct signing public key. To get the key hashes for an existing SAML provider, call `GetSAMLProvider` and check the `SAMLKeyHashes` response element.  
This key is multivalued. To use it in a policy, use the `ForAnyValue` or `ForAllValues` set operators. `ForAllValues` is true when the key is missing or empty, because there are no values to fail. An Allow statement that uses `ForAllValues` therefore also allows requests that carry no issuer. For more information, see [Set operators for multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys). For more information about TIP, see [Trusted identity propagation for IAM federation](id_roles_providers_tip.html).  
This key is available for the `CreateSAMLProvider`, `UpdateSAMLProvider`, `CreateOpenIDConnectProvider`, and `UpdateOpenIDConnectProvider` API operations.  
Use this key to control changes to existing identity providers based on their issuer. An `UpdateSAMLProvider` request that enables TIP can't include a metadata document, and `UpdateOpenIDConnectProvider` requests never include a URL. So in these requests the issuer is available only in the resource key. The following example SCP prevents anyone from enabling TIP on an identity provider whose issuer isn't in the approved list. This applies both to new and to existing providers.  

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyTIPForUnapprovedIssuers",
            "Effect": "Deny",
            "Action": [
                "iam:CreateSAMLProvider",
                "iam:UpdateSAMLProvider",
                "iam:CreateOpenIDConnectProvider",
                "iam:UpdateOpenIDConnectProvider"
            ],
            "Resource": "*",
            "Condition": {
                "Bool": {
                    "iam:EnableIdentityPropagation": "true"
                },
                "ForAnyValue:StringNotEquals": {
                    "iam:ResourceIdentityProviderIssuers": [
                        "idp.example.com/oauth2/default",
                        "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2cEXAMPLE"
                    ]
                }
            }
        }
    ]
}
```

**iam:RequestIdentityCenterInstanceArn**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Filters access by the ARN of the IAM Identity Center instance that the request associates with the identity provider. The key is absent from requests that remove an IAM Identity Center association. To control removal, use [iam:EnableIdentityCenterAssociation](#ck_EnableIdentityCenterAssociation) and [iam:ResourceIdentityCenterInstanceArn](#ck_ResourceIdentityCenterInstanceArn). For more information about TIP, see [Trusted identity propagation for IAM federation](id_roles_providers_tip.html).  
This key is available for the `CreateSAMLProvider`, `UpdateSAMLProvider`, `CreateOpenIDConnectProvider`, and `UpdateOpenIDConnectProvider` API operations.  
The following example SCP allows identity providers to be associated only with the specified IAM Identity Center instance. The `Null` condition makes sure the statement applies only to requests that include an instance ARN. Without it, the `ArnNotEquals` condition would be true for every request that doesn't include the key, and the statement would deny those requests too.  

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyUnapprovedIdentityCenterInstance",
            "Effect": "Deny",
            "Action": [
                "iam:CreateSAMLProvider",
                "iam:UpdateSAMLProvider",
                "iam:CreateOpenIDConnectProvider",
                "iam:UpdateOpenIDConnectProvider"
            ],
            "Resource": "*",
            "Condition": {
                "Null": {
                    "iam:RequestIdentityCenterInstanceArn": "false"
                },
                "ArnNotEquals": {
                    "iam:RequestIdentityCenterInstanceArn": "arn:aws:sso:::instance/ssoins-1234567890abcdef"
                }
            }
        }
    ]
}
```

**iam:ResourceIdentityCenterInstanceArn**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Filters access by the ARN of the IAM Identity Center instance associated with the identity provider that the request acts on. The key is absent if the provider has no association. For more information about TIP, see [Trusted identity propagation for IAM federation](id_roles_providers_tip.html).  
This key is available for the `CreateSAMLProvider`, `UpdateSAMLProvider`, `CreateOpenIDConnectProvider`, and `UpdateOpenIDConnectProvider` API operations.  
This key is present in every update to an associated provider, and thus a Deny statement that uses only this key blocks all updates to those providers, including SAML metadata rotation. To block a specific change, combine it with another key. The following example SCP prevents anyone from removing the association between an identity provider and the specified IAM Identity Center instance. Other updates to those providers are still allowed.  

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyDisassociationFromProtectedInstance",
            "Effect": "Deny",
            "Action": [
                "iam:UpdateSAMLProvider",
                "iam:UpdateOpenIDConnectProvider"
            ],
            "Resource": "*",
            "Condition": {
                "Bool": {
                    "iam:EnableIdentityCenterAssociation": "false"
                },
                "ArnEquals": {
                    "iam:ResourceIdentityCenterInstanceArn": "arn:aws:sso:::instance/ssoins-1234567890abcdef"
                }
            }
        }
    ]
}
```

**iam:EnableIdentityCenterAssociation**  
Works with [Boolean operators](reference_policies_elements_condition_operators.md#Conditions_Boolean).  
Filters access by whether the request associates an IAM Identity Center instance with an identity provider, or removes the association. The key is available only in requests to `CreateSAMLProvider`, `UpdateSAMLProvider`, `CreateOpenIDConnectProvider`, and `UpdateOpenIDConnectProvider`. For more information about TIP, see [Trusted identity propagation for IAM federation](id_roles_providers_tip.html).  
The following example SCP prevents anyone from removing an IAM Identity Center association from any SAML or OIDC identity provider. Other updates to the provider are still allowed. To protect only providers associated with a specific instance, see the example for [iam:ResourceIdentityCenterInstanceArn](#ck_ResourceIdentityCenterInstanceArn).  

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyIdentityCenterDisassociation",
            "Effect": "Deny",
            "Action": [
                "iam:UpdateSAMLProvider",
                "iam:UpdateOpenIDConnectProvider"
            ],
            "Resource": "*",
            "Condition": {
                "Bool": {
                    "iam:EnableIdentityCenterAssociation": "false"
                }
            }
        }
    ]
}
```

## Available keys for AWS OIDC federation
<a name="condition-keys-wif"></a>

You can use OIDC federation to give temporary security credentials to users who have been authenticated through an OpenID Connect compatible identity provider (IdP) to an IAM OpenID Connect (OIDC) identity provider in your AWS account. Examples of such providers include GitHub, Amazon Cognito, Login with Amazon, and Google. Identity tokens and access tokens from your own IdP might be used, as well as [service account tokens](https://docs.aws.amazon.com/eks/latest/userguide/service-accounts.html#service-account-tokens) granted to Amazon Elastic Kubernetes Service workloads.

You can use AWS OIDC condition context keys to write policies that limit the access of federated principals to resources that are associated with a specific provider, app, or user. These keys are typically used in the trust policy for a role. Define condition keys using the name of the OIDC provider (`token.actions.githubusercontent.com`) followed by a claim (`:aud`): `token.actions.githubusercontent.com:aud`.

Some OIDC federation condition keys can be used in the role session to authorize resource access. If the value is **Yes** in the **Available in session** column, you can use these condition keys in policies to define what users are allowed to access in other AWS services. When a claim is not available in session, the OIDC condition context key can only be used in a role trust policy for the initial [AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html) authentication.

Select your IdP to see how claims from your IdP map to IAM condition context keys in AWS. More information on keys for GitHub and Google can be found under the **Default** tab.

------
#### [ Default ]

Default lists the standard OIDC claims and how they map to AWS STS condition context keys in AWS. You can use these keys to control access to a role. To do that, compare the **AWS STS condition keys** to the values in the **IdP JWT claim** column. Use this mapping if your IdP is not listed in the tab options. 

GitHub Actions workflows and Google are some examples of IdPs that use the default implementation in their OIDC JWT ID token.


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| amr | amr | Yes | 
| aud | azp<br />If no value is set for `azp`, the `aud` condition key maps to the `aud` claim.<br />If `azp` is set, AWS STS matches it against the registered client IDs. | Yes | 
| email | email | No | 
| oaud | aud | No | 
| sub | sub | Yes | 

For more information about using OIDC condition context keys with GitHub, see [Configuring a role for GitHub OIDC identity provider](id_roles_create_for-idp_oidc.md#idp_oidc_Create_GitHub). For more information about Google `aud` and `azp` fields, see the [Google Identity Platform OpenID Connect](https://developers.google.com/identity/protocols/OpenIDConnect) Guide. 

**amr**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String). The key is multivalued, meaning that you test it in a policy using [condition set operators](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys).  
**Example**: `token.actions.githubusercontent.com:amr`  
Authentication Methods Reference includes login information about the user. The key can contain the following values:  
+ If the user is unauthenticated, the key contains only `unauthenticated`.
+ If the user is authenticated, the key contains the value `authenticated` and the name of the login provider used in the call (`accounts.google.com`).

**aud**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String). The key is single-valued. If the `aud` claim in the token contains more than one value, the token must also contain an `azp` claim. In that case, the `aud` condition key contains the `azp` value. Don't use the `ForAllValues` or `ForAnyValue` condition set operators with this key. For more information, see [Single-valued vs. multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md).  
**Examples**:   
+ `accounts.google.com:aud`
+ `token.actions.githubusercontent.com:aud`
Use the `aud` condition key to verify that the audience matches the one you specify in the policy. You can use the `aud` condition key with the `sub` condition key for the same identity provider.  
For identity providers that use the default mapping, the following table shows which claim AWS STS matches against the client IDs that you registered for the IAM OIDC identity provider, and which claim each condition key contains.  


<table>
<thead>
  <tr><th>ID token</th><th>Claim matched against client IDs</th><th><code>aud</code> condition key</th><th><code>oaud</code> condition key</th></tr>
</thead>
<tbody>
  <tr><td>No <code>azp</code> claim (single <code>aud</code> value)</td><td><code>aud</code></td><td><code>aud</code></td><td><code>aud</code></td></tr>
  <tr><td><code>azp</code> claim present</td><td><code>azp</code></td><td><code>azp</code></td><td><code>aud</code> (first value if multi-valued)</td></tr>
  <tr><td>No <code>azp</code> claim (more than one <code>aud</code> value)</td><td>None. The request fails with <code>InvalidIdentityToken</code>.</td><td>Not applicable</td><td>Not applicable</td></tr>
</tbody>
</table>

A token with more than one `aud` value must contain an `azp` claim. Otherwise, the request fails with `InvalidIdentityToken`. If the `azp` claim doesn't match a registered client ID, the request fails with `InvalidIdentityToken`, even if the `aud` claim matches. To accept the token, add the `azp` value as a client ID. For more information, see [Creating and managing an OIDC provider (console)](id_roles_providers_create_oidc.md#manage-oidc-provider-console).  
If tokens from your identity provider can contain an `azp` claim, review the `aud` conditions in your role trust policies. To verify the token audience in that case, see the guidance for the [`oaud`](#condition-keys-wif-oaud) condition key.
For Google, the `aud` condition key is set from the following token fields:  
+ `aud` for OAuth 2.0 Google client IDs of your application, when the `azp` field is not set. When the `azp` field is set, the `aud` field matches the `accounts.google.com:oaud` condition key.
+ `azp` when the `azp` field is set. This can happen for hybrid apps where a web application and Android app have a different OAuth 2.0 Google client ID but share the same Google APIs project. 
When you write a policy using the `accounts.google.com:aud` condition key, you must know whether the app is a hybrid app that sets the `azp` field.   
`azp` Field Not Set  
The following example policy works for non-hybrid apps that do not set the `azp` field. In this case the Google ID Token `aud` field value matches both the `accounts.google.com:aud` and the `accounts.google.com:oaud` condition key values.  

------
#### [ JSON ]  
****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {"Federated": "accounts.google.com"},
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
                "StringEquals": {
                    "accounts.google.com:aud": "aud-value",
                    "accounts.google.com:oaud": "aud-value",
                    "accounts.google.com:sub": "sub-value"
                }
            }
        }
    ]
}
```

------
`azp` Field Set  
The following example policy works for hybrid apps that do set the `azp` field. In this case, the Google ID Token `aud` field value matches only the `accounts.google.com:oaud` condition key value. The `azp` field value matches the `accounts.google.com:aud` condition key value.  

------
#### [ JSON ]  
****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {"Federated": "accounts.google.com"},
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
                "StringEquals": {
                    "accounts.google.com:aud": "azp-value",
                    "accounts.google.com:oaud": "aud-value",
                    "accounts.google.com:sub": "sub-value"
                }
            }
        }
    ]
}
```

------

**email**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example**: `accounts.google.com:email`  
This condition key validates the user's email address. The value of this claim might not be unique to this account and could change over time, therefore you should not use this value as the primary identifier to verify your user record.

**oaud**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String). The key is single-valued. For more information, see [Single-valued vs. multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md).  
**Example**: `accounts.google.com:oaud`  
This key always contains the `aud` (audience) claim of the ID token. If the `aud` claim has more than one value, `oaud` contains only the first value. The OIDC specification doesn't guarantee the order of `aud` values. When the token contains an `azp` claim, AWS STS doesn't check this value against your registered client IDs.  
<a name="condition-keys-wif-oaud"></a>When the token contains an `azp` claim, the client ID that you registered for the IAM OIDC identity provider is the `azp` value. The `aud` claim can contain a different value, such as an API or resource identifier. To make sure that the token was issued for your application, add a condition that matches the `oaud` condition key (for example, `accounts.google.com:oaud`) to the value that your identity provider issues in the `aud` claim, along with a condition on the `sub` condition key. Use `oaud` conditions only when the `aud` claim contains a single value.

**sub**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Examples**:  
+ `accounts.google.com:sub`
+ token.actions.githubusercontent.com:sub
Use these keys to verify that the subject matches the one that you specify in the policy. You can use the `sub` key with the `aud` key for the same identity provider.  
In the following role trust policy, the `sub` condition key limits the role to the GitHub branch named `demo`.  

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
        "Federated": "arn:aws:iam::{{111122223333}}:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:{{org-name/repo-name}}:ref:refs/heads/{{demo}}"
        }
      }
    }
  ]
}
```

------

------
#### [ AWS STS ]

<a name="condition-keys-wif-aws-sts"></a>This tab explains how [AWS STS](https://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html) maps claims in JSON Web Tokens (JWTs) generated by [GetWebIdentityToken](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetWebIdentityToken.html) to AWS STS condition context keys. You can use these keys in the destination role's trust policy to control access to the role. The **IdP JWT claim** column identifies the token claim mapped to each condition key.

For AWS STS, issuer-prefixed keys consist of your source account's issuer host, a colon, and the claim name. The issuer host is your issuer URL without the `https://` prefix. For example, the `sub` claim maps to `a1d2b0fd-1177-4468-9351-2fEXAMPLE723.tokens.sts.global.api.aws:sub`. For claims nested under the `https://sts.amazonaws.com/` namespace, omit the namespace—for example, use `{{issuer-host}}:org_id`. The `request_tags` and `source_identity` claims use the separate mappings shown in the table. To find your issuer URL, see [Getting started with outbound identity federation](id_roles_providers_outbound_getting_started.md).

The Available in session column indicates whether the same condition key is retained for policies evaluated on subsequent requests made with the role's temporary credentials.

For more information, see [Federating AWS identities across AWS partitions](id_roles_providers_outbound_cross_partition.md).


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| {{issuer-host}}:sub | sub | Yes | 
| {{issuer-host}}:aud | aud | Yes | 
| {{issuer-host}}:jti | jti | No | 
| {{issuer-host}}:aws\_account | aws\_account | No | 
| {{issuer-host}}:source\_region | source\_region | No. The value is retained as [aws:CrossPartitionSourceRegion](reference_policies_condition-keys.md#condition-keys-crosspartitionsourceregion). | 
| {{issuer-host}}:principal\_id | principal\_id | No | 
| {{issuer-host}}:original\_session\_exp | original\_session\_exp | No | 
| {{issuer-host}}:invoked\_by | invoked\_by | No | 
| {{issuer-host}}:mfa\_present | mfa\_present | No | 
| {{issuer-host}}:mfa\_age | mfa\_age | No | 
| {{issuer-host}}:org\_id | org\_id | No | 
| {{issuer-host}}:ou\_path | ou\_path | No | 
| {{issuer-host}}:identity\_store\_user\_id | identity\_store\_user\_id | No | 
| {{issuer-host}}:identity\_store\_arn | identity\_store\_arn | No | 
| {{issuer-host}}:ec2\_source\_instance\_arn | ec2\_source\_instance\_arn | No | 
| {{issuer-host}}:ec2\_role\_delivery | ec2\_role\_delivery | No | 
| {{issuer-host}}:ec2\_instance\_source\_vpc | ec2\_instance\_source\_vpc | No | 
| {{issuer-host}}:ec2\_instance\_source\_private\_ipv4 | ec2\_instance\_source\_private\_ipv4 | No | 
| {{issuer-host}}:lambda\_source\_function\_arn | lambda\_source\_function\_arn | No | 
| {{issuer-host}}:glue\_credential\_issuing\_service | glue\_credential\_issuing\_service | No | 
| aws:RequestTag/{{tag-key}} | A tag value in request\_tags | No. The tag is retained as [aws:PrincipalTag/{{tag-key}}](reference_policies_condition-keys.md#condition-keys-principaltag). | 
| aws:TagKeys | The tag keys in request\_tags | No | 
| sts:SourceIdentity | source\_identity | No. The value is retained as [aws:SourceIdentity](reference_policies_condition-keys.md#condition-keys-sourceidentity). | 

**Note**  
The `iss`, `iat`, `exp`, `principal_tags`, and `federated_provider` claims aren't mapped to condition keys for cross-partition role assumption.

**{{issuer-host}}:sub**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The ARN of the source IAM principal that requested the token. This claim is always present. For example, `arn:aws:iam::123456789012:role/SourceWorkloadRole`.

**{{issuer-host}}:aud**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The audience for which the token was requested. This claim is always present. For example, `my-destination-app`.

**{{issuer-host}}:jti**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The unique identifier of the token. This claim is always present. For example, `a1b2c3d4-5678-90ab-cdef-0123456789ab`.

**{{issuer-host}}:aws\_account**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The account ID of the source IAM principal. This claim is always present. For example, `123456789012`.

**{{issuer-host}}:source\_region**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The AWS Region where the token was requested. This claim is always present. For example, `us-east-1`.

**{{issuer-host}}:principal\_id**  
**Data type:** ARN. Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
The ARN of the source IAM principal that requested the token. This claim is always present. For example, `arn:aws:iam::123456789012:role/SourceWorkloadRole`.

**{{issuer-host}}:original\_session\_exp**  
**Data type:** Date. Works with [date operators](reference_policies_elements_condition_operators.md#Conditions_Date).  
The expiration time of the source session credentials, in ISO 8601 format. This claim is present when the credentials have an expiration time. For example, `2026-10-02T02:03:26Z`.

**{{issuer-host}}:invoked\_by**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The AWS service acting on the customer's behalf by assuming the source role, or the last service in a [forward access session](access_forward_access_sessions.md). This claim is present only when the source session includes that service's identity. For example, `ec2.amazonaws.com`.

**{{issuer-host}}:mfa\_present**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Indicates that the source IAM principal authenticated with MFA. This claim is present only when MFA was used and has the string value `"true"`. It is never `"false"`.  
To require MFA, use `StringEquals` with `"true"` in an `Allow` statement. To deny requests where the key is absent, use `Null` with `"true"` in a `Deny` statement.

**{{issuer-host}}:mfa\_age**  
**Data type:** Numeric. Works with [numeric operators](reference_policies_elements_condition_operators.md#Conditions_Numeric).  
The number of seconds since the source IAM principal authenticated with MFA, encoded as a string. This claim is present when MFA was used and the authentication age is available. For example, `"1800"`.

**{{issuer-host}}:org\_id**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The AWS Organizations ID of the source account. This claim is present when the account belongs to an organization and its ID is available. For example, `o-a1b2c3d4e5`.

**{{issuer-host}}:ou\_path**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String) and the `ForAnyValue` or `ForAllValues` set operator.  
**Value type:** Multivalued.  
The AWS Organizations paths for the source account. This claim is present when the source account's organization paths are available. For example, `["o-a1b2c3d4e5/r-ab12/ou-ab12-11111111/"]`.  
Use `ForAnyValue:StringLike` with a path ending in `/*`, such as `o-a1b2c3d4e5/r-ab12/ou-ab12-11111111/*`, to match an organizational unit and its descendants. For more information, see [aws:PrincipalOrgPaths](reference_policies_condition-keys.md#condition-keys-principalorgpaths).

**{{issuer-host}}:identity\_store\_user\_id**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The IAM Identity Center user ID associated with the source session. This claim is present when the session includes an IAM Identity Center user identity. For example, `94482488-3041-7026-1234-123456789012`. Use it with `{{issuer-host}}:identity_store_arn` to identify the user and identity store.

**{{issuer-host}}:identity\_store\_arn**  
**Data type:** ARN. Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
The ARN of the IAM Identity Center identity store. This claim is present when the source session includes the identity store ARN. For example, `arn:aws:identitystore::123456789012:identitystore/d-1234567890`.

**{{issuer-host}}:ec2\_source\_instance\_arn**  
**Data type:** ARN. Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
The ARN of the Amazon EC2 instance that received the source role credentials. This claim is present when those credentials include the instance ARN. For example, `arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789abcdef0`.

**{{issuer-host}}:ec2\_role\_delivery**  
**Data type:** Numeric. Works with [numeric operators](reference_policies_elements_condition_operators.md#Conditions_Numeric).  
The instance metadata service (IMDS) version used to deliver the source role credentials. This claim is present when the credentials include the [IMDS version](reference_policies_condition-keys.md#condition-keys-ec2-role-delivery): `1.0` for IMDSv1 or `2.0` for IMDSv2. For example, `2.0`.

**{{issuer-host}}:ec2\_instance\_source\_vpc**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The VPC ID of the Amazon EC2 instance that received the source role credentials. This claim is present when those credentials include the instance VPC ID. For example, `vpc-0123456789abcdef0`.

**{{issuer-host}}:ec2\_instance\_source\_private\_ipv4**  
**Data type:** IP address. Works with [IP address operators](reference_policies_elements_condition_operators.md#Conditions_IPAddress).  
The primary private IPv4 address of the Amazon EC2 instance that received the source role credentials. This claim is present when those credentials include the instance's private IPv4 address. For example, `10.0.0.15`.

**{{issuer-host}}:lambda\_source\_function\_arn**  
**Data type:** ARN. Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
The ARN of the Lambda function associated with the source credentials. This claim is present when those credentials include the function ARN. For example, `arn:aws:lambda:us-east-1:123456789012:function:MyFunction`.

**{{issuer-host}}:glue\_credential\_issuing\_service**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The AWS Glue service that issued the source credentials. This claim is present when credentials for a Glue job or developer endpoint include the [service identifier](reference_policies_condition-keys.md#condition-keys-glue-credential-issuing). For example, `glue.amazonaws.com`.

**aws:RequestTag/{{tag-key}}**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
A tag value from the token's `request_tags` claim. This key is present when the caller passes the corresponding tag to `GetWebIdentityToken`. For example, [aws:RequestTag/project](reference_policies_condition-keys.md#condition-keys-requesttag) has the value `migration`.  
The destination role's trust policy must allow `sts:TagSession`. Apply `aws:RequestTag/{{tag-key}}` conditions to that statement to restrict tag values.

**aws:TagKeys**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String) and the `ForAnyValue` or `ForAllValues` set operator.  
**Value type:** Multivalued.  
The tag keys in the token's `request_tags` claim. This key is present when the caller passes tags to `GetWebIdentityToken`. For example, `["project"]`.  
The destination role's trust policy must allow `sts:TagSession`. Apply [aws:TagKeys](reference_policies_condition-keys.md#condition-keys-tagkeys) conditions to that statement to restrict tag keys.

**sts:SourceIdentity**  
**Data type:** String. Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The source identity from the token's `source_identity` claim. This key is present when the source session has a source identity. For example, `alice`.  
The destination role's trust policy must allow `sts:SetSourceIdentity`. Apply `sts:SourceIdentity` conditions to that statement to restrict source identity values.

The following example trust policy allows a single role in the source partition to assume the destination role when the token has the expected audience and was issued in `us-east-1`. The source partition is `aws` and the destination partition is `aws-cn`. The `Federated` principal identifies the OIDC provider in the destination account. Replace the issuer host in the provider ARN and condition keys with your source account's issuer host, and replace `your-audience` with the audience configured for your destination OIDC provider. Replace `us-east-1` with the source AWS Region you want to allow.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws-cn:iam::{{111122223333}}:oidc-provider/{{a1d2b0fd-1177-4468-9351-2fEXAMPLE723.tokens.sts.global.api.aws}}"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "{{a1d2b0fd-1177-4468-9351-2fEXAMPLE723.tokens.sts.global.api.aws}}:sub": "arn:aws:iam::{{123456789012}}:role/{{SourceWorkloadRole}}",
          "{{a1d2b0fd-1177-4468-9351-2fEXAMPLE723.tokens.sts.global.api.aws}}:aud": "{{your-audience}}",
          "{{a1d2b0fd-1177-4468-9351-2fEXAMPLE723.tokens.sts.global.api.aws}}:source_region": "{{us-east-1}}"
        }
      }
    }
  ]
}
```

**Note**  
The `sub` condition matches every session of `SourceWorkloadRole`. To limit access to a specific Amazon EC2 instance or AWS Lambda function, also add a condition on `{{issuer-host}}:ec2_source_instance_arn` or `{{issuer-host}}:lambda_source_function_arn`. These claims are included only when the source workload runs on that service. To trust any principal from a source organization instead of a single role, use `{{issuer-host}}:org_id`.

------
#### [ Amazon Cognito ]

This tab explains how Amazon Cognito maps OIDC claims to AWS STS condition context keys in AWS. You can use these keys to control access to a role. To do that, compare the **AWS STS condition keys** to the values in the **IdP JWT claim** column.

For roles used by Amazon Cognito, keys are defined using `cognito-identity.amazonaws.com` followed by the claim.

For more information about identity pool claim mapping, see [Default provider mappings](https://docs.aws.amazon.com/cognito/latest/developerguide/provider-mappings.html) in the *Amazon Cognito Developer Guide*. For more information about user pool claim mapping see [Using the ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) in the *Amazon Cognito Developer Guide*.


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| amr | amr | Yes | 
| aud | aud | Yes | 
| oaud | aud | No | 
| sub | sub | Yes | 

**amr**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String). The key is multivalued, meaning that you test it in a policy using [condition set operators](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys).  
**Example** – `cognito-identity.amazonaws.com:amr`  
Authentication Methods Reference includes login information about the user. The key can contain the following values:  
+ If the user is unauthenticated, the key contains only `unauthenticated`.
+ If the user is authenticated, the key contains the value `authenticated` and the name of the login provider used in the call (`cognito-identity.amazonaws.com`).
As an example, the following condition in the trust policy for an Amazon Cognito role tests whether the user is unauthenticated.  

```json
"Condition": {
  "StringEquals": 
    { "cognito-identity.amazonaws.com:aud": "us-east-2:{{identity-pool-id}}" },
  "ForAnyValue:StringLike": 
    { "cognito-identity.amazonaws.com:amr": "unauthenticated" }
}
```

**aud**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `cognito-identity.amazonaws.com:aud`  
The user pool app client that authenticated your user. Amazon Cognito renders the same value in the access token `client_id` claim.

**oaud**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `cognito-identity.amazonaws.com:oaud`  
The user pool app client that authenticated your user. Amazon Cognito renders the same value in the access token `client_id` claim.

**sub**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `cognito-identity.amazonaws.com:sub`  
A unique identifier (UUID), or subject, for the authenticated user. The username might not be unique in your user pool. The sub claim is the best way to identify a given user. You can use the `sub` key with the `aud` key for the same identity provider.  

```json
"Condition": {
         "StringEquals": {
            "cognito-identity.amazonaws.com:aud": "us-east-1:12345678-abcd-abcd-abcd-123456790ab",
            "cognito-identity.amazonaws.com:sub": [
               "us-east-1:12345678-1234-1234-1234-123456790ab",
               "us-east-1:98765432-1234-1234-1243-123456790ab"
            ]
         }
      }
```

------
#### [ Login with Amazon ]

This tab explains how Login with Amazon maps OIDC claims to AWS STS condition context keys in AWS. You can use these keys to control access to a role. To do that, compare the **AWS STS condition keys** to the values in the **IdP JWT claim** column.


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| app\_id | Application ID | Yes | 
| sub | User ID | Yes | 
| user\_id | User ID | Yes | 

**app\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `www.amazon.com:app_id`  
This key specifies the audience context that matches the `aud` field used by other identity providers.

**sub**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `www.amazon.com:sub`  
This key verifies that the user ID matches the one that you specify in the policy. You can use the `sub `key with the `aud` key for the same identity provider.

**user\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `www.amazon.com:user_id`  
This key specifies the audience context that matches the `aud` field used by other identity providers.You can use the `user_id` key with the `id` key for the same identity provider.

------
#### [ Facebook ]

This tab explains how Facebook maps OIDC claims to AWS STS condition context keys in AWS. You can use these keys to control access to a role. To do that, compare the **AWS STS condition keys** to the values in the **IdP JWT claim** column.


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| app\_id | Application ID | Yes | 
| id | id | Yes | 

**app\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `graph.facebook.com:app_id`  
This key verifies that the audience context matches the `aud` field used by other identity providers.

**id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `graph.facebook.com:id`  
This key verified that the application (or site) ID matches the one that you specify in the policy.

------
#### [ GitHub ]

This tab explains how GitHub Actions maps OIDC claims to AWS STS condition context keys in AWS. You can use these keys to control access to a role. To do that, compare the **AWS STS condition keys** to the values in the **IdP JWT claim** column.


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| actor | actor | No | 
| actor\_id | actor\_id | No | 
| job\_workflow\_ref | job\_workflow\_ref | No | 
| repository | repository | No | 
| repository\_id | repository\_id | No | 
| repository\_owner\_id | repository\_owner\_id | No | 
| workflow | workflow | No | 
| ref | ref | No | 
| environment | environment | No | 
| enterprise\_id | enterprise\_id | No | 

**actor**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `token.actions.githubusercontent.com:actor`  
This key identifies the personal account that initiated the workflow run. Use this to restrict access to specific actors.

**actor\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `token.actions.githubusercontent.com:actor_id`  
This key verifies the ID of the personal account that initiated the workflow run. Actor IDs are generated by GitHub and are immutable.

**job\_workflow\_ref**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `token.actions.githubusercontent.com:job_workflow_ref`  
This key contains the reference path to the reusable workflow for jobs using a reusable workflow. Use this to restrict access to specific workflows and to make sure only approved workflows can assume roles.

**repository**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `token.actions.githubusercontent.com:repository`  
This key identifies the repository from where the workflow is running. Use this to limit access to specific GitHub repositories.

**repository\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `token.actions.githubusercontent.com:repository_id`  
This key verifies the ID of the repository from where the workflow is running. Repository IDs are immutable and don't change even if the repository is renamed.

**repository\_owner\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `token.actions.githubusercontent.com:repository_owner_id`  
This key verifies the ID of the organization in which the repository is stored. The repository owner ID is a stable, unique identifier that does not change.

**workflow**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `token.actions.githubusercontent.com:workflow`  
This key contains the name of the workflow. Use this to restrict access to specific workflows within your repositories.

**ref**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `token.actions.githubusercontent.com:ref`  
This key identifies the git ref (branch or tag) that triggered the workflow run. Use this to limit access based on specific branches, such as allowing only `main` or `production` branches.

**environment**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `token.actions.githubusercontent.com:environment`  
This key contains the name of the environment used by the job. Use this to implement environment-based access controls, such as separate permissions for development, staging, and production environments.  
If the environment claim is included in your trust policy, an environment must be configured and provided in the GitHub workflow.

**enterprise\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `token.actions.githubusercontent.com:enterprise_id`  
This key verifies the ID of the enterprise that contains the repository from where the workflow is running. Use this to make sure access is limited to repositories within your GitHub Enterprise organization.

**Use immutable identifiers, not names**  
On GitHub, repository, organization, and user names can change. A name that is freed by renaming or deletion can be claimed by a different account. Policies that rely solely on mutable name-based claims (such as `repository` or `actor`) could grant access to unintended identities. To help protect against this, use the immutable identifiers that GitHub provides, such as `repository_id`, `repository_owner_id`, or `actor_id`, in your role trust policies or resource control policies.

The following example trust policy uses custom claims in GitHub OIDC token to limit access to a role.

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
    {
        "Effect": "Allow",
        "Principal": {
            "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"
         },
         "Action": "sts:AssumeRoleWithWebIdentity",
         "Condition": {
            "StringEquals": {
                "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
                "token.actions.githubusercontent.com:repository_owner_id": "123456",
                "token.actions.githubusercontent.com:repository_id": "1296269",
                "token.actions.githubusercontent.com:actor_id": "1",
                "token.actions.githubusercontent.com:ref": "refs/heads/main",
                "token.actions.githubusercontent.com:enterprise_id": "345"
               }
           }
        }
    ]
}
```

------
#### [ Google ]

This tab explains how Google maps OIDC claims to AWS STS condition context keys in AWS. You can use these keys to control access to a role. To do that, compare the **AWS STS condition keys** to the values in the **IdP JWT claim** column.


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| google/organization\_number | google:organization\_number | No | 

**google/organization\_number**  
Works with [numeric operators](reference_policies_elements_condition_operators.md#Conditions_Numeric).  
**Example** – `accounts.google.com:google/organization_number`  
This key verifies that a token represents a Google identity belonging to a specific Google Cloud or Google Workspace organization. Use this to restrict access to users from specific organizations, ensuring that only identities from your organization can assume the role.

The following example trust policy uses the `google/organization_number` claim to limit access to a role.

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
    {
        "Effect": "Allow",
        "Principal": {
            "Federated": "accounts.google.com"
         },
         "Action": "sts:AssumeRoleWithWebIdentity",
         "Condition": {
            "NumericEquals": {
                "accounts.google.com:google/organization_number": "123456"
               }
           }
        }
    ]
}
```

------
#### [ CircleCI ]

This tab explains how CircleCI maps OIDC claims to AWS STS condition context keys in AWS. You can use these keys to control access to a role. To do that, compare the **AWS STS condition keys** to the values in the **IdP JWT claim** column.


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| oidc.circleci.com/project-id | oidc.circleci.com/project-id | No | 

**oidc.circleci.com/project-id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `circleci-issuer-url:oidc.circleci.com/project-id`  
This key identifies the CircleCI project in which the job is running. Its value is a string containing a UUID that uniquely identifies the CircleCI project. Use this to restrict access to specific CircleCI projects.

The following example trust policy uses the `oidc.circleci.com/project-id` claim to limit access to a role.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.circleci.com/org/12345"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.circleci.com/org/12345:aud": "sts.amazonaws.com",
          "oidc.circleci.com/org/12345:oidc.circleci.com/project-id": "76543210-ba98-fedc-3210-edcba0987654"
        }
      }
    }
  ]
}
```

------
#### [ Oracle Cloud Infrastructure (OCI) ]

This tab explains how Oracle Cloud Infrastructure maps OIDC claims to AWS STS condition context keys in AWS. You can use these keys to control access to a role. To do that, compare the **AWS STS condition keys** to the values in the **IdP JWT claim** column.


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| rpst\_id | rpst\_id | No | 

**rpst\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `oci-issuer-url:rpst_id`  
This key uniquely identifies the resource principal in OCI. Use this to restrict access to specific OCI resource principals. The rpst\_id (Resource Principal Session Token ID) provides a stable identifier for OCI resource-based authentication.

The following example trust policy uses the `rpst_id` claim to limit access to a role.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/idcs-abc123ef5678901234abcd.identity.oraclecloud.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "idcs-abc123ef5678901234abcd.identity.oraclecloud.com:aud": "sts.amazonaws.com",
          "idcs-abc123ef5678901234abcd.identity.oraclecloud.com:rpst_id": "your-rpst-id"
        }
      }
    }
  ]
}
```

------
#### [ GitLab.com ]

This tab explains how GitLab.com CI/CD maps OIDC claims to AWS STS condition context keys in AWS. You can use these keys to control access to a role. To do that, compare the **AWS STS condition keys** to the values in the **IdP JWT claim** column.

**Note**  
These custom condition keys are only supported when using the GitLab.com multi-tenant SaaS instance as an OIDC identity provider. You cannot use these condition keys with GitLab Dedicated or GitLab Self-Managed instances.


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| namespace\_id | namespace\_id | No | 
| project\_id | project\_id | No | 
| user\_id | user\_id | No | 
| user\_login | user\_login | No | 
| user\_email | user\_email | No | 
| user\_access\_level | user\_access\_level | No | 
| ref\_protected | ref\_protected | No | 
| pipeline\_source | pipeline\_source | No | 
| runner\_environment | runner\_environment | No | 

**namespace\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `gitlab.com:namespace_id`  
This key identifies the namespace (group) ID of the project running the CI/CD job. The namespace ID is a stable, unique identifier that does not change if the group is renamed.

**project\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `gitlab.com:project_id`  
This key identifies the ID of the project running the CI/CD job. The project ID is a stable, unique identifier that does not change if the project is renamed or moved.

**user\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `gitlab.com:user_id`  
This key identifies the ID of the user executing the CI/CD job. The user ID is a stable, unique identifier.

**user\_login**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `gitlab.com:user_login`  
This key identifies the username of the user executing the CI/CD job. Usernames can be changed; for a stable identifier, use `user_id` instead.

**user\_email**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `gitlab.com:user_email`  
This key identifies the email address of the user executing the CI/CD job. The value of this claim might change over time; for a stable identifier, use `user_id` instead.

**user\_access\_level**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `gitlab.com:user_access_level`  
This key identifies the access level of the user within the project (for example, `maintainer`, `developer`, `owner`).

**ref\_protected**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `gitlab.com:ref_protected`  
This key indicates whether the Git ref that triggered the job is protected. The value is `true` if protected, `false` otherwise.

**pipeline\_source**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `gitlab.com:pipeline_source`  
This key identifies the source that triggered the pipeline (for example, `push`, `web`, `schedule`, `api`, `merge_request_event`).

**runner\_environment**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `gitlab.com:runner_environment`  
This key identifies the type of runner used by the CI/CD job.

**Important**  
On GitLab.com SaaS, deleted group or project paths could previously be recreated by different users, which could cause policies relying solely on path-based claims (such as `sub`) to grant access to unintended identities. As of June 1, 2026, GitLab has deployed a platform-side update that prevents new CI ID tokens from being issued for project paths that previously issued tokens, reducing this risk going forward. As an additional layer of protection, AWS and GitLab recommend including conditions on stable, unique identifiers — such as `namespace_id` or `project_id` — in your role trust policies or resource control policies.

The following example trust policy uses the `namespace_id` claim together with `sub` to limit access to a specific GitLab.com project and branch.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/gitlab.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "gitlab.com:sub": "project_path:mygroup/myproject:ref_type:branch:ref:main",
          "gitlab.com:namespace_id": "12345"
        }
      }
    }
  ]
}
```

------
#### [ Buildkite ]

This tab explains how Buildkite maps OIDC claims to AWS STS condition context keys in AWS. You can use these keys to control access to a role. To do that, compare the **AWS STS condition keys** to the values in the **IdP JWT claim** column.


| AWS STS condition key | IdP JWT claim | Available in session | 
| --- | --- | --- | 
| organization\_slug | organization\_slug | No | 
| organization\_id | organization\_id | No | 
| pipeline\_slug | pipeline\_slug | No | 
| pipeline\_id | pipeline\_id | No | 
| cluster\_name | cluster\_name | No | 
| cluster\_id | cluster\_id | No | 
| build\_branch | build\_branch | No | 

**organization\_slug**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `agent.buildkite.com:organization_slug`  
This key identifies the Buildkite organization from which the job is running. Use this to restrict access to specific organizations.

**organization\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `agent.buildkite.com:organization_id`  
This key verifies the ID of the Buildkite organization from which the job is running. Organization IDs are generated by Buildkite and are immutable.

**pipeline\_slug**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `agent.buildkite.com:pipeline_slug`  
This key identifies the pipeline in which the job is running. Use this to restrict access to specific Buildkite pipelines.

**pipeline\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `agent.buildkite.com:pipeline_id`  
This key verifies the ID of the pipeline in which the job is running. Pipeline IDs are generated by Buildkite and are immutable.

**cluster\_name**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `agent.buildkite.com:cluster_name`  
This key identifies the cluster on which the job is running. Use this to restrict access to specific Buildkite clusters.

**cluster\_id**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `agent.buildkite.com:cluster_id`  
This key verifies the ID of the cluster on which the job is running. Cluster IDs are generated by Buildkite and are immutable.

**build\_branch**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
**Example** – `agent.buildkite.com:build_branch`  
This key identifies the git branch that triggered the build. Use this to limit access based on specific branches, such as allowing only `main` or `production` branches.

**Use immutable identifiers, not slugs**  
On Buildkite, a deleted organization or pipeline slug can be immediately re-registered by a different organization or pipeline. Buildkite issues OIDC tokens for these slugs from the same issuer (`agent.buildkite.com`). As a result, policies that rely solely on slug-based claims (such as `organization_slug` or `pipeline_slug`) could grant access to unintended identities. To help protect against this, use stable, immutable identifiers, such as `organization_id` or `pipeline_id`, in your role trust policies or resource control policies.

The following example trust policy uses custom claims in the Buildkite OIDC token to limit access to a role.

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
    {
        "Effect": "Allow",
        "Principal": {
            "Federated": "arn:aws:iam::123456789012:oidc-provider/agent.buildkite.com"
        },
        "Action": "sts:AssumeRoleWithWebIdentity",
        "Condition": {
            "StringEquals": {
                "agent.buildkite.com:aud": "sts.amazonaws.com",
                "agent.buildkite.com:organization_id": "0191e7a0-1234-7abc-def0-123456789abc",
                "agent.buildkite.com:pipeline_id": "0191e7a1-5678-7abc-def0-123456789abc",
                "agent.buildkite.com:build_branch": "main"
            }
        }
    }
    ]
}
```

------

### More information about OIDC federation
<a name="condition-keys-wif-more-info"></a>


+ [Amazon Cognito User Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-identity.html)
+ [OIDC federation](id_roles_providers_oidc.md)

## Available keys for SAML-based AWS STS federation
<a name="condition-keys-saml"></a>

If you are working with [SAML-based federation](https://docs.aws.amazon.com/STS/latest/UsingSTS/CreatingSAML.html) using AWS Security Token Service (AWS STS), you can include additional condition keys in the policy. 

### SAML role trust policies
<a name="condition-keys-saml_trust-policy"></a>

In the trust policy of a role, you can include the following keys, which help you establish whether the caller is allowed to assume the role. Except for `saml:doc`, all the values are derived from the SAML assertion. All items in the list are available in the IAM console visual editor when you create or edit a policy with conditions. Items marked with `[]` *can* have a value that is a list of the specified type.

**saml:aud**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
An endpoint URL to which SAML assertions are presented. The value for this key comes from the `SAML Recipient` field in the assertion, *not *the `Audience` field.

**saml:commonName[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is a `commonName` attribute.

**saml:cn[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduOrg` attribute.

**saml:doc**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This represents the principal that was used to assume the role. The format is {{account-ID}}/{{provider-friendly-name}}, such as `123456789012/SAMLProviderName`. The *account-ID* value refers to the account that owns the [SAML provider](id_roles_providers_create_saml.md). 

**saml:edupersonaffiliation[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:edupersonassurance[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:edupersonentitlement[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:edupersonnickname[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:edupersonorgdn**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:edupersonorgunitdn[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:edupersonprimaryaffiliation**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:edupersonprimaryorgunitdn**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:edupersonprincipalname**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:edupersonscopedaffiliation[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:edupersontargetedid[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduPerson` attribute.

**saml:eduorghomepageuri[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduOrg` attribute.

**saml:eduorgidentityauthnpolicyuri[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduOrg` attribute.

**saml:eduorglegalname[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduOrg` attribute.

**saml:eduorgsuperioruri[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduOrg` attribute.

**saml:eduorgwhitepagesuri[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `eduOrg` attribute.

**saml:givenName[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is a `givenName` attribute.

**saml:iss**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The issuer, which is represented by a URN. 

**saml:mail[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is a `mail` attribute.

**saml:name[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is a `name` attribute.

**saml:namequalifier**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
A hash value based on the friendly name of the SAML provider. The value is the concatenation of the following values, in order and separated by a '/' character:  

1. The `Issuer` response value (`saml:iss`)

1. The `AWS` account ID

1.  The friendly name (the last part of the ARN) of the SAML provider in IAM 
The concatenation of the account ID and friendly name of the SAML provider is available to IAM policies as the key `saml:doc`. For more information, see [Uniquely identifying users in SAML-based federation](id_roles_providers_saml.md#CreatingSAML-userid).

**saml:organizationStatus[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `organizationStatus` attribute.

**saml:primaryGroupSID[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is a `primaryGroupSID` attribute.

**saml:sub**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is the subject of the claim, which includes a value that uniquely identifies an individual user within an organization (for example, `_cbb88bf52c2510eabe00c1642d4643f41430fe25e3`). 

**saml:sub\_type**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This key can have the value `persistent`, `transient`, or consist of the full `Format` URI from the `Subject` and `NameID` elements used in your SAML assertion. A value of `persistent` indicates that the value in `saml:sub` is the same for a user between sessions. If the value is `transient`, the user has a different `saml:sub` value for each session. For information about the `NameID` element's `Format` attribute, see [Configure SAML assertions for the authentication response](id_roles_providers_create_saml_assertions.md).

**saml:surname[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is a `surnameuid` attribute.

**saml:uid[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is a `uid` attribute.

**saml:x500UniqueIdentifier[]**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is an `x500UniqueIdentifier` attribute.

For general information about `eduPerson` and `eduOrg` attributes, see the [REFEDS Wiki website](https://wiki.refeds.org/display/STAN/eduPerson). For a list of `eduPerson` attributes, see [eduPerson Object Class Specification (201602)](https://software.internet2.edu/eduperson/internet2-mace-dir-eduperson-201602.html). 

Condition keys whose type is a list can include multiple values. To create conditions in the policy for list values, you can use [set operators](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys) (`ForAllValues`, `ForAnyValue`). For example, to allow any user whose affiliation is "faculty" or "staff" (but not "student"), you might use a condition like the following: 

```json
"Condition": {
   "ForAllValues:StringLike": {
     "saml:edupersonaffiliation":[ "faculty", "staff"] 
   }
}
```

## Cross-service SAML-based AWS STS federation context keys
<a name="cross-condition-keys-saml"></a>

Some SAML-based federation condition keys can be used in subsequent requests to authorize AWS operations in other services and `AssumeRole` calls. These are the following condition keys that can be used in role trust policies when federated principals assume another role, and in resource policies from other AWS services to authorize resource access by federated principals. For more information about using these keys, see [About SAML 2.0-based federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_saml.html#CreatingSAML-userid). 

Select a condition key to see the description.
+ [saml:namequalifier](#ck_saml-namequalifier)
+ [saml:sub](#ck_saml-sub)
+ [saml:sub_type](#ck_saml-subtype)

**Note**  
No other SAML-based federation condition keys are available for use after the initial external identity provider (IdP) authentication response.

## Available keys for AWS STS
<a name="condition-keys-sts"></a>

You can use the following condition keys in IAM role trust policies for roles that are assumed using AWS Security Token Service (AWS STS) operations. 

**saml:sub**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
This is the subject of the claim, which includes a value that uniquely identifies an individual user within an organization (for example, `_cbb88bf52c2510eabe00c1642d4643f41430fe25e3`). 

**sts:AWSServiceName**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Use this key to specify a service where a bearer token can be used. When you use this condition key in a policy, specify the service using a service principal. A service principal is the name of a service that can be specified in the `Principal` element of a policy. For example, `codeartifact.amazonaws.com` is the AWS CodeArtifact service principal.  
**Availability** – This key is present in requests that get a bearer token. You cannot make a direct call to AWS STS to get a bearer token. When you perform some operations in other services, the service requests the bearer token on your behalf.  
Some AWS services require that you have permission to get an AWS STS service bearer token before you can access their resources programmatically. For example, AWS CodeArtifact requires principals to use bearer tokens to perform some operations. The `aws codeartifact get-authorization-token` command returns a bearer token. You can then use the bearer token to perform AWS CodeArtifact operations. For more information about bearer tokens, see [Service bearer tokens](id_credentials_bearer.md).   
You can use this condition key to allow principals to get a bearer token for use with a specific service.

**sts:DurationSeconds**  
Works with [numeric operators](reference_policies_elements_condition_operators.md#Conditions_Numeric).  
Use this key to specify the duration (in seconds) that a principal can use when getting an AWS AWS STS bearer token or a JSON Web Token from the [GetWebIdentityToken](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetWebIdentityToken.html) API.  
**Availability** – This key is present in requests that get a bearer token or a JSON Web Token from the GetWebIdentityToken API. You cannot make a direct call to AWS STS to get a bearer token. When you perform some operations in other services, the service requests the bearer token on your behalf. The key is not applicable for AWS STS assume-role operations.  
Some AWS services require that you have permission to get an AWS STS service bearer token before you can access their resources programmatically. For example, AWS CodeArtifact requires principals to use bearer tokens to perform some operations. The `aws codeartifact get-authorization-token` command returns a bearer token. You can then use the bearer token to perform AWS CodeArtifact operations. For more information about bearer tokens, see [Service bearer tokens](id_credentials_bearer.md). 

**sts:IdentityTokenAudience**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Use this key to specify the audiences for which an IAM principal can request JSON Web Tokens (JWTs) using the [GetWebIdentityToken](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetWebIdentityToken.html) API. External services validate the audience ("aud") claim in the JSON Web Token to make sure the token was intended for them.  
**Availability** – This key is present in requests to the GetWebIdentityToken API which is used to obtain JSON Web Tokens (JWTs) for authentication with external services.  
When you use this condition key in a policy, specify the audience value that matches the intended recipient's identifier (for example, https://api.example.com).  
This key is multivalued. In an `Allow` statement, use `ForAllValues:StringEquals` to require every requested audience to match an allowed value. Include a `Null` condition with `false` to require the key to be present and nonempty. For more information, see [Set operators for multivalued context keys](reference_policies_condition-single-vs-multi-valued-context-keys.md#reference_policies_condition-multi-valued-context-keys).  
The following example policy allows a principal to request tokens for the specified external services:  

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "sts:GetWebIdentityToken",
            "Resource": "*",
            "Condition": {
                "ForAllValues:StringEquals": {
                    "sts:IdentityTokenAudience": [
                        "https://api2.example.com",
                        "https://api1.example.com"
                    ]
                },
                "Null": {
                    "sts:IdentityTokenAudience": "false"
                }
            }
        }
    ]
}
```

**sts:IdentityTokenScope**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Use this key to compare the scope values in a `GetWebIdentityToken` request with the values that you specify in the policy. AWS STS adds the requested scope values to the JSON Web Token (JWT) that it issues.  
**Availability** – This key is present in `GetWebIdentityToken` requests that include the `Scope` parameter. It is always present when AWS STS evaluates the `sts:SetWebIdentityTokenScope` action. A `GetWebIdentityToken` request that omits the `Scope` parameter does not include this key. A request can include the `Scope` parameter only when the effective `SubjectMode` is `OriginIdentity`, the request specifies exactly one audience, and the request does not include the `TokenType` parameter. AWS STS evaluates this key for the `sts:GetWebIdentityToken`, `sts:TagGetWebIdentityToken`, and `sts:SetWebIdentityTokenScope` actions.  
This key is multivalued. AWS STS represents each requested scope as a separate value. A request that repeats a scope value is rejected. Use a multivalued condition operator such as `ForAllValues:StringEquals` to restrict the allowed values. Add a `Null` condition only when the policy must deny `GetWebIdentityToken` requests that omit the `Scope` parameter. Values in the `Scope` parameter are case-sensitive when you use case-sensitive string operators.

**sts:SigningAlgorithm**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Use this key to specify the cryptographic algorithm AWS AWS STS uses to sign JSON Web Tokens (JWTs) generated by the [GetWebIdentityToken](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetWebIdentityToken.html) API. When you use this condition key in a policy, specify either ES384 (ECDSA with P-384 curve and SHA-384) or RS256 (RSA with SHA-256).  
**Availability** – This key is present in requests to the GetWebIdentityToken API which is used to obtain JSON Web Tokens (JWTs) for authentication with external services.  
You can use this condition key to enforce that IAM principals request tokens using signing algorithms compatible with your security requirements or the external services you integrate with. ES384 provides optimal security and performance, while RS256 offers broader compatibility with systems that do not support ECDSA.  
The following example policy requires principals to use the ES384 signing algorithm:  

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "sts:GetWebIdentityToken",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "sts:SigningAlgorithm": "ES384"
                }
            }
        }
    ]
}
```

**sts:ExternalId**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Use this key to require that a principal provide a specific identifier when assuming an IAM role.  
**Availability** – This key is present in the request when the principal provides an external ID while assuming a role using the AWS CLI or AWS API.   
A unique identifier that might be required when you assume a role in another account. If the administrator of the account to which the role belongs provided you with an external ID, then provide that value in the `ExternalId` parameter. This value can be any string, such as a passphrase or account number. The primary function of the external ID is to address and prevent the confused deputy problem. For more information about the external ID and the confused deputy problem, see [Access to AWS accounts owned by third parties](id_roles_common-scenarios_third-party.md).  
The `ExternalId` value must have a minimum of 2 characters and a maximum of 1,224 characters. The value must be alphanumeric without white space. It can also include the following symbols: plus (\+), equal (=), comma (,), period (.), at (@), colon (:), forward slash (/), and hyphen (-).

**sts:RequestContext/*context-key***  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Use this key to compare context values that AWS STS evaluates while attaching context to a role session with the values specified in the role trust policy.  
**Availability** – This key is present when an `AssumeRole` request carries a context assertion through the `ProvidedContexts` parameter. It is also present when AWS STS attaches TIP context during supported federation operations.  
This context key is formatted as `"sts:RequestContext/context-key":"context-value"` where `context-key` and `context-value` are a context key-value pair. When multiple context keys are embedded in the signed context assertion passed in the request, there is one context key for each key-value pair. To learn more about the supported IAM Identity Center context keys that can be used with this key, see [AWS STS condition keys for IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/condition-context-keys-sts-idc.html) in the *AWS IAM Identity Center User Guide*.  
When an `AssumeRole` request carries eligible TIP context, AWS STS implicitly authorizes the `sts:SetContext` action. You do not need to grant `sts:SetContext`. An explicit `Deny` still prevents the context from being attached. `ProvidedContexts` that are not eligible TIP context retain the existing customer-authored `Allow` behavior.  
For TIP role sessions, AWS CloudTrail records the originating identity in `userIdentity.onBehalfOf`. For event structure and request-path behavior, see [Logging TIP activity with AWS CloudTrail](id_roles_providers_tip_cloudtrail.md).

**iam:CertificateAuthorityAccount**  
**Preview release**  
Agent and workload identity is in preview release for AWS Identity and Access Management (IAM) and is subject to change.
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The account that owns the signer's AWS Private Certificate Authority (AWS Private CA). Available on `CreateWorkloadIdentityProviderOutboundSigner`, `UpdateWorkloadIdentityProviderOutboundSigner`, and `DeleteWorkloadIdentityProviderOutboundSigner`. For more information, see [Condition keys for agent and workload identity](workload-identity-condition-keys.md).

**iam:WorkloadIdentityPathPrefix**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The template's path prefix, without leading or trailing slashes. Available on workload identity template actions except `ListWorkloadIdentityTemplates`. On `CreateWorkloadIdentityTemplate`, this is the path prefix in the request. For more information, see [Condition keys for agent and workload identity](workload-identity-condition-keys.md).

**iam:WorkloadIdentityPathPattern**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The template's path pattern. Available on `CreateWorkloadIdentityTemplate`, `AssociateWorkloadIdentityTemplate`, and `DisassociateWorkloadIdentityTemplate`.

**iam:WorkloadIdentityProviderScope**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The scope of the workload identity provider, either `ACCOUNT` or `ORGANIZATION`. Available on workload identity provider actions, including `ListWorkloadIdentityProviders`.

**iam:WorkloadIdentityProviderDomain**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The provider's trust domain. Available on workload identity provider actions, including resource policy, tag, and outbound signer actions, but not on `ListWorkloadIdentityProviders` or `GetWorkloadIdentityProviderDeletionStatus`. On `CreateWorkloadIdentityProvider`, this is the domain in the request.

**iam:WorkloadIdentityResourceScope**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The resource scope of a workload identity template action, either `ACCOUNT` or `ORGANIZATION`. Available on workload identity template actions. Present even when the request omits it.

**sts:RequestContextProviders**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Use this key to identify the context provider whose context AWS STS is evaluating for attachment to a role session.  
**Availability** – This key is present when an `AssumeRole` request supplies a context assertion through the `ProvidedContexts` parameter. It is also present for `AssumeRoleWithSAML` and `AssumeRoleWithWebIdentity` requests when the IAM identity provider has TIP configured. This key is multivalued. On an `AssumeRole` request, it contains the context provider ARN of each assertion in the `ProvidedContexts` parameter that names one, for example `arn:aws:iam::aws:contextProvider/IdentityCenter`.  
For federation requests, AWS STS uses these AWS-owned context-provider ARN formats:  

```
arn:<partition>:iam::aws:contextProvider/SAMLProvider
arn:<partition>:iam::aws:contextProvider/OIDCProvider
```
Use `sts:RequestContextProviders` in an explicit `Deny` statement to block initial federation requests that attach a selected context-provider type. During initial SAML or OIDC federation, this key identifies the type of TIP context that AWS STS attaches.  
The following role trust policy allows OIDC federation into the role and denies requests that attach OIDC provider context:  

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOIDCFederation",
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/idp.example.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "idp.example.com:aud": "example-client-id"
        }
      }
    },
    {
      "Sid": "DenyOIDCProviderContext",
      "Effect": "Deny",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/idp.example.com"
      },
      "Action": "sts:SetContext",
      "Condition": {
        "ForAnyValue:ArnEquals": {
          "sts:RequestContextProviders": "arn:aws:iam::aws:contextProvider/OIDCProvider"
        }
      }
    }
  ]
}
```
This condition matches only during initial OIDC federation. It does not match later propagation because `sts:RequestContextProviders` is absent during direct role chaining and contains an empty list when a supported AWS service reattaches context extracted from the initiating session.  
To restrict downstream access based on the originating identity issuer, use the applicable `aws:OriginIdentity` condition keys. For complete policy evaluation behavior and additional examples, see [Control TIP for IAM federation with IAM policies](id_roles_providers_tip_federation_policies.md).  
When AWS STS attaches an agent or workload identity to a role session, this key contains the ARN of the workload identity provider. Because the key can also carry the providers of trusted identity propagation contexts, use string condition operators, such as `ForAllValues:StringEquals`, with a Null check. For details, see [Condition keys for agent and workload identity](workload-identity-condition-keys.md).

**sts:RequestContext/WorkloadIdentifier**  
**Preview release**  
Agent and workload identity is in preview release for AWS Identity and Access Management (IAM) and is subject to change.
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The identifier in the context being attached. Available in role trust policies. For more information, see [Condition keys for agent and workload identity](workload-identity-condition-keys.md).

**sts:RequestContext/SubjectType**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The subject type in the context being attached, either `workload` or `user`. Available in role trust policies.

**sts:RequestContext/WorkloadIdentityTemplateArn**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
The template in the context being attached. Available in role trust policies.

**sts:SubjectMode**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Use this key to control which identity AWS STS places in the `sub` claim of a JSON Web Token (JWT) that `GetWebIdentityToken` issues. The value `AWSIdentity` selects the ARN of the requesting IAM principal. The value `OriginIdentity` selects the TIP Subject that the calling session carries.  
**Availability** – This key is present in every `GetWebIdentityToken` request except a request that sets the `TokenType` parameter to `JWT_SVID`. A JWT-SVID request can't set a subject mode. If you omit the `SubjectMode` parameter, AWS STS sets the `sts:SubjectMode` condition key to `AWSIdentity` for policy evaluation.  
An `Allow` statement that requires `OriginIdentity` does not match a request that omits the `SubjectMode` parameter because the `sts:SubjectMode` value is `AWSIdentity`.

**sts:TokenType**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
The requested token type on `GetWebIdentityToken`, either `AWSIdentity` or `JWT_SVID`. Use it to allow or deny JWT-SVID requests. For more information, see [Condition keys for agent and workload identity](workload-identity-condition-keys.md).

**sts:RoleAuthorizedByIdp**  
Works with [Boolean operators](reference_policies_elements_condition_operators.md#Conditions_Boolean).  
Use this key to verify that the identity provider (IdP) explicitly authorized the requested role through the `https://aws.amazon.com/roles` claim in the OIDC token. The roles claim contains the IAM role ARNs that the token is allowed to assume. AWS STS supports two formats for the claim value:  
**JSON array (recommended):**  

```
"https://aws.amazon.com/roles": [
  "arn:aws:iam::111122223333:role/RoleA",
  "arn:aws:iam::111122223333:role/RoleB"
]
```
**Semicolon-delimited string:**  

```
"https://aws.amazon.com/roles": "arn:aws:iam::111122223333:role/RoleA;arn:aws:iam::111122223333:role/RoleB"
```
**Availability** – This key is present in requests that use the `AssumeRoleWithWebIdentity` operation. The value is `true` when the token includes the `https://aws.amazon.com/roles` claim and the requested role ARN matches a value in the claim. The value is `false` when the token does not include the claim. Because the key is always present in `AssumeRoleWithWebIdentity` requests, use the `Bool` condition operator rather than `BoolIfExists`.  
When the token includes the claim but the requested role ARN does not match a value in the claim, the `AssumeRoleWithWebIdentity` call returns an `InvalidIdentityToken` error.  
You can use this condition key in role trust policies, resource control policies (RCPs), and VPC endpoint policies to require that an IdP authorize the role before it can be assumed.  
The following role trust policy allows `AssumeRoleWithWebIdentity` only when the IdP authorized the requested role in the token.  

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Federated": "arn:aws:iam::111122223333:oidc-provider/idp.example.com"
            },
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
                "StringEquals": { "idp.example.com:aud": "my-app-id" },
                "Bool": { "sts:RoleAuthorizedByIdp": "true" }
            }
        }
    ]
}
```
**Region availability** – This condition key is available in the AWS Regions (`aws`), the China Regions (`aws-cn`), the AWS GovCloud (US) Regions (`aws-us-gov`), and the AWS European Sovereign Cloud (`aws-eusc`).

**sts:RoleSessionName**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Use this key to compare the session name that a principal specifies when assuming a role with the value that is specified in the policy.  
**Availability** – This key is present in the request when the principal assumes the role using the AWS Management Console, any assume-role CLI command, or any AWS STS `AssumeRole` API operation.  
For [AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html) requests, the session name can also come from the identity provider. When the identity token includes the `https://aws.amazon.com/role_session_name` claim, the claim value names the session. When the token omits the claim, the `RoleSessionName` request parameter names it. If the request supplies both, the values must be identical, including letter case. This key compares the policy value against the resulting session name.  
You can use this key in a role trust policy to require that your users provide a specific session name when they assume a role. For example, you can require that IAM users specify their own user name as their session name. After the IAM user assumes the role, activity appears in [AWS CloudTrail logs](cloudtrail-integration.md#cloudtrail-integration_signin-tempcreds) with the session name that matches their user name. This makes it easier for administrators to differentiate between role sessions when a role is used by different principals.  
The following role trust policy requires that IAM users in account `111122223333` provide their IAM user name as the session name when they assume the role. This requirement is enforced using the `aws:username` [condition variable](reference_policies_variables.md) in the condition key. This policy allows IAM users to assume the role to which the policy is attached. This policy does not allow anyone using temporary credentials to assume the role because the `username` variable is present for only IAM users.  
You can use any single-valued condition key as a [variable](reference_policies_variables.md). You can't use a multivalued condition key as a variable.

------
#### [ JSON ]  
****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "RoleTrustPolicyRequireUsernameForSessionName",
            "Effect": "Allow",
            "Action": "sts:AssumeRole",
            "Principal": {"AWS": "arn:aws:iam::{{111122223333}}:root"},
            "Condition": {
                "StringLike": {"sts:RoleSessionName": "prefix-${aws:username}"}
            }
        }
    ]
}
```

------
When an administrator views the AWS CloudTrail log for an action, they can compare the session name to the user names in their account. In the following example, the user named `matjac` performed the operation using the role named `MateoRole`. The administrator can then contact Mateo Jackson, who has the user named `matjac`.  

```json
    "assumedRoleUser": {
        "assumedRoleId": "AROACQRSTUVWRAOEXAMPLE:{{matjac}}",
        "arn": "arn:aws:sts::111122223333:assumed-role/{{MateoRole}}/{{matjac}}"
    }
```
If you allow [cross-account access using roles](id_roles_common-scenarios_aws-accounts.md), then users in one account can assume a role in another account. The ARN of the assumed role user listed in CloudTrail includes the account *where the role exists*. It does not include the account of the user that assumed the role. Users are unique only within an account. Therefore, we recommend that you use this method for checking CloudTrail logs only for roles that are assumed by users in accounts that you administer. Your users might use the same user name in multiple accounts.

**sts:SourceIdentity**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Use this key to compare the source identity that a principal specifies when assuming a role with the value that is specified in the policy.  
**Availability** – This key is present in the request when the principal provides a source identity while assuming a role using any AWS STS assume-role CLI command, or AWS STS `AssumeRole` API operation.  
You can use this key in a role trust policy to require that your users set a specific source identity when they assume a role. For example, you can require your workforce or federated identities to specify a value for source identity. You can configure your identity provider (IdP) to use one of the attributes that are associated with your users, like a user name or email as the source identity. The IdP then passes the source identity as an attribute in the assertions or claims that it sends to AWS. The value of the source identity attribute identifies the user or application who is assuming the role.  
After the user assumes the role, activity appears in [AWS CloudTrail logs](cloudtrail-integration.md#cloudtrail-integration_signin-tempcreds) with the source identity value that was set. This makes it easier for administrators to determine who or what performed actions with a role in AWS. You must grant permissions for the `sts:SetSourceIdentity` action to allow an identity to set a source identity.   
Unlike [`sts:RoleSessionName`](#ck_rolesessionname), after the source identity is set, the value cannot be changed. It is present in the request context for all actions taken with the role by the source identity. The value persists into subsequent role sessions when you use the session credentials to assume another role. Assuming one role from another is called [role chaining](id_roles.md#iam-term-role-chaining).   
You can use the [`aws:SourceIdentity`](reference_policies_condition-keys.md#condition-keys-sourceidentity) global condition key to further control access to AWS resources based on the value of source identity in subsequent requests.   
The following role trust policy allows the IAM user `AdminUser` to assume a role in account `111122223333`. It also grants permission to the `AdminUser` to set a source identity, as long as the source identity set is `DiegoRamirez`.  

------
#### [ JSON ]  
****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "AllowAdminUserAssumeRole",
            "Effect": "Allow",
            "Principal": {"AWS": " arn:aws:iam::111122223333:user/AdminUser"},
            "Action": [
                "sts:AssumeRole",
                "sts:SetSourceIdentity"
            ],
            "Condition": {
                "StringEquals": {"sts:SourceIdentity": "DiegoRamirez"}
            }
        }
    ]
}
```

------
To learn more about using source identity information, see [Monitor and control actions taken with assumed roles](id_credentials_temp_control-access_monitor.md).

**sts:TaskPolicyArn**  
Works with [ARN operators](reference_policies_elements_condition_operators.md#Conditions_ARN).  
Use this key to compare the policy ARN in an [sts:AssumeRoot](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoot.html) request with the policy ARN specified in the policy.  
**Availability** – This key is present in the request when you make a request using [sts:AssumeRoot](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoot.html).  
Administrators can use this condition key in IAM policies to restrict specific roles or users within the management account or delegated administrator account from performing certain actions when assuming root credentials. For more information, see [Perform a privileged task on an AWS Organizations member account](id_root-user-privileged-task.md).

**sts:TransitiveTagKeys**  
Works with [string operators](reference_policies_elements_condition_operators.md#Conditions_String).  
Use this key to compare the transitive session tag keys in the request with those specified in the policy.   
**Availability** – This key is present in the request when you make a request using temporary security credentials. These include credentials created using any assume-role operation, or the `GetFederationToken` operation.  
When you make a request using temporary security credentials, the [request context](reference_policies_elements_condition.md#AccessPolicyLanguage_RequestContext) includes the `aws:PrincipalTag` context key. This key includes a list of [session tags](id_session-tags.md), [transitive session tags](id_session-tags.md#id_session-tags_role-chaining), and role tags. Transitive session tags are tags that persist into all subsequent sessions when you use the session credentials to assume another role. Assuming one role from another is called [role chaining](id_roles.md#iam-term-role-chaining).   
You can use this condition key in a policy to require setting specific session tags as transitive when assuming a role or federating a user.