

# Source configuration for Orca Security

## Supported API and platform versions
<a name="orca-security-supported-versions"></a>


| Component | Version | Notes | 
| --- | --- | --- | 
| Alerts, Vulnerability, and Compliance API | v1.0.0 | Serving layer APIs. Base URL: <domain>/api/serving-layer | 
| Audit API | Not applicable | REST APIs. Base URL: <domain>/api | 
| OCSF Schema | v1.5.0 | Open Cybersecurity Schema Framework mapping | 

## Prerequisites
<a name="orca-security-prerequisites"></a>

Before you begin, make sure you have the following:
+ An active Orca Security account with API access enabled.
+ An Orca Security user with permissions to generate API tokens, typically an Administrator role.
+ Knowledge of your Orca Security region (US, EU, AU, IN, SA, or ID), which determines the correct API domain.
+ An AWS account with permissions to create and manage CloudWatch pipelines. For more information, see [API caller permissions](pipeline-iam-reference.md#api-caller-permissions).
+ An AWS account with [permissions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access.html#reference_iam-permissions) to create, retrieve, and update secrets in AWS Secrets Manager.
+ An AWS account with permissions to create and manage CloudWatch Logs log groups. For more information, see [CloudWatch Logs API operations and required permissions for actions](permissions-reference-cw.md#cwl-permissions-table).

## Configure Orca Security
<a name="orca-security-product-configuration"></a>

1. Sign in to the Orca Security console for your platform's region:
   + **US** – [Orca Security US console](https://app.orcasecurity.io) (`app.orcasecurity.io`)
   + **Europe** – [Orca Security Europe console](https://eu.app.orcasecurity.io) (`eu.app.orcasecurity.io`)
   + **Australia** – [Orca Security Australia console](https://au.app.orcasecurity.io) (`au.app.orcasecurity.io`)
   + **India** – [Orca Security India console](https://in.app.orcasecurity.io) (`in.app.orcasecurity.io`)
   + **Brazil** – [Orca Security Brazil console](https://app.sa.orcasecurity.io) (`app.sa.orcasecurity.io`)
   + **Indonesia** – [Orca Security Indonesia console](https://app.id.orcasecurity.io) (`app.id.orcasecurity.io`)

1. Navigate to **Settings** > **Integrations** > **API Documentation**.

1. Choose **See API Tokens**, and then choose **Add API Token**.

1. Enter a **Token Name**, set the **Role** to **Viewer and audit log read**, and leave the remaining settings at their defaults. By default, the token has no expiration.

1. Choose **Add** to generate the API token.

1. Copy and securely store the generated API token, and then choose **Continue**. The token is displayed only once and can't be viewed again.

For more information, see [API Authentication](https://docs.orcasecurity.io/docs/api-authentication) on the Orca Security website.

## Integrating with Orca Security
<a name="orca-security-integration"></a>

1. **Store credentials in AWS Secrets Manager**

   1. Open the [Store a new secret page of the AWS Secrets Manager console](https://console.aws.amazon.com/secretsmanager/newsecret).

   1. For the secret type, choose **Other type of secret**.

   1. Add the following key-value pair:
      + `api_token` – Your Orca Security API token.

   1. Name the secret, for example, `orca-security-credentials`.

1. **Create the destination CloudWatch Logs log group**

   1. Open the [Log groups page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home#logsV2:log-groups).

   1. Choose **Create log group**.

   1. Choose a descriptive name, for example, `/aws/cloudwatch/pipelines/orca-security`.

1. **Create the source IAM role**

   Create an IAM role with the required permissions for pipeline access. For information about the required policies and permissions, see [CloudWatch pipelines IAM policies and permissions](pipeline-iam-reference.md).

1. **Create the CloudWatch pipeline**

   1. Open the [Pipelines page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home?#/telemetry-config:pipelines?useCase=All).

   1. Choose **Orca Security** as the data source.

   1. Configure authentication with the `domain` and `api_token`.

   1. Select the destination log group.

   For the complete pipeline YAML configuration and parameter reference, see [CloudWatch pipelines configuration for Orca Security](orca-security-pipeline-setup.md).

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

## Supported Open Cybersecurity Schema Framework event classes
<a name="orca-security-ocsf-support"></a>

This integration supports OCSF schema version v1.5.0. Orca Security events map to the following OCSF classes.


| Event type | OCSF class | Description | 
| --- | --- | --- | 
| Alerts | Detection Finding (2004) | Security alerts, including vulnerabilities, misconfigurations, malicious activity, and compliance violations detected across cloud assets. | 
| Vulnerabilities | Vulnerability Finding (2002) | Individual CVE-level vulnerability findings with CVSS scores, exploit availability, EPSS data, and affected package information. | 
| Compliance | Compliance Finding (2003) | Compliance control test results from CSPM frameworks, including CIS benchmarks and NIST standards. | 
| Audit – Authentication | Authentication (3002) | User login, logout, and SSO login events within the Orca Security platform. | 
| Audit – Account Management | Account Change (3001) | User account creation, deletion, password changes, permission changes, and invitations. | 
| Audit – Entity Management | Entity Management (3004) | RBAC role management, business unit operations, trusted account changes, and API token lifecycle events. | 

For the definition of each class, see [OCSF Schema 1.5.0](https://schema.ocsf.io/1.5.0/) on the OCSF website.

Events that do not match any of the OCSF event classes listed above are automatically passed through and sent directly to the configured sink in their original format without additional processing.