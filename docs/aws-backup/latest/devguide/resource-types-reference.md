

# Supported resource types reference

When you register a resource provider, AWS Backup discovers the resource targets beneath it and assigns each a standard AWS ARN. This section lists the provider-to-target pairs supported and the resource type identifiers and ARN formats you use in IAM policies, backup plans, and API calls.

## Resource providers and resource targets
<a name="resource-types-provider-target"></a>

The following table shows each resource provider you register and the resource that AWS Backup helps protect beneath it (the resource target).


| Workload | Resource provider (what you register) | Resource target (what gets backed up) | 
| --- | --- | --- | 
| VMware | vCenter Server or standalone ESXi host | Virtual machine | 
| NAS | NAS file share (mount path and protocol) | The same NAS file share | 
| Windows server | Windows server host | Server (file systems) | 
| Linux server | Linux server host | Server (file systems) | 
| SQL Server | Windows host | Database | 
| Oracle | Standalone server or RAC cluster | Database | 

## Resource type identifiers and ARNs
<a name="resource-types-identifiers-arns"></a>

Each protected resource type has an identifier that you use in backup plans and IAM policies, and each resource and recovery point has a standard AWS ARN.


| Resource type | Resource provider types | Resource target type | 
| --- | --- | --- | 
| VMware virtual machines | `VMWARE_VCENTER`, `VMWARE_ESXI` | `VMWARE_VM` | 
| NAS file shares | `NAS_SHARE` | `NAS_FILESYSTEM` | 
| SQL Server databases | `MSSQL_SERVER` | `MSSQL_DATABASE` | 
| Oracle databases | `ORACLEDB_SERVER`, `ORACLEDB_CLUSTER` | `ORACLEDB_DATABASE` | 
| Linux and Windows servers | `SERVER_HOST` | `SERVER_FILESYSTEM` | 

Resource provider ARNs use the format `arn:aws:backup-external:region:account-id:resource-provider:type/id`. Resource target ARNs use the format `arn:aws:backup-external:region:account-id:resource-target:type/id`.

Registered resources behave like any other AWS resource: they are taggable, selectable in backup plans, and usable in IAM policies and cost allocation. The recovery-point ARN uses the `backup` namespace. When you copy a recovery point to another vault, the copy gets its own ARN.