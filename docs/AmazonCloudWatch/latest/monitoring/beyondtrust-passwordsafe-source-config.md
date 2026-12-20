

# Source configuration for BeyondTrust Password Safe

## Supported API and platform versions
<a name="beyondtrust-passwordsafe-supported-versions"></a>


| Component | Version | Notes | 
| --- | --- | --- | 
| BeyondTrust Password Safe API | v3 | REST API for sessions, managed systems, managed accounts, user audits, workgroup assets, and password rules | 
| OCSF Schema | v1.5.0 | Open Cybersecurity Schema Framework mapping | 

## Prerequisites
<a name="beyondtrust-passwordsafe-prerequisites"></a>

Before you begin, make sure you have the following:
+ An active BeyondTrust Password Safe deployment with an instance URL that is reachable from the public internet. Cloud deployments meet this requirement by default. On-premises deployments must expose a publicly reachable endpoint.
+ BeyondInsight API access enabled on the instance.
+ A BeyondInsight license that includes REST API access. Verify your entitlements in the BeyondInsight console under **Configuration** > **Licensing**, or confirm with your BeyondTrust account team.
+ An API registration with OAuth 2.0 client credentials (`client_id` and `client_secret`).
+ Read permissions for the API registration on Sessions, Managed Systems, Managed Accounts, User Audits, Workgroups, and Password Rules.
+ An AWS account with permissions to create and manage CloudWatch pipelines. For more information, see [API caller permissions](pipeline-iam-reference.md#api-caller-permissions).
+ An AWS account with [permissions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access.html#reference_iam-permissions) to create, retrieve, and update secrets in AWS Secrets Manager.
+ An AWS account with permissions to create and manage CloudWatch Logs log groups. For more information, see [CloudWatch Logs API operations and required permissions for actions](permissions-reference-cw.md#cwl-permissions-table).

## Configure BeyondTrust Password Safe
<a name="beyondtrust-passwordsafe-product-configuration"></a>

1. **Sign in to the BeyondInsight console**

   Navigate to your BeyondTrust instance URL, and sign in with an administrator account. Your exact instance URL is in the browser address bar when you're signed in to the BeyondInsight console. BeyondTrust cloud URLs can include additional segments, such as `.ps.`, that aren't apparent from your account name alone.

1. **Create an API registration**

   1. Navigate to **Configuration** > **API Registrations**.

   1. Choose **Add API Registration**.

   1. Enter a descriptive name, for example, `CloudWatch Pipeline Integration`.

   1. Set **Authentication Type** to **OAuth 2.0 (Client Credentials)**.

1. **Configure API permissions**

   Assign read-only permissions for the following resources:
   + Sessions
   + Managed Systems
   + Managed Accounts
   + User Audits
   + Workgroups
   + Password Rules

1. **Note the credentials**

   After you save the registration, note the following values:
   + `client_id` – The API registration client ID.
   + `client_secret` – The API registration client secret.
   + `base_url` – Your BeyondTrust instance URL from the browser address bar, for example, `https://mycompany.ps.beyondtrustcloud.com`.

## Integrating with BeyondTrust Password Safe
<a name="beyondtrust-passwordsafe-integration"></a>

1. **Store credentials in AWS Secrets Manager**

   1. Open the [Store a new secret page of the AWS Secrets Manager console](https://console.aws.amazon.com/secretsmanager/newsecret).

   1. For the secret type, choose **Other type of secret**.

   1. Add the following key-value pairs:
      + `client_id` – Your BeyondTrust API registration client ID.
      + `client_secret` – Your BeyondTrust API registration client secret.

   1. Name the secret, for example, `beyondtrust-passwordsafe`.

1. **Create the destination CloudWatch Logs log group**

   1. Open the [Log groups page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home#logsV2:log-groups).

   1. Choose **Create log group**.

   1. Choose a descriptive name, for example, `/aws/cloudwatch/pipelines/beyondtrust-passwordsafe`.

1. **Create the source IAM role**

   Create an IAM role with the required permissions. For information about the required policies and permissions, see [CloudWatch pipelines IAM policies and permissions](pipeline-iam-reference.md).

1. **Create the CloudWatch pipeline**

   1. Open the [Pipelines page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home?#/telemetry-config:pipelines?useCase=All).

   1. Choose **BeyondTrust Password Safe** as the data source.

   1. Configure authentication with the base URL, client ID, and client secret.

   1. Select the destination log group.

   For the complete pipeline YAML configuration and parameter reference, see [CloudWatch pipelines configuration for BeyondTrust Password Safe](beyondtrust-passwordsafe-pipeline-setup.md).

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

## Authenticating with BeyondTrust Password Safe
<a name="beyondtrust-passwordsafe-authentication"></a>

The pipeline uses the OAuth 2.0 client credentials grant to authenticate with BeyondTrust Password Safe. The pipeline exchanges the `client_id` and `client_secret` for a bearer access token at the token endpoint (`POST /beyondtrust/api/public/v3/auth/connect/token`). The pipeline then uses the token in the `Authorization` header for all subsequent API calls.

## Supported Open Cybersecurity Schema Framework event classes
<a name="beyondtrust-passwordsafe-ocsf-support"></a>

This integration supports OCSF schema version v1.5.0. BeyondTrust Password Safe events are mapped to OCSF classes based on the event type and security context.


| Event type | OCSF class | Description | 
| --- | --- | --- | 
| Session Activities | Authentication (3002) | Privileged session start, end, monitoring, and recording events. | 
| Managed Systems | Device Inventory Info (5001), Entity Management (3004) | Records that reflect creation or modification of a managed system emit Entity Management (3004). The periodic inventory snapshot emits Device Inventory Info (5001). | 
| Managed Accounts | User Inventory Info (5003) | Privileged account creation, modification, and credential changes. | 
| User Audit Logs | Authentication (3002), Entity Management (3004) | Records that reflect login or authentication activity emit Authentication (3002). Records that reflect administrative actions, user management, and configuration changes emit Entity Management (3004). | 
| Workgroup Assets | Device Inventory Info (5001) | Asset inventory associated with workgroups. | 

For the definition of each class, see [OCSF Schema 1.5.0](https://schema.ocsf.io/1.5.0/) on the OCSF website.

### Ingestion-only event types
<a name="beyondtrust-passwordsafe-ingestion-only-events"></a>

The following event type is ingested and forwarded to the configured sink in its original format without OCSF transformation:


| Event type | Description | 
| --- | --- | 
| Password Rules | Password policy configurations, including complexity, length, and character requirements. Password rules represent static policy configuration rather than discrete security events, so no OCSF class applies. Events are ingested as-is for policy audit and compliance purposes. | 

Events that do not match any OCSF mapping transformation are automatically passed through and sent directly to the configured sink without additional processing.