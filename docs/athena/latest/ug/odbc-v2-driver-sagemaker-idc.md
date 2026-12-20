

# SageMaker Browser IDC

An authentication plugin that connects to Amazon Athena through SageMaker Unified Studio. It opens a browser for AWS Identity and Access Management Identity Center sign-in using the OAuth 2.0 Authorization Code flow with PKCE, then exchanges the resulting token for temporary credentials scoped to your SageMaker Unified Studio domain and Athena project environment.

## Authentication Type
<a name="odbc-v2-driver-sagemaker-idc-authentication-type"></a>



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| AuthenticationType | Required | none | AuthenticationType=SageMakerBrowserIdc; | 

## SageMaker domain ID
<a name="odbc-v2-driver-sagemaker-idc-domain-id"></a>

The identifier of the SageMaker domain to use.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SageMakerDomainId | Required | none | SageMakerDomainId=d-abcdef1234; | 

## SageMaker project ID
<a name="odbc-v2-driver-sagemaker-idc-project-id"></a>

The identifier of the SageMaker project to use.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SageMakerProjectId | Required | none | SageMakerProjectId=p-abcdef1234; | 

## SageMaker domain region
<a name="odbc-v2-driver-sagemaker-idc-domain-region"></a>

The AWS Region where your SageMaker domain is provisioned.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SageMakerDomainRegion | Required | none | SageMakerDomainRegion=us-east-1; | 

## SSO OIDC start URL
<a name="odbc-v2-driver-sagemaker-idc-sso-oidc-start-url"></a>

The issuer URL of the AWS Identity and Access Management Identity Center instance that the SageMaker domain uses.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| sso\_oidc\_start\_url | Required | none | sso\_oidc\_start\_url=https://d-1234567890.awsapps.com/start; | 

## SSO OIDC region
<a name="odbc-v2-driver-sagemaker-idc-sso-oidc-region"></a>

The AWS Region where the AWS Identity and Access Management Identity Center instance is provisioned.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| sso\_oidc\_region | Required | none | sso\_oidc\_region=us-east-1; | 

## SSO OIDC cache
<a name="odbc-v2-driver-sagemaker-idc-sso-oidc-cache"></a>

When enabled, allows the same AWS Identity and Access Management Identity Center access token to be cached to disk and reused across driver connections. This prevents SQL tools that create multiple driver connections from launching multiple browser windows.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| sso\_oidc\_cache | Optional | false | sso\_oidc\_cache=true; | 

## Credentials cache
<a name="odbc-v2-driver-sagemaker-idc-credentials-cache"></a>

When set to `1`, the driver saves the Athena connection credentials that Amazon DataZone returns in the driver's cache directory. The driver reuses them across connections and driver processes until two minutes before they expire. Only the value `1` enables the cache.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SageMakerCredentialsCache | Optional | 0 | SageMakerCredentialsCache=1; | 

## Sign-in host and outbound access
<a name="odbc-v2-driver-sagemaker-idc-sign-in-host"></a>

**Note**  
Starting with driver version 2.7.0.0, the driver redeems the IAM Identity Center access token at `https://signin.datazone.{{region}}.on.aws`. If your network allows outbound HTTPS only to listed hosts, add `signin.datazone.{{region}}.on.aws`. If this host cannot be reached, or rejects the call as the wrong endpoint, the driver retries once at `https://datazone.{{region}}.api.aws` and logs a warning. The driver does not retry when you set `SageMakerSignInEndpointOverride` or `SageMakerEndpointOverride`. For more information, see [SageMaker sign-in endpoint override](odbc-v2-driver-endpoint-overrides.md#odbc-v2-driver-endpoint-overrides-sagemaker-signin).