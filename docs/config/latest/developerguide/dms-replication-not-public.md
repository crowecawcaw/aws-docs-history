

# dms-replication-not-public

Checks if AWS Database Migration Service (AWS DMS) replication instances are public. The rule is NON\_COMPLIANT if PubliclyAccessible field is set to true. 



**Identifier:** DMS\_REPLICATION\_NOT\_PUBLIC

**Resource Types:** AWS::DMS::ReplicationInstance

**Trigger type:** Periodic

**AWS Region:** All supported AWS regions except South America (Chile) Region

**Parameters:**

None  

## AWS CloudFormation template
<a name="w2aac20c16c17b7d489c19"></a>

To create AWS Config managed rules with AWS CloudFormation templates, see [Creating AWS Config Managed Rules With AWS CloudFormation Templates](aws-config-managed-rules-cloudformation-templates.md).