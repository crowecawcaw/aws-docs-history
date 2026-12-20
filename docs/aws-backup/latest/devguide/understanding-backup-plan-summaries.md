

# Backup plan summaries

The backup plan summary in AWS Backup provides a comprehensive view of your backup plan configuration to help you validate that your backup strategy meets your requirements. The summary includes two key components that address common customer challenges when managing complex backup configurations across multiple AWS services.

## Summary components
<a name="backup-plan-summary-components"></a>

Each backup plan summary contains the following information:
+ Next 10 scheduled backup runs – Shows when your backup rules will execute, including merged rules and proper time zone handling.
+ Feature compatibility notes – Information about which services support point-in-time recovery (PITR) and cold tier storage if these are part of your backup plan rule.

## Scheduled backup runs preview
<a name="scheduled-backup-runs-preview"></a>

The scheduled runs preview shows up to 10 future backup executions based on your backup plan rules. This preview helps you understand when backups will occur and how multiple rules interact with each other.

### How multiple rules are merged
<a name="rule-merging-logic"></a>

When you have multiple backup rules in a plan, AWS Backup applies merging logic to determine the final backup behavior:
+ **Overlapping backup windows** – It is best practice not to have two rules with conflicting rules. When two rules would execute at the same time, AWS Backup selects one.
+ **PITR and snapshot combinations** – PITR applies to supported resources, whereas snapshots apply to all resources in the selection
+ **Multiple time zones** – Each rule respects its configured time zone for execution scheduling
+ **Cross-Region copy actions** – The summary preserves copy actions and displays them with their destination information. Note that if a copy rule is attached to a conflicting schedule rule, the copy rule runs only if the schedule rule has run.

**Example Rule merging example**  
Consider a backup plan with two rules:  
+ Rule 1: Daily snapshot at 08:00 PDT, 35-day retention
+ Rule 2: Weekly snapshot at 08:00 PDT, 90-day retention
When both rules would execute on the same day (such as Sunday), the preview shows Rule 2 because it has longer retention (90 days compared with 35 days).

### Execution types
<a name="execution-types"></a>

The scheduled runs preview displays different execution types based on your rule configuration:
+ `CONTINUOUS` – Continuous backups for supported services
+ `SNAPSHOTS` – Snapshot (periodic) backups for all resources in the selection
+ `CONTINUOUS_AND_SNAPSHOTS` – Point-in-time-restore (PITR) for resource types which support it; snapshot (periodic) for all other resource types.

## Feature compatibility validation
<a name="feature-compatibility-validation"></a>

The summary includes compatibility reminders to help you understand which AWS services support advanced backup features. This prevents configuration errors and unexpected costs.

### Point-in-time recovery support
<a name="pitr-compatibility"></a>

When you enable continuous backups in a rule, the summary reminds you that PITR is only supported for:
+ Aurora databases
+ Amazon RDS databases
+ SAP HANA databases
+ Amazon S3 buckets
+ SQL Server databases
+ Oracle databases

### Cold tier storage support
<a name="cold-tier-compatibility"></a>

When you configure cold tier transitions, the summary shows which services support this feature:
+ Amazon DynamoDB tables
+ Amazon Elastic File System file systems
+ SAP HANA databases
+ Amazon Timestream databases
+ VMware virtual machines (Backup Gateway)
+ VMware virtual machines (backup appliance)
+ network-attached storage (NAS) file shares
+ SQL Server databases
+ Oracle databases
+ Linux and Windows servers

## Accessing backup plan summaries
<a name="accessing-backup-plan-summaries"></a>

You can view backup plan summaries in the AWS Backup console after creating or updating a backup plan. The summary appears on the plan details page and provides immediate feedback about your configuration.

**To view a backup plan summary (console)**

1. Open the AWS Backup console at [https://console.aws.amazon.com/backup/](https://console.aws.amazon.com/backup/).

1. In the navigation pane, choose **Backup plans**.

1. Choose the backup plan you want to review.

1. Expand the backup plan summary on the plan details page to see scheduled runs and compatibility notes.

**To retrieve backup plan information (AWS CLI)**
+ Run the following command, replacing {{backup-plan-id}} with the ID of your backup plan:

  ```
  aws backup get-backup-plan --backup-plan-id {{backup-plan-id}}
  ```