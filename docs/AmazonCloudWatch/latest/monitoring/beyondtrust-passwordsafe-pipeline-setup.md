

# CloudWatch pipelines configuration for BeyondTrust Password Safe

Collects privileged access management events from BeyondTrust Password Safe using OAuth 2.0 client credentials authentication.

You can create the pipeline in two ways:
+ **Using the CloudWatch console** – The wizard collects the base URL, client ID, and client secret and builds the pipeline configuration for you. No YAML is required.
+ **Using the AWS CLI or API** – Provide the following YAML configuration with the values that you gathered during source configuration.

The parameter descriptions apply to both methods.

## YAML configuration
<a name="beyondtrust-passwordsafe-yaml-configuration"></a>

Replace each `<<value>>` placeholder with your own value. The `<<...>>` markers must not appear in your final configuration.

```yaml
extension:
  aws:
    secrets:
      beyondtrust_passwordsafe:
        secret_id: <<arn:aws:secretsmanager:<region>:<account-id>:secret:<secret-name>>>
        region: <<region>>
        sts_role_arn: <<arn:aws:iam::<account-id>:role/<role-name>>>
pipeline:
  source:
    beyondtrust_passwordsafe:
      base_url: <<https://mycompany.ps.beyondtrustcloud.com>>
      authentication:
        oauth2:
          client_id: ${{aws_secrets:beyondtrust_passwordsafe:client_id}}
          client_secret: ${{aws_secrets:beyondtrust_passwordsafe:client_secret}}
      range: P30D
  processor:
    - ocsf:
        version: "1.5"
        mapping_version: 1.5.0
        schema:
          beyondtrust_passwordsafe: null
  sink:
    - cloudwatch_logs:
        log_group: <</aws/cloudwatch/pipelines/beyondtrust-passwordsafe>>
```

## AWS extension parameters
<a name="beyondtrust-passwordsafe-extension-parameters"></a>

The AWS extension configures AWS Secrets Manager access for securely retrieving credentials at runtime. Define a named secret block, such as `beyondtrust_passwordsafe`, with `secret_id` set to the ARN of your AWS Secrets Manager secret, `region` set to the AWS Region where the secret is stored, and `sts_role_arn` set to the IAM role ARN to assume when accessing the secret. Credentials are then referenced in the pipeline by using `${{aws_secrets:<name>:<key>}}`. For the complete configuration reference, see the [AWS Secrets Manager extension](pipeline-extensions.md#aws-secrets-manager-extension).

## Source parameters
<a name="beyondtrust-passwordsafe-source-parameters"></a>Parameters

`base_url` (required)  
The full URL of your BeyondTrust instance. Copy it from the browser address bar while you're signed in to the BeyondInsight console. Don't construct it manually, because the hostname can include additional segments, for example, `https://mycompany.ps.beyondtrustcloud.com`.

`authentication.oauth2.client_id` (required)  
The OAuth 2.0 client ID from the API registration. Store the value in AWS Secrets Manager and reference it using `${{aws_secrets:beyondtrust_passwordsafe:client_id}}`.

`authentication.oauth2.client_secret` (required)  
The OAuth 2.0 client secret from the API registration. Store the value in AWS Secrets Manager and reference it using `${{aws_secrets:beyondtrust_passwordsafe:client_secret}}`.

`range` (optional)  
Lookback duration for initial data collection, in ISO 8601 format. Applies to the time-filterable User Audits endpoint. The minimum value is `PT1H`, the maximum value is `P90D`, and the default value is `P30D`.

**Note**  
The pipeline retrieves the `client_id` and `client_secret` values from AWS Secrets Manager. You generate them in the BeyondInsight console under **Configuration** > **API Registrations**.

## Sink parameters
<a name="beyondtrust-passwordsafe-sink-parameters"></a>

The sink delivers processed events to a CloudWatch Logs log group. Set `log_group` to the name of your destination log group, for example, `/aws/cloudwatch/pipelines/beyondtrust-passwordsafe`. For complete configuration options, see the [CloudWatch Logs sink](pipeline-sinks.md#cloudwatch-logs-sink).

## Processor parameters
<a name="beyondtrust-passwordsafe-processor-parameters"></a>

The processor transforms ingested events into OCSF format using the `beyondtrust_passwordsafe` schema key. Set `schema.beyondtrust_passwordsafe` to `null`. The presence of the key activates the BeyondTrust Password Safe schema mapping. Set `version` to `"1.5"` and `mapping_version` to `1.5.0`. For the full parameter reference, see the [OCSF processor](parser-processors.md#ocsf-processor).

## Known platform limitations
<a name="beyondtrust-passwordsafe-limitations"></a>


| Limitation | Details | Impact | 
| --- | --- | --- | 
| API-only coverage | The REST API provides six event types. The Event Forwarder (TCP or UDP push) provides more than 60 audit categories, but this integration doesn't support it. | Some administrator audit events, such as policy changes, failed authentication, and approval workflows, are not available through the API. | 
| No time filter on inventory APIs | The Sessions, Managed Systems, Managed Accounts, Workgroup Assets, and Password Rules APIs return the current state without time-range filtering. | The full dataset is retrieved on each poll cycle, and the pipeline doesn't deduplicate it, so the same records appear in your log group on every cycle. Sessions, Managed Systems, Managed Accounts, and Workgroup Assets are polled once a day, and Password Rules once every 15 days. CloudWatch Logs ingestion cost for these endpoints scales with inventory size rather than event volume. | 
| API rate limits | BeyondTrust doesn't document its rate limits. The API returns HTTP 429 when it rate limits requests. | The pipeline automatically backs off and retries with exponential backoff. | 

## Troubleshooting
<a name="beyondtrust-passwordsafe-troubleshooting"></a>


| Error | Likely cause | Resolution or connector behavior | 
| --- | --- | --- | 
| 401 Unauthorized | The OAuth 2.0 credentials are invalid or expired. | Verify the client\_id and client\_secret stored in AWS Secrets Manager. If necessary, regenerate the API registration credentials. | 
| 403 Forbidden | The API registration has insufficient permissions. | Make sure that the API registration has read permissions for all required resources: Sessions, Managed Systems, Managed Accounts, User Audits, Workgroups, and Password Rules. | 
| 429 Too Many Requests | The API rate limit is exceeded. | The pipeline automatically backs off and retries with exponential backoff. | 
| No data appears in the log group. | The resource policy is missing or incomplete. This happens when the pipeline was created through the CLI or API, or when you reuse a log group that already had a resource policy. | Delete and recreate the pipeline, and then immediately add the CloudWatch Logs resource policy. This failure can't occur when you use the console with a new log group, because the resource policy is created automatically in that case. | 
| Connection timeout | The BeyondTrust instance URL isn't reachable from the public internet. | Verify that the base\_url is reachable from the public internet. The pipeline runs in an AWS-managed data plane and requires a publicly accessible endpoint. This integration doesn't support VPC attachment, private egress, VPN, or AWS PrivateLink. | 
| Incorrect base\_url format | The instance URL was constructed manually or is missing segments. | Copy your exact instance URL from the browser address bar while you're signed in to the BeyondInsight console. BeyondTrust cloud URLs can include additional segments, for example, https://mycompany.ps.beyondtrustcloud.com, that aren't apparent from the account name alone. | 

### No session data appears
<a name="beyondtrust-passwordsafe-troubleshooting-sessions"></a>
+ Verify that active privileged sessions exist in your BeyondTrust environment.
+ Check that the API registration has read access to the Sessions resource.

### User audit logs show stale data
<a name="beyondtrust-passwordsafe-troubleshooting-user-audits"></a>
+ The User Audit API filters on event time. Events are available in near real time after they occur.
+ Verify that the `range` parameter covers your desired lookback period.

### Workgroup assets return empty results
<a name="beyondtrust-passwordsafe-troubleshooting-workgroup-assets"></a>
+ The pipeline retrieves workgroup assets in two steps: first the workgroups, and then the assets for each workgroup.
+ Verify that workgroups with associated assets exist in your BeyondTrust environment.

### Password rules are not mapped to OCSF
<a name="beyondtrust-passwordsafe-troubleshooting-password-rules"></a>
+ Password rules are ingested and forwarded to the configured sink in their original format without OCSF transformation. This is by design, because password rules represent static policy configuration rather than discrete security events. The data is retained as-is for policy audit and compliance purposes.