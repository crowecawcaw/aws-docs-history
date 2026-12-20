

# Service roles

## How Deadline Cloud uses IAM service roles
<a name="how-deadline-cloud-manages-credentials"></a>

Deadline Cloud automatically assumes IAM roles and provides temporary credentials to workers, jobs, and the Deadline Cloud monitor. This approach eliminates manual credential management while maintaining security through role-based access control.

Four roles cover the lifecycle of work in a farm. On a customer-managed fleet, a new host starts with the *worker host role*, uses it to register as a worker, and trades it for *fleet role* credentials. On a service-managed fleet, the service performs that bootstrap for you, so only the other three roles apply. The worker uses the fleet role to receive work and report progress, and receives *queue role* credentials while it runs each job. People and tools get their credentials from the *monitor role* when they sign in to the Deadline Cloud monitor.


**Deadline Cloud service roles at a glance**  

| Role | Who uses its credentials | What it grants | Associated resource | 
| --- | --- | --- | --- | 
| [Worker host role](#customer-managed-fleet-host-role) | Customer-managed fleet hosts during startup | Register a new worker and assume the fleet role | The worker host, for example through an Amazon EC2 instance profile | 
| [Fleet role](#fleet-role) | Workers on the fleet | Receive work, report progress, and write worker logs to CloudWatch Logs | The fleet | 
| [Queue role](#queue-role) | Jobs while they run; monitor and CLI users working with job attachments and logs | Read and write the queue's job attachments bucket, read job logs, download third-party software, plus any permissions you add for your jobs | The queue | 
| [Monitor role](#monitor-role) | People signed in to the Deadline Cloud monitor, and the CLI and submitters through the profile it creates | Access to farm, fleet, queue, and job data based on each user's memberships and access level | The monitor | 

When you create monitors, fleets, and queues in the console, Deadline Cloud can create the fleet, queue, and monitor roles for you with the necessary permissions. You create the worker host role yourself when you set up a customer-managed fleet. Use the following sections to understand each role for troubleshooting, to create the roles yourself, or to extend them.

## Fleet role
<a name="fleet-role"></a>

Configure a fleet role to give Deadline Cloud workers the permissions they need to receive work and report progress on that work.

You usually do not have to configure this role yourself. This role can be created for you in the Deadline Cloud console to include the necessary permissions. Use the following guide to understand the specifics of this role for troubleshooting.

When creating or updating fleets programmatically, specify the fleet role ARN using the `CreateFleet` or `UpdateFleet` API operations.

### What the fleet role does
<a name="what-fleet-role-does"></a>

The fleet role provides workers with permissions to:
+ Receive new work and report progress on ongoing work to the Deadline Cloud service
+ Manage worker lifecycle and status
+ Record log events to Amazon CloudWatch Logs for the worker logs

### Set up the fleet role trust policy
<a name="fleet-role-trust-policy"></a>

Your fleet role must trust the Deadline Cloud service and be scoped to your specific farm.

As a best practice, the trust policy should include security conditions for Confused Deputy protection. To learn more about Confused Deputy protection, see [Confused Deputy](cross-service-confused-deputy-prevention.md) in the *Deadline Cloud User Guide*.
+ `aws:SourceAccount` ensures only resources from the same AWS account can assume this role.
+ `aws:SourceArn` restricts role assumption to a specific Deadline Cloud farm.

```
{
  "Version": "2012-10-17", 		 	 	 
  "Statement": [
    {
      "Sid": "AllowDeadlineCredentialsService",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Principal": {
        "Service": "credentials.deadline.amazonaws.com"
      },
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "{{YOUR_ACCOUNT_ID}}"
        },
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:deadline:{{REGION}}:{{YOUR_ACCOUNT_ID}}:farm/{{YOUR_FARM_ID}}"
        }
      }
    }
  ]
}
```

### Attach the Fleet role permissions
<a name="fleet-role-permissions"></a>

Every fleet role needs two policies: the `AWSDeadlineCloud-FleetWorker` managed policy for Deadline Cloud API operations, and a policy you create that grants access to the fleet's CloudWatch Logs log group. Workers can't start until the fleet role has both.

Attach the following AWS managed policy to your fleet role:

[AWSDeadlineCloud-FleetWorker](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSDeadlineCloud-FleetWorker.html)

This managed policy provides permissions for:
+ `deadline:AssumeFleetRoleForWorker` - Allows workers to refresh their credentials.
+ `deadline:UpdateWorker` - Allows workers to update their status (for example, to STOPPED when exiting).
+ `deadline:UpdateWorkerSchedule` - For obtaining work and reporting progress.
+ `deadline:BatchGetJobEntity` - For fetching job information.
+ `deadline:AssumeQueueRoleForWorker` - For accessing queue role credentials during job execution.

The managed policy doesn't include CloudWatch Logs permissions because they're scoped to the log groups in your farm. Add the following policy to your fleet role as well. When you create a fleet, Deadline Cloud creates a CloudWatch Logs log group for it. When a worker starts, Deadline Cloud uses the fleet role to create a log stream for that worker, so the `logs:CreateLogStream` statement uses the `aws:CalledVia` condition to allow the call only when it comes through the Deadline Cloud service. After the worker is running, it uses `logs:PutLogEvents` to send its log events directly to CloudWatch Logs, and the Deadline Cloud monitor uses `logs:GetLogEvents` to read them.

```
{
  "Version": "2012-10-17", 		 	 	 
  "Statement": [
    {
      "Sid": "CreateLogStream",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream"
      ],
      "Resource": "arn:aws:logs:{{REGION}}:{{YOUR_ACCOUNT_ID}}:log-group:/aws/deadline/{{YOUR_FARM_ID}}/*",
      "Condition": {
        "ForAnyValue:StringEquals": {
          "aws:CalledVia": [
            "deadline.amazonaws.com"
          ]
        }
      }
    },
    {
      "Sid": "ManageLogEvents",
      "Effect": "Allow",
      "Action": [
        "logs:PutLogEvents",
        "logs:GetLogEvents"
      ],
      "Resource": "arn:aws:logs:{{REGION}}:{{YOUR_ACCOUNT_ID}}:log-group:/aws/deadline/{{YOUR_FARM_ID}}/*"
    }
  ]
}
```

If the fleet role is missing `logs:CreateLogStream`, Deadline Cloud can't create the worker's log stream and the worker fails to start with an `AccessDeniedException`. On a service-managed fleet, the workers that Deadline Cloud launches can't start, so the fleet stays unhealthy until you add the permission.

### Add KMS permissions for encrypted farms
<a name="fleet-role-kms-permissions"></a>

If your farm was created using a KMS key, also add these permissions to your fleet role so the worker can access encrypted data in the farm.

The KMS permissions are only necessary if your farm has an associated KMS key. The `kms:ViaService` condition must use the format `deadline.{{{region}}}.amazonaws.com`.

```
{
  "Version": "2012-10-17", 		 	 	 
  "Statement": [
    {
      "Sid": "ManageKmsKey",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey",
        "kms:GenerateDataKey"
      ],
      "Resource": "{{YOUR_FARM_KMS_KEY_ARN}}",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "deadline.{{REGION}}.amazonaws.com"
        }
      }
    }
  ]
}
```

### Modifying the fleet role
<a name="modifying-fleet-role"></a>

Permissions for the fleet role are not customizable. The described permissions are always required and adding additional permissions has no effect.

## Worker host role
<a name="customer-managed-fleet-host-role"></a>

Set up a worker host role if you use customer-managed fleets on Amazon EC2 instances or on-premises hosts.

### What the worker host role does
<a name="what-workerhost-role-does"></a>

The worker host role (`WorkerHost`) bootstraps workers on customer-managed fleet hosts. It provides the minimal permissions needed for a host to:
+ Create a worker in Deadline Cloud
+ Assume the fleet role to fetch operational credentials
+ Tag workers with fleet tags (if tag propagation is enabled)

### Set up worker host role permissions
<a name="workerhost-role-permissions"></a>

Attach the following AWS managed policy to your worker host role:

[AWSDeadlineCloud-WorkerHost](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSDeadlineCloud-WorkerHost.html)

This managed policy provides permissions for:
+ `deadline:CreateWorker` - Allows the host to register a new worker.
+ `deadline:AssumeFleetRoleForWorker` - Allows the host to assume the fleet role.
+ `deadline:TagResource` - Allows tagging workers during creation (if enabled).
+ `deadline:ListTagsForResource` - Allows reading fleet tags for propagation.

### Understand the bootstrap process
<a name="bootstrap-process"></a>

The worker host role is only used during initial worker startup:

1. The worker agent starts on the host using worker host role credentials.

1. It invokes `deadline:CreateWorker` to register with Deadline Cloud.

1. It then invokes `deadline:AssumeFleetRoleForWorker` to fetch fleet role credentials.

1. From this point forward, the worker uses only fleet role credentials for all operations.

After the worker starts running, it no longer uses the worker host role. Service-managed fleets don't need this role because the service performs the bootstrap automatically.

## Queue role
<a name="queue-role"></a>

The queue role is assumed by the worker when processing a task. This role provides the permissions needed to complete the task.

When creating or updating queues programmatically, specify the queue role ARN using the `CreateQueue` or `UpdateQueue` API operations.

### Set up the queue role trust policy
<a name="queue-role-trust-policy"></a>

Your queue role must trust the Deadline Cloud service.

The trust policy names two service principals. Workers, the Deadline Cloud CLI, and Deadline Cloud monitor get queue role credentials through `credentials.deadline.amazonaws.com`. Deadline Cloud assumes the role as `deadline.amazonaws.com` when it copies job attachments between the farm's Region and a satellite Region, one of the additional Regions where a multi-Region fleet runs workers. A queue role that trusts only `credentials.deadline.amazonaws.com` works for single-Region fleets, but Deadline Cloud can't copy job attachments to or from satellite Regions with it.

As a best practice, the trust policy should include security conditions for Confused Deputy protection. To learn more about Confused Deputy protection, see [Confused Deputy](cross-service-confused-deputy-prevention.md) in the *Deadline Cloud User Guide*.
+ `aws:SourceAccount` ensures only resources from the same AWS account can assume this role.
+ `aws:SourceArn` restricts role assumption to a specific Deadline Cloud farm. For both service principals, the value is the farm's ARN, which contains the farm's Region. Copies to and from satellite Regions use the same farm ARN.

```
{
  "Version": "2012-10-17", 		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": [
          "credentials.deadline.amazonaws.com",
          "deadline.amazonaws.com"
        ]
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "{{YOUR_ACCOUNT_ID}}"
        },
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:deadline:us-west-2:123456789012:farm/{farm-id}"
        }        
      }
    }
  ]
}
```

### Understand queue role permissions
<a name="queue-role-permissions"></a>

The queue role doesn't use a single managed policy. Instead, when you configure your queue in the console, Deadline Cloud creates a custom policy for your queue based on your configuration. These are the default queue role permissions. When the console creates a new queue role for an existing queue, the new role has only these permissions.

This automatically created policy provides access to:

#### Job attachments
<a name="job-attachments-permissions"></a>

Read and write access to the queue's job attachments buckets for job input and output files. The policy lists the job attachments bucket and root folder for the queue's home Region. If the queue runs on a multi-Region fleet, the policy also lists the bucket and root folder for each satellite Region. For more information, see [Multi-Region fleets](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/smf-multi-region.html) in the *Deadline Cloud User Guide*.

```
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject", 
    "s3:ListBucket",
    "s3:GetBucketLocation"
  ],
  "Resource": [
    "arn:aws:s3:::{{YOUR_JOB_ATTACHMENTS_BUCKET}}",
    "arn:aws:s3:::{{YOUR_SATELLITE_REGION_BUCKET}}",
    "arn:aws:s3:::{{YOUR_JOB_ATTACHMENTS_BUCKET}}/{{YOUR_PREFIX}}/*",
    "arn:aws:s3:::{{YOUR_SATELLITE_REGION_BUCKET}}/{{YOUR_SATELLITE_REGION_PREFIX}}/*"
  ],
  "Condition": {
    "StringEquals": {
      "aws:ResourceAccount": "{{YOUR_ACCOUNT_ID}}"
    }
  }
}
```

Deadline Cloud uses the queue role to copy job attachment data between the Region buckets, and workers in each Region use it to read and write that Region's bucket. If the role can't access a Region's bucket, jobs can't run in that Region. If you use a queue role that you manage, add each satellite Region bucket and root folder to the role's policy when you add the bucket to the queue. The console shows the statement to add.

If a job attachments bucket uses server-side encryption with a customer managed KMS key (SSE-KMS), the queue role also needs `kms:Decrypt` and `kms:GenerateDataKey` on that bucket's key, through Amazon S3. With a multi-Region fleet, Deadline Cloud copies inputs from the home Region bucket to each satellite Region's bucket and copies outputs back, so the role reads and writes every bucket. Each Region's bucket has its own key ARN, so list each bucket's key. Buckets that use SSE-S3 or the AWS managed key `aws/s3` don't need this statement.

```json
{
  "Effect": "Allow",
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": [
    "arn:aws:kms:{{HOME_REGION}}:{{YOUR_ACCOUNT_ID}}:key/{{HOME_BUCKET_KEY_ID}}",
    "arn:aws:kms:{{SATELLITE_REGION}}:{{YOUR_ACCOUNT_ID}}:key/{{SATELLITE_REGION_BUCKET_KEY_ID}}"
  ],
  "Condition": {
    "StringLike": {
      "kms:ViaService": "s3.*.amazonaws.com"
    }
  }
}
```

If the key policy of a bucket's KMS key doesn't allow IAM policies to grant access to the key, also add the queue role to that key policy.

#### Job logs
<a name="job-logs-permissions"></a>

Read access to CloudWatch Logs for jobs in this queue. Each queue has its own log group and each session has its own log stream:

```
{
  "Effect": "Allow",
  "Action": [
    "logs:GetLogEvents"
  ],
  "Resource": "arn:aws:logs:{{REGION}}:{{YOUR_ACCOUNT_ID}}:log-group:/aws/deadline/{{YOUR_FARM_ID}}/*"
}
```

#### Third-party software
<a name="dcc-software-permissions"></a>

Access to download third-party software supported by Deadline Cloud (such as Maya, Blender, and others):

```
{
  "Effect": "Allow",
  "Action": [
    "s3:ListBucket",
    "s3:GetObject"
  ],
  "Resource": "*",
  "Condition": {
    "ArnLike": {
      "s3:DataAccessPointArn": "arn:aws:s3:*:*:accesspoint/deadline-software-*"
    },
    "StringEquals": {
      "s3:AccessPointNetworkOrigin": "VPC"
    }
  }
}
```

### Add permissions for your jobs
<a name="add-permissions-for-jobs"></a>

Add permissions to your queue role for AWS services that your jobs need to access. When writing OpenJobDescription step scripts, the AWS CLI and SDK will automatically use credentials from your queue role. Use this to access additional services needed to complete your job.

Example use cases include:
+  for fetching custom data
+ SSM permissions to tunnel to a custom license server
+ CloudWatch for emitting custom metrics
+ Deadline Cloud permission to create new jobs for dynamic workflows

### How queue role credentials are used
<a name="how-queue-role-credentials-used"></a>

Deadline Cloud provides queue role credentials to:
+ Workers during job execution
+ Users via Deadline Cloud CLI and monitor when interacting with job attachments and logs

Deadline Cloud creates separate CloudWatch Logs log groups for each queue. The Deadline Cloud CLI and monitor use the queue role (through `deadline:AssumeQueueRoleForRead`) to read job logs from the queue's log group. The Deadline Cloud CLI and monitor use the queue role (through `deadline:AssumeQueueRoleForUser`) to upload or download job attachments data.

## Monitor role
<a name="monitor-role"></a>

Configure a monitor role to give the Deadline Cloud monitor web and desktop applications access to your Deadline Cloud resources.

When creating or updating monitors programmatically, specify the monitor role ARN using the `CreateMonitor` or `UpdateMonitor` API operations.

### What the monitor role does
<a name="what-monitor-role-does"></a>

The monitor role enables Deadline Cloud monitor to provide end users with access to:
+ Basic functionality required for the Deadline Cloud Integrated Submitters, CLI and monitor
+ Custom functionality for end users

### Set up the monitor role trust policy
<a name="monitor-role-trust-policy"></a>

Your monitor role must trust the Deadline Cloud service.

As a best practice, the trust policy should include security conditions for Confused Deputy protection. To learn more about Confused Deputy protection, see [Confused Deputy](cross-service-confused-deputy-prevention.md) in the *Deadline Cloud User Guide*.

`aws:SourceAccount` ensures only resources from the same AWS account can assume this role.

```
{
  "Version": "2012-10-17", 		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "credentials.deadline.amazonaws.com"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "{{YOUR_ACCOUNT_ID}}"
        }
      }
    }
  ]
}
```

### Attach monitor role permissions
<a name="monitor-role-permissions"></a>

Attach all of the following AWS managed policies to your monitor role for basic operation:
+ [AWSDeadlineCloud-UserAccessFarms](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSDeadlineCloud-UserAccessFarms.html)
+ [AWSDeadlineCloud-UserAccessFleets](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSDeadlineCloud-UserAccessFleets.html)
+ [AWSDeadlineCloud-UserAccessJobs](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSDeadlineCloud-UserAccessJobs.html)
+ [AWSDeadlineCloud-UserAccessQueues](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSDeadlineCloud-UserAccessQueues.html)

### How the monitor role works
<a name="how-monitor-role-works"></a>

When using the Deadline Cloud monitor, a service user signs in using AWS IAM Identity Center (IAM Identity Center), and the monitor role is assumed. The assumed role credentials are used by the monitor application to display the monitor UI, including the list of farms, fleets, queues, and other information.

When using the Deadline Cloud monitor desktop application, these credentials are additionally made available on the workstation using a named AWS credential profile corresponding to the profile name provided by the end user. Learn more about named profiles in the [AWS SDK and Tools reference guide](https://docs.aws.amazon.com/sdkref/latest/guide/file-format.html).

This named profile is how the Deadline CLI and submitters access Deadline Cloud resources.

### Customizing the monitor role for advanced use cases
<a name="customizing-monitor-role"></a>

You can customize the monitor role to modify what users can do at each access level (Viewer, Contributor, Manager, Owner) or to add permissions for advanced workflows.

#### Customizing access level permissions
<a name="customizing-access-levels"></a>

The four AWS managed policies attached to the monitor role control what each access level can do. You can add custom policies to the monitor role to grant or restrict permissions for specific access levels using the `deadline:MembershipLevel` condition key.

For example, to allow Contributors to update and cancel jobs (which is normally restricted to Managers and Owners), add a policy like the following:

```
{
  "Version": "2012-10-17", 		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "deadline:UpdateJob",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "deadline:MembershipLevel": "CONTRIBUTOR"
        }
      }
    }
  ]
}
```

With this policy, Contributors can update and cancel jobs in addition to submitting them.

#### Adding permissions for advanced workflows
<a name="adding-monitor-permissions"></a>

You can add custom IAM policies to the monitor role to grant additional permissions to all monitor users. Custom policies are useful for advanced scripting workflows where users need access to AWS services beyond the standard Deadline Cloud functionality.

Follow these guidelines when modifying your monitor role:
+ Don't remove any of the managed policies. Removing these policies breaks monitor functionality.

### How Deadline Cloud monitor uses monitor role credentials
<a name="how-monitor-uses-credentials"></a>

Deadline Cloud monitor automatically obtains monitor role credentials when you authenticate. These temporary credentials last for 15 minutes and automatically refresh as long as you are signed in to IAM Identity Center. This capability enables the desktop application to provide monitoring capabilities beyond what's available in a standard web browser.

When you log in with Deadline Cloud monitor, it automatically creates a profile that you can use with the AWS CLI or any other AWS tool. This profile uses the monitor role credentials, giving you programmatic access to AWS services based on the permissions in your monitor role.

Deadline Cloud submitters work the same way - they use the profile created by Deadline Cloud monitor to access AWS services with the appropriate role permissions.

## Advanced customization of Deadline Cloud roles
<a name="advanced-customization"></a>

You can extend Deadline Cloud roles with additional permissions to enable advanced use cases beyond basic rendering workflows. This approach uses the access management system in Deadline Cloud to control access to additional AWS services based on queue membership.

### Team collaboration with AWS CodeCommit
<a name="codecommit-collaboration"></a>

Add AWS CodeCommit permissions to your Queue role to enable team collaboration on project repositories. This approach uses the access management system in Deadline Cloud for additional use cases. Only users with access to the specific queue receive these AWS CodeCommit permissions, so you can manage per-project repository access through Deadline Cloud queue membership.

Repository access through queue membership is useful when artists need to access project-specific assets, scripts, or configuration files stored in AWS CodeCommit repositories as part of their rendering workflow.

#### Add AWS CodeCommit permissions to queue role
<a name="add-codecommit-permissions-advanced"></a>

Add the following permissions to your queue role to enable AWS CodeCommit access:

```
{
  "Effect": "Allow",
  "Action": [
    "codecommit:GitPull",
    "codecommit:GitPush",
    "codecommit:GetRepository",
    "codecommit:ListRepositories"
  ],
  "Resource": "arn:aws:codecommit:{{REGION}}:{{YOUR_ACCOUNT_ID}}:{{PROJECT_REPOSITORY}}"
}
```

#### Set up credential provider on artist workstations
<a name="setup-credential-provider-advanced"></a>

Configure each artist workstation to use Deadline Cloud queue credentials for AWS CodeCommit access. This setup is done once per workstation.

**To configure the credential provider**

1. Add a credential provider profile to your AWS config file (`~/.aws/config`):

   ```
   [profile queue-codecommit]
   credential_process = deadline queue export-credentials --farm-id {{farm-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX}} --queue-id {{queue-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX}}
   ```

1. Configure Git to use this profile for AWS CodeCommit repositories:

   ```
   git config --global credential.https://git-codecommit.{{REGION}}.amazonaws.com.helper '!aws codecommit credential-helper --profile queue-codecommit $@'
   git config --global credential.https://git-codecommit.{{REGION}}.amazonaws.com.UseHttpPath true
   ```

Replace {{farm-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX}} and {{queue-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX}} with your actual farm and queue IDs. Replace {{REGION}} with your AWS region (for example, `us-west-2`).

#### Using AWS CodeCommit with queue credentials
<a name="using-codecommit-with-queue-credentials-advanced"></a>

Once configured, Git operations will automatically use the queue role credentials when accessing AWS CodeCommit repositories. The `deadline queue export-credentials` command returns temporary credentials that look like this:

```
{
  "Version": 1,
  "AccessKeyId": "ASIA...",
  "SecretAccessKey": "...",
  "SessionToken": "...",
  "Expiration": "2025-11-10T23:02:23+00:00"
}
```

Deadline Cloud automatically refreshes these credentials as needed, and your Git operations work without additional configuration:

```
git clone https://git-codecommit.{{REGION}}.amazonaws.com/v1/repos/{{PROJECT_REPOSITORY}}
git pull
git push
```

Artists can now access project repositories using their queue permissions without needing separate AWS CodeCommit credentials. Only users with access to the specific queue will be able to access the associated repository, so you can control repository access through queue membership in Deadline Cloud.