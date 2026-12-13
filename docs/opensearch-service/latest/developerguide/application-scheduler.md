

# Scheduling jobs

Use the OpenSearch UI scheduler to run jobs on a recurring schedule, even when no one is signed in to the application. You can schedule the following jobs:
+ **Refresh index pattern fields** – Read the index mapping of a data source and update the index pattern's field list.
+ **Generate a report link** – Create a link that generates a saved report when someone opens it, and optionally send the link to a notification channel.

Jobs can run once, every few minutes, hourly, daily, weekly, or monthly. The shortest interval is one minute.

## Scheduled job runs
<a name="application-scheduler-how"></a>

You create an IAM role in the account that owns the OpenSearch UI application, and each job runs as that role. When a job runs, OpenSearch UI assumes the role and uses it for two things:

1. To open the application, which requires `opensearch:ApplicationAccessAll` on that application only.

1. To query the job's data source, which requires read access to one OpenSearch domain.

The domain must be one of the application's data sources. For more information, see [Managing data source associations and Virtual Private Cloud access permissions](application-data-sources-and-vpc.md).

The role's trust policy allows only the OpenSearch UI service principal to assume it, and only on behalf of your application. OpenSearch UI checks this when you create or resume a job.

To see your jobs, open the **Scheduler** page under **Management**. For each job in the workspace, the page shows the job's action, the role it runs as, its cadence, its state, the result and time of its last run, and its next run time. When a run succeeds, **Last run** shows **succeeded**, or **no changes** for an index pattern refresh that found nothing new. From this page you can pause, run, or delete a job and view its run history.

The following image shows the **Scheduler** page with two jobs. One generates a report link every 60 minutes, and its last run succeeded. The other refreshes an index pattern's fields every 3 minutes, and its last run found no changes. Both jobs are active and run as scheduler roles.

![Scheduler page in OpenSearch UI listing two scheduled jobs with their role, cadence, state, and run results.](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/images/application-scheduler-jobs.png)


**Note**  
Report links don't attach files. When you open a report link, OpenSearch UI generates the report with your own permissions.  
Notification channels deliver report messages as plain text, so links appear as full URLs.

## Creating scheduler roles
<a name="application-scheduler-role"></a>

Each scheduled job needs a role. You can have OpenSearch UI create one for you with AWS CloudFormation (CloudFormation), reuse a role from another job, or create the role yourself.

**To choose a role for a scheduled job**

1. Open the job's schedule panel, for example **Schedule a field refresh** on an index pattern, and go to **Run as**.

1. Choose one of the following options:
   + **Create a role for me** – Opens a CloudFormation quick-create stack with the required trust and permissions.
   + **Use a role this application already has** – Reuses a role from another scheduled job.
   + **Paste a role ARN** – Uses a role that you create in IAM yourself. For the policies, see [Creating roles manually](#application-scheduler-role-manual).

1. If you chose **Create a role for me**, sign in to the CloudFormation console with the account that owns the application, check the prefilled parameters, and create the stack. Creating the stack usually takes less than a minute.

1. Return to OpenSearch UI. It checks the role automatically, and you can choose **Check now** to check again. When the role is ready, save the schedule.

The following image shows **Create a role for me** while OpenSearch UI waits for the role.

![Run as section of the Schedule a field refresh panel, with Create a role for me selected and waiting for the role.](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/images/application-scheduler-run-as.png)


The CloudFormation stack opens with these parameters filled in: `ApplicationArn`, `ApplicationId`, `DomainAccountId`, `DomainName`, `DomainRegion`, and `RoleSuffix`. The following image shows the prefilled parameters.

![CloudFormation console quick-create page for the scheduler role, with its parameters prefilled.](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/images/application-scheduler-cfn-parameters.png)


If you created the role from an earlier version of the template, it doesn't include `OpenTheApplication`. Update the stack to the latest template, or add the statement yourself.

If the domain uses fine-grained access control, also map the role as described in [Fine-grained access control](#application-scheduler-fgac).

### Creating roles manually
<a name="application-scheduler-role-manual"></a>

Create the role yourself if your organization manages IAM roles through its own process instead of CloudFormation. Create it in the application's account with the following trust policy.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "application.opensearchservice.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:opensearch:{{region}}:{{account-id}}:application/{{application-id}}"
        }
      }
    }
  ]
}
```

Replace the following values:

{{region}}  
The Region of your OpenSearch UI application.

{{account-id}}  
The ID of the account that owns the application.

{{application-id}}  
The ID of your OpenSearch UI application.

Then attach the following permissions policy.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "QueryTheDatasource",
      "Effect": "Allow",
      "Action": ["es:ESHttpGet", "es:ESHttpPost", "es:ESHttpHead"],
      "Resource": "arn:aws:es:{{domain-region}}:{{domain-account-id}}:domain/{{domain-name}}/*"
    },
    {
      "Sid": "OpenTheApplication",
      "Effect": "Allow",
      "Action": "opensearch:ApplicationAccessAll",
      "Resource": "arn:aws:opensearch:{{region}}:{{account-id}}:application/{{application-id}}"
    }
  ]
}
```

Replace the following values:

{{domain-region}}  
The Region of the domain that the job reads. It can differ from the application's Region.

{{domain-account-id}}  
The ID of the account that owns the domain. It's usually the application's account.

{{domain-name}}  
The name of the domain that the job reads.

{{region}}, {{account-id}}, {{application-id}}  
The same values that you used in the trust policy.

### Fine-grained access control
<a name="application-scheduler-fgac"></a>

If the domain uses fine-grained access control, the role can't read anything until you map its ARN as a backend role of a role that can read the job's indexes, such as `readall`. You need security admin permissions on the domain, such as the `all_access` or `security_manager` role.

**To map the scheduler role**

1. Open OpenSearch Dashboards for the domain and sign in with your security admin user.

1. From the main menu, choose **Security**, **Roles**, and then **readall**, or another role that can read the job's indexes.

1. Choose **Mapped users**, **Manage mapping**.

1. Under **Backend roles**, enter the scheduler role's ARN. OpenSearch UI shows the ARN under **Run as**, and the CloudFormation stack lists it as the `RoleArn` output.

1. Choose **Map** and confirm that the role appears under **Mapped users**.

The mapping takes effect right away. If **Manage mapping** isn't available, or you get a permissions error, sign in with a user that has the `all_access` or `security_manager` role.

The following image shows the scheduler role mapped to `readall`.

![OpenSearch Dashboards readall role page, with the scheduler role ARN listed as a backend role on the Mapped users tab.](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/images/application-scheduler-fgac-readall.png)


To use the REST API instead, send the following request with your security admin credentials. The request adds the role without removing existing mappings.

```json
PATCH _plugins/_security/api/rolesmapping/readall
[
  { "op": "add", "path": "/backend_roles/-", "value": "{{scheduler-role-arn}}" }
]
```

Replace {{scheduler-role-arn}} with the ARN of the scheduler role. A successful request returns `200 OK`, and the change takes effect right away. If you get a `403` error, send the request with a user that has the `all_access` or `security_manager` role.

For more information, see [Mapping roles to users](fgac.md#fgac-mapping).

### Job permissions
<a name="application-scheduler-job-permissions"></a>

The role's IAM policy already lets it call the domain. If the domain uses fine-grained access control, also map the role to a role that has the following permissions.


| Job | Fine-grained access control permissions | 
| --- | --- | 
| Refresh index pattern fields | Read access to the index pattern's indexes, for example by mapping the role to readall. | 
| Generate a report link | Read access to the report's indexes.<br />If the job sends the link to a notification channel, also these cluster permissions:<br />+  `cluster:admin/opensearch/notifications/configs/get` – to find the channel. <br />+  `cluster:admin/opendistro/alerting/monitor/execute` – to send the message through the channel.  | 

To grant the cluster permissions, create a role with them, or use the predefined `notifications_read_access` and `alerting_full_access` roles. Then map the scheduler role to it the same way as `readall`. For more information, see [Configuring alerts in Amazon OpenSearch Service](alerting.md) and [Notifications](https://opensearch.org/docs/latest/observing-your-data/notifications/index/) in the OpenSearch documentation.

## Cross-account domains
<a name="application-scheduler-cross-account"></a>

The role must be in the application's account, but the domain it reads can be in another account or Region. In that case:

1. Create the role in the application's account. In the permissions policy, use the domain's account ID and Region in the domain ARN.

1. In the domain's account, add the role's ARN to the domain access policy. For more information, see [Resource-based policies](ac.md#ac-types-resource).

1. If the domain uses fine-grained access control, map the role's ARN as a backend role, for example to `readall`.

A role that you create in the domain's account can't run scheduled jobs for an application in a different account. For other cross-account data sources in OpenSearch UI, see [Cross-account data access to OpenSearch domains](application-cross-account-data-access-domains.md).

## Troubleshooting jobs
<a name="application-scheduler-troubleshooting"></a>

When you choose **Check now**, OpenSearch UI reports what the role is missing:


| Message | What to do | 
| --- | --- | 
| The role isn't in this application's account | Create the role in the account that owns the application. | 
| Scheduled runs can't reach this application with this role | Add opensearch:ApplicationAccessAll on this application, or update the role's stack to the latest template. | 
| The role can't read {{domain}} | Grant es:ESHttpGet, es:ESHttpPost, and es:ESHttpHead on the domain. For a domain in another account, also add the role to the domain access policy. | 
| Fine-grained access control refused the role | Map the role's ARN as a backend role of a role that can read the indexes. | 

If you just created the role, the first check might fail while IAM applies it. Check again after a minute.