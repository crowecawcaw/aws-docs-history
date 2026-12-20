

# Endpoint overrides

## Athena endpoint override
<a name="odbc-v2-driver-endpoint-overrides-athena"></a>

The `endpointOverride ClientConfiguration` class uses this value override the default HTTP endpoint for the Amazon Athena client. For more information, see [AWS Client configuration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html) in the *AWS SDK for C\+\+ Developer Guide*.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| EndpointOverride | Optional | none | EndpointOverride=athena.us-west-2.amazonaws.com; | 

## Athena streaming endpoint override
<a name="odbc-v2-driver-endpoint-overrides-athena-streaming"></a>

The `ClientConfiguration.endpointOverride` method uses this value to override the default HTTP endpoint for the Amazon Athena streaming client. For more information, [AWS Client configuration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html) in the *AWS SDK for C\+\+ Developer Guide*. The Athena Streaming service is available through port 444.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| StreamingEndpointOverride | Optional | none | StreamingEndpointOverride=athena.us-west-1.amazonaws.com:444; | 

## AWS STS endpoint override
<a name="odbc-v2-driver-endpoint-overrides-sts"></a>

The `ClientConfiguration.endpointOverride` method uses this value to override the default HTTP endpoint for the AWS STS client. For more information, see [AWS Client configuration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html) in the *AWS SDK for C\+\+ Developer Guide*.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| StsEndpointOverride | Optional | none | StsEndpointOverride=sts.us-west-1.amazonaws.com; | 

## Lake Formation endpoint override
<a name="odbc-v2-driver-endpoint-overrides-lake-formation"></a>

The `ClientConfiguration.endpointOverride` method uses this value to override the default HTTP endpoint for the Lake Formation client. For more information, see [AWS Client configuration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html) in the *AWS SDK for C\+\+ Developer Guide*.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| LakeFormationEndpointOverride | Optional | none | LakeFormationEndpointOverride=lakeformation.us-west-1.amazonaws.com; | 

## AWS Glue endpoint override
<a name="odbc-v2-driver-endpoint-overrides-glue"></a>

The `ClientConfiguration.endpointOverride` method uses this value to override the default HTTP endpoint for the AWS Glue client that the driver uses for multi-catalog browsing. For more information, see [AWS Client configuration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html) in the *AWS SDK for C\+\+ Developer Guide*.

If a call to list AWS Glue catalogs fails for a reason other than an access-denied or entity-not-found error, such as throttling, catalog functions fail with SQLSTATE `HY000` and a message that begins with `[AmazonAthena][GlueClientError]`. To avoid the AWS Glue call for the top-level catalog list, set `UseSingleCatalogAndSchema=1`. For more information, see [Use single catalog and schema](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-use-single-catalog-and-schema).

The Windows ODBC Data Source Administrator dialog box has no field for this parameter, and saving a DSN from that dialog box removes the parameter. Set this parameter in your connection string or directly in your DSN.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| GlueEndpointOverride | Optional | none | GlueEndpointOverride=glue.us-west-1.amazonaws.com; | 

## SSO endpoint override
<a name="odbc-v2-driver-endpoint-overrides-sso"></a>

The `ClientConfiguration.endpointOverride` method uses this value to override the default HTTP endpoint for the SSO client. For more information, see [AWS Client configuration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html) in the *AWS SDK for C\+\+ Developer Guide*.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SSOEndpointOverride | Optional | none | SSOEndpointOverride=portal.sso.us-east-2.amazonaws.com; | 

## SSO OIDC endpoint override
<a name="odbc-v2-driver-endpoint-overrides-sso-oidc"></a>

The `ClientConfiguration.endpointOverride` method uses this value to override the default HTTP endpoint for the SSO OIDC client. For more information, see [AWS Client configuration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html) in the *AWS SDK for C\+\+ Developer Guide*.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SSOOIDCEndpointOverride | Optional | none | SSOOIDCEndpointOverride=oidc.us-east-2.amazonaws.com | 

## SSO Admin endpoint override
<a name="odbc-v2-driver-endpoint-overrides-sso-admin"></a>

The `ClientConfiguration.endpointOverride` method uses this value to override the default HTTP endpoint for SSO Admin client. For more information, see [ClientConfiguration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html).



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SSOAdminEndpointOverride | Optional | none | SSOAdminEndpointOverride=sso.us-east-2.amazonaws.com | 

## S3 endpoint override
<a name="odbc-v2-driver-endpoint-overrides-s3"></a>

The `ClientConfiguration.endpointOverride` method uses this value to override the default HTTP endpoint for S3 client. The endpoint that the driver will use to download query results when it uses the Amazon S3 fetcher. If this parameter is not specified, the driver uses a default Amazon S3 endpoint. For more information, see [ClientConfiguration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html).



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| S3EndpointOverride | Optional | none | S3EndpointOverride=s3.us-east-2.amazonaws.com | 

## SageMaker endpoint override
<a name="odbc-v2-driver-endpoint-overrides-sagemaker"></a>

The `ClientConfiguration.endpointOverride` method uses this value to override the default HTTP endpoint for the DataZone client. For more information, see [ClientConfiguration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html).

For `SageMakerBrowserIdc` authentication, the driver also uses this value for the sign-in token call when `SageMakerSignInEndpointOverride` is not set. The driver then does not retry the call at `https://datazone.{{region}}.api.aws`. For more information, see [SageMaker sign-in endpoint override](#odbc-v2-driver-endpoint-overrides-sagemaker-signin).



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SageMakerEndpointOverride | Optional | none | SageMakerEndpointOverride=datazone.us-east-1.amazonaws.com | 

## SageMaker sign-in endpoint override
<a name="odbc-v2-driver-endpoint-overrides-sagemaker-signin"></a>

This parameter applies to `SageMakerBrowserIdc` authentication only. The driver uses this value as the host for the call that redeems the IAM Identity Center access token. By default, this call goes to `https://signin.datazone.{{region}}.on.aws`. The parameter applies to this call only. The other Amazon DataZone calls use `SageMakerEndpointOverride` or their default endpoint. When this parameter is set, the driver does not retry the call at `https://datazone.{{region}}.api.aws`. For more information, see [Sign-in host and outbound access](odbc-v2-driver-sagemaker-idc.md#odbc-v2-driver-sagemaker-idc-sign-in-host).

The value must be `https://` followed by a host name or an IPv6 address in brackets, an optional port from 1 to 65535, and no path. The driver ignores one trailing `/`. The driver checks the value when you connect, for every authentication type, and before the browser opens. Any other value fails the connection. On Windows, the DSN configuration dialog shows this parameter as **SageMaker Sign-in** under **Endpoint Overrides**. This parameter is available in driver version 2.7.0.0 and later.

Set this parameter only to an AWS endpoint or your own VPC endpoint. The driver sends your IAM Identity Center access token to this host.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SageMakerSignInEndpointOverride | Optional | none | SageMakerSignInEndpointOverride=https://signin.datazone.us-east-2.on.aws; | 