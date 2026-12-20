

# Sharing encrypted snapshots for Amazon RDS

You can share DB snapshots that have been encrypted "at rest" using the AES-256 encryption algorithm, as described in [Encrypting Amazon RDS resources](Overview.Encryption.md).

The following restrictions apply to sharing encrypted snapshots:
+ You can't share encrypted snapshots as public.
+ You can't share Oracle or Microsoft SQL Server snapshots that are encrypted using Transparent Data Encryption (TDE).
+ You can't share a snapshot that has been encrypted using the default KMS key of the AWS account that shared the snapshot.

  For more information about AWS KMS key management for Amazon RDS, see [AWS KMS key management](Overview.Encryption.Keys.md).

If the owner of a shared snapshot deletes it while another AWS account is restoring a DB instance from it, the restore still completes. The owner continues to be billed for the snapshot storage until the restore finishes.

If a target AWS account restores a DB instance and keeps your KMS key to encrypt it, that DB instance depends on your key. If you disable or delete the key, or remove the target AWS account's access to it, the restored DB instance moves to the `inaccessible-encryption-credentials` state.

To share an encrypted snapshot, perform the following tasks. If the snapshot is already encrypted with a customer managed key, you can give the target AWS account access to that key and share the snapshot without copying it.

1. [Create a customer managed key and give access to it](#share-encrypted-snapshot.cmk).

1. [Copy and share the snapshot from the source account](#share-encrypted-snapshot.share).

1. [Restore or copy the shared snapshot in the target account](#share-encrypted-snapshot.target).

## Create a customer managed key and give access to it
<a name="share-encrypted-snapshot.cmk"></a>

First you create a custom KMS key in the same AWS Region as the encrypted DB snapshot. While creating the customer managed key, you give access to it for another AWS account.

**Note**  
You can also use a KMS key from another AWS account when the key policy grants access to the source and target accounts.

**To create a customer managed key and give access to it**

1. Sign in to the AWS Management Console from the source AWS account.

1. Open the AWS KMS console at [https://console.aws.amazon.com/kms](https://console.aws.amazon.com/kms).

1. To change the AWS Region, use the Region selector in the upper-right corner of the page.

1. In the navigation pane, choose **Customer managed keys**.

1. Choose **Create key**.

1. On the **Configure key** page:

   1. For **Key type**, select **Symmetric**.

   1. For **Key usage**, select **Encrypt and decrypt**.

   1. Expand **Advanced options**.

   1. For **Key material origin**, select **KMS**.

   1. For **Regionality**, select **Single-Region key**.

   1. Choose **Next**.

1. On the **Add labels** page:

   1. For **Alias**. enter a display name for your KMS key, for example **share-snapshot**.

   1. (Optional) Enter a description for your KMS key.

   1. (Optional) Add tags to your KMS key.

   1. Choose **Next**.

1. On the **Define key administrative permissions** page, choose **Next.**

1. On the **Define key usage permissions** page:

   1. For **Other AWS accounts**, choose **Add another AWS account**.

   1. Enter the ID of the AWS account to which you want to give access.

      You can give access to multiple AWS accounts.

   1. Choose **Next**.

1. Review your KMS key, then choose **Finish**.

For the target AWS account to restore a DB instance directly from the shared snapshot, the source AWS account must add a statement to the key policy that allows the following actions. The following example key policy statement gives these permissions to AWS account `444455556666`.

```
 1. {
 2.     "Sid": "AllowRestoreFromSharedSnapshot",
 3.     "Effect": "Allow",
 4.     "Principal": {
 5.         "AWS": "arn:aws:iam::{{444455556666}}:root"
 6.     },
 7.     "Action": [
 8.         "kms:CreateGrant",
 9.         "kms:Decrypt",
10.         "kms:DescribeKey",
11.         "kms:GenerateDataKey",
12.         "kms:GenerateDataKeyWithoutPlaintext",
13.         "kms:ReEncryptFrom",
14.         "kms:ReEncryptTo"
15.     ],
16.     "Resource": "*"
17. }
```

The target AWS account must also allow its IAM users or roles to use the key, and needs the same permissions on the KMS key that it chooses for the restored DB instance. For more information, see [Allowing users in other accounts to use a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html) in the *AWS Key Management Service Developer Guide*.

## Copy and share the snapshot from the source account
<a name="share-encrypted-snapshot.share"></a>

Next you copy the source DB snapshot to a new snapshot using the customer managed key. Then you share it with the target AWS account.

**To copy and share the snapshot**

1. Sign in to the AWS Management Console from the source AWS account.

1. Open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/)

1. In the navigation pane, choose **Snapshots**.

1. Select the DB snapshot you want to copy.

1. For **Actions**, choose **Copy snapshot**.

1. On the **Copy snapshot** page:

   1. For **Destination Region**, choose the AWS Region where you created the customer managed key in the previous procedure.

   1. Enter the name of the DB snapshot copy in **New DB Snapshot Identifier**.

   1. For **AWS KMS key**, choose the customer managed key that you created.  
![The customer managed key selection.](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/images/copy-encrypted-snapshot.png)

   1. Choose **Copy snapshot**.

1. When the snapshot copy is available, select it.

1. For **Actions**, choose **Share snapshot**.

1. On the **Snapshot permissions** page:

   1. Enter the **AWS account ID** with which you're sharing the snapshot copy, then choose **Add**.

   1. Choose **Save**.

   The snapshot is shared.

## Restore or copy the shared snapshot in the target account
<a name="share-encrypted-snapshot.target"></a>

In the target AWS account, you can restore a DB instance directly from the shared snapshot. When you restore, specify a KMS key to encrypt the restored DB instance. For more information, see [Restoring from an encrypted DB snapshot shared from another AWS account](USER_RestoreFromSnapshot.md#USER_RestoreFromSnapshot.SharedEncrypted).

You can also copy the shared snapshot to the target AWS account, for example to restore it in a different AWS Region or to keep a copy that you own.

**To copy the shared snapshot**

1. Sign in to the AWS Management Console from the target AWS account.

1. Open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/)

1. In the navigation pane, choose **Snapshots**.

1. Choose the **Shared with me** tab.

1. Select the shared snapshot.

1. For **Actions**, choose **Copy snapshot**.

1. Choose your settings for copying the snapshot as in the previous procedure, but use an AWS KMS key that belongs to the target account.

   Choose **Copy snapshot**.