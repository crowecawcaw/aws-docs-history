

# DataZone Identity Center authentication

Use `CredentialsProvider=DataZoneIdc` for a browser connection with IAM Identity Center. `SageMakerBrowserIdc` is an alias. Supply `DataZoneDomainId`, `DataZoneDomainRegion`, `IdentityCenterIssuerUrl`, and either `DataZoneProjectId` or `DataZoneEnvironmentId`. A project identifier takes precedence over an environment identifier. By default, the token exchange uses `signin.datazone.{{<region>}}.on.aws`, or the DataZone API host if that host is unreachable.

The following table describes datazone identity center parameters.



| Parameter | Default | Behavior | 
| --- | --- | --- | 
| DataZoneDomainId | Unset; required | Domain identifier. | 
| DataZoneDomainRegion | Unset; required | Region containing the domain. | 
| IdentityCenterIssuerUrl | Unset; required | IAM Identity Center issuer URL. | 
| DataZoneProjectId | Unset | Project identifier. | 
| DataZoneEnvironmentId | Unset | Legacy environment identifier. | 
| Region | Unset | Query Region; required for a legacy environment connection. | 
| DataZoneEndpointOverride | Unset | Optional DataZone endpoint URI. | 
| DataZoneSignInEndpointOverride | Unset | DataZone sign-in endpoint for the token exchange instead of the default for the domain Region. The value must be an HTTPS URL with a host and no path. Takes precedence over DataZoneEndpointOverride. | 
| WorkGroup | primary | Workgroup name of the project's Athena connection, not the connection name such as project.athena. If the project has more than one Athena connection, the driver uses the connection whose workgroup matches this value. Queries run in this workgroup. | 
| EnableTokenCaching | false | Enables token reuse between connections. | 
| ListenPort | 7890 for projects; 8000 for legacy environments | Local browser callback port. | 
| IdpResponseTimeout | 120 seconds | Browser authentication timeout; project connections apply a minimum of 60 seconds. | 