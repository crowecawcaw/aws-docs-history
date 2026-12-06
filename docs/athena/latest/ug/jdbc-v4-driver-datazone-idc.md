

# DataZone Identity Center authentication

Use `CredentialsProvider=DataZoneIdc` for a browser connection with IAM Identity Center. `SageMakerBrowserIdc` is an alias. Supply `DataZoneDomainId`, `DataZoneDomainRegion`, `IdentityCenterIssuerUrl`, and either `DataZoneProjectId` or `DataZoneEnvironmentId`. A project identifier takes precedence over an environment identifier.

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
| EnableTokenCaching | false | Enables token reuse between connections. | 
| ListenPort | 7890 for projects; 8000 for legacy environments | Local browser callback port. | 
| IdpResponseTimeout | 120 seconds | Browser authentication timeout; project connections apply a minimum of 60 seconds. | 