

# Copying backups from a local vault to the cloud

Recovery points that you create in a local vault are stored on your appliance. To store a copy of a recovery point in the AWS Cloud, you copy it from the local vault to a cloud vault. A backup plan does this automatically. [By default](backup-onprem-how-it-works.md#backup-onprem-local-backup-settings), each rule copies the recovery point to its target vault. You can also start a copy job on demand. Copying is the only way to get a local recovery point into cloud storage.

## Starting with a same-Region, same-account copy
<a name="copy-local-same-region-account"></a>

The first copy from a local vault must go to a cloud vault in the same Region and the same account as the appliance. This is because the appliance's credentials are scoped to the account and Region where you created it.

You can copy from a local vault to a standard backup vault or to a logically air-gapped vault in the same Region and account. You cannot copy from one local vault to another.

Copies to and from a local vault are restricted to the same Region and account as the appliance. Only copies between two cloud vaults can cross Regions or accounts.

## Copying across Regions and accounts after the first cloud copy
<a name="copy-local-cross-region-account"></a>

After a recovery point is in a cloud vault, you can copy it again to another cloud vault across Regions or across accounts. These cloud-to-cloud copies do not involve the appliance.

A typical disaster-recovery flow is:

1. Back up the resource to the local vault.

1. Copy the recovery point to a cloud vault in the same account and Region.

1. Copy the cloud recovery point to a cloud vault in another account or Region.

## How copy tags are handled
<a name="copy-local-tags"></a>

AWS Backup can import tags from your source environment onto your resources, and copy jobs can apply tags onto the backups they create.

## Billing for copied recovery points
<a name="copy-local-billing"></a>

When a recovery point is copied into a cloud vault, it consumes cloud backup storage, which is measured in *back-end terabytes* (BETB). A copy transfers only the data that changed since the newest warm copy of the same resource in that vault. If that copy has moved to cold storage, or the vault's key has changed, the next copy is a full copy. To keep copies incremental, keep the latest copy in warm storage. For how storage size is measured, see [Deduplication and backup storage size](local-vault-dedupe.md).

AWS Backup bills a copy from a cloud vault to a local vault for each gigabyte of data transferred. For an appliance outside AWS, standard AWS data transfer out charges also apply to this copy. For more information about these charges, see [Pricing](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html#pricing).