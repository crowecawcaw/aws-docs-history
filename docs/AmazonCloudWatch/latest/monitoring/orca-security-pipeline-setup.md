

# CloudWatch pipelines configuration for Orca Security

Collects alerts, vulnerabilities, compliance findings, and audit events from Orca Security using API token authentication.

## YAML configuration
<a name="orca-security-yaml-configuration"></a>

Replace each `<<value>>` placeholder with your own value. The `<<...>>` markers must not appear in your final configuration.

```yaml
extension:
  aws:
    secrets:
      orca_security:
        secret_id: <<arn:aws:secretsmanager:<region>:<account-id>:secret:<secret-name>>>
        region: <<region>>
        sts_role_arn: <<arn:aws:iam::<account-id>:role/<role-name>>>
pipeline:
  source:
    orca_security:
      domain: <<app.us.orcasecurity.io>>
      authentication:
        api_token: ${{aws_secrets:orca_security:api_token}}
      range: P5D
  processor:
    - ocsf:
        version: "1.5"
        mapping_version: 1.5.0
        schema:
          orca_security: null
  sink:
    - cloudwatch_logs:
        log_group: <<orca-security-log-group>>
```

## AWS extension parameters
<a name="orca-security-extension-parameters"></a>

The AWS extension configures AWS Secrets Manager access for securely retrieving credentials at runtime. Define a named secret block, such as `orca_security`, with `secret_id` set to the ARN of your AWS Secrets Manager secret, `region` set to the AWS Region where the secret is stored, and `sts_role_arn` set to the IAM role ARN to assume when accessing the secret. Credentials are then referenced in the pipeline by using `${{aws_secrets:<name>:<key>}}`. For the complete configuration reference, see the [AWS Secrets Manager extension](pipeline-extensions.md#aws-secrets-manager-extension).

## Source parameters
<a name="orca-security-source-parameters"></a>Parameters

`domain` (required)  
The Orca Security API domain for your tenant region, without the `https://` scheme. This value determines which regional API endpoint the pipeline connects to. The API domain is different from the console URL that you sign in to. Use the value for your region from the following list:  
+ `app.us.orcasecurity.io` (US)
+ `app.eu.orcasecurity.io` (Europe)
+ `app.au.orcasecurity.io` (Australia)
+ `app.in.orcasecurity.io` (India)
+ `api.sa.orcasecurity.io` (Brazil)
+ `api.id.orcasecurity.io` (Indonesia)

`authentication.api_token` (required)  
The API token used for platform API authentication. Store the value in AWS Secrets Manager and reference it using `${{aws_secrets:orca_security:api_token}}`.

`range` (optional)  
Lookback duration for the initial data backfill of alerts, vulnerabilities, and audit events, in ISO 8601 format. The minimum value is `P1D`, the maximum value is `P30D`, and the default value is `P5D`.

**Note**  
The pipeline retrieves the `api_token` value from AWS Secrets Manager. You generate the API token in the Orca Security console under **Settings** > **Integrations** > **API**.

## Sink parameters
<a name="orca-security-sink-parameters"></a>

The sink delivers processed events to a CloudWatch Logs log group. Set `log_group` to the name of your destination log group, for example, `orca-security-log-group`. For complete configuration options, see the [CloudWatch Logs sink](pipeline-sinks.md#cloudwatch-logs-sink).

## Processor parameters
<a name="orca-security-processor-parameters"></a>

The processor transforms ingested events into OCSF format using the `orca_security` schema key. Set `schema.orca_security` to `null`. The presence of the key activates the Orca Security schema mapping. Set `version` to `"1.5"` and `mapping_version` to `1.5.0`. For the full parameter reference, see the [OCSF processor](parser-processors.md#ocsf-processor).

## Known platform limitations
<a name="orca-security-limitations"></a>


| Limitation | Details | Impact | 
| --- | --- | --- | 
| API rate limits | The Orca Security Serving Layer API, which serves alerts, vulnerabilities, and compliance data, allows 2 requests per second for each user and 100,000 requests per day for each organization. The Audit API falls under the default limit of 50 requests per second. | High-volume tenants might experience throttling during the initial backfill. On HTTP 429 responses, the pipeline automatically retries with exponential backoff. For more information, see [API Throttling](https://docs.orcasecurity.io/docs/api-throttling) on the Orca Security website. | 
| Delayed data availability for historical collection | The strict rate limits of the Serving Layer API throttle historical data ingestion. The delay depends on the dataset volume. | Large datasets require multiple paginated requests, which increases ingestion time. | 
| Snapshot-based compliance data | Compliance findings represent point-in-time posture evaluations with no time-based filtering. | The full compliance state is retrieved on each poll cycle rather than incremental changes. | 

## Troubleshooting
<a name="orca-security-troubleshooting"></a>


| Error | Likely cause | Resolution or connector behavior | 
| --- | --- | --- | 
| 401 Unauthorized | The API token is invalid or revoked. | Verify that the API token stored in AWS Secrets Manager is correct. If necessary, generate a new token in the Orca Security console. | 
| 403 Forbidden | The API token lacks the required permissions. | Make sure that the token was generated by a user with the Administrator role or with read permissions for Alerts, Assets, and Cloud Accounts. | 
| 429 Too Many Requests | The Serving Layer API rate limit of 2 requests per second is exceeded. | The pipeline automatically backs off and retries with exponential backoff and jitter. No action is required. | 
| No data appears in the log group. | The resource policy is missing or incomplete. This happens when the pipeline was created through the CLI or API, or when you reuse a log group that already had a resource policy. | Delete and recreate the pipeline, and then immediately add the CloudWatch Logs resource policy. This failure can't occur when you use the console with a new log group, because the resource policy is created automatically in that case. | 
| Empty responses for alerts | The filter criteria are too restrictive, or there is no matching data. | Verify that your Orca Security account has active alerts. Check that the configured range covers periods with alert activity. | 
| Incorrect region domain | The domain value doesn't match the tenant region. | Identify your Orca Security region from the console URL that you sign in to, and then set domain to the API domain for that region, as listed in [Source parameters](#orca-security-source-parameters). Don't copy the console URL itself, because the console and API use different hostnames. | 

### Large initial backfill takes extended time
<a name="orca-security-troubleshooting-backfill"></a>
+ On the first run, the pipeline retrieves historical data based on the configured `range` parameter. The default is 5 days, and you can configure up to 30 days. For tenants with high alert volumes, the initial backfill can take longer because of API rate limits.
+ To reduce the initial backfill time, set a shorter `range` value, for example, `P2D`.

### Compliance data appears stale
<a name="orca-security-troubleshooting-compliance"></a>
+ Compliance findings are snapshot-based and represent the posture at the time of the last Orca scan cycle. They don't support time-based incremental filtering.
+ Compliance data refreshes on each poll cycle based on the current state of your frameworks.

### Missing vulnerability details
<a name="orca-security-troubleshooting-vulnerabilities"></a>
+ Vulnerability findings use the VulnerabilityV2 model, which is separate from alerts. Make sure that your Orca Security license tier includes vulnerability scanning capabilities.