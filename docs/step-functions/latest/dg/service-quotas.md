

# Step Functions service quotas

AWS Step Functions provide default service quotas for state machine parameters, such as the number of API actions during a time period or the number of state machines that you can define. Quotas are designed to prevent misconfigured state machine from consuming all of the resources of the system, although many do not have hard limits. 

To request a service quota increase, you can do one of the following:
+ Use the Service Quotas console at [https://console.aws.amazon.com/servicequotas/home](https://console.aws.amazon.com/servicequotas/home). For information about requesting a quota increase using the Service Quotas console, see [Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) in the *Service Quotas User Guide*.
+ Use the **Support Center** page in the AWS Management Console to request a quota increase for resources provided by AWS Step Functions on a per-Region basis. For more information, see [AWS service quotas](https://docs.aws.amazon.com/general/latest/gr/aws_service_limits.html) in the *AWS General Reference*.

**Important**  
New AWS accounts have reduced state transition quotas. AWS raises these quotas automatically based on your usage.

**Note**  
If a particular stage of your state machine execution or activity execution takes too long, you can configure a state machine timeout to cause a timeout event.

**Topics**
+ [General quotas](#service-limits-general)
+ [Quotas related to accounts](#service-limits-accounts)
+ [Quotas related to HTTP Task](#service-limits-http-task)
+ [Quotas related to state throttling](#service-limits-api-state-throttling)
+ [Quotas related to API action throttling](#service-limits-api-action-throttling-general)
+ [Quotas related to state machine executions](#service-limits-state-machine-executions)
+ [Quotas related to task executions](#service-limits-task-executions)
+ [Quotas related to versions and aliases](#quotas-versions-aliases)
+ [Restrictions related to tagging](#sfn-limits-tagging)

## General quotas
<a name="service-limits-general"></a>

Names of state machines, executions, and activity tasks must not exceed 80 characters in length. These names must be unique for your account and AWS Region, and must not contain any of the following:
+ Whitespace
+ Wildcard characters (`? *`)
+ Bracket characters (`< > { } [ ]`)
+ Special characters (`" # % \ ^ | ~ ` $ & , ; : /`)
+ Control characters (`\\u0000` - `\\u001f` or `\\u007f` - `\\u009f`).

Step Functions accepts names for state machines, executions, activities, and labels that contain non-ASCII characters. Because such characters will prevent Amazon CloudWatch from logging data, we recommend using only ASCII characters so you can track Step Functions metrics.

## Quotas related to accounts
<a name="service-limits-accounts"></a>


<table>
<thead>
  <tr><th>Resource</th><th>Default quota</th><th>Can be increased to</th></tr>
</thead>
<tbody>
  <tr><td>Maximum number of registered state machines</td><td>100,000</td><td>150,000</td></tr>
  <tr><td>Maximum number of registered activities</td><td>100,000</td><td>150,000</td></tr>
  <tr><td>Maximum size of state machine definition</td><td>1 MB</td><td>Hard quota</td></tr>
  <tr><td>Maximum request size</td><td>1 MB per request. This is the total data size per Step Functions API request, including the request header and all other associated request data. </td><td>Hard quota</td></tr>
  <tr><td>Maximum open executions per account</td><td>1,000,000 executions for each AWS account in each AWS Region. Exceeding this limit will cause an <code>ExecutionLimitExceeded</code> error. This doesn't apply to Express Workflows.</td><td><i>Millions</i></td></tr>
  <tr><td>Maximum number of open Map Runs</td><td>1000<br />This quota applies to <a href="state-map-distributed.md">*Distributed Map state*</a>.<br />An open <a href="concepts-examine-map-run.md">Map Run</a> has started, but hasn't yet completed. Backlogged Map Runs wait at the <a href="https://docs.aws.amazon.com/step-functions/latest/apireference/API_MapRunStartedEventDetails.html">MapRunStarted</a> event until the total number of open Map Runs is less than the quota.</td><td>Hard quota</td></tr>
  <tr><td>Maximum <a href="redrive-map-run.md">redrives</a> of a Map Run.</td><td>1000<br />This quota applies to <i>Distributed Map state</i>.</td><td>Hard quota</td></tr>
  <tr><td>Maximum number of parallel child executions within a single Map Run</td><td>10,000<br />Step Functions dispatches express executions at up to 1,000 TPS and standard executions at up to 100 TPS.</td><td>Hard quota</td></tr>
</tbody>
</table>


## Quotas related to HTTP Task
<a name="service-limits-http-task"></a>

HTTP Tasks are throttled using a token bucket scheme to maintain the Step Functions service bandwidth.


| Resource | Bucket size | Refill rate per second | 
| --- | --- | --- | 
| [HTTP Task](call-https-apis.md) | 300 | 300 | 


| Resource | Default quota | 
| --- | --- | 
| HTTP Task duration — time to send an HTTP request and receive a response | 60 seconds (Hard quota) | 

## Quotas related to state throttling
<a name="service-limits-api-state-throttling"></a>

Step Functions state transitions are throttled using a token bucket scheme to maintain service bandwidth. Standard Workflows and Express Workflows have different state transition throttling. Standard Workflows quotas are soft quotas and can be increased.

**Note**  
Throttling on the `StateTransition` service metric is reported as `ExecutionThrottled` in Amazon CloudWatch. For more information, see the [`ExecutionThrottled` CloudWatch metric](procedure-cw-metrics.md#cloudwatch-step-functions-execution-metrics).


<table>
<thead>
  <tr><th><b> </b></th><th colspan="2"><b>Standard</b></th><th colspan="2"><b>Express</b></th></tr>
  <tr><th>Service metric</th><th>Bucket size</th><th>Refill rate per second </th><th>Bucket size</th><th>Refill rate per second </th></tr>
</thead>
<tbody>
  <tr><td><code>StateTransition</code> — <i> US East (N. Virginia), US West (Oregon), and Europe (Ireland)</i></td><td>5,000</td><td>5,000</td><td>Unlimited</td><td>Unlimited</td></tr>
  <tr><td><code>StateTransition</code> — <i>All other regions</i></td><td>800</td><td>800</td><td>Unlimited</td><td>Unlimited</td></tr>
</tbody>
</table>


## Quotas related to API action throttling
<a name="service-limits-api-action-throttling-general"></a>

Some Step Functions API actions are throttled using a token bucket scheme to maintain service bandwidth. The following are soft quotas and can be increased.

**Note**  
Throttling quotas are per account, per AWS Region.  
AWS Step Functions may increase both the bucket size and refill rate at any time.


<table>
<thead>
  <tr><th><b> </b></th><th colspan="2"><b>Standard</b></th><th colspan="2"><b>Express</b></th></tr>
  <tr><th>API name</th><th>Bucket size</th><th>Refill rate per second</th><th>Bucket size</th><th>Refill rate per second</th></tr>
</thead>
<tbody>
  <tr><td><code>StartExecution</code> — <i>US East (N. Virginia), US West (Oregon), and Europe (Ireland)</i></td><td>1,300</td><td>300</td><td>6,000</td><td>6,000</td></tr>
  <tr><td><code>StartExecution</code> — <i>All other regions</i></td><td>800</td><td>150</td><td>6,000</td><td>6,000</td></tr>
</tbody>
</table>


### Other quotas
<a name="service-limits-large-regions"></a>

The following are soft quotas and can be increased.


<table>
<thead>
  <tr><th><b> </b></th><th colspan="2"><b>US East (N. Virginia), US West (Oregon), and Europe (Ireland)</b></th><th colspan="2"><b>All other regions</b></th></tr>
  <tr><th>API name</th><th>Bucket size</th><th>Refill rate per second</th><th>Bucket size</th><th>Refill rate per second</th></tr>
</thead>
<tbody>
  <tr><td><code>CreateActivity</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>CreateStateMachine</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>CreateStateMachineAlias</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>DeleteActivity</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>DeleteStateMachine</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>DeleteStateMachineAlias</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>DeleteStateMachineVersion</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>DescribeActivity</code></td><td>200</td><td>1</td><td>200</td><td>1</td></tr>
  <tr><td><code>DescribeExecution</code></td><td>300</td><td>15</td><td>250</td><td>10</td></tr>
  <tr><td><code>DescribeMapRun</code></td><td>200</td><td>1</td><td>200</td><td>1</td></tr>
  <tr><td><code>DescribeStateMachine</code></td><td>200</td><td>20</td><td>200</td><td>20</td></tr>
  <tr><td><code>DescribeStateMachineAlias</code></td><td>200</td><td>1</td><td>200</td><td>1</td></tr>
  <tr><td><code>DescribeStateMachineForExecution</code></td><td>200</td><td>1</td><td>200</td><td>1</td></tr>
  <tr><td><code>GetActivityTask</code></td><td>3,000</td><td>500</td><td>1,500</td><td>300</td></tr>
  <tr><td><code>GetExecutionHistory</code></td><td>400</td><td>20</td><td>400</td><td>20</td></tr>
  <tr><td><code>ListActivities</code></td><td>100</td><td>10</td><td>100</td><td>5</td></tr>
  <tr><td><code>ListExecutions</code></td><td>200</td><td>5</td><td>100</td><td>2</td></tr>
  <tr><td><code>ListMapRuns</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>ListStateMachineAliases</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>ListStateMachines</code></td><td>100</td><td>5</td><td>100</td><td>5</td></tr>
  <tr><td><code>ListStateMachineVersions</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>ListTagsForResource</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>PublishStateMachineVersion</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>RedriveExecution</code></td><td>1,300</td><td>300</td><td>800</td><td>150</td></tr>
  <tr><td><code>SendTaskFailure</code></td><td>3,000</td><td>500</td><td>1,500</td><td>300</td></tr>
  <tr><td><code>SendTaskHeartbeat</code></td><td>3,000</td><td>500</td><td>1,500</td><td>300</td></tr>
  <tr><td><code>SendTaskSuccess</code></td><td>3,000</td><td>500</td><td>1,500</td><td>300</td></tr>
  <tr><td>StartSyncExecution</td><td colspan="4">Synchronous Express execution API calls don't contribute to existing account capacity limits. Step Functions provides capacity on demand and automatically scales with sustained workload. Surges in workload may be throttled until capacity is available.<br />If you experience throttling, try again after some time. For information about Synchronous Express workflows, see <a href="choosing-workflow-type.md#concepts-express-synchronous">Synchronous and Asynchronous Express Workflows in Step Functions</a>.</td></tr>
  <tr><td><code>StopExecution</code></td><td>1,000</td><td>200</td><td>500</td><td>25</td></tr>
  <tr><td><code>TagResource</code></td><td>200</td><td>1</td><td>200</td><td>1</td></tr>
  <tr><td><code>TestState</code></td><td>50</td><td>10</td><td>50</td><td>10</td></tr>
  <tr><td><code>UntagResource</code></td><td>200</td><td>1</td><td>200</td><td>1</td></tr>
  <tr><td><code>UpdateMapRun</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>UpdateStateMachine</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>UpdateStateMachineAlias</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
  <tr><td><code>ValidateStateMachineDefinition</code></td><td>100</td><td>1</td><td>100</td><td>1</td></tr>
</tbody>
</table>


## Quotas related to state machine executions
<a name="service-limits-state-machine-executions"></a>

The following table describes quotas related to state machine executions. State machine execution quotas are hard quotas that can't be changed, except for the *Execution history retention time* quota.


| Quota | Standard | Express | 
| --- | --- | --- | 
| Maximum execution time | 1 year. If an execution runs for more than the 1-year maximum, it will fail with a `States.Timeout` error and emit a `ExecutionsTimedOut` CloudWatch metric. | 5 minutes. If an execution runs for more than the 5-minute maximum, it will fail with a `States.Timeout` error and emit a `ExecutionsTimedOut` CloudWatch metric. | 
| Maximum execution history size | 25,000 events in a single state machine execution history. If the execution history reaches this quota, the execution will fail. To avoid this, see [Starting new executions to avoid reaching the history quota in Step Functions](sfn-best-practices.md#bp-history-limit). | Unlimited. | 
| Maximum execution idle time | 1 year<br />Constrained by maximum execution time. | 5 minutes<br />Constrained by maximum execution time. | 
| Execution history retention time | 90 days after an execution is closed. After this time, you can no longer retrieve or view the execution history. There is no further quota for the number of closed executions that Step Functions retains.<br />To meet compliance, organizational, or regulatory requirements, you can reduce the execution history retention period to 30 days by sending a quota request. To do this, use the AWS Support Center Console and create a new case.<br />The change to reduce the retention period to 30 days applies per account per Region. To reduce retention across multiple Regions or accounts, submit a separate request for each account-Region combination. | To see execution history, Amazon CloudWatch Logs logging must be configured. For more information, see [Using CloudWatch Logs to log execution history in Step Functions](cw-logs.md). | 
| Execution redrivable period | 14 days<br />Hard quota applies to [*Distributed Map state*](state-map-distributed.md).<br />Redrivable period refers to the time during which you can [redrive](redrive-executions.md) a given [Standard Workflow](choosing-workflow-type.md) execution. This period starts from the day a state machine completes its execution. | Redrive is not supported for Express workflows. | 

## Quotas related to task executions
<a name="service-limits-task-executions"></a>

The following table describes quotas related to task executions. These are all **hard quotas** that cannot be changed.


| Quota | Standard | Express | 
| --- | --- | --- | 
| Maximum task execution time | 1 year — Constrained by maximum execution time. | 5 minutes — Constrained by maximum execution time. | 
| Maximum time Step Functions keeps a task in the queue | 1 year — Constrained by maximum execution time. | 5 minutes — Constrained by maximum execution time. | 
| Maximum input or output size for a task, state, or execution | 256 KiB of data as a UTF-8 encoded string. This quota affects tasks (activity, Lambda function, or integrated service), state or execution output, and input data when scheduling a task, entering a state, or starting an execution. | 256 KiB of data as a UTF-8 encoded string. This quota affects tasks (activity, Lambda function, or integrated service), state or execution output, and input data when scheduling a task, entering a state, or starting an execution. | 

## Quotas related to versions and aliases
<a name="quotas-versions-aliases"></a>


| Resource | Default quota | 
| --- | --- | 
| Maximum number of published state machine versions | 1000 per state machine | 
| Maximum number of state machine aliases | 100 per state machine | 

To request an increase to soft limits for published state machine versions and aliases, use the **Support Center** page in the [AWS Management Console](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html). 

## Restrictions related to tagging
<a name="sfn-limits-tagging"></a>

The following tagging restrictions can **not** be modified or increased.
+ **Prefix restriction** — Do not use the `aws:` prefix in your tag names or values because it is reserved for AWS use only. You cannot edit or delete tag names or values with an `aws:` prefix. Tags with the `aws:` prefix do not count against your tags per resource quota.
+ **Character restrictions** — Tags may only contain Unicode letters, digits, whitespace, or the following symbols: `_ . : / = + - @`


| Restriction | Description | 
| --- | --- | 
| Maximum number of tags per resource | 50 | 
| Maximum key length | 128 Unicode characters in UTF-8 | 
| Maximum value length | 256 Unicode characters in UTF-8 | 