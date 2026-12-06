

# Common authentication parameters

The parameters in this section are common to the authentication types as noted.

## Use Proxy for IdP
<a name="odbc-v4-driver-common-authentication-parameters-use-proxy-for-idp"></a>

When both `UseProxy=1` and `UseProxyForIdP=1` are set, these plugins explicitly configure their SDK identity-provider HTTP clients with the proxy. For AD FS, this applies to form-based authentication. The process-wide factory behavior described in [Proxy options](odbc-v4-driver-proxy-options.md) can also apply a proxy to SDK HTTP clients when `UseProxyForIdP=0`.
+ AD FS
+ Azure AD
+ Browser Azure AD
+ Browser trusted identity propagation
+ Okta
+ Ping



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| UseProxyForIdP | Optional | 0 | UseProxyForIdP=1; | 

## Use Lake Formation
<a name="odbc-v4-driver-common-authentication-parameters-use-lake-formation"></a>

Uses the [AssumeDecoratedRoleWithSAML](https://docs.aws.amazon.com/lake-formation/latest/APIReference/API_AssumeDecoratedRoleWithSAML.html) Lake Formation API action to retrieve temporary IAM credentials instead of the [AssumeRoleWithSAML](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithSAML.html) AWS STS API action. This option is available for the Azure AD, Browser Azure AD, Browser SAML, Okta, Ping, and AD FS authentication plugins.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| LakeformationEnabled | Optional | 0 | LakeformationEnabled=1; | 

## SSL insecure (IdP)
<a name="odbc-v4-driver-common-authentication-parameters-ssl-insecure-idp"></a>

Disables SSL certificate verification for the SDK HTTP clients used by Azure AD, Browser Azure AD, Okta, Ping, and AD FS form-based authentication. These requests still use HTTPS. This option does not configure the AD FS Integrated Windows Authentication HTTP client.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| SSL\_Insecure | Optional | 0 | SSL\_Insecure=1; | 