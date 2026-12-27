

The AWS Marketplace API Reference was restructured. For more information about the supported API operations, see the [AWS Marketplace API Reference](https://docs.aws.amazon.com/marketplace/latest/APIReference/Welcome.html).

# Access control for the AWS Marketplace Compliance API

You can use the AWS Marketplace Compliance API to manage seller compliance in AWS Marketplace. However, first make sure your user or role can access the API functionality that you want to call.

Use AWS Identity and Access Management (IAM) to create users and roles and assign policies that grant limited permissions to end users. The policies define the actions that the user or role can take on your resources through the AWS Marketplace Compliance API.

**Note**  
To sell products on AWS Marketplace, your AWS account must be set up as a seller account. For more details about becoming an AWS Marketplace seller, see [Getting started as a seller](https://docs.aws.amazon.com/marketplace/latest/userguide/user-guide-for-sellers.html) in the *AWS Marketplace Seller Guide*.

**Topics**
+ [Allowing actions with AWS managed policies](#compliance-allowing-actions-with-managed-policies)
+ [Allowing actions on all resources](#compliance-allowing-actions-on-all-resources)
+ [Allowing actions on specific resources](#compliance-allowing-actions-on-specific-resources)
+ [Allowing actions with specific aws:ResourceTag condition key](#compliance-allowing-actions-with-resource-tag)
+ [Managing tags on resources](#compliance-managing-tags-on-resources)
+ [Granting permission to manage tags on resources](#compliance-grant-permission-manage-tags)
+ [Granting permission to manage tags on resources only when those resources have specific tags](#compliance-grant-permission-manage-tags-specific-tags)
+ [Requiring tags when starting invoice submission tasks](#compliance-requiring-tags-when-starting-tasks)
+ [Requiring tags when starting tax compliance profile change tasks](#compliance-requiring-tags-when-starting-tcp-tasks)
+ [Verification evidence operations](#compliance-verification-verification-evidence-operations)

## Allowing actions with AWS managed policies
<a name="compliance-allowing-actions-with-managed-policies"></a>

You can use policies that are managed by AWS to grant permissions to your user or role.

To work with invoice submissions on AWS Marketplace, you can use the `AWSMarketplaceSellerFullAccess` IAM managed policy, which includes full access to the AWS Marketplace Compliance API actions in addition to its other permissions. For more information, see [Policies and permissions for AWS Marketplace sellers](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html) and [AWS managed policies for AWS Marketplace sellers](https://docs.aws.amazon.com/marketplace/latest/userguide/security-iam-awsmanpol.html) in the *AWS Marketplace Seller Guide*.

Alternatively, you can create your own IAM policies to have more granular control than is available in AWS managed policies. Use the following topics to create your own IAM policies.

## Allowing actions on all resources
<a name="compliance-allowing-actions-on-all-resources"></a>

Resources are objects that the actions can act upon. The Compliance API has the following resource types:
+ **InvoiceSubmissionTask** – An invoice submission task tracks the processing of a seller-submitted invoice in AWS Marketplace.
+ **IssuedTaxInvoice** – A tax invoice that AWS Marketplace issued on behalf of a seller.
+ **VerificationEvidence** – Contains verification data for a specific verification category and subject being verified.
+ **TaxComplianceProfile** – A tax compliance profile that represents a seller's compliance configuration for a specific jurisdiction.
+ **TaxComplianceProfileChangeTask** – A task that tracks the asynchronous processing of a tax compliance profile create or update request.

To allow a user or role full access to invoice submission task operations, you can add the following IAM policy. With this policy, the user or role can use all invoice submission task actions on all resources (`"*"`).

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:StartInvoiceSubmissionTask",
        "aws-marketplace:GetInvoiceSubmissionTask",
        "aws-marketplace:ListInvoiceSubmissionTasks",
        "aws-marketplace:ListPayables"
      ],
      "Resource": "*"
    }
  ]
}
```

To allow a user or role full access to issued tax invoice operations, you can add the following IAM policy.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:ListIssuedTaxInvoices",
        "aws-marketplace:GetIssuedTaxInvoice"
      ],
      "Resource": "*"
    }
  ]
}
```

To allow a user or role full access to verification operations, you can add the following IAM policy.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:CreateVerificationEvidence",
        "aws-marketplace:UpdateVerificationEvidence",
        "aws-marketplace:GetVerificationEvidence",
        "aws-marketplace:ListVerificationEvidence",
        "aws-marketplace:StartVerification",
        "aws-marketplace:GetVerification",
        "aws-marketplace:ListVerifications"
      ],
      "Resource": "*"
    }
  ]
}
```

To allow a user or role full access to tax compliance profile operations, you can add the following IAM policy.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:StartTaxComplianceProfileChangeTask",
        "aws-marketplace:ListTaxComplianceProfileChangeTasks",
        "aws-marketplace:GetTaxComplianceProfile",
        "aws-marketplace:ListTaxComplianceProfiles"
      ],
      "Resource": "*"
    }
  ]
}
```

For information about all actions available for the Compliance API, see [Actions, resources, and condition keys for AWS Marketplace Compliance](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsmarketplacecompliance.html) in the *Service Authorization Reference*.

## Allowing actions on specific resources
<a name="compliance-allowing-actions-on-specific-resources"></a>

You can use resource-level permissions to allow actions on a specific resource instead of all resources. You do this by specifying the Amazon Resource Name (ARN) of the resource in the `Resource` of the IAM policy.

The following example allows the `GetInvoiceSubmissionTask` action on a specific invoice submission task.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:GetInvoiceSubmissionTask"
      ],
      "Resource": [
        "arn:aws:aws-marketplace:us-east-1:{{123456789012}}:catalog/{{example-catalog}}/invoice-submission-task/{{example-task-id}}"
      ]
    }
  ]
}
```

The following example allows the `GetIssuedTaxInvoice` action on a specific issued tax invoice.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:GetIssuedTaxInvoice"
      ],
      "Resource": [
        "arn:aws:aws-marketplace:us-east-1:{{123456789012}}:catalog/{{AWSMarketplace}}/issued-tax-invoice/{{example-invoice-id}}"
      ]
    }
  ]
}
```

The following example allows the `GetVerificationEvidence` action on a specific verification evidence resource.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:GetVerificationEvidence"
      ],
      "Resource": [
        "arn:aws:aws-marketplace:us-east-1:{{123456789012}}:verification-type/business-verification/verification-evidence/{{evidence-a1b2c3d4e5f6g}}"
      ]
    }
  ]
}
```

The following example allows the `GetTaxComplianceProfile` action on a specific tax compliance profile.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:GetTaxComplianceProfile"
      ],
      "Resource": [
        "arn:aws:aws-marketplace:us-east-1:{{123456789012}}:tax-compliance-profile/{{tcp-a1b2c3d4e5f6g}}"
      ]
    }
  ]
}
```

AWS Marketplace authorizes the `StartTaxComplianceProfileChangeTask` action against two resources. These are the change task that the call creates and the tax compliance profile that the change task creates or updates. Grant the action on both resources. If you grant it on only one of them, every call fails with an `AccessDenied` error.

The change task ARN always ends with a wildcard, because AWS Marketplace generates a new change task identifier for each call. For the profile, use the `tax-compliance-profile/*` wildcard. This covers both creating a profile and updating one. The following example allows the `StartTaxComplianceProfileChangeTask` action on any tax compliance profile in the account.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:StartTaxComplianceProfileChangeTask"
      ],
      "Resource": [
        "arn:aws:aws-marketplace:us-east-1:{{123456789012}}:tax-compliance-profile-change-task/*",
        "arn:aws:aws-marketplace:us-east-1:{{123456789012}}:tax-compliance-profile/*"
      ]
    }
  ]
}
```

**Note**  
You can also use the ARN of a specific profile, such as `tax-compliance-profile/{{tcp-a1b2c3d4e5f6g}}`. With that ARN you can update that profile, but you cannot create a new one. A profile that you are creating has no identifier yet, so AWS Marketplace authorizes the call against the `tax-compliance-profile/*` wildcard.

## Allowing actions with specific aws:ResourceTag condition key
<a name="compliance-allowing-actions-with-resource-tag"></a>

You can allow actions on resources based on their tags without having to specify individual ARNs. Adding tags to resources allows you to control access to those resources based on their tags.

For example, the following IAM policy allows the `GetInvoiceSubmissionTask` action on any invoice submission task resource (`"*"`) that has a tag key of `product-team` and tag value of `team-xyz`.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:GetInvoiceSubmissionTask"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/product-team": "team-xyz"
        }
      }
    }
  ]
}
```

Similarly, the following IAM policy allows the `GetIssuedTaxInvoice` action on any issued tax invoice resource (`"*"`) that has a tag key of `Department` and tag value of `Tax`.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:GetIssuedTaxInvoice"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Department": "Tax"
        }
      }
    }
  ]
}
```

The following IAM policy allows the `GetVerificationEvidence` action on any verification evidence resource (`"*"`) that has a tag key of `Department` and tag value of `Compliance`.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:GetVerificationEvidence"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Department": "Compliance"
        }
      }
    }
  ]
}
```

Similarly, the following IAM policy allows the `GetTaxComplianceProfile` action on any tax compliance profile resource (`"*"`) that has a tag key of `Department` and tag value of `Tax`.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:GetTaxComplianceProfile"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Department": "Tax"
        }
      }
    }
  ]
}
```

For the `StartTaxComplianceProfileChangeTask` action, `aws:ResourceTag` evaluates the tags on the tax compliance profile that the change task updates. The following IAM policy allows that action on a profile that has a tag key of `Department` and tag value of `Tax`.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:StartTaxComplianceProfileChangeTask"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Department": "Tax"
        }
      }
    }
  ]
}
```

**Note**  
This condition matches only when you update an existing profile. A profile that you are creating has no tags yet, so you cannot use this policy to create a profile. To control tags when you create a profile, use the `aws:RequestTag` and `aws:TagKeys` condition keys instead. For more information, see [Requiring tags when starting tax compliance profile change tasks](#compliance-requiring-tags-when-starting-tcp-tasks).

## Managing tags on resources
<a name="compliance-managing-tags-on-resources"></a>

You can add, list, and remove tags from existing Compliance API resources such as invoice submission tasks, issued tax invoices, and tax compliance profiles.

### Add tags to resources
<a name="compliance-add-tags-to-resources"></a>

To add tags to a resource, use the `TagResource` API action.

**Request**

```xml
POST /TagResource HTTP/1.1
Content-type: application/json

{
  "ResourceArn": "string",
  "Tags": [
    {
      "Key": "string",
      "Value": "string"
    }
  ]
}
```

Request parameters include:
+ ResourceArn (String) – (Required) ARN of the resource.
+ Tags (Array of objects) – (Required) A list of objects specifying each tag key and value. Number of objects allowed: 1–50.
  + Key (String) – (Required) Name of the tag. Regex pattern: `^([\p{L}\p{Z}\p{N}_.:/=+\-@]*)$`. Character length: 1–128.
  + Value (String) – (Required) Value of the tag. Regex pattern: `^([\p{L}\p{Z}\p{N}_.:/=+\-@]*)$`. Character length: 0–256.

### Remove tags from resources
<a name="compliance-remove-tags-from-resources"></a>

To remove a tag or list of tags from a resource, use the `UntagResource` API action.

**Request**

```xml
POST /UntagResource HTTP/1.1
Content-type: application/json

{
  "ResourceArn": "string",
  "TagKeys": [
    "string"
  ]
}
```

Request parameters include:
+ ResourceArn (String) – (Required) ARN of the resource.
+ TagKeys (Array of strings) – (Required) A list of key names of tags to be removed.

### List all tags on a resource
<a name="compliance-list-all-tags-on-resource"></a>

To list all tags on a resource, use the `ListTagsForResource` API action.

**Request**

```xml
POST /ListTagsForResource HTTP/1.1
Content-type: application/json

{
  "ResourceArn": "string"
}
```

**Response**

```json
{
  "ResourceArn": "string",
  "Tags": [
    {
      "Key": "string",
      "Value": "string"
    }
  ]
}
```

## Granting permission to manage tags on resources
<a name="compliance-grant-permission-manage-tags"></a>

To allow a user or role to add, remove, and list tags on all Compliance API resources, they need the following IAM policy.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:TagResource",
        "aws-marketplace:UntagResource",
        "aws-marketplace:ListTagsForResource"
      ],
      "Resource": "*"
    }
  ]
}
```

## Granting permission to manage tags on resources only when those resources have specific tags
<a name="compliance-grant-permission-manage-tags-specific-tags"></a>

You can allow a user or role to add, remove, and list tags on Compliance API resources that have specific tags. The following IAM policy allows those actions on any resource (`"*"`) that has a tag key of `product-team` and tag value of `team-xyz`.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:TagResource",
        "aws-marketplace:UntagResource",
        "aws-marketplace:ListTagsForResource"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/product-team": "team-xyz"
        }
      }
    }
  ]
}
```

## Requiring tags when starting invoice submission tasks
<a name="compliance-requiring-tags-when-starting-tasks"></a>

You can enforce tagging when invoice submission tasks are created by using the `aws:RequestTag` and `aws:TagKeys` condition keys with the `StartInvoiceSubmissionTask` action.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:StartInvoiceSubmissionTask"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/product-team": "team-xyz"
        },
        "ForAllValues:StringEquals": {
          "aws:TagKeys": [
            "product-team"
          ]
        }
      }
    }
  ]
}
```

## Requiring tags when starting tax compliance profile change tasks
<a name="compliance-requiring-tags-when-starting-tcp-tasks"></a>

You can enforce tagging when you create tax compliance profile change tasks by using the `aws:RequestTag` and `aws:TagKeys` condition keys with the `StartTaxComplianceProfileChangeTask` action.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:StartTaxComplianceProfileChangeTask"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/RequiresApproval": "true"
        },
        "ForAllValues:StringEquals": {
          "aws:TagKeys": [
            "RequiresApproval"
          ]
        }
      }
    }
  ]
}
```

**Note**  
You can set tags only when you create a profile. If you specify tags together with a profile identifier, the request fails with a validation error. To change the tags on an existing profile, use the `TagResource` and `UntagResource` actions.

## Verification evidence operations
<a name="compliance-verification-verification-evidence-operations"></a>

The AWS Marketplace Compliance API provides operations for managing verification evidence and verification processes. You can use IAM policies to control access to these operations.

### IAM actions for verification operations
<a name="compliance-verification-iam-actions"></a>

The following IAM actions are available for verification operations. All actions use the `aws-marketplace` namespace.

**Evidence management actions**
+ `aws-marketplace:CreateVerificationEvidence` – Create new verification evidence.
+ `aws-marketplace:UpdateVerificationEvidence` – Update existing verification evidence.
+ `aws-marketplace:GetVerificationEvidence` – Get details of verification evidence.
+ `aws-marketplace:ListVerificationEvidence` – List verification evidence resources.

**Verification process actions**
+ `aws-marketplace:StartVerification` – Submit evidence and enable data sharing.
+ `aws-marketplace:GetVerification` – Get detailed verification status.
+ `aws-marketplace:ListVerifications` – List all verification statuses.

### Resource type
<a name="compliance-verification-resource-type"></a>

The **VerificationEvidence** resource contains verification data for a specific verification category and subject being verified. The ARN format for this resource is:

```
arn:aws:aws-marketplace:{{region}}:{{account-id}}:verification-type/{{type-value}}/verification-evidence/{{evidence-id}}
```

The following is an example ARN for business verification:

`arn:aws:aws-marketplace:us-east-1:123456789012:verification-type/business-verification/verification-evidence/evidence-a1b2c3d4e5f6g`

### Using the VerificationType condition key
<a name="compliance-verification-condition-key"></a>

The `aws-marketplace:VerificationType` condition key filters verification process operations by type. This condition key applies to the following actions:
+ `StartVerification`
+ `GetVerification`
+ `ListVerifications`

Valid values for this condition key are:
+ `BusinessVerification`
+ `BankAccountVerification`
+ `AuthorizedUserVerification`

**Note**  
Evidence management operations (`CreateVerificationEvidence`, `UpdateVerificationEvidence`, `GetVerificationEvidence`, `ListVerificationEvidence`) do not use this condition key because the verification type is already encoded in the resource ARN.

### Allowing actions with AWS managed policies
<a name="compliance-verification-managed-policy"></a>

The `AWSMarketplaceSellerFullAccess` IAM managed policy includes all seven verification permissions in addition to its other permissions. For more information, see [AWS managed policies for AWS Marketplace sellers](https://docs.aws.amazon.com/marketplace/latest/userguide/security-iam-awsmanpol.html) in the *AWS Marketplace Seller Guide*.

### Allowing full access to all verification operations
<a name="compliance-verification-full-access"></a>

To allow a user or role full access to all verification operations, you can add the following IAM policy.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:CreateVerificationEvidence",
        "aws-marketplace:UpdateVerificationEvidence",
        "aws-marketplace:GetVerificationEvidence",
        "aws-marketplace:ListVerificationEvidence",
        "aws-marketplace:StartVerification",
        "aws-marketplace:GetVerification",
        "aws-marketplace:ListVerifications"
      ],
      "Resource": "*"
    }
  ]
}
```

### Allowing read-only access to business verification evidence
<a name="compliance-verification-read-only-access"></a>

To allow a user or role read-only access to business verification evidence, you can use ARN-based filtering to restrict access to a specific verification type.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:GetVerificationEvidence",
        "aws-marketplace:ListVerificationEvidence"
      ],
      "Resource": [
        "arn:aws:aws-marketplace:*:{{123456789012}}:verification-type/business-verification/verification-evidence/*"
      ]
    }
  ]
}
```

### Restricting verification process operations by type
<a name="compliance-verification-condition-key-example"></a>

To restrict verification process operations to a specific verification type, use the `aws-marketplace:VerificationType` condition key. The following example allows verification process operations only for business verification.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:StartVerification",
        "aws-marketplace:GetVerification",
        "aws-marketplace:ListVerifications"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws-marketplace:VerificationType": "BusinessVerification"
        }
      }
    }
  ]
}
```

### Allowing actions on specific verification evidence resources
<a name="compliance-verification-specific-resources"></a>

To allow actions on specific verification evidence resources, specify the ARN of the resource in the `Resource` element of the IAM policy. The following example allows all evidence management actions on a specific verification evidence resource.

```json
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:GetVerificationEvidence",
        "aws-marketplace:UpdateVerificationEvidence"
      ],
      "Resource": [
        "arn:aws:aws-marketplace:us-east-1:{{123456789012}}:verification-type/business-verification/verification-evidence/{{evidence-id}}"
      ]
    }
  ]
}
```