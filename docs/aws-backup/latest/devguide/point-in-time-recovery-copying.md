

# Copying continuous backups

A continuous backup rule can also specify a cross-account or cross-Region copy. If AWS Backup supports the operation for the resource type, AWS Backup takes a snapshot of the resource and copies the snapshot to the destination vault. To learn more about copying your recovery points across accounts and Regions, see [Copying a backup ](recov-point-create-a-copy.md).

Continuous backups create periodic backups in accordance with the frequency set in the backup plan rule in the destination account, Region, or both.

AWS Backup does not support on-demand copies of continuous backups.

## Copying continuous backups of SQL Server and Oracle databases
<a name="copying-continuous-backups-sqlserver-oracle"></a>

For SQL Server database and Oracle database resources, continuous backups stay in the local vault of the resource's backup appliance. When AWS Backup copies one of these recovery points to a cloud vault, the copy is a snapshot (periodic) backup, and point-in-time recovery isn't available for it in the cloud vault. To run point-in-time recovery from a cloud copy, first copy it back to the local vault. For more information, see [Copying backups from a local vault to the cloud](copy-local-vault-cloud.md).

**Note**  
For database resources, ensure that your IAM role has the `rds:DeleteDBSnapshot` permission. AWS Backup temporarily creates a source snapshot during a point-in-time recovery (PITR) copy. After the copy completes, the service removes the snapshot. If the role lacks this permission, AWS Backup cannot remove the temporary snapshot. Instead, it creates an expired recovery point to prevent a snapshot leak. You must manually delete any expired recovery points that result from insufficient permissions.