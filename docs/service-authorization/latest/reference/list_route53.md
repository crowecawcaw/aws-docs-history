

# Actions, resources, and condition keys for Amazon Route 53

Amazon Route 53 (service prefix: `route53`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/Route53/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/auth-and-access-control.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/route53/route53.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by Amazon Route 53](#list_route53-operations)
+ [Actions defined by Amazon Route 53](#list_route53-actions-as-permissions)
+ [Permission-only actions for Amazon Route 53](#list_route53-permission-only-actions)
+ [Resource types defined by Amazon Route 53](#list_route53-resources-for-iam-policies)
+ [Condition keys for Amazon Route 53](#list_route53-policy-keys)

## API operations defined by Amazon Route 53
<a name="list_route53-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_route53-actions-as-permissions).




- **   ActivateKeySigningKey  **
  - **IAM action:**  [route53:ActivateKeySigningKey](#list_route53-action-ActivateKeySigningKey) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AssociateVPCWithHostedZone  **
  - **IAM action:**  [route53:AssociateVPCWithHostedZone](#list_route53-action-AssociateVPCWithHostedZone) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   ChangeCidrCollection  **
  - **IAM action:**  [route53:ChangeCidrCollection](#list_route53-action-ChangeCidrCollection) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   ChangeResourceRecordSets  **
  - **IAM action:**  [route53:ChangeResourceRecordSets](#list_route53-action-ChangeResourceRecordSets) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   ChangeTagsForResource  **
  - **IAM action:**  [route53:ChangeTagsForResource](#list_route53-action-ChangeTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   CreateCidrCollection  **
  - **IAM action:**  [route53:CreateCidrCollection](#list_route53-action-CreateCidrCollection) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateHealthCheck  **
  - **IAM action:**  [route53:CreateHealthCheck](#list_route53-action-CreateHealthCheck) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateHealthCheckSource  **
  - **IAM action:**  [route53:ChangeTagsForResource](#list_route53-action-ChangeTagsForResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [route53:CreateHealthCheckSource](#list_route53-action-CreateHealthCheckSource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write

- **   CreateHostedZone  **
  - **IAM action:**  [route53:CreateHostedZone](#list_route53-action-CreateHostedZone) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateKeySigningKey  **
  - **IAM action:**  [route53:CreateKeySigningKey](#list_route53-action-CreateKeySigningKey) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateQueryLoggingConfig  **
  - **IAM action:**  [route53:CreateQueryLoggingConfig](#list_route53-action-CreateQueryLoggingConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateResourceRecordSetProtections  **
  - **IAM action:**  [route53:CreateResourceRecordSetProtections](#list_route53-action-CreateResourceRecordSetProtections) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateReusableDelegationSet  **
  - **IAM action:**  [route53:CreateReusableDelegationSet](#list_route53-action-CreateReusableDelegationSet) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateTrafficPolicy  **
  - **IAM action:**  [route53:CreateTrafficPolicy](#list_route53-action-CreateTrafficPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateTrafficPolicyInstance  **
  - **IAM action:**  [route53:CreateTrafficPolicyInstance](#list_route53-action-CreateTrafficPolicyInstance) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateTrafficPolicyVersion  **
  - **IAM action:**  [route53:CreateTrafficPolicyVersion](#list_route53-action-CreateTrafficPolicyVersion) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateVPCAssociationAuthorization  **
  - **IAM action:**  [route53:CreateVPCAssociationAuthorization](#list_route53-action-CreateVPCAssociationAuthorization) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeactivateKeySigningKey  **
  - **IAM action:**  [route53:DeactivateKeySigningKey](#list_route53-action-DeactivateKeySigningKey) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteCidrCollection  **
  - **IAM action:**  [route53:DeleteCidrCollection](#list_route53-action-DeleteCidrCollection) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteHealthCheck  **
  - **IAM action:**  [route53:DeleteHealthCheck](#list_route53-action-DeleteHealthCheck) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteHealthCheckSource  **
  - **IAM action:**  [route53:DeleteHealthCheckSource](#list_route53-action-DeleteHealthCheckSource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteHostedZone  **
  - **IAM action:**  [route53:DeleteHostedZone](#list_route53-action-DeleteHostedZone) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteKeySigningKey  **
  - **IAM action:**  [route53:DeleteKeySigningKey](#list_route53-action-DeleteKeySigningKey) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteQueryLoggingConfig  **
  - **IAM action:**  [route53:DeleteQueryLoggingConfig](#list_route53-action-DeleteQueryLoggingConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteResourceRecordSetProtections  **
  - **IAM action:**  [route53:DeleteResourceRecordSetProtections](#list_route53-action-DeleteResourceRecordSetProtections) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteReusableDelegationSet  **
  - **IAM action:**  [route53:DeleteReusableDelegationSet](#list_route53-action-DeleteReusableDelegationSet) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteTrafficPolicy  **
  - **IAM action:**  [route53:DeleteTrafficPolicy](#list_route53-action-DeleteTrafficPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteTrafficPolicyInstance  **
  - **IAM action:**  [route53:DeleteTrafficPolicyInstance](#list_route53-action-DeleteTrafficPolicyInstance) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteVPCAssociationAuthorization  **
  - **IAM action:**  [route53:DeleteVPCAssociationAuthorization](#list_route53-action-DeleteVPCAssociationAuthorization) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DisableHostedZoneDNSSEC  **
  - **IAM action:**  [route53:DisableHostedZoneDNSSEC](#list_route53-action-DisableHostedZoneDNSSEC) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DisassociateVPCFromHostedZone  **
  - **IAM action:**  [route53:DisassociateVPCFromHostedZone](#list_route53-action-DisassociateVPCFromHostedZone) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   EnableHostedZoneDNSSEC  **
  - **IAM action:**  [route53:EnableHostedZoneDNSSEC](#list_route53-action-EnableHostedZoneDNSSEC) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetAccountLimit  **
  - **IAM action:**  [route53:GetAccountLimit](#list_route53-action-GetAccountLimit) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetChange  **
  - **IAM action:**  [route53:GetChange](#list_route53-action-GetChange) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   GetCheckerIpRanges  **
  - **IAM action:**  [route53:GetCheckerIpRanges](#list_route53-action-GetCheckerIpRanges) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   GetDNSSEC  **
  - **IAM action:**  [route53:GetDNSSEC](#list_route53-action-GetDNSSEC) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetGeoLocation  **
  - **IAM action:**  [route53:GetGeoLocation](#list_route53-action-GetGeoLocation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   GetHealthCheck  **
  - **IAM action:**  [route53:GetHealthCheck](#list_route53-action-GetHealthCheck) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetHealthCheckCount  **
  - **IAM action:**  [route53:GetHealthCheckCount](#list_route53-action-GetHealthCheckCount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   GetHealthCheckLastFailureReason  **
  - **IAM action:**  [route53:GetHealthCheckLastFailureReason](#list_route53-action-GetHealthCheckLastFailureReason) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   GetHealthCheckSource  **
  - **IAM action:**  [route53:GetHealthCheckSource](#list_route53-action-GetHealthCheckSource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetHealthCheckStatus  **
  - **IAM action:**  [route53:GetHealthCheckStatus](#list_route53-action-GetHealthCheckStatus) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   GetHostedZone  **
  - **IAM action:**  [route53:GetHostedZone](#list_route53-action-GetHostedZone) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   GetHostedZoneChangeBatch  **
  - **IAM action:**  [route53:GetHostedZoneChangeBatch](#list_route53-action-GetHostedZoneChangeBatch)  / **Condition key:**  / **Possible value(s):**  / **Access level:** List
  - **IAM action:**  [route53:ListResourceRecordSets](#list_route53-action-ListResourceRecordSets)  / **Condition key:**  / **Possible value(s):**  / **Access level:** List

- **   GetHostedZoneCount  **
  - **IAM action:**  [route53:GetHostedZoneCount](#list_route53-action-GetHostedZoneCount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   GetHostedZoneLimit  **
  - **IAM action:**  [route53:GetHostedZoneLimit](#list_route53-action-GetHostedZoneLimit) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetQueryLoggingConfig  **
  - **IAM action:**  [route53:GetQueryLoggingConfig](#list_route53-action-GetQueryLoggingConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetReusableDelegationSet  **
  - **IAM action:**  [route53:GetReusableDelegationSet](#list_route53-action-GetReusableDelegationSet) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   GetReusableDelegationSetLimit  **
  - **IAM action:**  [route53:GetReusableDelegationSetLimit](#list_route53-action-GetReusableDelegationSetLimit) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetTrafficPolicy  **
  - **IAM action:**  [route53:GetTrafficPolicy](#list_route53-action-GetTrafficPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetTrafficPolicyInstance  **
  - **IAM action:**  [route53:GetTrafficPolicyInstance](#list_route53-action-GetTrafficPolicyInstance) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetTrafficPolicyInstanceCount  **
  - **IAM action:**  [route53:GetTrafficPolicyInstanceCount](#list_route53-action-GetTrafficPolicyInstanceCount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListCidrBlocks  **
  - **IAM action:**  [route53:ListCidrBlocks](#list_route53-action-ListCidrBlocks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCidrCollections  **
  - **IAM action:**  [route53:ListCidrCollections](#list_route53-action-ListCidrCollections) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCidrLocations  **
  - **IAM action:**  [route53:ListCidrLocations](#list_route53-action-ListCidrLocations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListGeoLocations  **
  - **IAM action:**  [route53:ListGeoLocations](#list_route53-action-ListGeoLocations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListHealthCheckSources  **
  - **IAM action:**  [route53:ListHealthCheckSources](#list_route53-action-ListHealthCheckSources) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListHealthChecks  **
  - **IAM action:**  [route53:ListHealthChecks](#list_route53-action-ListHealthChecks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListHealthChecksBySource  **
  - **IAM action:**  [route53:ListHealthChecksBySource](#list_route53-action-ListHealthChecksBySource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListHostedZoneChangeBatches  **
  - **IAM action:**  [route53:ListHostedZoneChangeBatches](#list_route53-action-ListHostedZoneChangeBatches) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListHostedZones  **
  - **IAM action:**  [route53:ListHostedZones](#list_route53-action-ListHostedZones) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListHostedZonesByName  **
  - **IAM action:**  [route53:ListHostedZonesByName](#list_route53-action-ListHostedZonesByName) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListHostedZonesByVPC  **
  - **IAM action:**  [route53:ListHostedZonesByVPC](#list_route53-action-ListHostedZonesByVPC) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListQueryLoggingConfigs  **
  - **IAM action:**  [route53:ListQueryLoggingConfigs](#list_route53-action-ListQueryLoggingConfigs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResourceRecordSetChanges  **
  - **IAM action:**  [route53:GetHostedZoneChangeBatch](#list_route53-action-GetHostedZoneChangeBatch)  / **Condition key:**  / **Possible value(s):**  / **Access level:** List
  - **IAM action:**  [route53:ListResourceRecordSets](#list_route53-action-ListResourceRecordSets)  / **Condition key:**  / **Possible value(s):**  / **Access level:** List

- **   ListResourceRecordSetProtections  **
  - **IAM action:**  [route53:ListResourceRecordSetProtections](#list_route53-action-ListResourceRecordSetProtections) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResourceRecordSets  **
  - **IAM action:**  [route53:ListResourceRecordSets](#list_route53-action-ListResourceRecordSets) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListReusableDelegationSets  **
  - **IAM action:**  [route53:ListReusableDelegationSets](#list_route53-action-ListReusableDelegationSets) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListTagsForResource  **
  - **IAM action:**  [route53:ListTagsForResource](#list_route53-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListTagsForResources  **
  - **IAM action:**  [route53:ListTagsForResources](#list_route53-action-ListTagsForResources) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListTrafficPolicies  **
  - **IAM action:**  [route53:ListTrafficPolicies](#list_route53-action-ListTrafficPolicies) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTrafficPolicyInstances  **
  - **IAM action:**  [route53:ListTrafficPolicyInstances](#list_route53-action-ListTrafficPolicyInstances) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListTrafficPolicyInstancesByHostedZone  **
  - **IAM action:**  [route53:ListTrafficPolicyInstancesByHostedZone](#list_route53-action-ListTrafficPolicyInstancesByHostedZone) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTrafficPolicyInstancesByPolicy  **
  - **IAM action:**  [route53:ListTrafficPolicyInstancesByPolicy](#list_route53-action-ListTrafficPolicyInstancesByPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTrafficPolicyVersions  **
  - **IAM action:**  [route53:ListTrafficPolicyVersions](#list_route53-action-ListTrafficPolicyVersions) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListVPCAssociationAuthorizations  **
  - **IAM action:**  [route53:ListVPCAssociationAuthorizations](#list_route53-action-ListVPCAssociationAuthorizations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   TestDNSAnswer  **
  - **IAM action:**  [route53:TestDNSAnswer](#list_route53-action-TestDNSAnswer) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   UpdateHealthCheck  **
  - **IAM action:**  [route53:UpdateHealthCheck](#list_route53-action-UpdateHealthCheck) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateHostedZoneComment  **
  - **IAM action:**  [route53:UpdateHostedZoneComment](#list_route53-action-UpdateHostedZoneComment) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateHostedZoneFeatures  **
  - **IAM action:**  [route53:UpdateHostedZoneFeatures](#list_route53-action-UpdateHostedZoneFeatures) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateHostedZoneTier  **
  - **IAM action:**  [route53:UpdateHostedZoneTier](#list_route53-action-UpdateHostedZoneTier) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateTrafficPolicyComment  **
  - **IAM action:**  [route53:UpdateTrafficPolicyComment](#list_route53-action-UpdateTrafficPolicyComment) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateTrafficPolicyInstance  **
  - **IAM action:**  [route53:UpdateTrafficPolicyInstance](#list_route53-action-UpdateTrafficPolicyInstance) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by Amazon Route 53
<a name="list_route53-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [ActivateKeySigningKey](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ActivateKeySigningKey.html)  **
  - **Description:** Grants permission to activate a key-signing key so that it can be used for signing by DNSSEC
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [AssociateVPCWithHostedZone](https://docs.aws.amazon.com/Route53/latest/APIReference/API_AssociateVPCWithHostedZone.html)  **
  - **Description:** Grants permission to associate an additional Amazon VPC with a private hosted zone
  - **Resource types (\*required):** [hostedzone](#list_route53-resource-hostedzone)
  - **Condition keys:** [route53:VPCs](#list_route53-route53_VPCs)
  - **Access level:** Write

- **   [ChangeCidrCollection](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ChangeCidrCollection.html)  **
  - **Description:** Grants permission to create or delete CIDR blocks within a CIDR collection
  - **Resource types (\*required):** [cidrcollection\*](#list_route53-resource-cidrcollection)
  - **Condition keys:**  
  - **Access level:** Write

- **   [ChangeResourceRecordSets](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ChangeResourceRecordSets.html)  **
  - **Description:** Grants permission to create, update, or delete a record, which contains authoritative DNS information for a specified domain or subdomain name
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:** [route53:ChangeResourceRecordSetsActions](#list_route53-route53_ChangeResourceRecordSetsActions)<br />[route53:ChangeResourceRecordSetsNormalizedRecordNames](#list_route53-route53_ChangeResourceRecordSetsNormalizedRecordNames)<br />[route53:ChangeResourceRecordSetsRecordTypes](#list_route53-route53_ChangeResourceRecordSetsRecordTypes)
  - **Access level:** Write

- **   [ChangeTagsForResource](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ChangeTagsForResource.html)  **
  - **Description:** Grants permission to add, edit, or delete tags for a health check, health check source, or hosted zone
  - **Resource types (\*required):** [healthcheck\*](#list_route53-resource-healthcheck) / **Condition keys:**  
  - **Resource types (\*required):** [healthchecksource\*](#list_route53-resource-healthchecksource) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53-aws_TagKeys)
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone) / **Condition keys:**  
  - **Access level:** Tagging, Write

- **   [CreateCidrCollection](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateCidrCollection.html)  **
  - **Description:** Grants permission to create a new CIDR collection
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [CreateHealthCheck](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateHealthCheck.html)  **
  - **Description:** Grants permission to create a new health check, which monitors the health and performance of your web applications, web servers, and other resources
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [CreateHealthCheckSource](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateHealthCheckSource.html)  **
  - **Description:** Grants permission to create a health check source, which Route 53 uses to run health checks against private endpoints in a VPC
  - **Resource types (\*required):** [healthchecksource\*](#list_route53-resource-healthchecksource)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53-aws_TagKeys)
  - **Access level:** Write

- **   [CreateHostedZone](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateHostedZone.html)  **
  - **Description:** Grants permission to create a public hosted zone, which you use to specify how the Domain Name System (DNS) routes traffic on the Internet for a domain, such as example.com, and its subdomains
  - **Resource types (\*required):** 
  - **Condition keys:** [route53:VPCs](#list_route53-route53_VPCs)
  - **Access level:** Write

- **   [CreateKeySigningKey](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateKeySigningKey.html)  **
  - **Description:** Grants permission to create a new key-signing key associated with a hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [CreateQueryLoggingConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateQueryLoggingConfig.html)  **
  - **Description:** Grants permission to create a configuration for DNS query logging
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [CreateResourceRecordSetProtections](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateResourceRecordSetProtections.html)  **
  - **Description:** Grants permission to create protections that block changes to specified records in a hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [CreateReusableDelegationSet](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateReusableDelegationSet.html)  **
  - **Description:** Grants permission to create a delegation set (a group of four name servers) that can be reused by multiple hosted zones
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [CreateTrafficPolicy](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateTrafficPolicy.html)  **
  - **Description:** Grants permission to create a traffic policy, which you use to create multiple DNS records for one domain name (such as example.com) or one subdomain name (such as www.example.com)
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [CreateTrafficPolicyInstance](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateTrafficPolicyInstance.html)  **
  - **Description:** Grants permission to create records in a specified hosted zone based on the settings in a specified traffic policy version
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone) / **Condition keys:**  
  - **Resource types (\*required):** [trafficpolicy\*](#list_route53-resource-trafficpolicy) / **Condition keys:**  
  - **Access level:** Write

- **   [CreateTrafficPolicyVersion](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateTrafficPolicyVersion.html)  **
  - **Description:** Grants permission to create a new version of an existing traffic policy
  - **Resource types (\*required):** [trafficpolicy\*](#list_route53-resource-trafficpolicy)
  - **Condition keys:**  
  - **Access level:** Write

- **   [CreateVPCAssociationAuthorization](https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateVPCAssociationAuthorization.html)  **
  - **Description:** Grants permission to authorize the AWS account that created a specified VPC to submit an AssociateVPCWithHostedZone request, which associates the VPC with a specified hosted zone that was created by a different account
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:** [route53:VPCs](#list_route53-route53_VPCs)
  - **Access level:** Write

- **   [DeactivateKeySigningKey](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeactivateKeySigningKey.html)  **
  - **Description:** Grants permission to deactivate a key-signing key so that it will not be used for signing by DNSSEC
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DeleteCidrCollection](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteCidrCollection.html)  **
  - **Description:** Grants permission to delete a CIDR collection
  - **Resource types (\*required):** [cidrcollection\*](#list_route53-resource-cidrcollection)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DeleteHealthCheck](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteHealthCheck.html)  **
  - **Description:** Grants permission to delete a health check
  - **Resource types (\*required):** [healthcheck\*](#list_route53-resource-healthcheck)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DeleteHealthCheckSource](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteHealthCheckSource.html)  **
  - **Description:** Grants permission to delete a health check source
  - **Resource types (\*required):** [healthchecksource\*](#list_route53-resource-healthchecksource)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteHostedZone](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteHostedZone.html)  **
  - **Description:** Grants permission to delete a hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DeleteKeySigningKey](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteKeySigningKey.html)  **
  - **Description:** Grants permission to delete a key-signing key
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DeleteQueryLoggingConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteQueryLoggingConfig.html)  **
  - **Description:** Grants permission to delete a configuration for DNS query logging
  - **Resource types (\*required):** [queryloggingconfig\*](#list_route53-resource-queryloggingconfig)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DeleteResourceRecordSetProtections](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteResourceRecordSetProtections.html)  **
  - **Description:** Grants permission to delete protections from specified records in a hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DeleteReusableDelegationSet](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteReusableDelegationSet.html)  **
  - **Description:** Grants permission to delete a reusable delegation set
  - **Resource types (\*required):** [delegationset\*](#list_route53-resource-delegationset)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DeleteTrafficPolicy](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteTrafficPolicy.html)  **
  - **Description:** Grants permission to delete a traffic policy
  - **Resource types (\*required):** [trafficpolicy\*](#list_route53-resource-trafficpolicy)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DeleteTrafficPolicyInstance](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteTrafficPolicyInstance.html)  **
  - **Description:** Grants permission to delete a traffic policy instance and all the records that Route 53 created when you created the instance
  - **Resource types (\*required):** [trafficpolicyinstance\*](#list_route53-resource-trafficpolicyinstance)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DeleteVPCAssociationAuthorization](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteVPCAssociationAuthorization.html)  **
  - **Description:** Grants permission to remove authorization for associating an Amazon Virtual Private Cloud with a Route 53 private hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:** [route53:VPCs](#list_route53-route53_VPCs)
  - **Access level:** Write

- **   [DisableHostedZoneDNSSEC](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DisableHostedZoneDNSSEC.html)  **
  - **Description:** Grants permission to disable DNSSEC signing in a specific hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [DisassociateVPCFromHostedZone](https://docs.aws.amazon.com/Route53/latest/APIReference/API_DisassociateVPCFromHostedZone.html)  **
  - **Description:** Grants permission to disassociate an Amazon Virtual Private Cloud from a Route 53 private hosted zone
  - **Resource types (\*required):** [hostedzone](#list_route53-resource-hostedzone)
  - **Condition keys:** [route53:VPCs](#list_route53-route53_VPCs)
  - **Access level:** Write

- **   [EnableHostedZoneDNSSEC](https://docs.aws.amazon.com/Route53/latest/APIReference/API_EnableHostedZoneDNSSEC.html)  **
  - **Description:** Grants permission to enable DNSSEC signing in a specific hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [GetAccountLimit](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetAccountLimit.html)  **
  - **Description:** Grants permission to get the specified limit for the current account, for example, the maximum number of health checks that you can create using the account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetChange](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetChange.html)  **
  - **Description:** Grants permission to get the current status of a request to create, update, or delete one or more records
  - **Resource types (\*required):** [change\*](#list_route53-resource-change)
  - **Condition keys:**  
  - **Access level:** List

- **   [GetCheckerIpRanges](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetCheckerIpRanges.html)  **
  - **Description:** Grants permission to get a list of the IP ranges that are used by Route 53 health checkers to check the health of your resources
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [GetDNSSEC](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetDNSSEC.html)  **
  - **Description:** Grants permission to get information about DNSSEC for a specific hosted zone, including the key-signing keys in the hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetGeoLocation](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetGeoLocation.html)  **
  - **Description:** Grants permission to get information about whether a specified geographic location is supported for Route 53 geolocation records
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [GetHealthCheck](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetHealthCheck.html)  **
  - **Description:** Grants permission to get information about a specified health check
  - **Resource types (\*required):** [healthcheck\*](#list_route53-resource-healthcheck)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetHealthCheckCount](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetHealthCheckCount.html)  **
  - **Description:** Grants permission to get the number of health checks that are associated with the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [GetHealthCheckLastFailureReason](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetHealthCheckLastFailureReason.html)  **
  - **Description:** Grants permission to get the reason that a specified health check failed most recently
  - **Resource types (\*required):** [healthcheck\*](#list_route53-resource-healthcheck)
  - **Condition keys:**  
  - **Access level:** List

- **   [GetHealthCheckSource](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetHealthCheckSource.html)  **
  - **Description:** Grants permission to get information about a specified health check source
  - **Resource types (\*required):** [healthchecksource\*](#list_route53-resource-healthchecksource)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetHealthCheckStatus](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetHealthCheckStatus.html)  **
  - **Description:** Grants permission to get the status of a specified health check
  - **Resource types (\*required):** [healthcheck\*](#list_route53-resource-healthcheck)
  - **Condition keys:**  
  - **Access level:** List

- **   [GetHostedZone](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetHostedZone.html)  **
  - **Description:** Grants permission to get information about a specified hosted zone including the four name servers that Route 53 assigned to the hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** List

- **   [GetHostedZoneChangeBatch](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetHostedZoneChangeBatch.html)  **
  - **Description:** Grants permission to get the records that a specified change batch created, updated, or deleted in a hosted zone, and to list the changes to a specified record in a hosted zone's change history
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** List

- **   [GetHostedZoneCount](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetHostedZoneCount.html)  **
  - **Description:** Grants permission to get the number of hosted zones that are associated with the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [GetHostedZoneLimit](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetHostedZoneLimit.html)  **
  - **Description:** Grants permission to get the specified limit for a specified hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetQueryLoggingConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetQueryLoggingConfig.html)  **
  - **Description:** Grants permission to get information about a specified configuration for DNS query logging
  - **Resource types (\*required):** [queryloggingconfig\*](#list_route53-resource-queryloggingconfig)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetReusableDelegationSet](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetReusableDelegationSet.html)  **
  - **Description:** Grants permission to get information about a specified reusable delegation set, including the four name servers that are assigned to the delegation set
  - **Resource types (\*required):** [delegationset\*](#list_route53-resource-delegationset)
  - **Condition keys:**  
  - **Access level:** List

- **   [GetReusableDelegationSetLimit](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetReusableDelegationSetLimit.html)  **
  - **Description:** Grants permission to get the maximum number of hosted zones that you can associate with the specified reusable delegation set
  - **Resource types (\*required):** [delegationset\*](#list_route53-resource-delegationset)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetTrafficPolicy](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetTrafficPolicy.html)  **
  - **Description:** Grants permission to get information about a specified traffic policy version
  - **Resource types (\*required):** [trafficpolicy\*](#list_route53-resource-trafficpolicy)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetTrafficPolicyInstance](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetTrafficPolicyInstance.html)  **
  - **Description:** Grants permission to get information about a specified traffic policy instance
  - **Resource types (\*required):** [trafficpolicyinstance\*](#list_route53-resource-trafficpolicyinstance)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetTrafficPolicyInstanceCount](https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetTrafficPolicyInstanceCount.html)  **
  - **Description:** Grants permission to get the number of traffic policy instances that are associated with the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListCidrBlocks](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListCidrBlocks.html)  **
  - **Description:** Grants permission to get a list of the CIDR blocks within a specified CIDR collection
  - **Resource types (\*required):** [cidrcollection\*](#list_route53-resource-cidrcollection)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListCidrCollections](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListCidrCollections.html)  **
  - **Description:** Grants permission to get a list of the CIDR collections that are associated with the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListCidrLocations](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListCidrLocations.html)  **
  - **Description:** Grants permission to get a list of the CIDR locations that belong to a specified CIDR collection
  - **Resource types (\*required):** [cidrcollection\*](#list_route53-resource-cidrcollection)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListGeoLocations](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListGeoLocations.html)  **
  - **Description:** Grants permission to get a list of geographic locations that Route 53 supports for geolocation
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListHealthCheckSources](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListHealthCheckSources.html)  **
  - **Description:** Grants permission to get a list of the health check sources that are associated with the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListHealthChecks](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListHealthChecks.html)  **
  - **Description:** Grants permission to get a list of the health checks that are associated with the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListHealthChecksBySource](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListHealthChecksBySource.html)  **
  - **Description:** Grants permission to get a list of the health checks that use a specified health check source
  - **Resource types (\*required):** [healthchecksource\*](#list_route53-resource-healthchecksource)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListHostedZoneChangeBatches](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListHostedZoneChangeBatches.html)  **
  - **Description:** Grants permission to get a list of the change batches in a specified hosted zone's change history
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListHostedZones](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListHostedZones.html)  **
  - **Description:** Grants permission to get a list of the public and private hosted zones that are associated with the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListHostedZonesByName](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListHostedZonesByName.html)  **
  - **Description:** Grants permission to get a list of your hosted zones in lexicographic order. Hosted zones are sorted by name with the labels reversed, for example, com.example.www
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListHostedZonesByVPC](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListHostedZonesByVPC.html)  **
  - **Description:** Grants permission to get a list of all the private hosted zones that a specified VPC is associated with
  - **Resource types (\*required):** 
  - **Condition keys:** [route53:VPCs](#list_route53-route53_VPCs)
  - **Access level:** List

- **   [ListQueryLoggingConfigs](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListQueryLoggingConfigs.html)  **
  - **Description:** Grants permission to list the configurations for DNS query logging that are associated with the current AWS account or the configuration that is associated with a specified hosted zone
  - **Resource types (\*required):** [hostedzone](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListResourceRecordSetProtections](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListResourceRecordSetProtections.html)  **
  - **Description:** Grants permission to list the record protections in a specified hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListResourceRecordSets](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListResourceRecordSets.html)  **
  - **Description:** Grants permission to list the records in a specified hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListReusableDelegationSets](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListReusableDelegationSets.html)  **
  - **Description:** Grants permission to list the reusable delegation sets that are associated with the current AWS account. 
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListTagsForResource](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to list tags for one health check, health check source, or hosted zone
  - **Resource types (\*required):** [healthcheck](#list_route53-resource-healthcheck) / **Condition keys:**  
  - **Resource types (\*required):** [healthchecksource](#list_route53-resource-healthchecksource) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [hostedzone](#list_route53-resource-hostedzone) / **Condition keys:**  
  - **Access level:** Read

- **   [ListTagsForResources](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListTagsForResources.html)  **
  - **Description:** Grants permission to list tags for up to 10 health checks, health check sources, or hosted zones
  - **Resource types (\*required):** [healthcheck](#list_route53-resource-healthcheck) / **Condition keys:**  
  - **Resource types (\*required):** [healthchecksource](#list_route53-resource-healthchecksource) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [hostedzone](#list_route53-resource-hostedzone) / **Condition keys:**  
  - **Access level:** Read

- **   [ListTrafficPolicies](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListTrafficPolicies.html)  **
  - **Description:** Grants permission to get information about the latest version for every traffic policy that is associated with the current AWS account. Policies are listed in the order in which they were created
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListTrafficPolicyInstances](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListTrafficPolicyInstances.html)  **
  - **Description:** Grants permission to get information about the traffic policy instances that you created by using the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListTrafficPolicyInstancesByHostedZone](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListTrafficPolicyInstancesByHostedZone.html)  **
  - **Description:** Grants permission to get information about the traffic policy instances that you created in a specified hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListTrafficPolicyInstancesByPolicy](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListTrafficPolicyInstancesByPolicy.html)  **
  - **Description:** Grants permission to get information about the traffic policy instances that you created using a specified traffic policy version
  - **Resource types (\*required):** [trafficpolicy\*](#list_route53-resource-trafficpolicy)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListTrafficPolicyVersions](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListTrafficPolicyVersions.html)  **
  - **Description:** Grants permission to get information about all the versions for a specified traffic policy
  - **Resource types (\*required):** [trafficpolicy\*](#list_route53-resource-trafficpolicy)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListVPCAssociationAuthorizations](https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListVPCAssociationAuthorizations.html)  **
  - **Description:** Grants permission to get a list of the VPCs that were created by other accounts and that can be associated with a specified hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** List

- **   [TestDNSAnswer](https://docs.aws.amazon.com/Route53/latest/APIReference/API_TestDNSAnswer.html)  **
  - **Description:** Grants permission to get the value that Route 53 returns in response to a DNS query for a specified record name and type
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [UpdateHealthCheck](https://docs.aws.amazon.com/Route53/latest/APIReference/API_UpdateHealthCheck.html)  **
  - **Description:** Grants permission to update an existing health check
  - **Resource types (\*required):** [healthcheck\*](#list_route53-resource-healthcheck)
  - **Condition keys:**  
  - **Access level:** Write

- **   [UpdateHostedZoneComment](https://docs.aws.amazon.com/Route53/latest/APIReference/API_UpdateHostedZoneComment.html)  **
  - **Description:** Grants permission to update the comment for a specified hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [UpdateHostedZoneFeatures](https://docs.aws.amazon.com/Route53/latest/APIReference/API_UpdateHostedZoneFeatures.html)  **
  - **Description:** Grants permission to update features for a specified hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [UpdateHostedZoneTier](https://docs.aws.amazon.com/Route53/latest/APIReference/API_UpdateHostedZoneTier.html)  **
  - **Description:** Grants permission to update the tier for a specified hosted zone
  - **Resource types (\*required):** [hostedzone\*](#list_route53-resource-hostedzone)
  - **Condition keys:**  
  - **Access level:** Write

- **   [UpdateTrafficPolicyComment](https://docs.aws.amazon.com/Route53/latest/APIReference/API_UpdateTrafficPolicyComment.html)  **
  - **Description:** Grants permission to update the comment for a specified traffic policy version
  - **Resource types (\*required):** [trafficpolicy\*](#list_route53-resource-trafficpolicy)
  - **Condition keys:**  
  - **Access level:** Write

- **   [UpdateTrafficPolicyInstance](https://docs.aws.amazon.com/Route53/latest/APIReference/API_UpdateTrafficPolicyInstance.html)  **
  - **Description:** Grants permission to update the records in a specified hosted zone that were created based on the settings in a specified traffic policy version
  - **Resource types (\*required):** [trafficpolicyinstance\*](#list_route53-resource-trafficpolicyinstance)
  - **Condition keys:**  
  - **Access level:** Write



## Permission-only actions for Amazon Route 53
<a name="list_route53-permission-only-actions"></a>

The following actions are defined by Amazon Route 53 but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [CreateIpGuardrailPolicy](https://docs.aws.amazon.com/vpc/latest/ipam/iam-ipam-managed-pol.html#iam-ipam-managed-pol-AWSIPAMServiceRolePolicy)  | Grants permission to create an IP guardrail policy |  |   | Write | 
|   [DeleteIpGuardrailPolicy](https://docs.aws.amazon.com/vpc/latest/ipam/iam-ipam-managed-pol.html#iam-ipam-managed-pol-AWSIPAMServiceRolePolicy)  | Grants permission to delete an IP guardrail policy |  |   | Write | 
|   [GetIpGuardrailPolicy](https://docs.aws.amazon.com/vpc/latest/ipam/iam-ipam-managed-pol.html#iam-ipam-managed-pol-AWSIPAMServiceRolePolicy)  | Grants permission to get information about an IP guardrail policy |  |   | Read | 
|   [ListIpGuardrailPolicies](https://docs.aws.amazon.com/vpc/latest/ipam/iam-ipam-managed-pol.html#iam-ipam-managed-pol-AWSIPAMServiceRolePolicy)  | Grants permission to list the IP guardrail policies in an organization |  |   | List | 
|   [UpdateIpGuardrailPolicy](https://docs.aws.amazon.com/vpc/latest/ipam/iam-ipam-managed-pol.html#iam-ipam-managed-pol-AWSIPAMServiceRolePolicy)  | Grants permission to update the rules of an IP guardrail policy |  |   | Write | 

## Resource types defined by Amazon Route 53
<a name="list_route53-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [change](https://docs.aws.amazon.com/Route53/latest/APIReference/API_Change.html)  | arn:${Partition}:route53:::change/${Id} |   | 
|  [cidrcollection](API_CidrCollection.html)  | arn:${Partition}:route53:::cidrcollection/${Id} |   | 
|  [delegationset](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-concepts.html#route-53-concepts-reusable-delegation-set)  | arn:${Partition}:route53:::delegationset/${Id} |   | 
|  [healthcheck](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-concepts.html#route-53-concepts-health-check)  | arn:${Partition}:route53:::healthcheck/${Id} |   | 
|  [healthchecksource](https://docs.aws.amazon.com/Route53/latest/APIReference/API_HealthCheckSource.html)  | arn:${Partition}:route53:::healthchecksource/${Id} | [aws:ResourceTag/${TagKey}](#list_route53-aws_ResourceTag___TagKey_) | 
|  [hostedzone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-concepts.html#route-53-concepts-hosted-zone)  | arn:${Partition}:route53:::hostedzone/${Id} |   | 
|  [queryloggingconfig](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/query-logs.html)  | arn:${Partition}:route53:::queryloggingconfig/${Id} |   | 
|  [trafficpolicy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/traffic-policies.html)  | arn:${Partition}:route53:::trafficpolicy/${Id} |   | 
|  [trafficpolicyinstance](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/traffic-policy-records.html)  | arn:${Partition}:route53:::trafficpolicyinstance/${Id} |   | 

## Condition keys for Amazon Route 53
<a name="list_route53-policy-keys"></a>

Amazon Route 53 defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by a tag's key and value in a request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters actions based on the presence of tag key-value pairs in the request | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the tag keys in a request | ArrayOfString | 
|   [route53:ChangeResourceRecordSetsActions](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/specifying-conditions-route53.html#route53_rrsetConditionKeys)  | Filters access by the change actions, CREATE, UPSERT, or DELETE, in a ChangeResourceRecordSets request | ArrayOfString | 
|   [route53:ChangeResourceRecordSetsNormalizedRecordNames](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/specifying-conditions-route53.html#route53_rrsetConditionKeys)  | Filters access by the normalized DNS record names in a ChangeResourceRecordSets request | ArrayOfString | 
|   [route53:ChangeResourceRecordSetsRecordTypes](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/specifying-conditions-route53.html#route53_rrsetConditionKeys)  | Filters access by the DNS record types in a ChangeResourceRecordSets request | ArrayOfString | 
|   [route53:VPCs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/specifying-conditions-route53.html#route53_rrsetConditionKeys)  | Filters access by VPCs in request | String | 