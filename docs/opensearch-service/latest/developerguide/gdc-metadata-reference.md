

# Metadata reference for OpenSearch assets in the AWS Glue Data Catalog

Each OpenSearch asset in the AWS Glue Data Catalog stores its metadata in forms. For the asset types and their identifiers, see [Cataloged resources](gdc-integration.md#gdc-whats-cataloged). Every asset has the `catalog::Resource` form, which holds the resource name and, for collections and domains, the description.

The catalog doesn't include the network and data access policies of collections, or the access policies, advanced options, and VPC configuration of domains.

## Domains
<a name="gdc-metadata-domains"></a>

The `amazon.opensearch::OpenSearchDomain` form contains the following fields. A field inside a nested object is shown with a dot, such as `ebs.volumeType`.


| Field | Description | Values | 
| --- | --- | --- | 
| domainId | The domain ID, in the form {{account-id}}/{{domain-name}}. | For example, 111122223333/my-domain | 
| engine | The search engine that the domain runs. | OpenSearch, Elasticsearch | 
| engineVersion | The engine version, in the form OpenSearch\_X.Y or Elasticsearch\_X.Y. | For example, OpenSearch\_2.19 | 
| engineMode | The engine mode of the domain. | General, Optimized | 
| useCase | The primary use case of the domain. | Search, Vector, Observability, Mixed | 
| status | The domain status. | Creating, Active, Modifying, UpgradingEngineVersion, UpdatingServiceSoftware, Isolated | 
| serviceSoftwareVersion | The service software version that the domain runs. | A string | 
| networkAccess | Whether the domain is reachable from the public internet or only from within a VPC. | Public, Vpc | 
| ipAddressType | The type of IP addresses that the domain endpoints support. | Ipv4, Dualstack | 
| endpoint | The public endpoint for index, search, and data upload requests. For a domain with VPC network access, use vpcEndpoint. | A host name | 
| endpointV2 | The dual-stack public endpoint. Present only for public domains with dual-stack IP addresses. | A host name | 
| vpcEndpoint | The VPC endpoint for index, search, and data upload requests. Present only for domains with VPC network access. | A host name | 
| vpcEndpointV2 | The dual-stack VPC endpoint. Present only for VPC domains with dual-stack IP addresses. | A host name | 
| instanceType | The instance type of the data nodes. | For example, r7g.large.search | 
| instanceCount | The number of data nodes. | A number | 
| clusterManagerEnabled | Whether dedicated cluster manager nodes are enabled. | Enabled, Disabled | 
| clusterManagerInstanceType | The instance type of the dedicated cluster manager nodes. Present only when dedicated cluster manager nodes are enabled. | For example, m7g.large.search | 
| clusterManagerInstanceCount | The number of dedicated cluster manager nodes. Present only when dedicated cluster manager nodes are enabled. | A number | 
| zoneAwareness | Whether the domain spreads its nodes across multiple Availability Zones. | Enabled, Disabled | 
| availabilityZoneCount | The number of Availability Zones the domain uses. 1 when zone awareness is disabled. | A number | 
| multiAzWithStandby | Whether the domain is deployed across multiple Availability Zones with a standby zone. | Enabled, Disabled | 
| warmStorage | Whether UltraWarm storage is enabled. | Enabled, Disabled | 
| warmInstanceType | The instance type of the UltraWarm nodes. Present only when UltraWarm storage is enabled. | For example, ultrawarm1.medium.search | 
| warmInstanceCount | The number of UltraWarm nodes. Present only when UltraWarm storage is enabled. | A number | 
| coldStorage | Whether cold storage is enabled. | Enabled, Disabled | 
| coordinatorNode.enabled | Whether coordinator nodes are enabled. | Enabled, Disabled | 
| coordinatorNode.instanceType | The instance type of the coordinator nodes. | A string | 
| coordinatorNode.instanceCount | The number of coordinator nodes. | A number | 
| ebs.enabled | Whether EBS volumes are attached to the data nodes. | Enabled, Disabled | 
| ebs.volumeType | The EBS volume type. | For example, gp3 | 
| ebs.volumeSizeInGibibytes | The size of each EBS volume, in gibibytes. | A number | 
| ebs.iops | The baseline IOPS of each EBS volume. Present only for gp3 and io1 volumes. | A number | 
| ebs.throughputInMebibytesPerSecond | The throughput of each EBS volume, in mebibytes per second. Present only for gp3 volumes. | A number | 
| encryptionAtRest | Whether encryption of data at rest is enabled. | Enabled, Disabled | 
| nodeToNodeEncryption.enabled | Whether node-to-node encryption is enabled. | Enabled, Disabled | 
| enforceHttps | Whether the domain requires that all traffic arrives over HTTPS. | Enabled, Disabled | 
| tlsSecurityPolicy | The TLS security policy applied to the HTTPS endpoint of the domain. | For example, Policy-Min-TLS-1-2-2019-07 | 
| customEndpointEnabled | Whether a custom endpoint is enabled. | Enabled, Disabled | 
| customEndpoint | The fully qualified domain name of the custom endpoint. Present only when a custom endpoint is enabled. | A host name | 
| customEndpointCertificateArn | The ARN of the AWS Certificate Manager certificate for the custom endpoint. Present only when a custom endpoint is enabled. | An ARN | 
| fineGrainedAccessControl | Whether fine-grained access control is enabled. | Enabled, Disabled | 
| internalUserDatabase | Whether the fine-grained access control internal user database is enabled. | Enabled, Disabled | 
| samlAuthentication | Whether SAML authentication for OpenSearch Dashboards is enabled. | Enabled, Disabled | 
| jwtAuthentication | Whether JWT authentication is enabled. | Enabled, Disabled | 
| iamFederation | Whether IAM identity federation is enabled. | Enabled, Disabled | 
| cognitoAuthentication | Whether Amazon Cognito authentication for OpenSearch Dashboards is enabled. | Enabled, Disabled | 
| identityCenterApiAccess | Whether IAM Identity Center API access is enabled. | Enabled, Disabled | 
| identityCenterInstanceArn | The ARN of the IAM Identity Center instance integrated with the domain. | An ARN | 
| identityCenterApplicationArn | The ARN of the IAM Identity Center application integrated with the domain. | An ARN | 
| naturalLanguageQueryGeneration | Whether natural language query generation is enabled. | Enabled, Disabled | 
| s3VectorsEngine | Whether the S3 vectors engine is enabled. | Enabled, Disabled | 
| serverlessVectorAcceleration | Whether serverless vector acceleration is enabled. | Enabled, Disabled | 
| autoTuneState | The current state of Auto-Tune. | Enabled, Disabled, EnableInProgress, DisableInProgress, DisabledAndRollbackScheduled, DisabledAndRollbackInProgress, DisabledAndRollbackComplete, DisabledAndRollbackError, Error | 
| autoTuneUseOffPeakWindow | Whether Auto-Tune deploys changes during the off-peak window. | Enabled, Disabled | 
| offPeakWindow.enabled | Whether the off-peak window is enabled. | Enabled, Disabled | 
| offPeakWindow.startHourUtc | The hour, in UTC, at which the off-peak window starts. | A number | 
| offPeakWindow.startMinuteUtc | The minute, in UTC, at which the off-peak window starts. | A number | 
| autoSoftwareUpdate | Whether automatic service software updates are enabled. | Enabled, Disabled | 
| useLatestServiceSoftwareForBlueGreen | Whether blue/green deployments use the latest available service software. | Enabled, Disabled | 
| deploymentStrategy.strategy | The deployment strategy that the domain uses for configuration changes. | Default, CapacityOptimized | 
| indexSlowLogs.enabled | Whether index slow logs are published to Amazon CloudWatch Logs. | Enabled, Disabled | 
| indexSlowLogs.logGroupArn | The ARN of the CloudWatch Logs log group that index slow logs are published to. | An ARN | 
| searchSlowLogs.enabled | Whether search slow logs are published to Amazon CloudWatch Logs. | Enabled, Disabled | 
| searchSlowLogs.logGroupArn | The ARN of the CloudWatch Logs log group that search slow logs are published to. | An ARN | 
| applicationLogs.enabled | Whether application logs are published to Amazon CloudWatch Logs. | Enabled, Disabled | 
| applicationLogs.logGroupArn | The ARN of the CloudWatch Logs log group that application logs are published to. | An ARN | 
| auditLogs.enabled | Whether audit logs are published to Amazon CloudWatch Logs. | Enabled, Disabled | 
| auditLogs.logGroupArn | The ARN of the CloudWatch Logs log group that audit logs are published to. | An ARN | 

Endpoints appear after the domain becomes active. Instance types use the `.search` suffix, for example `r7g.large.search`. If encryption at rest is enabled, the `catalog::Encryption` form contains the ARN of the AWS Key Management Service (AWS KMS) key that encrypts the domain, whether that's the AWS managed key (`aws/es`) or a customer managed key.

## Collections
<a name="gdc-metadata-collections"></a>

The `amazon.opensearch::OpenSearchCollection` form contains the following fields.


| Field | Description | Values | 
| --- | --- | --- | 
| collectionId | The collection ID. | For example, k7v2m9x4q1w8e5r3t6y0 | 
| collectionType | The collection type. For more information, see [Choosing a collection type](serverless-overview.md#serverless-usecase). | SEARCH, VECTORSEARCH, TIMESERIES | 
| status | The collection status. | CREATING, ACTIVE, UPDATING, DELETING, FAILED, UPDATE\_FAILED | 
| collectionEndpoint | The endpoint for index and search requests. | For example, https://k7v2m9x4q1w8e5r3t6y0.us-east-1.aoss.amazonaws.com | 
| fipsCollectionEndpoint | The FIPS endpoint, if the collection has one. | For example, https://k7v2m9x4q1w8e5r3t6y0.us-east-1.aoss-fips.amazonaws.com | 
| standbyReplicas | Whether the collection uses standby replicas. | ENABLED, DISABLED | 
| deletionProtection | Whether deletion protection is turned on. | ENABLED, DISABLED | 
| serverlessVectorAcceleration | The serverless vector acceleration setting. | ENABLED, DISABLED, ALLOWED | 
| collectionGroupName | The collection group, if the collection belongs to one. For more information, see [Amazon OpenSearch Serverless collection groups](serverless-collection-groups.md). | For example, storefront | 
| generation | The collection generation. | CLASSIC, NEXTGEN | 

If the collection is encrypted with a customer managed AWS KMS key, the `catalog::Encryption` form contains the key ARN in `kmsKeyId`. Collections encrypted with an AWS owned key don't have this form.

## Indexes
<a name="gdc-metadata-indexes"></a>

The `amazon.opensearch::OpenSearchIndex` form contains `settings`, a map of the index settings that `GET /{{index-name}}` returns. The map leaves out three settings that the asset holds elsewhere: `index.uuid` is the last part of the asset identifier, `index.creation_date` is the asset's creation time, and `index.provided_name` is the asset name. The keys use the dotted OpenSearch format, such as `index.number_of_shards`, `index.refresh_interval`, and `index.knn`. All values are strings.

The `catalog::RelatedTo` form links the index to its collection in `belongsTo`.

## Index fields
<a name="gdc-metadata-index-fields"></a>

Each field in the index mapping is a separate item in the index's `fields` list. The item name is the full field path, such as `title` or `title.keyword`. Multi-fields and fields inside objects appear as their own items. You can attach glossary terms to individual fields.
+ An `object` field isn't cataloged as a field, but its subfields are. A `nested` field and its subfields are both cataloged.
+ A field whose full path is longer than 255 characters isn't cataloged. The rest of the index is cataloged.

Each field item has the `amazon.opensearch::OpenSearchField` form. Each field in the form matches the OpenSearch mapping parameter of the same name. The form contains a field only when the mapping sets it.


| Field | Mapping parameter | Description | 
| --- | --- | --- | 
| type | type | The field type, such as text, keyword, date, or knn\_vector. | 
| index | index | Whether the field is searchable: true or false. | 
| docValues | doc\_values | Whether the field supports sorting and aggregations: true or false. | 
| analyzer | analyzer | The analyzer used at index time. | 
| searchAnalyzer | search\_analyzer | The analyzer used at search time. | 
| normalizer | normalizer | The normalizer for a keyword field. | 
| copyTo | copy\_to | The field that this field's values are copied to. | 
| format | format | The date format of a date field. | 
| meta | meta | The field's metadata, as a JSON string. | 
| path | path | For an alias field, the field that the alias points to. | 

Other mapping parameters aren't cataloged. For example, the `dimension` and `method` of a `knn_vector` field, `ignore_above`, and `scaling_factor` aren't in the catalog.