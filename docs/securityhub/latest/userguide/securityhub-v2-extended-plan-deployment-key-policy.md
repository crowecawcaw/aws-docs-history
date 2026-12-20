

# Encryption at rest for Extended plan tenant data

When you configure auto deployment, you enter tenant data. The console shows the tenant data in the **Provider signup information** section. The provider uses it to provision your tenant. Security Hub encrypts the tenant data at rest.

By default, Security Hub encrypts the tenant data with an AWS owned key, at no additional charge. You can't view or audit an AWS owned key, and you don't manage it. If you want to control the key, you can use a symmetric customer managed key in AWS Key Management Service (AWS KMS) instead. You choose the key for each tenant when you create the tenant, and you can change it later.

**Note**  
If you use a customer managed key, AWS KMS charges apply. For more information, see [AWS Key Management Service pricing](https://aws.amazon.com/kms/pricing/).

Security Hub uses envelope encryption with the AWS Encryption SDK. Security Hub generates a unique data key for each encryption operation, and the key that you choose encrypts that data key.

**Topics**
+ [Key types](#securityhub-v2-extended-plan-deployment-key-policy-types)
+ [Configuring a customer managed key](#securityhub-v2-extended-plan-deployment-key-policy-setup)
+ [Key requirements](#securityhub-v2-extended-plan-deployment-key-policy-requirements)
+ [How Security Hub uses your key](#securityhub-v2-extended-plan-deployment-key-policy-usage)
+ [Required AWS KMS actions](#securityhub-v2-extended-plan-deployment-key-policy-actions)
+ [Key policy](#securityhub-v2-extended-plan-deployment-key-policy-policy)
+ [Specifying the key](#securityhub-v2-extended-plan-deployment-key-policy-specify)
+ [Changing the key](#securityhub-v2-extended-plan-deployment-key-policy-change)
+ [Encryption context](#securityhub-v2-extended-plan-deployment-key-policy-context)
+ [Key availability](#securityhub-v2-extended-plan-deployment-key-policy-availability)
+ [Monitoring your keys](#securityhub-v2-extended-plan-deployment-key-policy-monitor)

## Key types
<a name="securityhub-v2-extended-plan-deployment-key-policy-types"></a>

You specify the key type with the `EncryptionKeyType` parameter of the `CreateProviderTenant` and `UpdateProviderTenant` operations:

`AWS_OWNED_KEY`  
Security Hub encrypts the tenant data with an AWS owned key. This is the default value. You don't have to configure anything, and there is no charge.

`CUSTOMER_MANAGED_KEY`  
Security Hub encrypts the tenant data with the customer managed key that you specify in the `KmsEncryptionKeyId` parameter. You control the key policy, the rotation, and the lifecycle of the key.

In `CreateProviderTenant`, if you specify `KmsEncryptionKeyId` and don't specify `EncryptionKeyType`, Security Hub uses a customer managed key. To change from an AWS owned key to a customer managed key with `UpdateProviderTenant`, set `EncryptionKeyType` to `CUSTOMER_MANAGED_KEY`. `KmsEncryptionKeyId` accepts a key ID, a key ARN, an alias name, or an alias ARN. Security Hub records the key ARN with the tenant. The response returns this ARN in `KmsEncryptionKeyArn`, and the key type in `EncryptionKeyType`.

## Configuring a customer managed key
<a name="securityhub-v2-extended-plan-deployment-key-policy-setup"></a>

Create a symmetric encryption key in your delegated administrator account, or use an existing key. Make sure that the key meets the requirements in [Key requirements](#securityhub-v2-extended-plan-deployment-key-policy-requirements), and that its key policy allows the actions in [Key policy](#securityhub-v2-extended-plan-deployment-key-policy-policy).

You specify the key when you create or edit a tenant. In the console, select **Customize encryption settings (advanced)**, and then enter the key ARN. The console accepts only a key ARN, not a key ID or an alias. If you clear **Customize encryption settings (advanced)**, Security Hub uses an AWS owned key. With the API, specify `KmsEncryptionKeyId`.

## Key requirements
<a name="securityhub-v2-extended-plan-deployment-key-policy-requirements"></a>

Security Hub supports only a symmetric encryption key for tenant data. When you create or update a tenant, Security Hub uses your credentials to call `kms:DescribeKey` to validate that the key meets the following requirements. If the key doesn't meet them, the request fails with a validation error.


| Property | Requirement | 
| --- | --- | 
| Key type | Symmetric | 
| Key spec | SYMMETRIC\_DEFAULT | 
| Key usage | ENCRYPT\_DECRYPT | 
| Key state | Enabled | 

Use a key in the same AWS Region as the tenant. If you use a multi-Region key, specify the replica key in that Region.

## How Security Hub uses your key
<a name="securityhub-v2-extended-plan-deployment-key-policy-usage"></a>

Security Hub uses your customer managed key in two situations. In each situation, Security Hub uses the credentials of a principal in your account. AWS KMS authorizes the call against the permissions of that principal:
+ **When you call the API.** For `CreateProviderTenant` and `UpdateProviderTenant`, Security Hub uses your credentials to validate the key and to encrypt the tenant data. The call succeeds only if your principal can use the key.
+ **When the provider reads the tenant.** The provider assumes the tenant access role `AWSSecurityHubProviderTenantAccess-{{provider-id}}` in your account. Security Hub uses the credentials of that role to decrypt the tenant data. You create this role and you set its permissions, so you control the access of the provider to the key.

**Note**  
Security Hub doesn't create AWS KMS grants on your key. Security Hub doesn't use its own service credentials to call your key. To remove access, change the key policy or the role.

## Required AWS KMS actions
<a name="securityhub-v2-extended-plan-deployment-key-policy-actions"></a>

Allow the following actions in your key policy. If a permission is missing, the request that needs it fails with an error.


| AWS KMS action | Use | 
| --- | --- | 
| kms:DescribeKey | Validate the type, spec, usage, and state of the key when you create or update a tenant. The console also calls this action directly to validate the key that you enter. | 
| kms:GenerateDataKey | Generate the data key that encrypts the tenant data. | 
| kms:Decrypt | Decrypt the tenant data when you or the provider read it. | 

## Key policy
<a name="securityhub-v2-extended-plan-deployment-key-policy-policy"></a>

The following example key policy gives Security Hub the access that it needs. Except in the `AllowKeyDescribeForConsole` statement, the `kms:ViaService` condition lets principals use the key only for requests through Security Hub. The `kms:EncryptionContext` conditions limit the access to the identifiers of your tenant.

Security Hub calls your key with your credentials or with the credentials of the tenant access role. It doesn't use its own service credentials. The `kms:ViaService` and encryption context conditions limit this access, so the key policy doesn't need `aws:SourceArn` or `aws:SourceAccount` conditions.

```json
{
  "Version":"2012-10-17", 		 	 	 
  "Statement": [
    {
      "Sid": "AllowTenantDataEncryptionThroughSecurityHub",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::{{delegated-admin-account-id}}:role/{{admin-role-name}}" },
      "Action": [ "kms:GenerateDataKey", "kms:Decrypt" ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "securityhub.{{region}}.amazonaws.com",
          "kms:EncryptionContext:aws:securityhub:providerId": "{{provider-id}}",
          "kms:EncryptionContext:aws:securityhub:productId": "{{product-id}}",
          "kms:EncryptionContext:aws:securityhub:customerAccountId": "{{delegated-admin-account-id}}"
        }
      }
    },
    {
      "Sid": "AllowKeyValidationThroughSecurityHub",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::{{delegated-admin-account-id}}:role/{{admin-role-name}}" },
      "Action": "kms:DescribeKey",
      "Resource": "*",
      "Condition": {
        "StringEquals": { "kms:ViaService": "securityhub.{{region}}.amazonaws.com" }
      }
    },
    {
      "Sid": "AllowKeyDescribeForConsole",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::{{delegated-admin-account-id}}:role/{{admin-role-name}}" },
      "Action": "kms:DescribeKey",
      "Resource": "*"
    },
    {
      "Sid": "AllowProviderTenantDataDecryptionThroughSecurityHub",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::{{delegated-admin-account-id}}:root" },
      "Action": "kms:Decrypt",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalArn": "arn:aws:iam::{{delegated-admin-account-id}}:role/AWSSecurityHubProviderTenantAccess-{{provider-id}}",
          "kms:ViaService": "securityhub.{{region}}.amazonaws.com",
          "kms:EncryptionContext:aws:securityhub:providerId": "{{provider-id}}",
          "kms:EncryptionContext:aws:securityhub:productId": "{{product-id}}",
          "kms:EncryptionContext:aws:securityhub:customerAccountId": "{{delegated-admin-account-id}}"
        }
      }
    }
  ]
}
```

**Note**  
This example doesn't include the key administration statement. That statement gives a principal permissions such as `kms:Create*`, `kms:Describe*`, `kms:Enable*`, `kms:Put*`, `kms:Revoke*`, `kms:ScheduleKeyDeletion`, and `kms:RotateKeyOnDemand`. These permissions let the principal manage the key. The statement isn't specific to Security Hub. Your key policy still needs a statement that gives key administration permissions to a principal that you control. Add the statements in the example to your usual key administration statements.

The policy contains the following statements:
+ `AllowTenantDataEncryptionThroughSecurityHub` lets the IAM principal that configures auto deployment generate a data key and decrypt tenant data through Security Hub. The `kms:ViaService` condition and the three `kms:EncryptionContext` conditions limit the access to Security Hub requests for this tenant.
+ `AllowKeyValidationThroughSecurityHub` lets Security Hub validate the key with `DescribeKey` when you create or update a tenant. Use the same principal as in the first statement.
+ `AllowKeyDescribeForConsole` lets the IAM principal that configures auto deployment call `DescribeKey` directly, without a `kms:ViaService` condition. The console calls `DescribeKey` to validate the key that you enter. You need this statement to use the console.
+ `AllowProviderTenantDataDecryptionThroughSecurityHub` lets the tenant access role decrypt the tenant data when the provider reads it. The `kms:ViaService` condition and the encryption context conditions limit this access.
+ The `AllowProviderTenantDataDecryptionThroughSecurityHub` statement specifies the role in an `aws:PrincipalArn` condition, not in the `Principal` element. A key policy that specifies a role that doesn't exist in the `Principal` element isn't valid. With the condition, you can write this statement before you create the role. The statement gives access when the role exists. This statement lets IAM policies give access to the key, so the tenant access role also needs `kms:Decrypt` in its permissions policy. For more information, see [Tenant access role](securityhub-v2-extended-plan-deployment-prereqs-native.md#securityhub-v2-extended-plan-deployment-prereqs-tenant-role).

In the example policy, replace the following values:
+ Replace {{delegated-admin-account-id}} with the ID of your Security Hub delegated administrator account.
+ Replace {{admin-role-name}} with the role name of the IAM principal that configures auto deployment. If the role has a path, include the path, for example `aws-reserved/sso.amazonaws.com/{{region}}/AWSReservedSSO_{{permission-set-name}}_{{suffix}}` for a role of IAM Identity Center. Omit the Region segment if your IAM Identity Center instance is in `us-east-1`.
+ Replace {{region}} with your AWS Region (for example, `us-east-1`).
+ Replace {{provider-id}} with the provider ID.
+ Replace {{product-id}} with the product ID.

For the provider ID and product ID of each product, see the product's prerequisites page in [Product-specific prerequisites](securityhub-v2-extended-plan-deployment-prereqs.md#securityhub-v2-extended-plan-deployment-prereqs-products).

## Specifying the key
<a name="securityhub-v2-extended-plan-deployment-key-policy-specify"></a>

You can use a customer managed key only for a tenant that has tenant data. To use a customer managed key, specify `EncryptionKeyType` as `CUSTOMER_MANAGED_KEY` and set `KmsEncryptionKeyId` when you create a tenant with the `CreateProviderTenant` operation:

```json
{
  "EncryptionKeyType": "CUSTOMER_MANAGED_KEY",
  "KmsEncryptionKeyId": "arn:aws:kms:{{region}}:{{delegated-admin-account-id}}:key/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111"
}
```

To use the default AWS owned key, don't specify `KmsEncryptionKeyId`, or set `EncryptionKeyType` to `AWS_OWNED_KEY`.

## Changing the key
<a name="securityhub-v2-extended-plan-deployment-key-policy-change"></a>

You can change the key only after the tenant finishes provisioning, whether provisioning succeeded or failed. To change the tenant key, use the console or call the `UpdateProviderTenant` operation. To use a customer managed key, set `EncryptionKeyType` to `CUSTOMER_MANAGED_KEY` and set `KmsEncryptionKeyId`. To use an AWS owned key, set `EncryptionKeyType` to `AWS_OWNED_KEY` and don't specify `KmsEncryptionKeyId`. For instructions on changing the key in the console, see [Changing the encryption key or tags of a tenant](securityhub-v2-extended-plan-deployment-update.md#securityhub-v2-extended-plan-deployment-setup-edit-tenant).

When you change the key, Security Hub decrypts the tenant data with the current key and encrypts it again with the new key. Each `UpdateProviderTenant` call also makes the provider provision your tenant again. The tenant status changes to `PROVIDER_PROVISIONING_IN_PROGRESS`. You can change between an AWS owned key and a customer managed key, or between two customer managed keys.

## Encryption context
<a name="securityhub-v2-extended-plan-deployment-key-policy-context"></a>

An encryption context is a set of key-value pairs that aren't secret. AWS KMS binds the encryption context to the encrypted data as additional authenticated data. Security Hub sets the following encryption context on each cryptographic operation for a tenant:

```json
{
  "aws:securityhub:providerId": "{{provider-id}}",
  "aws:securityhub:productId": "{{product-id}}",
  "aws:securityhub:customerAccountId": "{{delegated-admin-account-id}}"
}
```

These pairs identify the provider, the product, and your account. Use them in the conditions of your key policy, as the example policy shows. You can also use them to find the requests for your key in AWS CloudTrail.

**Note**  
Security Hub signs each encrypted message, so AWS KMS requests for a tenant also include an `aws-crypto-public-key` pair in the encryption context. The AWS Encryption SDK adds this pair, and it shows in CloudTrail with the other pairs. Write your key policy conditions for the specific `aws:securityhub:*` keys that you need, not for the full encryption context.

## Key availability
<a name="securityhub-v2-extended-plan-deployment-key-policy-availability"></a>

The tenant data is available only when Security Hub can use the key that encrypts it. If Security Hub can't use your customer managed key, requests that read or write the tenant data fail.

**Important**  
If you disable your customer managed key, remove the access of Security Hub to it, or schedule its deletion, Security Hub can't decrypt the tenant data. If you delete the key, you can't recover the tenant data.


| Action on the key | Effect | 
| --- | --- | 
| You remove access in the key policy | Read and write of the tenant data fail with an access denied error. | 
| You disable the key | Read and write of the tenant data fail. | 
| You schedule the deletion of the key | Read and write of the tenant data fail. | 
| You delete the key | The tenant data is permanently lost. You can't recover it. | 

If the key is disabled, scheduled for deletion, or deleted, the `GetProviderTenant` and `UpdateProviderTenant` operations return a `ConflictException` error with the following message. The message includes details about the key in place of {{key-details}}.

```
Provider tenant data is currently unavailable because the tenant's encryption key is not usable: {{key-details}}. Re-enable the key or cancel its scheduled deletion, then retry.
```

If the provider calls `GetProviderTenant`, the provider gets a different message that doesn't include the key details.

Before you disable or delete a key, review the tenants that use it. Disable or delete the key only if no active tenant uses it. AWS KMS applies a waiting period before it deletes a key. During this period, you can cancel the deletion. After AWS KMS deletes a key, you can't restore it.

## Monitoring your encryption keys
<a name="securityhub-v2-extended-plan-deployment-key-policy-monitor"></a>

If you use a customer managed key, use [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) to track the requests that Security Hub makes to AWS KMS for you. You can filter events by the following values:
+ **Event source**: `kms.amazonaws.com`
+ **Encryption context**: the `aws:securityhub:*` keys in [Encryption context](#securityhub-v2-extended-plan-deployment-key-policy-context)
+ **Key ARN**: the ARN of your customer managed key in the request parameters

The related AWS KMS operations are `GenerateDataKey` and `Decrypt`, to encrypt and read the tenant data, and `DescribeKey`, to validate the key when you create or update a tenant.