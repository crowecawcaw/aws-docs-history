

# Source configuration for PagerDuty

## Supported API and platform versions
<a name="pagerduty-supported-versions"></a>


| Component | Version | Notes | 
| --- | --- | --- | 
| REST API | v2 | Base URL: https://api.pagerduty.com | 
| Audit Records API | v2 | Endpoint: GET /audit/records | 
| OCSF Schema | v1.5.0 | Open Cybersecurity Schema Framework mapping | 

## Prerequisites
<a name="pagerduty-prerequisites"></a>

Before you begin, make sure you have the following:
+ An active PagerDuty account with API access enabled.
+ A PagerDuty user with permissions to generate API keys, typically an Account Owner or Admin role.
+ A read-only, account-scoped API key. This key is sufficient for all of the data that the pipeline collects.
+ An AWS account with permissions to create and manage CloudWatch pipelines. For more information, see [API caller permissions](pipeline-iam-reference.md#api-caller-permissions).
+ An AWS account with [permissions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access.html#reference_iam-permissions) to create, retrieve, and update secrets in AWS Secrets Manager.
+ An AWS account with permissions to create and manage CloudWatch Logs log groups. For more information, see [CloudWatch Logs API operations and required permissions for actions](permissions-reference-cw.md#cwl-permissions-table).

## Configure PagerDuty
<a name="pagerduty-product-configuration"></a>

1. Sign in to the PagerDuty console.

1. Navigate to **Integrations** > **API Access Keys**.

1. Choose **Create New API Key**.

1. Enter a **Description** for the key, for example, `CloudWatch Pipeline - Read Only`.

1. Select **Read-only API Key** to follow least-privilege best practices.

1. Choose **Create Key** to generate the API key.

1. Copy and securely store the generated API key. The key is displayed only once and can't be viewed again.

For more information, see [API Concepts](https://developer.pagerduty.com/api-reference/a47605517c19a-api-concepts) on the PagerDuty developer website.

## Integrating with PagerDuty
<a name="pagerduty-integration"></a>

1. **Store credentials in AWS Secrets Manager**

   1. Open the [Store a new secret page of the AWS Secrets Manager console](https://console.aws.amazon.com/secretsmanager/newsecret).

   1. For the secret type, choose **Other type of secret**.

   1. Add the following key-value pairs:
      + `api_token` – Your PagerDuty API key.

   1. Name the secret, for example, `pagerduty-credentials`.

1. **Create the destination CloudWatch Logs log group**

   1. Open the [Log groups page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home#logsV2:log-groups).

   1. Choose **Create log group**.

   1. Choose a descriptive name, for example, `/aws/cloudwatch/pipelines/pagerduty`.

1. **Create the source IAM role**

   Create an IAM role with the required permissions. For information about the required policies and permissions, see [CloudWatch pipelines IAM policies and permissions](pipeline-iam-reference.md).

1. **Create the CloudWatch pipeline**

   1. Open the [Pipelines page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home?#/telemetry-config:pipelines?useCase=All).

   1. Choose **PagerDuty** as the data source.

   1. Configure authentication with the `api_token`.

   1. Select the destination log group.

   For the complete pipeline YAML configuration and parameter reference, see [CloudWatch pipelines configuration for PagerDuty](pagerduty-pipeline-setup.md).

1. **Add the CloudWatch Logs resource policy**

   The resource policy behavior depends on whether the log group is new or already exists:
   + **New log group (first-time use)** – The resource policy is created automatically. No action is required.
   + **Existing log group (reusing)** – If the selected log group already has a resource policy, the console displays the following warning:

     *Resource Policy Detected: The log group you selected already has a resource policy. Please verify that this policy includes permissions for pipelines to write to the destination log group. You may need to modify the existing resource policy to add the necessary permissions.*

     In this case, add the [CloudWatch Logs resource policy](pipeline-iam-reference.md#resource-policies) within 5 minutes of pipeline creation. Review and update the existing resource policy to make sure that it includes the required pipeline write permissions.
**Note**  
If you create the pipeline using the AWS CLI or API, a resource policy is never created automatically, regardless of whether the log group is new or existing. You must create the [CloudWatch Logs resource policy](pipeline-iam-reference.md#resource-policies) manually before the pipeline becomes active.

1. **Verify data flow**

   1. Wait a few minutes for the initial data pull.

   1. Check the destination log group for incoming events.

   1. Monitor [pipeline metrics](pipelines-metrics.md) for successful ingestion.

## Authenticating with PagerDuty
<a name="pagerduty-authentication"></a>

The pipeline uses a static REST API token to authenticate with PagerDuty. The token is passed in the `Authorization` header as `Token token=<api-token>` on all API calls. No token refresh is required. The key is long-lived and doesn't expire unless you revoke it.

## Supported Open Cybersecurity Schema Framework event classes
<a name="pagerduty-ocsf-support"></a>

This integration supports OCSF schema version v1.5.0. PagerDuty events map to the following OCSF classes.


| Event type | OCSF class | Description | 
| --- | --- | --- | 
| Audit – Users | Entity Management (3004) | User account lifecycle and role or permission changes, including creation, updates, and deletion within the PagerDuty platform. | 
| Audit – Teams | Entity Management (3004) | Team creation, membership additions and removals, and team role changes. | 
| Audit – Services | Entity Management (3004) | Service object configuration changes, including integration key modifications. | 
| Audit – Escalation Policies | Entity Management (3004) | Escalation path creation, updates, and deletion, including team assignment changes. | 
| Audit – Schedules | Entity Management (3004) | On-call schedule creation, updates, and deletion, including team assignment changes. | 
| Audit – IP Allow Lists | Entity Management (3004) | Network access control list configuration changes. | 
| Users (inventory) | User Inventory Info (5003) | Current-state user inventory, including name, email, base role, teams, and contact methods. | 
| Services (inventory) | Entity Management (3004) | Current-state service inventory, including name, status, escalation policy, and integrations. | 
| Incidents | Incident Finding (2005) | Incident lifecycle events, including triggered, acknowledged, and resolved states with priority and assignment details. | 
| Alerts | Detection Finding (2004) | Raw alert signals grouped into incidents, representing the detection findings that formed each incident. | 

For the definition of each class, see [OCSF Schema 1.5.0](https://schema.ocsf.io/1.5.0/) on the OCSF website.

### Ingestion-only event types
<a name="pagerduty-ingestion-only-events"></a>

The following event type is ingested and forwarded to the configured sink in its original format without OCSF transformation:


| Event type | Description | 
| --- | --- | 
| Log Entries | Incident activity timeline events, such as trigger, acknowledge, escalate, resolve, and annotate. | 

Events that do not match any OCSF mapping transformation are automatically passed through and sent directly to the configured sink without additional processing.