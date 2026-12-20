

# Parameter names and aliases

The following table lists registered parameter names and aliases, plus `Host`, which the driver populates from the URL host. Prefer current parameter names for new connection configurations. Required values and defaults are documented in the basic, advanced, and authentication topics.

The following table describes parameter names and aliases.



| Parameter | Aliases | Deprecated aliases | 
| --- | --- | --- | 
| AccessRoleArn | None | None | 
| AclOption | None | None | 
| AdfsRelyingParty | LoginToRP | None | 
| AdfsWiaEnabled | None | None | 
| ApplicationName | None | None | 
| ApplicationRoleArn | None | None | 
| AthenaEndpoint | Endpoint | EndpointOverride | 
| AthenaStreamingEndpoint | StreamingEndpoint | StreamingEndpointOverride | 
| AzureAdClientId | None | client\_id | 
| AzureAdClientSecret | None | client\_secret | 
| AzureAdTenantId | None | tenant\_id | 
| Catalog | None | None | 
| ConnectionTest | None | None | 
| CredentialsProvider | None | AWSCredentialsProviderClass | 
| CredentialsProviderArguments | None | AwsCredentialsProviderArguments, aws\_credentials\_provider\_arguments | 
| CustomerIdcApplicationArn | None | None | 
| DataZoneDomainId | None | None | 
| DataZoneDomainRegion | None | None | 
| DataZoneEndpointOverride | None | None | 
| DataZoneEnvironmentId | None | None | 
| DataZoneProjectId | None | None | 
| Database | Schema | None | 
| EnableResultReuseByAge | None | None | 
| EnableTokenCaching | None | None | 
| EncryptionOption | None | S3OutputEncOption, query\_results\_encryption\_option | 
| EngineVersion | None | None | 
| ExpectedBucketOwner | None | None | 
| FetchSize | None | RowsToFetchPerBlock | 
| GlueEndpoint | None | None | 
| Host | None | None | 
| IdentityCenterIssuerUrl | None | None | 
| IdpHostName | OktaHostName, PingHostName, AdfsHostName, IdP\_Host | None | 
| IdpPortNumber | PingPortNumber, AdfsPortNumber, IdP\_Port | None | 
| IdpResponseTimeout | None | idp\_response\_timeout | 
| IdpWellKnownConfigurationUrl | None | None | 
| JwtRoleArn | None | role\_arn | 
| JwtRoleSessionName | RoleSessionName | role\_session\_name | 
| JwtWebIdentityToken | None | web\_identity\_token | 
| KmsKey | None | S3OutputEncKMSKey, query\_results\_aws\_kms\_key | 
| LakeFormationEnabled | None | None | 
| LakeFormationEndpoint | None | LfEndpointOverride | 
| LegacyModes | None | None | 
| ListenPort | None | listen\_port | 
| LogLevel | None | None | 
| LogPath | None | None | 
| MaxFileCount | None | None | 
| MaxFileSize | None | None | 
| MaxQueryExecutionPollingIntervalMillis | None | MaxQueryExecutionPollingInterval | 
| MaxResultReuseAgeInMinutes | None | None | 
| MinQueryExecutionPollingIntervalMillis | None | MinQueryExecutionPollingInterval | 
| NetworkTimeoutMillis | None | None | 
| NumRetries | None | MaxErrorRetry, max\_error\_retries | 
| OidcClientId | None | None | 
| OidcClientSecret | None | None | 
| OktaAppId | None | App\_ID | 
| OktaAppName | None | App\_Name | 
| OktaMfaType | None | okta\_mfa\_type | 
| OktaMfaWaitTime | None | okta\_mfa\_wait\_time | 
| OktaPhoneNumber | None | okta\_phone\_number | 
| OutputLocation | None | S3OutputLocation, s3\_staging\_dir | 
| Password | SecretAccessKey | PWD | 
| PingPartnerSpId | None | Partner\_SPID | 
| PreferredRole | None | preferred\_role | 
| ProfileName | None | None | 
| ProxyEnabledForIdP | UseProxyForIdP | None | 
| ProxyExemptHosts | NonProxyHosts | None | 
| ProxyHost | None | None | 
| ProxyPassword | None | ProxyPWD | 
| ProxyPort | None | None | 
| ProxyUsername | None | ProxyUID | 
| QueryExecutionPollingIntervalMultiplier | None | None | 
| Region | None | AwsRegion | 
| ResultFetcher | None | None | 
| RoleSessionDuration | None | Duration | 
| S3Endpoint | None | None | 
| Scope | None | None | 
| SessionToken | None | None | 
| SsoAdminEndpoint | None | None | 
| SsoEndpoint | None | None | 
| SsoLoginUrl | None | login\_url | 
| SsoOidcAccountId | sso\_oidc\_account\_id | None | 
| SsoOidcEndpoint | None | None | 
| SsoOidcRegion | sso\_oidc\_region | None | 
| SsoOidcRoleName | sso\_oidc\_role\_name | None | 
| SsoStartUrl | sso\_oidc\_start\_url | None | 
| StsEndpoint | None | StsEndpointOverride | 
| User | AccessKeyId | UID | 
| WorkGroup | None | None | 
| WorkgroupArn | None | None | 

Parameter names are matched without regard to case. URL values override values supplied in a `Properties` object; when multiple spellings of a parameter occur in that object, the driver selects a preferred spelling and reports the duplicate.