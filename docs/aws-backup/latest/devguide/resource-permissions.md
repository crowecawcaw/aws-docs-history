

# Resource permissions for backup

Registering and protecting a resource involves two kinds of permissions. One kind is the AWS permissions that AWS Backup and your appliance role use in your account. The other is the source-side privileges your appliance needs to connect to each workload.

## AWS permissions
<a name="permissions-aws"></a>

AWS Backup uses the following AWS permissions in your account:
+ **Secrets Manager read access** – For workloads that use credentials, your appliance IAM role must be able to read the AWS Secrets Manager secret that holds the credentials. For a secret in another account, its resource policy and AWS KMS key policy must grant read access to that appliance role.
+ **Backup and restore roles** – Use your AWS Backup service role for backup, copy, and restore operations, as you do for AWS resources.

## Source-side privileges for each workload
<a name="permissions-source-side"></a>

Each workload requires specific privileges or accounts on the source so that your appliance can discover and back up resources. The following summarizes the requirements for each workload. For details, see [Preparing resources for backup](prepare-resources.md).
+ **VMware** – A vCenter or ESXi account with privileges to discover VMs and create snapshots.
+ **NAS (NFS)** – IP allowlisting for the appliance node IPs on the NAS server (no credentials).
+ **NAS (SMB)** – A username and password stored in an AWS Secrets Manager secret, with read-only access for backup and read and write for restore.
+ **SQL Server** – The agent's Windows service must run as a domain account. That account must be a local administrator, hold the sysadmin role in SQL Server, and have the Log on as a service right. See [Preparing SQL Server databases](prepare-resources.md#prepare-sql-server).
+ **Oracle** – OS authentication only. The agent runs as root or a dedicated account with SYSDBA or SYSBACKUP.
+ **Linux and Windows servers** – The agent is installed with local administrator or local system privileges on each server.