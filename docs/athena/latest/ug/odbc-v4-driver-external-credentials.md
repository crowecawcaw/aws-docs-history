

# External credentials

The external credentials plugin runs a custom executable on Windows and uses its base64-encoded SAML response to obtain credentials. This plugin is available only on Windows.

## Authentication type
<a name="odbc-v4-driver-driver-external-credentials-authentication-type"></a>



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| AuthenticationType | Required | IAM Credentials | AuthenticationType=External Credentials; | 

## Executable path
<a name="odbc-v4-driver-driver-external-credentials-executable-path"></a>

The path to the Windows executable that supplies your custom SAML response. Its output must be a base64-encoded SAML response, which the driver decodes and parses.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| ExecutablePath | Required | none | ExecutablePath=C:\\Users\\{{user\_name}}\\{{external\_credential.exe}} | 

## Argument list
<a name="odbc-v4-driver-driver-external-credentials-argument-list"></a>

The list of arguments that you want to pass to the executable.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| ArgumentList | Optional | none | ArgumentList={{arg1}} {{arg2}} {{arg3}} | 