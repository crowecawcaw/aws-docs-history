

# Monitoring AWS Backup events using Amazon EventBridge

AWS Backup sends events to Amazon EventBridge when the state of a backup or copy job changes. You can use EventBridge to monitor AWS Backup events. For example, you can receive an alarm when a backup job fails. AWS Backup emits events to EventBridge in a best-effort manner every 5 minutes.

To track events using EventBridge, see the following:
+ [Creating a rule that reacts to events](https://docs.aws.amazon.com/eventbridge/latest/userguide/create-eventbridge-rule.html) (*Amazon EventBridge User Guide*)
+ [Amazon CloudWatch Events and Metrics for AWS Backup](https://aws.amazon.com/blogs/storage/amazon-cloudwatch-events-and-metrics-for-aws-backup/) (blog - see *Configure AWS Backup events to send to Amazon EventBridge*)

Some events report `status: COMPLETED` whereas other events report `state: COMPLETED`. This is consistent with the AWS Backup API. Some statuses are specific to the AWS Backup console: the status `Completed with issues` status is a representation of `Completed` jobs with status messages. To monitor `Completed with issues` events, monitor `COMPLETED` jobs that have a status message. Please note this is only specific to backup jobs.

You can alternatively use the AWS Backup notification API to track AWS Backup events with Amazon Simple Notification Service (Amazon SNS). However, EventBridge tracks more changes than the notification API does, including changes to backup vaults, copy job state, Region settings, and the number of cold or warm recovery points.

Most AWS Backup events use the source `aws.backup`. The backup job, copy job, restore job, and recovery point events also apply to the on-premises and self-managed resources that AWS Backup protects. AWS Backup also emits log backup events on this source for on-premises and self-managed databases. Log backup events report the status of transaction log capture: Log Backup Pending, Log Backup Capturing, Log Backup Not Capturing, and Log Backup Unknown. AWS Backup also emits a Log Backup Range Break event when it detects a gap in the log chain. For more information about transaction log backups, see [Transaction log backups and point-in-time recovery for SQL Server](backup-onprem-sqlserver.md#backup-onprem-sqlserver-logbackups) and [Transaction log backups and point-in-time recovery for Oracle](backup-onprem-oracle.md#backup-onprem-oracle-logbackups).

AWS Backup sends a separate set of events for on-premises and self-managed resources that a backup appliance protects. These events use the source `aws.backup-external` and cover the resource provider and resource target lifecycle, including synchronization, migration, deletion, and backup agent upgrade and compliance. For a list of these events, see [AWS Backup `aws.backup-external` events](#aws-backup-external-events-table).

**Topics**
+ [Backup Job events](#aws-backup-events-backup-job)
+ [Backup Plan events](#aws-backup-events-backup-plan)
+ [Backup Vault events](#aws-backup-events-backup-vault)
+ [Copy Job events](#aws-backup-events-copy-job)
+ [Recovery Point events](#aws-backup-events-recovery-point)
+ [Region Settings events](#aws-backup-events-region-settings)
+ [Restore Job events](#aws-backup-events-restore-job)
+ [Recovery point indexing events](#aws-backup-recovery-point-indexing)
+ [Malware scan Job events](#aws-backup-events-malware-scan-job)
+ [Backup access point events](#aws-backup-events-access-point)
+ [Log Backup Job events](#aws-backup-events-log-backup)
+ [Resource provider events](#aws-backup-external-events-resource-provider)
+ [Resource target events](#aws-backup-external-events-resource-target)
+ [Resource provider agent upgrade events](#aws-backup-external-events-agent-upgrade)
+ [Resource provider agent compliance events](#aws-backup-external-events-agent-compliance)

## Backup Job events
<a name="aws-backup-events-backup-job"></a>

The following are example events.

**Topics**
+ [FAILED](#backup-job-state-change-failed)
+ [COMPLETED](#backup-job-state-change-completed)
+ [RUNNING](#backup-job-state-change-running)
+ [ABORTED](#backup-job-state-change-aborted)
+ [EXPIRED](#backup-job-state-change-expired)
+ [PENDING](#backup-job-state-change-pending)
+ [CREATED](#backup-job-state-change-created)

### State: FAILED
<a name="backup-job-state-change-failed"></a>

```json
{
  "version": "0",
  "id": "710b0398-d48e-f3c3-afca-cfeb2fdaa656",
  "detail-type": "Backup Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-29T20:15:26Z",
  "region": "us-west-2",
  "resources": [],
  "detail": {
    "backupJobId": "34176239-e96d-4e1d-9fad-529dbb3c3556",
    "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:9ab3e749-82c6-4342-9320-5edbf4918b86",
    "backupVaultName": "9ab3e749-82c6-4342-9320-5edbf4918b86",
    "bytesTransferred": "0",
    "creationDate": "2020-07-29T20:13:07.392Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/MockRCBackupTestRole",
    "resourceArn": "arn:aws:service:us-west-2:1112233445566:resource-type/resource-id",
    "resourceType": "type",
    "state": "FAILED",
    "statusMessage": "\"Backup job failed because backup vault arn:aws:backup:us-west-2:1112233445566:backup-vault:9ab3e749-82c6-4342-9320-5edbf4918b86 does not exist.\"",
    "startBy": "2020-07-30T04:13:07.392Z",
    "percentDone": 0, 
    "retryCount": 3
  }
}
```

### State: COMPLETED
<a name="backup-job-state-change-completed"></a>

```json
{
  "version": "0",
  "id": "dafac799-9b88-0134-26b7-fef4d54a134f",
  "detail-type": "Backup Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-15T21:41:17Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:backup:us-west-2:1112233445566:recovery-point:f1d966fe-a3bd-410b-b292-99f442d13b56"
  ],
  "detail": {
    "backupJobId": "a827233a-d405-4a86-a440-759fa94f34dd",
    "backupSizeInBytes": "36048",
    "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:9732c1b4-1091-472a-9d9f-52e0565ee39a",
    "backupVaultName": "9732c1b4-1091-472a-9d9f-52e0565ee39a",
    "bytesTransferred": "36048",
    "creationDate": "2020-07-15T21:40:31.207Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/MockRCBackupTestRole",
    "resourceArn": "arn:aws:service:us-west-2:1112233445566:resource-type/resource-id",
    "resourceType": "type",
    "state": "COMPLETED",
    "completionDate": "2020-07-15T21:41:05.921Z",
    "startBy": "2020-07-16T05:40:31.207Z",
    "percentDone": 100,
    "retryCount": 3
  }
}
```

### State: RUNNING
<a name="backup-job-state-change-running"></a>

```json
{
  "version": "0",
  "id": "44946c39-b519-3505-44e6-ba74afeb2e30",
  "detail-type": "Backup Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-15T21:39:13Z",
  "region": "us-west-2",
  "resources": [],
  "detail": {
    "backupJobId": "B6EC38D2-CB3C-EF0A-F5A4-3CF324EF4945",
    "backupSizeInBytes": "3221225472",
    "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:e6625738-0655-4aa9-bd37-6ec1dd183b15",
    "backupVaultName": "e6625738-0655-4aa9-bd37-6ec1dd183b15",
    "bytesTransferred": "0",
    "creationDate": "2020-07-15T21:38:31.152Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/FullBackupTestRole",
    "resourceArn": "arn:aws:ec2:us-west-2:1112233445566:volume/vol-0b5ae24f2ee72d926",
    "resourceType": "EBS",
    "state": "RUNNING",
    "startBy": "2020-07-16T05:00:00Z",
    "expectedCompletionDate": "Jul 15, 2020 9:39:07 PM",
    "percentDone": 99,
    "createdBy": {
      "backupPlanId": "bde0f455-4e24-4668-aeaa-4932a97f5cc5",
      "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:bde0f455-4e24-4668-aeaa-4932a97f5cc5",
      "backupPlanVersion": "YTkzNmM0MmUtMWRhNS00Y2RkLThmZGUtNjA5NTc4NGM1YTc5",
      "backupPlanRuleId": "1f97bafa-14d6-4f39-94fd-94b51bd6d0d5"
    }
  }
}
```

### State: ABORTED
<a name="backup-job-state-change-aborted"></a>

```json
{
  "version": "0",
  "id": "4c91ceb0-b798-da82-6818-c29b3dce7543",
  "detail-type": "Backup Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-15T21:33:16Z",
  "region": "us-west-2",
  "resources": [],
  "detail": {
    "backupJobId": "58cdef95-7680-4c74-80d5-1b64093999c8",
    "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:f59bffcd-2538-4bbe-8343-1c60dae27c27",
    "backupVaultName": "f59bffcd-2538-4bbe-8343-1c60dae27c27",
    "bytesTransferred": "0",
    "creationDate": "2020-07-15T21:33:00.803Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/MockRCBackupTestRole",
    "resourceArn": "arn:aws:service:us-west-2:1112233445566:resource-type/resource-id",
    "resourceType": "type",
    "state": "ABORTED",
    "statusMessage": "\"Backup job was stopped by user.\"",
    "completionDate": "2020-07-15T21:33:01.621Z",
    "startBy": "2020-07-16T05:33:00.803Z",
    "percentDone": 0
  }
}
```

### State: EXPIRED
<a name="backup-job-state-change-expired"></a>

```json
{
  "version": "0",
  "id": "1d7bbc04-6120-1145-13b9-49b0af465328",
  "detail-type": "Backup Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-29T13:04:57Z",
  "region": "us-west-2",
  "resources": [],
  "detail": {
    "backupJobId": "01EE26DC-7107-4D8E-0C54-EAC27C662BA4",
    "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:aws/backup/AutomatedBackupVaultDel2",
    "backupVaultName": "aws/backup/AutomatedBackupVaultDel2",
    "bytesTransferred": "0",
    "creationDate": "2020-07-29T05:10:20.077Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/MockRCBackupTestRole",
    "resourceArn": "arn:aws:service:us-west-2:1112233445566:resource-type/resource-id",
    "resourceType": "type",
    "state": "EXPIRED",
    "statusMessage": "\"Backup job failed because there was a running job for the same resource.\"",
    "completionDate": "2020-07-29T13:02:15.234Z",
    "startBy": "2020-07-29T13:00:00Z",
    "percentDone": 0,
    "createdBy": {
      "backupPlanId": "aws/efs/414a5bd4-f880-47ad-95f3-f085108a4c3b",
      "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:aws/efs/414a5bd4-f880-47ad-95f3-f085108a4c3b",
      "backupPlanVersion": "NjBjOTUzZjYtYzZiNi00NjhlLWIzMTEtNWRjOWY0YTNjN2Vj",
      "backupPlanRuleId": "3eb0017c-f262-4211-a802-302cebb11dc2"
    }
  }
}
```

### State: PENDING
<a name="backup-job-state-change-pending"></a>

```json
{
  "version": "0",
  "id": "64dd1897-f863-31a3-9ee5-b05e306d81ff",
  "detail-type": "Backup Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-29T20:03:30Z",
  "region": "us-west-2",
  "resources": [],
  "detail": {
    "backupJobId": "2cffdb68-d6ed-485f-9f9b-8b530749f1c2",
    "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:ed1f2661-5587-48bf-8a98-fadb977bf975",
    "backupVaultName": "ed1f2661-5587-48bf-8a98-fadb977bf975",
    "bytesTransferred": "0",
    "creationDate": "2020-07-29T20:01:06.224Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/MockRCBackupTestRole",
    "resourceArn": "arn:aws:service:us-west-2:1112233445566:resource-type/resource-id",
    "resourceType": "type",
    "state": "PENDING",
    "statusMessage": "",
    "startBy": "2020-07-30T04:01:06.224Z",
    "percentDone": 0
  }
}
```

### State: CREATED
<a name="backup-job-state-change-created"></a>

```json
{
  "version": "0",
  "id": "29af2bf2-eace-58ab-da3a-8c0bf738d692",
  "detail-type": "Backup Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-06-22T20:32:53Z",
  "region": "us-west-2",
  "resources": [],
  "detail": {
    "backupJobId": "7e8845b5-ca30-415f-a842-e0152bf4d0ca",
    "state": "CREATED",
    "creationDate": "2020-06-22T20:32:47.466Z"
  }
}
```

## Backup Plan events
<a name="aws-backup-events-backup-plan"></a>

The following are example events.

**Topics**
+ [MODIFIED](#backup-plan-state-change-modified)
+ [DELETED](#backup-plan-state-change-deleted)
+ [CREATED](#backup-plan-state-change-created)

### State: MODIFIED
<a name="backup-plan-state-change-modified"></a>

```json
{
  "version": "0",
  "id": "2895aefb-dd4a-0a23-6071-2652abd92c3f",
  "detail-type": "Backup Plan State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-06-24T23:18:25Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:backup:us-west-2:1112233445566:backup-plan:83fcb8ee-2d93-42ac-b06f-591563f3f8de"
  ],
  "detail": {
    "backupPlanId": "83fcb8ee-2d93-42ac-b06f-591563f3f8de",
    "versionId": "NjIwNDFjMDEtNmZlNC00M2JmLTkzZDgtNzNkZjQyNzkxNDk0",
    "modifiedAt": "2020-06-24T23:18:19.168Z",
    "state": "MODIFIED"
  }
}
```

### State: DELETED
<a name="backup-plan-state-change-deleted"></a>

```json
{
  "version": "0",
  "id": "33fc5c1d-6db2-b3d9-1e70-1c9a2c23645c",
  "detail-type": "Backup Plan State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-06-24T23:18:25Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:backup:us-west-2:1112233445566:backup-plan:83fcb8ee-2d93-42ac-b06f-591563f3f8de"
  ],
  "detail": {
    "backupPlanId": "83fcb8ee-2d93-42ac-b06f-591563f3f8de",
    "versionId": "NjIwNDFjMDEtNmZlNC00M2JmLTkzZDgtNzNkZjQyNzkxNDk0",
    "deletionDate": "2020-06-24T23:18:19.411Z",
    "state": "DELETED"
  }
}
```

### State: CREATED
<a name="backup-plan-state-change-created"></a>

```json
{
  "version": "0",
  "id": "b64fb2d0-ae16-ff9a-faf6-0bdd0d4bfdef",
  "detail-type": "Backup Plan State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-06-24T23:18:19Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:backup:us-west-2:1112233445566:backup-plan:2c103c5f-6d6e-4cac-9147-d3afa4c84f59"
  ],
  "detail": {
    "backupPlanId": "2c103c5f-6d6e-4cac-9147-d3afa4c84f59",
    "versionId": "N2Q4OTczMzEtZmY1My00N2UwLWE3ODUtMjViYWYyOTUzZWY4",
    "creationDate": "2020-06-24T23:18:15.318Z",
    "state": "CREATED"
  }
}
```

## Backup Vault events
<a name="aws-backup-events-backup-vault"></a>

The following are example events.

**Topics**
+ [CREATED](#backup-vault-state-change-created)
+ [MODIFIED](#backup-vault-state-change-modified)
+ [DELETED](#backup-vault-state-change-deleted)

### State: CREATED
<a name="backup-vault-state-change-created"></a>

```json
{
  "version": "0",
  "id": "d415609e-5f35-d9a2-76d1-613683e4e024",
  "detail-type": "Backup Vault State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-06-24T23:18:19Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:backup:us-west-2:1112233445566:backup-vault:d8864642-155c-4283-a168-a04f40e12c97"
  ],
  "detail": {
    "backupVaultName": "d8864642-155c-4283-a168-a04f40e12c97",
    "state": "CREATED"
  }  
}
```

### State: MODIFIED
<a name="backup-vault-state-change-modified"></a>

```json
{
  "version": "0",
  "id": "1a2b3cd4-5e6f-7g8h-9i0j-123456k7l890",
  "detail-type": "Backup Vault State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-06-24T23:18:19Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:backup:us-west-2:1112233445566:backup-vault:nameOfTestBackup"
  ],
  "detail": {
    "backupVaultName": "vaultName",
    "state": "MODIFIED",
    "isLocked": "true"
  }  
}
```

### State: DELETED
<a name="backup-vault-state-change-deleted"></a>

```json
{
  "version": "0",
  "id": "344bccc1-6d2e-da93-3adf-b3f82460294d",
  "detail-type": "Backup Vault State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-06-22T02:42:37Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:backup:us-west-2:1112233445566:backup-vault:e8189629-1f8e-4ed2-af7d-b32415d04db1"
  ],
  "detail": {
    "backupVaultName": "e8189629-1f8e-4ed2-af7d-b32415d04db1",
    "state": "DELETED"
  }
}
```

## Copy Job events
<a name="aws-backup-events-copy-job"></a>

The following are example events.

**Topics**
+ [FAILED](#copy-job-state-change-failed)
+ [RUNNING](#copy-job-state-change-running)
+ [COMPLETED](#copy-job-state-change-completed)
+ [CREATED](#copy-job-state-change-created)

### State: FAILED
<a name="copy-job-state-change-failed"></a>

```json
{
  "version": "0",
  "id": "4660bc92-a44d-c939-4542-cda503f14855",
  "detail-type": "Copy Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-15T20:37:34Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:ec2:us-west-2::image/ami-00179b33a7a88cac5"
  ],
  "detail": {
    "copyJobId": "47C8EF56-74D8-059D-1301-C5BE1D5C926E",
    "backupSizeInBytes": 22548578304,
    "creationDate": "2020-07-15T20:36:13.239Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/RoleForEc2BackupWithNoDescribeTagsPermissions",
    "resourceArn": "arn:aws:ec2:us-west-2:1112233445566:instance/i-0515aee7de03f58e1",
    "resourceType": "EC2",
    "sourceBackupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:55aa945e-c46a-421b-aa27-f94b074e31b7",
    "state": "FAILED",
    "statusMessage": "Access denied exception while trying to list tags",
    "completionDate": "2020-07-15T20:37:28.704Z",
    "destinationBackupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:55aa945e-c46a-421b-aa27-f94b074e31b7",
    "destinationRecoveryPointArn": {}
  }
}
```

### State: RUNNING
<a name="copy-job-state-change-running"></a>

```json
{
  "version": "0",
  "id": "d17480ae-7042-edb2-0ff5-8b94822c58e4",
  "detail-type": "Copy Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-15T22:07:48Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:ec2:us-west-2::snapshot/snap-03886bc8d6ef3a1f9"
  ],
  "detail": {
    "copyJobId": "0175DE71-5784-589F-D8AC-541ACCB4CAC8",
    "backupSizeInBytes": 3221225472,
    "creationDate": "2020-07-15T22:06:27.234Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/OrganizationCanaryTestRole",
    "resourceArn": "arn:aws:ec2:us-west-2:1112233445566:volume/vol-050eba21ee4d3c001",
    "resourceType": "EBS",
    "sourceBackupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:846869de-4589-45c3-ab60-4fbbabcdd3ec",
    "state": "RUNNING",
    "destinationBackupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:846869de-4589-45c3-ab60-4fbbabcdd3ec",
    "destinationRecoveryPointArn": {},
    "createdBy": {
      "backupPlanId": "b58e3621-1c53-4997-ad8a-afc3347a850e",
      "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:b58e3621-1c53-4997-ad8a-afc3347a850e",
      "backupPlanVersion": "Mjc4ZTRhMzUtMGE5Ni00NmQ5LWE1YmMtOWMwY2IwMTY4NWQ4",
      "backupPlanRuleId": "78e356d3-1a11-4f61-8585-af5d6b69bb18"
    }
  }
}
```

### State: COMPLETED
<a name="copy-job-state-change-completed"></a>

```json
{
  "version": "0",
  "id": "47deb974-6473-aef1-56c2-52c3eaedfceb",
  "detail-type": "Copy Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-15T22:08:04Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:ec2:us-west-2::snapshot/snap-03886bc8d6ef3a1f9"
  ],
  "detail": {
    "copyJobId": "0175DE71-5784-589F-D8AC-541ACCB4CAC8",
    "backupSizeInBytes": 3221225472,
    "creationDate": "2020-07-15T22:06:27.234Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/OrganizationCanaryTestRole",
    "resourceArn": "arn:aws:ec2:us-west-2:1112233445566:volume/vol-050eba21ee4d3c001",
    "resourceType": "EBS",
    "sourceBackupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:846869de-4589-45c3-ab60-4fbbabcdd3ec",
    "state": "COMPLETED",
    "completionDate": "2020-07-15T22:07:58.111Z",
    "destinationBackupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:846869de-4589-45c3-ab60-4fbbabcdd3ec",
    "destinationRecoveryPointArn": "arn:aws:ec2:us-west-2::snapshot/snap-0726fe70935586180",
    "createdBy": {
      "backupPlanId": "b58e3621-1c53-4997-ad8a-afc3347a850e",
      "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:b58e3621-1c53-4997-ad8a-afc3347a850e",
      "backupPlanVersion": "Mjc4ZTRhMzUtMGE5Ni00NmQ5LWE1YmMtOWMwY2IwMTY4NWQ4",
      "backupPlanRuleId": "78e356d3-1a11-4f61-8585-af5d6b69bb18"
    }
  }
}
```

### State: CREATED
<a name="copy-job-state-change-created"></a>

```json
{
  "version": "0",
  "id": "8398a4c4-8fe8-2b49-a4b9-fd4fdcd34a4e",
  "detail-type": "Copy Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-06-22T21:06:32Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:ec2:us-west-2::image/ami-0888b126e2170b98e"
  ],
  "detail": {
    "creationDate": "2020-06-22T21:06:25.754Z",
    "state": "CREATED",
    "sourceBackupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:ef09da5a-21a6-461f-a98f-857e9e621a17",
    "destinationBackupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:ef09da5a-21a6-461f-a98f-857e9e621a17"
  }
}
```

## Recovery Point events
<a name="aws-backup-events-recovery-point"></a>

The following are the events.

**State**
+ [COMPLETED](#recovery-point-state-change-completed)
+ PARTIAL
+ DELETING
+ EXPIRED
+ AVAILABLE
+ STOPPED
+ CREATING

### State: COMPLETED
<a name="recovery-point-state-change-completed"></a>

```json
{
    "version": "0",
    "id": "ab32977c-378d-2122-e985-fgh4596f0709",
    "detail-type": "Recovery Point State Change",
    "source": "aws.backup",
    "account": "1112233445566",
    "time": "2020-07-15T21:39:07Z",
    "region": "us-west-2",
    "resources": [
        "arn:aws:rds:us-west-2:1112233445566:cluster-snapshot:awsbackup:job-4ece7121-d60e-00c2-5c3b-49960142d03b"
    ],
    "detail": {
        "backupVaultName": "e6625738-0655-4aa9-bd37-6ec1dd183b15",
        "backupVaultArn": "arn:aws:backup:us-west-2:496821122410:backup-vault:e6625738-0655-4aa9-bd37-6ec1dd183b15",
        "creationDate": "2020-07-15T21:38:31.152Z",
        "iamRoleArn": "arn:aws:iam::1112233445566:role/FullBackupTestRole",
        "resourceType": "Aurora",
        "resourceArn": "arn:aws:rds:us-west-2:1112233445566:cluster:id",
        "status": "COMPLETED",
        "isEncrypted": "false",
        "storageClass": "WARM",
        "completionDate": "2020-07-15T21:39:05.689Z",
        "createdBy": {
            "backupPlanId": "bde0f455-4e24-4668-aeaa-4932a97f5cc5",
            "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:bde0f455-4e24-4668-aeaa-4932a97f5cc5",
            "backupPlanVersion": "YTkzNmM0MmUtMWRhNS00Y2RkLThmZGUtNjA5NTc4NGM1YTc5",
            "backupPlanRuleId": "1f97bafa-14d6-4f39-94fd-94b51bd6d0d5"
        },
        "lifecycle": {
            "deleteAfterDays": 100
        },
        "calculatedLifeCycle": {
            "deleteAt": "2020-10-23T21:38:31.152Z"
        }
    }
}
```

## Region Settings events
<a name="aws-backup-events-region-settings"></a>

The following is an example event.

```json
{
  "version": "0",
  "id": "e7ed82ba-4955-4de5-10d6-dbafcfb68b4f",
  "detail-type": "Region Setting State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-06-24T22:55:03Z",
  "region": "us-west-2",
  "resources": [],
  "detail": {
    "modifiedAt": "2020-06-24T22:54:57.161Z",
    "ResourceTypeOptInPreference": {
      "Aurora": true
    },
    "state": "MODIFIED"
  }
}
```

## Restore Job events
<a name="aws-backup-events-restore-job"></a>

The following are example events. Note that your use case of a restore job will determine the required and optional parameters to include. For example, if your restore job is part of a restore testing plan, the parameter `restoreTestingPlanArn` is included. See `DescribeRestoreJob` for possible parameters.

**Topics**
+ [FAILED](#restore-job-state-change-failed)
+ [RUNNING](#restore-job-state-change-running)
+ [COMPLETED](#restore-job-state-change-completed)
+ [PENDING](#restore-job-state-change-pending)
+ [CREATED](#restore-job-state-change-created)

### State: FAILED
<a name="restore-job-state-change-failed"></a>

```json
{
  "version": "0",
  "id": "ab32977c-378d-2122-e985-fgh4596f0709",
  "detail-type": "Restore Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-15T20:19:29Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:ec2:us-west-2::image/ami-12b3456dfb7f8cf90"
  ],
  "detail": {
    "restoreJobId": "1B234A56-789B-01CD-2A34-4567A08901FD",
    "backupSizeInBytes": "22548578304",
    "creationDate": "2020-07-15T20:19:07.303Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/TestAWSBackupRole",
    "percentDone": 0,
    "resourceType": "EC2",
    "status": "FAILED",
    "statusMessage": "AWS Backup does not permit attaching a new instance profile to an EC2 instance. Please restore using the backed up instance profile."
  }
}
```

### State: RUNNING
<a name="restore-job-state-change-running"></a>

```json
{
  "version": "0",
  "id": "ab32977c-378d-2122-e985-fgh4596f0709",
  "detail-type": "Restore Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-29T20:26:06Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:ec2:us-west-2::snapshot/snap-0fe123ca456cfad7c"
  ],
  "detail": {
    "restoreJobId": "1B234A56-789B-01CD-2A34-4567A08901FD",
    "backupSizeInBytes": "3221225472",
    "creationDate": "2020-07-29T20:26:00.098Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/RestoreTestRole",
    "percentDone": 0,
    "resourceType": "EBS",
    "status": "RUNNING"
  }
}
```

### State: COMPLETED
<a name="restore-job-state-change-completed"></a>

```json
{
  "version":"0",
  "id":"ab32977c-378d-2122-e985-fgh4596f0709",
  "detail-type":"Restore Job State Change",
  "source":"aws.backup",
  "account":"1112233445566",
  "time":"2020-07-15T03:14:58Z",
  "region":"us-west-2",
  "resources":[
    "arn:aws:rds:us-west-2:1112233445566:snapshot:awsbackup:job-1a2bcd34-567e-8901-23f4-5g6hijkl7890"
  ],
  "detail":{
    "restoreJobId":"AB123456-78C9-0123-456D-789012E34567",
    "backupVaultArn":"arn:aws:backup:us-west-2:1112233445566:backup-vault:ExampleVault",
    "recoveryPointArn":"arn:aws:backup:us-west-2:1112233445566:recovery-point:6f7fc1f8-2f2e-40ac-943b-8f8efa9ba99d",
    "sourceResourceArn":"arn:aws:rds:us-west-2:1112233445566:db:example-database",
    "backupSizeInBytes":"0",
    "creationDate":"2020-07-15T03:10:01.742Z",
    "iamRoleArn":"arn:aws:iam::1112233445566:role/RestoreTestRole",
    "percentDone":0,
    "resourceType":"RDS",
    "status":"COMPLETED",
    "createdResourceArn":"arn:aws:rds:us-west-2:1112233445566:db:testinginstance1a2bcd34-567e-8901-23f4-5g6hijkl7890",
    "completionDate":"2020-07-15T03:14:53.128Z"
  }
}
```

### State: PENDING
<a name="restore-job-state-change-pending"></a>

```json
{
  "version": "0",
  "id": "ab32977c-378d-2122-e985-fgh4596f0709",
  "detail-type": "Restore Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-07-29T20:08:26Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:backup:us-west-2:1112233445566:recovery-point:42bb8260-92cd-46a2-ab8d-b29f4edb47b1"
  ],
  "detail": {
    "restoreJobId": "123EA45F-C678-EFE9-0123-4D56FC0E789A",
    "backupSizeInBytes": "36048",
    "creationDate": "2020-07-29T20:08:21.083Z",
    "iamRoleArn": "arn:aws:iam::1112233445566:role/RestoreTestRole",
    "percentDone": 0,
    "resourceType": "EC2",
    "status": "PENDING"
  }
}
```

### State: CREATED
<a name="restore-job-state-change-created"></a>

```json
{
  "version": "0",
  "id": "ab32977c-378d-2122-e985-fgh4596f0709",
  "detail-type": "Restore Job State Change",
  "source": "aws.backup",
  "account": "1112233445566",
  "time": "2020-06-22T18:50:49Z",
  "region": "us-west-2",
  "resources": [
    "arn:aws:backup:us-west-2:1112233445566:recovery-point:a6560b33-3660-494c-8d47-efgh939ij32k"
  ],
  "detail": {
    "restoreJobId": "123EA45F-C678-EFE9-0123-4D56FC0E789A",
    "creationDate": "2020-06-22T18:50:46.407Z",
    "state": "CREATED"
  }
}
```

## Recovery point indexing events
<a name="aws-backup-recovery-point-indexing"></a>

The following are example events.

**Topics**
+ [ACTIVE](#recovery-point-indexing-active)
+ [DELETED](#recovery-point-indexing-deleted)
+ [FAILED](#recovery-point-indexing-failed)

### State: ACTIVE
<a name="recovery-point-indexing-active"></a>

```json
{
  "version":"0",
  "id":"ab32977c-378d-2122-e985-fgh4596f0709",
  "detail-type":"Recovery Point Index State Change",
  "source":"aws.backup",
  "account":"1112233445566",
  "time":"2023-12-15T21:39:07Z",
  "region":"us-west-2",
  "resources":[
    "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456"
  ],
  "detail":{
    "recoveryPointArn":"arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
    "accountId":"1112233445566",
    "indexStatus":"ACTIVE",
    "iamRoleArn":"arn:aws:iam::1112233445566:role/BackupIndexRole",
    "resourceType":"EBS",
    "backupVaultArn":"arn:aws:cryo:us-west-2:1112233445566:pod/backup-pod-12345",
    "indexCreationTime":"2025-05-25T21:38:31.152Z",
    "isIndexingContinuous":false,
    "sourceResourceArn":"arn:aws:ec2:us-west-2:1112233445566:volume/vol-01234567890abcdef",
    "backupCreationTime":"2023-12-15T21:38:00.000Z",
    "indexStatusMessage":"An AWS Backup recovery point index was successfully completed. Indexed recovery point arn : arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
    "indexCompletionTime":"2025-05-25T21:39:05.689Z"
  }
}
```

### State: DELETED
<a name="recovery-point-indexing-deleted"></a>

```json
{
  "version":"0",
  "id":"ab32977c-378d-2122-e985-fgh4596f0709",
  "detail-type":"Recovery Point Index State Change",
  "source":"aws.backup",
  "account":"1112233445566",
  "time":"2023-12-15T21:39:07Z",
  "region":"us-west-2",
  "resources":[
    "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456"
  ],
  "detail":{
    "recoveryPointArn":"arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
    "accountId":"1112233445566",
    "indexStatus":"DELETED",
    "iamRoleArn":"arn:aws:iam::1112233445566:role/BackupIndexRole",
    "resourceType":"EBS",
    "backupVaultArn":"arn:aws:cryo:us-west-2:1112233445566:pod/backup-pod-12345",
    "indexCreationTime":"2025-05-25T21:38:31.152Z",
    "isIndexingContinuous":false,
    "sourceResourceArn":"arn:aws:ec2:us-west-2:1112233445566:volume/vol-01234567890abcdef",
    "backupCreationTime":"2023-12-15T21:38:00.000Z",
    "indexStatusMessage":"An AWS Backup recovery point index was deleted. Indexed recovery point arn : arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
    "indexDeletionTime":"2025-05-27T22:39:05.689Z"
  }
}
```

### State: FAILED
<a name="recovery-point-indexing-failed"></a>

```json
{
  "version":"0",
  "id":"ab32977c-378d-2122-e985-fgh4596f0709",
  "detail-type":"Recovery Point Index State Change",
  "source":"aws.backup",
  "account":"1112233445566",
  "time":"2023-12-15T21:39:07Z",
  "region":"us-west-2",
  "resources":[
    "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456"
  ],
  "detail":{
    "recoveryPointArn":"arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
    "accountId":"1112233445566",
    "indexStatus":"FAILED",
    "iamRoleArn":"arn:aws:iam::1112233445566:role/BackupIndexRole",
    "resourceType":"EBS",
    "backupVaultArn":"arn:aws:cryo:us-west-2:1112233445566:pod/backup-pod-12345",
    "indexCreationTime":"2025-05-25T21:38:31.152Z",
    "isIndexingContinuous":false,
    "sourceResourceArn":"arn:aws:ec2:us-west-2:1112233445566:volume/vol-01234567890abcdef",
    "backupCreationTime":"2023-12-15T21:38:00.000Z",
    "indexStatusMessage":"An AWS Backup recovery point index failed to create. Indexed recovery point arn : arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456"
  }
}
```

## Malware scan Job events
<a name="aws-backup-events-malware-scan-job"></a>

The following are example events.

**Topics**
+ [CREATED](#malware-scan-job-state-change-created)
+ [RUNNING](#malware-scan-job-state-change-running)
+ [COMPLETED](#malware-scan-job-state-change-completed)
+ [COMPLETED WITH ISSUES](#malware-scan-job-state-change-completed-with-issues)
+ [FAILED](#malware-scan-job-state-change-failed)
+ [CANCELED](#malware-scan-job-state-change-canceled)

### State: CREATED
<a name="malware-scan-job-state-change-created"></a>

```json
{  
    "version": "0",  
    "id": "60ce181d-67c7-496b-90fb-69636b42daee",
    "detail-type": "Scan Job State Change",
    "source": "aws.backup",
    "account": "1112233445566",
    "time": "2025-12-12T12:12:12Z",
    "region": "us-west-2",
    "resources": [  
        "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456"
    ],  
    "detail": {  
        "accountId": "1112233445566",
        "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:9ab3e749-82c6-4342-9320-5edbf4918b86",
        "backupVaultName": "9ab3e749-82c6-4342-9320-5edbf4918b86",
        "createdBy": {
            "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanId": "5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanVersion": "Mjc4ZTRhMzUtMGE5Ni00NmQ5LWE1YmMtOWMwY2IwMTY4NWQ4",
            "backupRuleId": "256ad167-f523-4cb9-93f3-f0c933efd97f"
        },  
        "creationDate": "2025-12-12T12:12:00Z",
        "iamRoleArn": "arn:aws:iam::1112233445566:role/RoleForEc2BackupWithNoDescribeTagsPermissions",
        "scannerRoleArn": "arn:aws:iam::1112233445566:role/RoleForAwsBackupGuarddutyScanner",
        "recoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
        "resourceArn": "arn:aws:ec2:us-west-2:1112233445566:instance/i-0515aee7de03f58e1",
        "resourceType": "EC2",
        "scanId": "43bc14a6-03e0-436a-abf5-8825d3aa6835",
        "scanJobId": "4d5fc12e-7e33-4336-a981-bbe43c300298",
        "scanBaseRecoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:46bd3edb-a499-4db1-8f8f-269a2ff76fab",
        "malwareScanner": "GUARDDUTY",
        "state": "CREATED"
    }  
}
```

### State: RUNNING
<a name="malware-scan-job-state-change-running"></a>

```json
{  
    "version": "0",  
    "id": "60ce181d-67c7-496b-90fb-69636b42daee",
    "detail-type": "Scan Job State Change",
    "source": "aws.backup",
    "account": "1112233445566",
    "time": "2025-12-12T12:12:12Z",
    "region": "us-west-2",
    "resources": [  
        "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456"
    ],  
    "detail": {  
        "accountId": "1112233445566",
        "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:9ab3e749-82c6-4342-9320-5edbf4918b86",
        "backupVaultName": "9ab3e749-82c6-4342-9320-5edbf4918b86",
        "createdBy": {
            "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanId": "5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanVersion": "Mjc4ZTRhMzUtMGE5Ni00NmQ5LWE1YmMtOWMwY2IwMTY4NWQ4",
            "backupRuleId": "256ad167-f523-4cb9-93f3-f0c933efd97f"
        },  
        "creationDate": "2025-12-12T12:12:00Z",
        "iamRoleArn": "arn:aws:iam::1112233445566:role/RoleForEc2BackupWithNoDescribeTagsPermissions",
        "scannerRoleArn": "arn:aws:iam::1112233445566:role/RoleForAwsBackupGuarddutyScanner",
        "recoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
        "resourceArn": "arn:aws:ec2:us-west-2:1112233445566:instance/i-0515aee7de03f58e1",
        "resourceType": "EC2",
        "scanId": "43bc14a6-03e0-436a-abf5-8825d3aa6835",
        "scanJobId": "4d5fc12e-7e33-4336-a981-bbe43c300298",
        "scanBaseRecoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:46bd3edb-a499-4db1-8f8f-269a2ff76fab",
        "malwareScanner": "GUARDDUTY",
        "state": "RUNNING"
    }  
}
```

### State: COMPLETED
<a name="malware-scan-job-state-change-completed"></a>

```json
{  
    "version": "0",  
    "id": "60ce181d-67c7-496b-90fb-69636b42daee",
    "detail-type": "Scan Job State Change",
    "source": "aws.backup",
    "account": "1112233445566",
    "time": "2025-12-12T12:12:12Z",
    "region": "us-west-2",
    "resources": [  
        "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456"
    ],  
    "detail": {  
        "accountId": "1112233445566",
        "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:9ab3e749-82c6-4342-9320-5edbf4918b86",
        "backupVaultName": "9ab3e749-82c6-4342-9320-5edbf4918b86",
        "completionDate": "2025-12-12T12:12:12Z",
        "createdBy": {
            "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanId": "5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanVersion": "Mjc4ZTRhMzUtMGE5Ni00NmQ5LWE1YmMtOWMwY2IwMTY4NWQ4",
            "backupRuleId": "256ad167-f523-4cb9-93f3-f0c933efd97f"
        },  
        "creationDate": "2025-12-12T12:12:00Z",
        "iamRoleArn": "arn:aws:iam::1112233445566:role/RoleForEc2BackupWithNoDescribeTagsPermissions",
        "scannerRoleArn": "arn:aws:iam::1112233445566:role/RoleForAwsBackupGuarddutyScanner",
        "recoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
        "resourceArn": "arn:aws:ec2:us-west-2:1112233445566:instance/i-0515aee7de03f58e1",
        "resourceType": "EC2",
        "scanId": "43bc14a6-03e0-436a-abf5-8825d3aa6835",
        "scanJobId": "4d5fc12e-7e33-4336-a981-bbe43c300298",
        "scanBaseRecoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:46bd3edb-a499-4db1-8f8f-269a2ff76fab",
        "malwareScanner": "GUARDDUTY",
        "scanResult": {  
            "scanResultStatus": "THREATS_FOUND"
        },  
        "state": "COMPLETED",
        "statusMessage": "An AWS Backup scan job was successful completed."
    }  
}
```

### State: COMPLETED WITH ISSUES
<a name="malware-scan-job-state-change-completed-with-issues"></a>

```json
{  
    "version": "0",  
    "id": "60ce181d-67c7-496b-90fb-69636b42daee",
    "detail-type": "Scan Job State Change",
    "source": "aws.backup",
    "account": "1112233445566",
    "time": "2025-12-12T12:12:12Z",
    "region": "us-west-2",
    "resources": [  
        "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456"
    ],  
    "detail": {  
        "accountId": "1112233445566",
        "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:9ab3e749-82c6-4342-9320-5edbf4918b86",
        "backupVaultName": "9ab3e749-82c6-4342-9320-5edbf4918b86",
        "completionDate": "2025-12-12T12:12:12Z",
        "createdBy": {
            "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanId": "5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanVersion": "Mjc4ZTRhMzUtMGE5Ni00NmQ5LWE1YmMtOWMwY2IwMTY4NWQ4",
            "backupRuleId": "256ad167-f523-4cb9-93f3-f0c933efd97f"
        },  
        "creationDate": "2025-12-12T12:12:00Z",
        "iamRoleArn": "arn:aws:iam::1112233445566:role/RoleForEc2BackupWithNoDescribeTagsPermissions",
        "scannerRoleArn": "arn:aws:iam::1112233445566:role/RoleForAwsBackupGuarddutyScanner",
        "recoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
        "resourceArn": "arn:aws:ec2:us-west-2:1112233445566:instance/i-0515aee7de03f58e1",
        "resourceType": "EC2",
        "scanId": "43bc14a6-03e0-436a-abf5-8825d3aa6835",
        "scanJobId": "4d5fc12e-7e33-4336-a981-bbe43c300298",
        "scanBaseRecoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:46bd3edb-a499-4db1-8f8f-269a2ff76fab",
        "malwareScanner": "GUARDDUTY",
        "scanResult": {  
            "scanResultStatus": "NO_THREATS_FOUND"
        },  
        "state": "COMPLETED_WITH_ISSUES",
        "statusMessage": "Scan job partially completed. View more details in Amazon GuardDuty"
    }  
}
```

### State: FAILED
<a name="malware-scan-job-state-change-failed"></a>

```json
{  
    "version": "0",  
    "id": "60ce181d-67c7-496b-90fb-69636b42daee",
    "detail-type": "Scan Job State Change",
    "source": "aws.backup",
    "account": "1112233445566",
    "time": "2025-12-12T12:12:12Z",
    "region": "us-west-2",
    "resources": [  
        "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456"
    ],  
    "detail": {  
        "accountId": "1112233445566",
        "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:9ab3e749-82c6-4342-9320-5edbf4918b86",
        "backupVaultName": "9ab3e749-82c6-4342-9320-5edbf4918b86",
        "completionDate": "2025-12-12T12:12:12Z",
        "createdBy": {
            "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanId": "5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanVersion": "Mjc4ZTRhMzUtMGE5Ni00NmQ5LWE1YmMtOWMwY2IwMTY4NWQ4",
            "backupRuleId": "256ad167-f523-4cb9-93f3-f0c933efd97f"
        },  
        "creationDate": "2025-12-12T12:12:00Z",
        "iamRoleArn": "arn:aws:iam::1112233445566:role/RoleForEc2BackupWithNoDescribeTagsPermissions",
        "scannerRoleArn": "arn:aws:iam::1112233445566:role/RoleForAwsBackupGuarddutyScanner",
        "recoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
        "resourceArn": "arn:aws:ec2:us-west-2:1112233445566:instance/i-0515aee7de03f58e1",
        "resourceType": "EC2",
        "scanId": "43bc14a6-03e0-436a-abf5-8825d3aa6835",
        "scanJobId": "4d5fc12e-7e33-4336-a981-bbe43c300298",
        "scanBaseRecoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:46bd3edb-a499-4db1-8f8f-269a2ff76fab",
        "malwareScanner": "GUARDDUTY",
        "state": "FAILED",
        "statusMessage": "<failure reason>"  
    }  
}
```

### State: CANCELED
<a name="malware-scan-job-state-change-canceled"></a>

```json
{  
    "version": "0",  
    "id": "60ce181d-67c7-496b-90fb-69636b42daee",
    "detail-type": "Scan Job State Change",
    "source": "aws.backup",
    "account": "1112233445566",
    "time": "2025-12-12T12:12:12Z",
    "region": "us-west-2",
    "resources": [  
        "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456"
    ],  
    "detail": {  
        "accountId": "1112233445566",
        "backupVaultArn": "arn:aws:backup:us-west-2:1112233445566:backup-vault:9ab3e749-82c6-4342-9320-5edbf4918b86",
        "backupVaultName": "9ab3e749-82c6-4342-9320-5edbf4918b86",
        "completionDate": "2025-12-12T12:12:12Z",
        "createdBy": {
            "backupPlanArn": "arn:aws:backup:us-west-2:1112233445566:backup-plan:5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanId": "5d5a14cc-4ee2-4b9f-beb6-4afa998bb98f",
            "backupPlanVersion": "Mjc4ZTRhMzUtMGE5Ni00NmQ5LWE1YmMtOWMwY2IwMTY4NWQ4",
            "backupRuleId": "256ad167-f523-4cb9-93f3-f0c933efd97f"
        },  
        "creationDate": "2025-12-12T12:12:00Z",
        "iamRoleArn": "arn:aws:iam::1112233445566:role/RoleForEc2BackupWithNoDescribeTagsPermissions",
        "scannerRoleArn": "arn:aws:iam::1112233445566:role/RoleForAwsBackupGuarddutyScanner",
        "recoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:abcd1234-5678-abcd-9012-abcdef123456",
        "resourceArn": "arn:aws:ec2:us-west-2:1112233445566:instance/i-0515aee7de03f58e1",
        "resourceType": "EC2",
        "scanId": "43bc14a6-03e0-436a-abf5-8825d3aa6835",
        "scanJobId": "4d5fc12e-7e33-4336-a981-bbe43c300298",
        "scanBaseRecoveryPointArn": "arn:aws:backup:us-west-2:1112233445566:recovery-point:46bd3edb-a499-4db1-8f8f-269a2ff76fab",
        "malwareScanner": "GUARDDUTY",
        "state": "CANCELED",
        "statusMessage": "Scan job was stopped by user."  
    }  
}
```

## Backup access point events
<a name="aws-backup-events-access-point"></a>

The following are example events.

**States:**
+ AVAILABLE
+ FAILED
+ DELETED
+ EXPIRED
+ DISASSOCIATED

### State: AVAILABLE
<a name="access-point-state-change-available"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "Backup Access Point State Change",
  "source": "aws.backup",
  "account": "123456789012",
  "time": "2026-07-28T12:00:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup:us-east-1:123456789012:accesspoint/my-access-point"
  ],
  "detail": {
    "accessPointArn": "arn:aws:backup:us-east-1:123456789012:accesspoint/my-access-point",
    "s3AccessPointArn": "arn:aws:s3:us-east-1:123456789012:accesspoint/my-access-point",
    "backupAccessPointName": "my-access-point",
    "backupVaultArn": "arn:aws:backup:us-east-1:123456789012:backup-vault:MyVault",
    "backupVaultName": "MyVault",
    "recoveryPointArn": "arn:aws:backup:us-east-1:123456789012:recovery-point:rp-1234567890abcdef0",
    "resourceArn": "arn:aws:s3:::my-bucket",
    "resourceType": "S3",
    "creationDate": "2026-07-28T11:59:00Z",
    "status": "AVAILABLE"
  }
}
```

### State: FAILED
<a name="access-point-state-change-failed"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "Backup Access Point State Change",
  "source": "aws.backup",
  "account": "123456789012",
  "time": "2026-07-28T12:05:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup:us-east-1:123456789012:accesspoint/my-access-point"
  ],
  "detail": {
    "accessPointArn": "arn:aws:backup:us-east-1:123456789012:accesspoint/my-access-point",
    "backupAccessPointName": "my-access-point",
    "backupVaultArn": "arn:aws:backup:us-east-1:123456789012:backup-vault:MyVault",
    "backupVaultName": "MyVault",
    "recoveryPointArn": "arn:aws:backup:us-east-1:123456789012:recovery-point:rp-1234567890abcdef0",
    "resourceArn": "arn:aws:s3:::my-bucket",
    "resourceType": "S3",
    "creationDate": "2026-07-28T12:04:00Z",
    "statusMessage": "An S3 access point with the same name already exists in this Region and account.",
    "status": "FAILED"
  }
}
```

## Log Backup Job events
<a name="aws-backup-events-log-backup"></a>

The following are example events.

### Log Backup Pending
<a name="log-backup-pending"></a>

```json
{
  "version": "0",
  "id": "a0fd85ed-6c8f-f0a4-9da0-d741d81f4a7e",
  "detail-type": "Log Backup Pending",
  "source": "aws.backup",
  "account": "123456789012",
  "time": "2026-11-19T04:53:23Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:oracledb-database/6afe7c288c762500f8d2ad4f7",
    "arn:aws:backup:us-east-1:123456789012:recovery-point:change-log:oracledb-database/6afe80b3c9a201d6da40635a2"
  ],
  "detail": {
    "backupJobId": "67740078-C2A3-E0FD-75C1-E41ED5F5C926",
    "backupVaultArn": "arn:aws:backup:us-east-1:123456789012:backup-vault:1775e2a4-28de-4f96-95a1-91f591f5827c",
    "resourceArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:oracledb-database/6afe7c288c762500f8d2ad4f7",
    "resourceType": "BackupExternal-ORACLEDB_DATABASE",
    "recoveryPointArn": "arn:aws:backup:us-east-1:123456789012:recovery-point:change-log:oracledb-database/6afe80b3c9a201d6da40635a2"
  }
}
```

### Log Backup Capturing
<a name="log-backup-capturing"></a>

```json
{
  "version": "0",
  "id": "64ccd44b-07fc-46ed-3f69-159046e46c4b",
  "detail-type": "Log Backup Capturing",
  "source": "aws.backup",
  "account": "123456789012",
  "time": "2026-11-19T06:06:23Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:oracledb-database/6af770d71b7eaeea354d752e6",
    "arn:aws:backup:us-east-1:123456789012:recovery-point:change-log:oracledb-database/6af77bc5122fadb2b8a5e4e79"
  ],
  "detail": {
    "backupJobId": "4834B761-7949-DE5F-3993-113630C2FFD2",
    "backupVaultArn": "arn:aws:backup:us-east-1:123456789012:backup-vault:4987c538-0cea-4f6d-b2a4-9e265cb14853",
    "resourceArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:oracledb-database/6af770d71b7eaeea354d752e6",
    "resourceType": "BackupExternal-ORACLEDB_DATABASE",
    "recoveryPointArn": "arn:aws:backup:us-east-1:123456789012:recovery-point:change-log:oracledb-database/6af77bc5122fadb2b8a5e4e79"
  }
}
```

### Log Backup Not Capturing
<a name="log-backup-not-capturing"></a>

```json
{
  "version": "0",
  "id": "b7fce9ff-7c4c-b360-93cd-5f7a4a335422",
  "detail-type": "Log Backup Not Capturing",
  "source": "aws.backup",
  "account": "123456789012",
  "time": "2026-11-18T21:07:11Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:mssql-database/6af77157c2ebe0b8fe1935e77",
    "arn:aws:backup:us-east-1:123456789012:recovery-point:change-log:mssql-database/6af77bb8a4b67e8f8404e2185"
  ],
  "detail": {
    "backupJobId": "D2A80853-8509-2150-4C06-8F08ECBE3BE4",
    "backupVaultArn": "arn:aws:backup:us-east-1:123456789012:backup-vault:4987c538-0cea-4f6d-b2a4-9e265cb14853",
    "resourceArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:mssql-database/6af77157c2ebe0b8fe1935e77",
    "resourceType": "BackupExternal-MSSQL_DATABASE",
    "recoveryPointArn": "arn:aws:backup:us-east-1:123456789012:recovery-point:change-log:mssql-database/6af77bb8a4b67e8f8404e2185",
    "statusMessage": "[1-1-4] Discovered a break in the logchain for following databases: MSSQLSERVER/YourDatabase, on Host 192.0.2.10. Please make sure there is no other product backing up these databases."
  }
}
```

### Log Backup Unknown
<a name="log-backup-unknown"></a>

```json
{
  "version": "0",
  "id": "f3e6a284-875c-3340-4bf8-5102fa7e6382",
  "detail-type": "Log Backup Unknown",
  "source": "aws.backup",
  "account": "123456789012",
  "time": "2026-11-19T06:06:30Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:oracledb-database/6ae79df7b3bdc6a33be8f394c",
    "arn:aws:backup:us-east-1:123456789012:recovery-point:change-log:oracledb-database/6ae7a9ba3747b854095539aec"
  ],
  "detail": {
    "backupJobId": "E15FAFFC-0107-0F2D-B2AE-A52469E374EB",
    "backupVaultArn": "arn:aws:backup:us-east-1:123456789012:backup-vault:4df0a01f-d777-403b-8d50-56981b7176c8",
    "resourceArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:oracledb-database/6ae79df7b3bdc6a33be8f394c",
    "resourceType": "BackupExternal-ORACLEDB_DATABASE",
    "recoveryPointArn": "arn:aws:backup:us-east-1:123456789012:recovery-point:change-log:oracledb-database/6ae7a9ba3747b854095539aec",
    "statusMessage": "Backup of 0 objects out of 1 objects failed, check task logs for details"
  }
}
```

### Log Backup Range Break
<a name="log-backup-range-break"></a>

```json
{
  "version": "0",
  "id": "ffe6a5ca-de34-086d-94a9-e5866870c4e4",
  "detail-type": "Log Backup Range Break",
  "source": "aws.backup",
  "account": "123456789012",
  "time": "2026-11-18T21:21:51Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:mssql-database/6af77157c2ebe0b8fe1935e77",
    "arn:aws:backup:us-east-1:123456789012:recovery-point:change-log:mssql-database/6af77bb8a4b67e8f8404e2185"
  ],
  "detail": {
    "recoveryPointArn": "arn:aws:backup:us-east-1:123456789012:recovery-point:change-log:mssql-database/6af77bb8a4b67e8f8404e2185",
    "backupJobId": "D2A80853-8509-2150-4C06-8F08ECBE3BE4",
    "backupVaultArn": "arn:aws:backup:us-east-1:123456789012:backup-vault:4987c538-0cea-4f6d-b2a4-9e265cb14853",
    "logBreakStartAt": "2026-11-18T20:51:33Z",
    "resourceArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:mssql-database/6af77157c2ebe0b8fe1935e77",
    "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:4987c538-0cea-4f6d-b2a4-9e265cb14853",
    "resourceType": "MSSQL_DATABASE"
  }
}
```

The following events use the source `aws.backup-external`.

## Resource provider events
<a name="aws-backup-external-events-resource-provider"></a>

The following are example events.

### Resource Provider Syncing
<a name="resource-provider-syncing"></a>

```json
{
  "version": "0",
  "id": "5ca962d2-3a60-a26a-d936-f1ed12c75d09",
  "detail-type": "Resource Provider Syncing",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:34:29Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6afe986b85e70c89adbcbeb37"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6afe986b85e70c89adbcbeb37",
      "resourceProviderType": "VMWARE_ESXI",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:d0bf474f-b4b5-4e17-9d4e-6c7206762fc4"
    },
    "data": {}
  }
}
```

### Resource Provider Sync Completed
<a name="resource-provider-sync-completed"></a>

```json
{
  "version": "0",
  "id": "abb5fcaf-c326-ecc6-c8f1-d759046068d3",
  "detail-type": "Resource Provider Sync Completed",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:37:43Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6afe986b85e70c89adbcbeb37"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6afe986b85e70c89adbcbeb37",
      "resourceProviderType": "VMWARE_ESXI",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:d0bf474f-b4b5-4e17-9d4e-6c7206762fc4"
    },
    "data": {}
  }
}
```

### Resource Provider Sync Failed
<a name="resource-provider-sync-failed"></a>

```json
{
  "version": "0",
  "id": "abfb158f-e63f-5685-c3e0-119ab24a6014",
  "detail-type": "Resource Provider Sync Failed",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:33:58Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:mssql-server/6afdf9cf1c4f496682ad8a22e"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:mssql-server/6afdf9cf1c4f496682ad8a22e",
      "resourceProviderType": "MSSQL_SERVER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:73b55a45-1c96-4b56-a39a-1e7a4afc1c66"
    },
    "data": {
      "statusMessage": "Resource sync timed out"
    }
  }
}
```

### Resource Provider Migrating
<a name="resource-provider-migrating"></a>

```json
{
  "version": "0",
  "id": "91ad09e8-b0b1-ca6e-b458-e074f8c82045",
  "detail-type": "Resource Provider Migrating",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-08T22:30:25Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6af0f742d5697c62bf7e44b54"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6af0f742d5697c62bf7e44b54",
      "resourceProviderType": "VMWARE_ESXI",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:e1c32640-31dd-41a0-914a-80839b997956"
    },
    "data": {}
  }
}
```

### Resource Provider Migration Completed
<a name="resource-provider-migration-completed"></a>

```json
{
  "version": "0",
  "id": "9d435963-bea0-7e8b-8fc6-c635e3f94bc3",
  "detail-type": "Resource Provider Migration Completed",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-08T22:30:55Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6af0f742d5697c62bf7e44b54"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6af0f742d5697c62bf7e44b54",
      "resourceProviderType": "VMWARE_ESXI",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:a4d2138b-2042-4f03-b94d-04fa9a90610b"
    },
    "data": {}
  }
}
```

### Resource Provider Migration Failed
<a name="resource-provider-migration-failed"></a>

```json
{
  "version": "0",
  "id": "00000000-0000-0000-0000-123456789012",
  "detail-type": "Resource Provider Migration Failed",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:33:58Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:mssql-server/6afdf9cf1c4f496682ad8a22e"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:mssql-server/6afdf9cf1c4f496682ad8a22e",
      "resourceProviderType": "MSSQL_SERVER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:73b55a45-1c96-4b56-a39a-1e7a4afc1c66"
    },
    "data": {
      "statusMessage": "Source appliance did not respond to the release request in time."
    }
  }
}
```

### Resource Provider Deleting
<a name="resource-provider-deleting"></a>

```json
{
  "version": "0",
  "id": "97424ffa-e2eb-c68d-1fce-99b8a80ab018",
  "detail-type": "Resource Provider Deleting",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:33:15Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-cluster/6afe7062f9b9f0a40b38e5caf"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-cluster/6afe7062f9b9f0a40b38e5caf",
      "resourceProviderType": "ORACLEDB_CLUSTER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:d0bf474f-b4b5-4e17-9d4e-6c7206762fc4"
    },
    "data": {}
  }
}
```

### Resource Provider Deletion Completed
<a name="resource-provider-deletion-completed"></a>

```json
{
  "version": "0",
  "id": "570d945d-49fa-fc6f-4666-4d2fedae9978",
  "detail-type": "Resource Provider Deletion Completed",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:37:57Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-cluster/6afe7062f9b9f0a40b38e5caf"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-cluster/6afe7062f9b9f0a40b38e5caf",
      "resourceProviderType": "ORACLEDB_CLUSTER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:d0bf474f-b4b5-4e17-9d4e-6c7206762fc4"
    },
    "data": {}
  }
}
```

### Resource Provider Deletion Failed
<a name="resource-provider-deletion-failed"></a>

```json
{
  "version": "0",
  "id": "20419266-dbc7-3888-17c4-246452e15f1b",
  "detail-type": "Resource Provider Deletion Failed",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-07T14:59:44Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:server-host/6aef217feb52bb6a3a5b7e17d"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:server-host/6aef217feb52bb6a3a5b7e17d",
      "resourceProviderType": "SERVER_HOST",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:4471700e-0582-4a6b-81a4-3ad161471504"
    },
    "data": {
      "statusMessage": "Resource deletion failed, check provider for detailed message"
    }
  }
}
```

## Resource target events
<a name="aws-backup-external-events-resource-target"></a>

The following are example events.

### Resource Target Created
<a name="resource-target-created"></a>

```json
{
  "version": "0",
  "id": "0ccf5f55-45a5-d472-cd69-cfa102538ad5",
  "detail-type": "Resource Target Created",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:37:23Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:vmware-vm/6afe99042fcc23938be302138"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceTargetArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:vmware-vm/6afe99042fcc23938be302138",
      "resourceTargetType": "VMWARE_VM",
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6afe986b85e70c89adbcbeb37",
      "resourceProviderType": "VMWARE_ESXI",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:d0bf474f-b4b5-4e17-9d4e-6c7206762fc4"
    },
    "data": {}
  }
}
```

### Resource Target Available
<a name="resource-target-available"></a>

```json
{
  "version": "0",
  "id": "81446e8b-580a-e7ce-64c4-8f65920f06ce",
  "detail-type": "Resource Target Available",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:37:23Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:vmware-vm/6afe99042fcc23938be302138"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceTargetArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:vmware-vm/6afe99042fcc23938be302138",
      "resourceTargetType": "VMWARE_VM",
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6afe986b85e70c89adbcbeb37",
      "resourceProviderType": "VMWARE_ESXI",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:d0bf474f-b4b5-4e17-9d4e-6c7206762fc4"
    },
    "data": {}
  }
}
```

### Resource Target Unavailable
<a name="resource-target-unavailable"></a>

```json
{
  "version": "0",
  "id": "9f0f1650-0879-ec62-9028-d19f17a164e7",
  "detail-type": "Resource Target Unavailable",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-07T04:54:16Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:mssql-database/6aee069b266c8d424437bdc4e"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceTargetArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:mssql-database/6aee069b266c8d424437bdc4e",
      "resourceTargetType": "MSSQL_DATABASE",
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:mssql-server/6aee03e3541f1f4163ec7d664",
      "resourceProviderType": "MSSQL_SERVER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:4df0a01f-d777-403b-8d50-56981b7176c8"
    },
    "data": {
      "statusMessage": "Could not connect to the source. Verify that the source is powered on and reachable from the appliance on the ports its resource type requires."
    }
  }
}
```

### Resource Target Deleting
<a name="resource-target-deleting"></a>

```json
{
  "version": "0",
  "id": "54537cac-0046-f447-ee8e-2c0f2d440d93",
  "detail-type": "Resource Target Deleting",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:33:25Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:oracledb-database/6afe70b148da197d816bb9110"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceTargetArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:oracledb-database/6afe70b148da197d816bb9110",
      "resourceTargetType": "ORACLEDB_DATABASE",
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-cluster/6afe7062f9b9f0a40b38e5caf",
      "resourceProviderType": "ORACLEDB_CLUSTER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:d0bf474f-b4b5-4e17-9d4e-6c7206762fc4"
    },
    "data": {}
  }
}
```

### Resource Target Deleted
<a name="resource-target-deleted"></a>

```json
{
  "version": "0",
  "id": "23877fed-5ae6-a5a2-5835-1dc4471e0c9a",
  "detail-type": "Resource Target Deleted",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:37:46Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:oracledb-database/6afe70b148da197d816bb9110"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceTargetArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:oracledb-database/6afe70b148da197d816bb9110",
      "resourceTargetType": "ORACLEDB_DATABASE",
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-cluster/6afe7062f9b9f0a40b38e5caf",
      "resourceProviderType": "ORACLEDB_CLUSTER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:d0bf474f-b4b5-4e17-9d4e-6c7206762fc4"
    },
    "data": {
      "deleteInitiatedBy": "API"
    }
  }
}
```

### Resource Target Migrating
<a name="resource-target-migrating"></a>

```json
{
  "version": "0",
  "id": "0b81ccdf-a6b5-03e9-2ca5-c6ece7b93753",
  "detail-type": "Resource Target Migrating",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-08T22:30:25Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:vmware-vm/6af0f77b46351d774d20e76e6"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceTargetArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:vmware-vm/6af0f77b46351d774d20e76e6",
      "resourceTargetType": "VMWARE_VM",
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6af0f742d5697c62bf7e44b54",
      "resourceProviderType": "VMWARE_ESXI",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:e1c32640-31dd-41a0-914a-80839b997956"
    },
    "data": {
      "statusMessage": "Resource target in the process of being migrated to another appliance"
    }
  }
}
```

### Resource Target Not Found
<a name="resource-target-not-found"></a>

```json
{
  "version": "0",
  "id": "c759b175-dd57-6633-a4a9-1bed2ab6b61e",
  "detail-type": "Resource Target Not Found",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-07T09:17:18Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-target:vmware-vm/6aeb9e1d980424559e0793b4f"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceTargetArn": "arn:aws:backup-external:us-east-1:123456789012:resource-target:vmware-vm/6aeb9e1d980424559e0793b4f",
      "resourceTargetType": "VMWARE_VM",
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:vmware-esxi/6aeb9d30ef93e6f7570bfadc0",
      "resourceProviderType": "VMWARE_ESXI",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:4df0a01f-d777-403b-8d50-56981b7176c8"
    },
    "data": {
      "statusMessage": "The backup source reported an error. Verify that the source is online and accepting connections, then retry."
    }
  }
}
```

## Resource provider agent upgrade events
<a name="aws-backup-external-events-agent-upgrade"></a>

The following are example events.

### Resource Provider Agent Upgrade Pending
<a name="resource-provider-agent-upgrade-pending"></a>

```json
{
  "version": "0",
  "id": "e97a1571-30a0-55d6-ffe9-9478990095fc",
  "detail-type": "Resource Provider Agent Upgrade Pending",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T03:27:30Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe6b89f9e020ada9959ad30"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe6b89f9e020ada9959ad30",
      "resourceProviderType": "ORACLEDB_SERVER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:ebde3e07-f1a7-4c0c-9a61-ebe19d56e6a1"
    },
    "data": {
      "agentVersionCurrent": "7.5.0.0_20261111_release",
      "agentVersionLatest": "7.5.0.0_20261113_release",
      "agentUpgradeStatusCode": "APPLIANCE_FAILED_UNKNOWN_RESOURCE",
      "agentUpgradeStatusMessage": "Root source was not found for agent upgrade"
    }
  }
}
```

### Resource Provider Agent Upgrade Running
<a name="resource-provider-agent-upgrade-running"></a>

```json
{
  "version": "0",
  "id": "431fd376-090c-5557-9cae-40a4b99a72e3",
  "detail-type": "Resource Provider Agent Upgrade Running",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T03:27:51Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe6b89f9e020ada9959ad30"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe6b89f9e020ada9959ad30",
      "resourceProviderType": "ORACLEDB_SERVER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:ebde3e07-f1a7-4c0c-9a61-ebe19d56e6a1"
    },
    "data": {
      "agentVersionCurrent": "7.5.0.0_20261111_release",
      "agentVersionLatest": "7.5.0.0_20261113_release",
      "agentUpgradeStatusCode": "APPLIANCE_FAILED_UNKNOWN_RESOURCE",
      "agentUpgradeStatusMessage": "Root source was not found for agent upgrade"
    }
  }
}
```

### Resource Provider Agent Upgrade Completed
<a name="resource-provider-agent-upgrade-completed"></a>

```json
{
  "version": "0",
  "id": "563631fb-4e82-7b29-3e34-6800cb8f87ed",
  "detail-type": "Resource Provider Agent Upgrade Completed",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T03:31:21Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe6b89f9e020ada9959ad30"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe6b89f9e020ada9959ad30",
      "resourceProviderType": "ORACLEDB_SERVER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:ebde3e07-f1a7-4c0c-9a61-ebe19d56e6a1"
    },
    "data": {
      "agentVersionCurrent": "7.5.0.0_20261113_release",
      "agentVersionLatest": "7.5.0.0_20261113_release",
      "agentUpgradeStatusCode": "APPLIANCE_FAILED_UNKNOWN_RESOURCE",
      "agentUpgradeStatusMessage": "Root source was not found for agent upgrade"
    }
  }
}
```

### Resource Provider Agent Upgrade Failed
<a name="resource-provider-agent-upgrade-failed"></a>

```json
{
  "version": "0",
  "id": "6fc1d455-2778-ea9c-d94f-399a1ec07a14",
  "detail-type": "Resource Provider Agent Upgrade Failed",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-03T20:58:44Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:server-host/6aea48cf3348079925f590b23"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:server-host/6aea48cf3348079925f590b23",
      "resourceProviderType": "SERVER_HOST",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:4df0a01f-d777-403b-8d50-56981b7176c8"
    },
    "data": {
      "agentUpgradeStatusCode": "APPLIANCE_FAILED_UNKNOWN_RESOURCE",
      "agentUpgradeStatusMessage": "Root source was not found for agent upgrade",
      "agentVersionCurrent": "7.5.0.0_20261111_release",
      "agentVersionLatest": "7.5.0.0_20261113_release"
    }
  }
}
```

## Resource provider agent compliance events
<a name="aws-backup-external-events-agent-compliance"></a>

The following are example events.

### Resource Provider Agent Up To Date
<a name="resource-provider-agent-up-to-date"></a>

```json
{
  "version": "0",
  "id": "19be8829-7325-89ff-d2ad-52992c818dc5",
  "detail-type": "Resource Provider Agent Up To Date",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:05:31Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe91177d6e9bba88f66652e"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe91177d6e9bba88f66652e",
      "resourceProviderType": "ORACLEDB_SERVER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:d0bf474f-b4b5-4e17-9d4e-6c7206762fc4"
    },
    "data": {
      "agentVersionCurrent": "7.5.0.0_20261113_release",
      "agentVersionLatest": "7.5.0.0_20261113_release"
    }
  }
}
```

### Resource Provider Agent Non Compliant
<a name="resource-provider-agent-non-compliant"></a>

```json
{
  "version": "0",
  "id": "00000000-0000-0000-0000-123456789012",
  "detail-type": "Resource Provider Agent Non Compliant",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T06:05:31Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe91177d6e9bba88f66652e"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe91177d6e9bba88f66652e",
      "resourceProviderType": "ORACLEDB_SERVER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:d0bf474f-b4b5-4e17-9d4e-6c7206762fc4"
    },
    "data": {
      "agentVersionCurrent": "7.4.0.0_20260601_release",
      "agentVersionLatest": "7.5.0.0_20261113_release"
    }
  }
}
```

### Resource Provider Agent Upgrade Available
<a name="resource-provider-agent-upgrade-available"></a>

```json
{
  "version": "0",
  "id": "a75e3b94-f971-a4e0-8a14-0abb2dae6ece",
  "detail-type": "Resource Provider Agent Upgrade Available",
  "source": "aws.backup-external",
  "account": "123456789012",
  "time": "2026-11-19T03:25:38Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe6b89f9e020ada9959ad30"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "resourceProviderArn": "arn:aws:backup-external:us-east-1:123456789012:resource-provider:oracledb-server/6afe6b89f9e020ada9959ad30",
      "resourceProviderType": "ORACLEDB_SERVER",
      "applianceArn": "arn:aws:backup-external:us-east-1:123456789012:appliance:ebde3e07-f1a7-4c0c-9a61-ebe19d56e6a1"
    },
    "data": {
      "agentVersionCurrent": "7.5.0.0_20261111_release",
      "agentVersionLatest": "7.5.0.0_20261113_release"
    }
  }
}
```


**AWS Backup `aws.backup-external` events**  
<a name="aws-backup-external-events-table"></a>

- **Resource provider events**
  - **Event type:**
    - Resource Provider Syncing
    - Resource Provider Sync Completed
    - Resource Provider Sync Failed
    - Resource Provider Migrating
    - Resource Provider Migration Completed
    - Resource Provider Migration Failed
    - Resource Provider Deleting
    - Resource Provider Deletion Completed
    - Resource Provider Deletion Failed
  - **Event details:** + resources<br />+ detail: version metadata: resourceProviderArn, resourceProviderType, applianceArn data: statusMessage 

- **Resource target events**
  - **Event type:**
    - Resource Target Created
    - Resource Target Available
    - Resource Target Unavailable
    - Resource Target Deleting
    - Resource Target Deleted
    - Resource Target Migrating
    - Resource Target Not Found
  - **Event details:** + resources<br />+ detail: version metadata: resourceTargetArn, resourceTargetType, resourceProviderArn, resourceProviderType, applianceArn data: statusMessage (Resource Target Deleted also carries deleteInitiatedBy, which is either `API` or `SYNC_AUTO_PRUNE`) 

- **Resource provider agent upgrade events**
  - **Event type:**
    - Resource Provider Agent Upgrade Pending
    - Resource Provider Agent Upgrade Running
    - Resource Provider Agent Upgrade Completed
    - Resource Provider Agent Upgrade Failed
  - **Event details:** + resources<br />+ detail: version metadata: resourceProviderArn, resourceProviderType, applianceArn data: agentUpgradeStatusCode, agentUpgradeStatusMessage, agentVersionCurrent, agentVersionLatest 

- **Resource provider agent compliance events**
  - **Event type:**
    - Resource Provider Agent Up To Date
    - Resource Provider Agent Non Compliant
    - Resource Provider Agent Upgrade Available
  - **Event details:** + resources<br />+ detail: version metadata: resourceProviderArn, resourceProviderType, applianceArn data: agentVersionCurrent, agentVersionLatest 

