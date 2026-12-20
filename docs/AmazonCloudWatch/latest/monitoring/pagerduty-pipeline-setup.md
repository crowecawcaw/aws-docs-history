

# CloudWatch pipelines configuration for PagerDuty

Collects audit records, user inventories, service inventories, incidents, log entries, and alerts from PagerDuty using API token authentication.

## YAML configuration
<a name="pagerduty-yaml-configuration"></a>

Replace each `<<value>>` placeholder with your own value. The `<<...>>` markers must not appear in your final configuration.

```yaml
extension:
  aws:
    secrets:
      pagerduty:
        secret_id: <<arn:aws:secretsmanager:<region>:<account-id>:secret:<secret-name>>>
        region: <<region>>
        sts_role_arn: <<arn:aws:iam::<account-id>:role/<role-name>>>
pipeline:
  source:
    pagerduty:
      authentication:
        api_token: ${{aws_secrets:pagerduty:api_token}}
      range: PT1H
  processor:
    - ocsf:
        version: "1.5"
        mapping_version: 1.5.0
        schema:
          pagerduty: null
  sink:
    - cloudwatch_logs:
        log_group: <</aws/cloudwatch/pipelines/pagerduty>>
```

## AWS extension parameters
<a name="pagerduty-extension-parameters"></a>

The AWS extension configures AWS Secrets Manager access for securely retrieving credentials at runtime. Define a named secret block, such as `pagerduty`, with `secret_id` set to the ARN of your AWS Secrets Manager secret, `region` set to the AWS Region where the secret is stored, and `sts_role_arn` set to the IAM role ARN to assume when accessing the secret. Credentials are then referenced in the pipeline by using `${{aws_secrets:<name>:<key>}}`. For the complete configuration reference, see the [AWS Secrets Manager extension](pipeline-extensions.md#aws-secrets-manager-extension).

## Source parameters
<a name="pagerduty-source-parameters"></a>Parameters

`authentication.api_token` (required)  
The PagerDuty REST API v2 token. Store the value in AWS Secrets Manager and reference it using `${{aws_secrets:pagerduty:api_token}}`.

`range` (optional)  
Lookback duration for initial data collection, in ISO 8601 format. Applies to the time-filterable endpoints: audit records, incidents, and log entries. The minimum value is `PT1H`, the maximum value is `P31D`, and the default value is `P31D`.

**Note**  
The pipeline retrieves the `api_token` value from AWS Secrets Manager. You generate the API key in the PagerDuty console under **Integrations** > **API Access Keys**.

## Sink parameters
<a name="pagerduty-sink-parameters"></a>

The sink delivers processed events to a CloudWatch Logs log group. Set `log_group` to the name of your destination log group, for example, `/aws/cloudwatch/pipelines/pagerduty`. For complete configuration options, see the [CloudWatch Logs sink](pipeline-sinks.md#cloudwatch-logs-sink).

## Processor parameters
<a name="pagerduty-processor-parameters"></a>

The processor transforms ingested events into OCSF format using the `pagerduty` schema key. Set `schema.pagerduty` to `null`. The presence of the key activates the PagerDuty schema mapping. Set `version` to `"1.5"` and `mapping_version` to `1.5.0`. For the full parameter reference, see the [OCSF processor](parser-processors.md#ocsf-processor).

## Known platform limitations
<a name="pagerduty-limitations"></a>


| Limitation | Details | Impact | 
| --- | --- | --- | 
| Audit query window | The since and until parameters of the Audit Records API have a maximum range of 31 days. | Historical backfill for audit records is limited to the most recent 31 days. Older audit events can't be retrieved. | 
| API rate limits | PagerDuty enforces approximately 960 requests per minute for each authentication token. | High-volume tenants might experience throttling during the initial backfill. The pipeline automatically retries with exponential backoff. | 
| Snapshot-based users and services | The Users and Services endpoints return current-state inventories with no time-based filtering. | The full inventory is retrieved on each poll cycle rather than incremental changes. | 
| Alerts require parent incident IDs | The Alerts endpoint (GET /incidents/{id}/alerts) requires a parent incident ID. | Alerts can't be retrieved independently. The pipeline retrieves incidents first and then retrieves their associated alerts. | 

## Troubleshooting
<a name="pagerduty-troubleshooting"></a>


| Error | Likely cause | Resolution or connector behavior | 
| --- | --- | --- | 
| 401 Unauthorized | The API key is invalid or revoked. | Verify that the API key stored in AWS Secrets Manager is correct. If necessary, generate a new key in the PagerDuty console under Integrations > API Access Keys. | 
| 403 Forbidden | The API key lacks the required permissions or is not account-scoped. | Make sure that the key is an account-level, read-only API key, not a user-level token. | 
| 429 Too Many Requests | The REST API rate limit of approximately 960 requests per minute is exceeded. | The pipeline automatically backs off and retries with exponential backoff and jitter, using the ratelimit-reset header. No action is required. | 
| No data appears in the log group. | The resource policy is missing or incomplete. This happens when the pipeline was created through the CLI or API, or when you reuse a log group that already had a resource policy. | Delete and recreate the pipeline, and then immediately add the CloudWatch Logs resource policy. This failure can't occur when you use the console with a new log group, because the resource policy is created automatically in that case. | 
| Empty audit records responses | The backfill window exceeds the 31-day maximum, or no changes occurred in the specified time frame. | Verify that range doesn't exceed P31D. Confirm that administrative changes occurred in the PagerDuty account within the configured window. | 
| Missing alerts for incidents | The incidents have no associated alerts. | Not all incidents have alerts. Incidents created manually or through the API might not have alert objects. This is expected behavior. | 

### Large initial backfill takes extended time
<a name="pagerduty-troubleshooting-backfill"></a>
+ On the first run, the pipeline retrieves historical audit records, incidents, and log entries for the window that `range` configures, up to 31 days. For tenants with high incident volumes, the initial backfill can take longer because of API rate limits.
+ To reduce the initial backfill time, set a shorter `range` value, for example, `P5D`.

### User or service inventory data appears stale
<a name="pagerduty-troubleshooting-inventory"></a>
+ The Users and Services endpoints return current-state snapshots with no time-based filtering. They don't support incremental changes.
+ Inventory data refreshes on each poll cycle based on the current state of your PagerDuty account.

### Audit records are missing for some resource types
<a name="pagerduty-troubleshooting-audit-resource-types"></a>
+ The Audit Records API supports exactly six root resource types: `users`, `teams`, `services`, `escalation_policies`, `schedules`, and `ip_allow_lists`. Changes to other PagerDuty objects, such as integrations and response plays, are not captured in the audit trail.

### Log entries are not mapped to OCSF
<a name="pagerduty-troubleshooting-log-entries"></a>
+ Log entries, which form the incident activity timeline, are ingested and passed through in their original format without OCSF transformation. This is by design, because log entries represent operational timeline data that doesn't map cleanly to an OCSF event class.