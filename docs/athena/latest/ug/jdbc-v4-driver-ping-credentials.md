

# Ping credentials

The `Ping` provider obtains a SAML assertion from Ping Federate and uses it to request temporary credentials from AWS STS or, when `LakeFormationEnabled` is true, Lake Formation.

Set the `Region` connection parameter explicitly when using `Ping`. For details, see [Region](jdbc-v4-driver-basic-connection-parameters.md#jdbc-v4-driver-region).

## Credentials provider
<a name="jdbc-v4-driver-ping-credentials-provider"></a>

The credentials provider that will be used to authenticate requests to AWS. Set the value of this parameter to `Ping`.



| Parameter name | Alias | Parameter type | Default value | Value to use | 
| --- | --- | --- | --- | --- | 
| CredentialsProvider | AWSCredentialsProviderClass (deprecated) | Required | none | Ping | 

## User
<a name="jdbc-v4-driver-ping-user"></a>

The user name used for Ping Federate authentication.



| Parameter name | Alias | Parameter type | Default value | 
| --- | --- | --- | --- | 
| User | UID (deprecated) | Required | none | 

## Password
<a name="jdbc-v4-driver-ping-password"></a>

The password for the Ping Federate user.



| Parameter name | Alias | Parameter type | Default value | 
| --- | --- | --- | --- | 
| Password | PWD (deprecated) | Required | none | 

## PingHostName
<a name="jdbc-v4-driver-ping-host-name"></a>

The host name used when the driver constructs requests to your Ping Federate server.



| Parameter name | Alias | Parameter type | Default value | 
| --- | --- | --- | --- | 
| IdpHostName | OktaHostName, PingHostName, AdfsHostName, IdP\_Host | Required | none | 

## PingPortNumber
<a name="jdbc-v4-driver-ping-port-number"></a>

The port number to use to connect to your IdP host.



| Parameter name | Alias | Parameter type | Default value | 
| --- | --- | --- | --- | 
| IdpPortNumber | PingPortNumber, AdfsPortNumber, IdP\_Port | Required | none | 

## PingPartnerSpId
<a name="jdbc-v4-driver-ping-partner-spid"></a>

The partner service provider identifier included in the Ping Federate authentication request.



| Parameter name | Alias | Parameter type | Default value | 
| --- | --- | --- | --- | 
| PingPartnerSpId | Partner\_SPID (deprecated) | Required | none | 

## Preferred role
<a name="jdbc-v4-driver-ping-preferred-role"></a>

The Amazon Resource Name (ARN) of the role to assume. For information about ARN roles, see [AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) in the *AWS Security Token Service API Reference*.



| Parameter name | Alias | Parameter type | Default value | 
| --- | --- | --- | --- | 
| PreferredRole | preferred\_role (deprecated) | Optional | none | 

## Role session duration
<a name="jdbc-v4-driver-role-ping-session-duration"></a>

The duration, in seconds, of the role session. For more information, see [AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) in the *AWS Security Token Service API Reference*. The accepted value range is 900 to 43,200.



| Parameter name | Alias | Parameter type | Default value | 
| --- | --- | --- | --- | 
| RoleSessionDuration | Duration (deprecated) | Optional | Unset by the driver | 

## Lake Formation enabled
<a name="jdbc-v4-driver-ping-lake-formation-enabled"></a>

Specifies whether to use the [AssumeDecoratedRoleWithSAML](https://docs.aws.amazon.com/lake-formation/latest/APIReference/API_AssumeDecoratedRoleWithSAML.html) Lake Formation API action to retrieve temporary IAM credentials instead of the [AssumeRoleWithSAML](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithSAML.html) AWS STS API action.



| Parameter name | Alias | Parameter type | Default value | 
| --- | --- | --- | --- | 
| LakeFormationEnabled | none | Optional | FALSE | 

## Enable token caching
<a name="jdbc-v4-driver-ping-enable-token-caching"></a>

Set `EnableTokenCaching=true` to reuse the credentials from an earlier login for new connections. The driver logs in again when the cached credentials are within 180 seconds of expiring. The default is `false`.



| Parameter name | Alias | Parameter type | Default value | 
| --- | --- | --- | --- | 
| EnableTokenCaching | none | Optional | FALSE | 