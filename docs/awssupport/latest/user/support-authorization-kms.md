

# Configuring AWS KMS keys for AWS Support authorization

## Key requirements
<a name="support-authorization-kms-requirements"></a>

A customer-managed AWS KMS key is required for cryptographic signing of support permits. Your key must meet the following requirements:
+ Key spec: `ECC_NIST_P384`
+ Key usage: `SIGN_VERIFY`
+ The key must be in the same AWS Region as the support permit.
+ The key can be owned by your account, or by another account that gives your account access to it. For more information, see [Using a key that another account owns](#support-authorization-kms-shared).

Your private key material never leaves AWS KMS. You create a grant on your key that allows it to call `DescribeKey`, `GetPublicKey`, and `Sign`. The grant is scoped to the support permit and retires when the support permit is deleted or deactivated.

## How AWS Support authorization uses your AWS KMS key
<a name="support-authorization-kms-how-used"></a>

When you create a support permit, your AWS KMS key is used in the following way:

1. Uses [forward access sessions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html) to call `DescribeKey` on your behalf, verifying that the key meets the required spec (`ECC_NIST_P384`) and usage (`SIGN_VERIFY`).

1. Creates a grant on the key by calling `CreateGrant` on your behalf. The grant allows `DescribeKey`, `GetPublicKey`, and `Sign` operations.

1. Verifies authorization when an AWS Support request matches an existing support permit by using the grant to call `Sign` on the key. The resulting signature verifies that AWS Support is authorized to perform the action.

## Required key policy statements
<a name="support-authorization-kms-policy"></a>

Add the following policy statements to your AWS KMS key policy. These are the minimum permissions required for AWS Support authorization to use your key.

```json
{
  "Sid": "Allows access to CreateGrant through SupportAuthZ",
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::111122223333:role/ExampleRole"},
  "Action": ["kms:CreateGrant"],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:ViaService": "supportauthz.us-east-1.amazonaws.com",
      "kms:GranteeServicePrincipal": "us-east-1.supportauthz.amazonaws.com",
      "kms:RetiringServicePrincipal": "us-east-1.supportauthz.amazonaws.com"
    },
    "ForAllValues:StringEquals": {
      "kms:GrantOperations": ["DescribeKey", "GetPublicKey", "Sign"]
    },
    "ArnLike": {
      "kms:GrantConstraintSourceArn": "arn:aws:supportauthz:us-east-1:111122223333:supportpermit/*"
    }
  }
},
{
  "Sid": "Allows access to DescribeKey through SupportAuthZ",
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::111122223333:role/ExampleRole"},
  "Action": ["kms:DescribeKey"],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:ViaService": "supportauthz.us-east-1.amazonaws.com"
    }
  }
}
```

These statements grant the following permissions:

CreateGrant  
Allows the creation of grants for `DescribeKey`, `GetPublicKey`, and `Sign` operations. The conditions restrict grant creation to requests that are made through the AWS Support authorization service and scoped to support permit resources in your account. AWS Support authorization uses [forward access sessions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html) to call `CreateGrant` as part of creating a support permit.

DescribeKey  
Allows verification that the key meets the required spec and usage type when you create a support permit using forward access sessions.

**Note**  
Replace `111122223333` with your AWS account ID and `us-east-1` with the AWS Region where you create your support permits.

## Using a key that another account owns
<a name="support-authorization-kms-shared"></a>

The signing key for your support permits can be owned by a different account, for example, a central account that holds your signing keys. The key stays in the owner's account, and the owner continues to manage it. The key owner can give your account access to the key in either of the following ways:
+ The owner shares the key through AWS Resource Access Manager (AWS RAM).
+ The owner adds your account to the key policy. For more information about allowing users in other accounts to use a key, see [Allowing users in other accounts to use a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html) in the *AWS Key Management Service Developer Guide*.

### Sharing the key through AWS Resource Access Manager
<a name="support-authorization-kms-shared-ram"></a>

The key owner shares the key with the account that creates the support permits. For the prerequisites, the supported Regions, and the steps to share the key and accept the resource share invitation, see [Prerequisites and supported KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/key-sharing-ram.html#key-sharing-ram-supported) and [Sharing a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-sharing-ram.html#key-sharing-ram-share) in the *AWS Key Management Service Developer Guide*. The key must also meet the requirements in [Key requirements](#support-authorization-kms-requirements).

When the key owner creates the resource share, the owner chooses a managed permission for the key. For more information, see [Managed permissions for KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/key-sharing-ram.html#key-sharing-ram-permissions) in the *AWS Key Management Service Developer Guide*. The default managed permission, `AWSRAMPermissionKMSKeySymmetricEncryption`, is enough for a signing key. The key owner doesn't need to add statements to the key policy.

The permission allows `kms:DescribeKey`. It also allows `kms:CreateGrant` when an AWS service makes the request on your behalf. AWS Support authorization creates a grant for each support permit and signs through that grant. The permission therefore doesn't need to allow `kms:Sign` or `kms:GetPublicKey`.

After the resource share is active, the following AWS CLI command lists the keys that other accounts share with your account in the Region {{region-code}}:

```bash
aws kms list-keys \
    --resource-owners OTHER_ACCOUNTS_VIA_RAM \
    --region {{region-code}}
```

The key ARN of a shared key contains the account ID of the key owner. Use this ARN when you create a support permit. Resource share changes take effect eventually, so the key might take a short time to appear in the list.

**Note**  
The `list-keys` command with `--resource-owners OTHER_ACCOUNTS_VIA_RAM` lists only the keys that are shared with your account through AWS RAM. It doesn't list keys that another account gives your account access to through a key policy. To use the `--resource-owners` parameter, you must have AWS CLI version 2.40.4 or later.

The users and roles in your account that create support permits need an IAM policy that allows them to use the shared key. For the policy, see Step 2 in [Getting started with AWS Support authorization](support-authorization-getting-started.md). For how shared keys work with IAM policies, see [Sharing a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-sharing-ram.html#key-sharing-ram-share) in the *AWS Key Management Service Developer Guide*.

AWS KMS evaluates the `default` and `AWS_RAM` key policies of a shared key together. For more information, see [How permissions are evaluated](https://docs.aws.amazon.com/kms/latest/developerguide/key-sharing-ram.html#key-sharing-ram-evaluation) in the *AWS Key Management Service Developer Guide*.

### Sharing the key through a key policy
<a name="support-authorization-kms-shared-policy"></a>

To give your account access through the key policy, the key owner adds the statements in [Required key policy statements](#support-authorization-kms-policy) to the key policy. In those statements, the key owner sets `Principal` to the IAM role or user that creates support permits. The key owner also uses the account ID of the account that creates the support permits in the support permit ARN of `kms:GrantConstraintSourceArn`.

Users and roles in your account also need an IAM policy that allows them to use the key. For the policy, see Step 2 in [Getting started with AWS Support authorization](support-authorization-getting-started.md). For more information, see [Step 2: Add IAM policies in the external account](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html#cross-account-iam-policy) in the *AWS Key Management Service Developer Guide*.

**Note**  
A key that you access through a key policy doesn't appear in the output of `aws kms list-keys --resource-owners OTHER_ACCOUNTS_VIA_RAM`, and it doesn't appear in the **Signing key** list in the AWS Support Center Console. Enter the key ARN instead.

## Revoking AWS Support authorization access
<a name="support-authorization-kms-revoke"></a>

The recommended way to revoke signing permissions on your key is to revoke the grant. This prevents further signing operations without affecting other uses of the key.

To list and revoke grants for AWS Support authorization:

1. List grants on the key to find the grant ID:

   ```bash
   aws kms list-grants \
       --key-id 1234abcd-12ab-34cd-56ef-1234567890ab
   ```

   Identify the grant by its name or the `GrantConstraints` source ARN that references your support permit.

1. Revoke the grant:

   ```bash
   aws kms revoke-grant \
       --key-id 1234abcd-12ab-34cd-56ef-1234567890ab \
       --grant-id grant-id-from-list-grants
   ```

After you revoke the grant, new signed authorizations can no longer be issued for any support permit that uses this key. Because the AWS KMS API follows an eventual consistency model, there might be a brief delay before the change is available throughout AWS KMS.

**Note**  
Revoking a grant doesn't delete the associated support permit. The support permit remains in ACTIVE state, but authorizations can't be signed for it. Grants are specific to each support permit. Creating a new support permit with the same AWS KMS key doesn't restore AWS Support authorization's ability to use the key for the original support permit.

### Revoking access to a key that another account owns
<a name="support-authorization-kms-revoke-shared"></a>

If another account owns the key, removing the key from an AWS RAM resource share, or deleting the resource share, removes the permissions that the share gave your account. It doesn't remove grants that already exist. A grant that AWS Support authorization created for a support permit stays in effect until it is retired or revoked. To stop AWS Support authorization from signing with the key, use one of the following:
+ Delete the support permit. AWS Support authorization retires the grant for the support permit when you delete the support permit.
+ Have the key owner revoke the grant by using the procedure in [Revoking AWS Support authorization access](#support-authorization-kms-revoke). The owner identifies the grant by the `GrantConstraints` source ARN that references your support permit.

For more information, see [Grants after you stop sharing](https://docs.aws.amazon.com/kms/latest/developerguide/key-sharing-ram.html#key-sharing-ram-security) in the *AWS Key Management Service Developer Guide*.

## Disabling or deleting the key
<a name="support-authorization-kms-disable-delete"></a>

You can also disable or schedule deletion of the AWS KMS key to prevent AWS Support authorization from issuing signed authorizations. However, this affects all uses of the key, not just AWS Support authorization.

**Important**  
Both AWS KMS and AWS Support authorization are eventually consistent. After you disable or schedule deletion of a key, it can take up to several minutes for the change to take full effect. During this period, signed authorizations might continue to be issued by using the key. Grant revocation is also eventually consistent.

If you disable a key, then you can re-enable it in the AWS KMS console or by calling `EnableKey`. If you delete a key, it can't be recovered.

## Monitoring key usage
<a name="support-authorization-kms-monitoring"></a>

When your AWS KMS key is used to sign an authorization, AWS CloudTrail logs the signing operation in the key's event history. You can use these events to audit when and how often authorizations are signed on your behalf.