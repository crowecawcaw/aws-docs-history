

# Backup vaults

In AWS Backup, a *backup vault* is a container that stores and organizes your backups.

When creating a backup vault, you must specify the AWS Key Management Service (AWS KMS) encryption key that encrypts some of the backups placed in this vault. Encryption for other backups is managed by their source AWS services. For more information about encryption, see the chart in [Encryption for backups in AWS](https://docs.aws.amazon.com/aws-backup/latest/devguide/encryption.html).

AWS Backup also offers a **Local vault**, the cloud-side logical representation of an appliance's on-premises storage. Backup data stays on your appliance. You can have one local vault per appliance, and it supports customer managed AWS KMS key encryption only. AWS Backup Vault Lock and Legal Hold are not supported for a local vault. You can copy recovery points from a local vault to a cloud vault, and from a cloud vault back into a local vault. For more information, see [Local vaults for backup appliances](local-backup-vault.md).

The following sections provide an overview of how to manage your backup vaults in AWS Backup.

**Topics**
+ [Backup vault creation and deletion](create-a-vault.md)
+ [Logically air-gapped vault](logicallyairgappedvault.md)
+ [Local vaults for backup appliances](local-backup-vault.md)
+ [Deduplication and backup storage size](local-vault-dedupe.md)
+ [Vault access policies](create-a-vault-access-policy.md)
+ [AWS Backup Vault Lock](vault-lock.md)