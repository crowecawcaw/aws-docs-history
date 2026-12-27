

# SageMaker Browser IDC

An authentication plugin that connects to Amazon Athena through SageMaker Unified Studio. It opens a browser for AWS Identity and Access Management Identity Center sign-in using the OAuth 2.0 Authorization Code flow with PKCE, then uses the resulting token to retrieve credentials for the Athena connection selected from your SageMaker Unified Studio domain and project.

## Authentication Type
<a name="odbc-v4-driver-sagemaker-idc-authentication-type"></a>



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| AuthenticationType | Required | IAM Credentials | AuthenticationType=SageMakerBrowserIdc; | 

## SageMaker domain ID
<a name="odbc-v4-driver-sagemaker-idc-domain-id"></a>

The identifier of the SageMaker Unified Studio domain to use.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SageMakerDomainId | Required | none | SageMakerDomainId=dzd-abcdef1234; | 

## SageMaker project ID
<a name="odbc-v4-driver-sagemaker-idc-project-id"></a>

The identifier of the SageMaker project to use.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SageMakerProjectId | Required | none | SageMakerProjectId=p-abcdef1234; | 

## SageMaker domain region
<a name="odbc-v4-driver-sagemaker-idc-domain-region"></a>

The AWS Region where your SageMaker domain is provisioned.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SageMakerDomainRegion | Required | none | SageMakerDomainRegion=us-east-1; | 

## SSO OIDC start URL
<a name="odbc-v4-driver-sagemaker-idc-sso-oidc-start-url"></a>

The issuer URL of the AWS Identity and Access Management Identity Center instance that the SageMaker domain uses.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| sso\_oidc\_start\_url | Required | none | sso\_oidc\_start\_url=https://d-1234567890.awsapps.com/start; | 

## SSO OIDC region
<a name="odbc-v4-driver-sagemaker-idc-sso-oidc-region"></a>

The AWS Region where the AWS Identity and Access Management Identity Center instance is provisioned.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| sso\_oidc\_region | Required | none | sso\_oidc\_region=us-east-1; | 

## Workgroup for projects with several Athena connections
<a name="odbc-v4-driver-sagemaker-idc-workgroup"></a>

When a SageMaker Unified Studio project has more than one Athena connection, the driver uses the connection whose workgroup matches `Workgroup`. If `Workgroup` is missing or matches none of them, the connection fails. For more information about the parameter, see [Workgroup](odbc-v4-driver-main-connection-parameters.md#odbc-v4-driver-workgroup).

## Sign-in host and outbound access
<a name="odbc-v4-driver-sagemaker-idc-sign-in-host"></a>

The driver redeems the IAM Identity Center access token at `https://signin.datazone.{{region}}.on.aws`. If your network allows outbound HTTPS only to listed hosts, add this host. If the host is unreachable or returns HTTP 403, the driver retries once at `https://datazone.{{region}}.api.aws`. It does not retry after an authentication error, or when `SageMakerEndpointOverride` or `SageMakerSignInEndpointOverride` is set. For more information about changing the sign-in host, see [SageMaker sign-in endpoint override](odbc-v4-driver-endpoint-overrides.md#odbc-v4-driver-endpoint-overrides-sagemaker-signin).

## SSO OIDC cache
<a name="odbc-v4-driver-sagemaker-idc-sso-oidc-cache"></a>

When enabled, this option allows the AWS Identity and Access Management Identity Center access token to be cached to disk and reused across driver connections. The driver runs the browser authorization flow if no cached token is available or if an expired token cannot be refreshed.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| sso\_oidc\_cache | Optional | 1 on Windows; disabled on Linux and macOS | sso\_oidc\_cache=1; | 