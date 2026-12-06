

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

## SSO OIDC cache
<a name="odbc-v4-driver-sagemaker-idc-sso-oidc-cache"></a>

When enabled, this option allows the AWS Identity and Access Management Identity Center access token to be cached to disk and reused across driver connections. The driver runs the browser authorization flow if no cached token is available or if an expired token cannot be refreshed.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| sso\_oidc\_cache | Optional | 1 on Windows; disabled on Linux and macOS | sso\_oidc\_cache=1; | 