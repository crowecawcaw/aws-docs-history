

# DataZone IAM authentication

Use `CredentialsProvider=DataZoneIam` for a DataZone connection authenticated with IAM credentials. `SageMakerIam` is an alias. Supply `DataZoneDomainId`, `DataZoneDomainRegion`, and either `DataZoneProjectId` for a project connection or `DataZoneEnvironmentId` for a legacy environment connection. When both identifiers are supplied, the project connection takes precedence.

The following table describes datazone iam parameters.



| Parameter | Default | Behavior | 
| --- | --- | --- | 
| DataZoneDomainId | Unset; required | Domain identifier. | 
| DataZoneDomainRegion | Unset; required | Region containing the domain. | 
| DataZoneProjectId | Unset | Project identifier for a project connection. | 
| DataZoneEnvironmentId | Unset | Environment identifier for a legacy environment connection. | 
| DataZoneEndpointOverride | Unset | Optional DataZone endpoint URI. | 
| User / Password | Default credentials provider chain | Optionally supply both static signing keys; supplying only one fails validation. | 
| WorkGroup | primary | Workgroup name of the project's Athena connection, not the connection name such as project.athena. If the project has more than one Athena connection, the driver uses the connection whose workgroup matches this value. Queries run in this workgroup. | 