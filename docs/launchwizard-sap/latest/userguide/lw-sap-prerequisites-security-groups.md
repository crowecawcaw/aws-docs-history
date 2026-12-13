

# Security groups

Launch Wizard for SAP can create security groups automatically during deployment, or you can provide existing security groups. If you let Launch Wizard for SAP create security groups, this page helps you understand what rules are applied. If you prefer to use existing security groups, use this page to ensure they include the required rules.

## LW-managed security groups
<a name="_lw_managed_security_groups"></a>

When you choose **Create new** during deployment, Launch Wizard for SAP creates security groups with the following naming conventions and assigns them to the deployed instances:
+  `_App_SecurityGroup` - assigned to SAP application server instances
+  `_DB_SecurityGroup` - assigned to database instances
+  `WD_Security_Group` - assigned to SAP Web Dispatcher instances (when Web Dispatcher is deployed)
+  `WD_LB_Security_Group` - assigned to the Web Dispatcher load balancer (when a load balancer is deployed)

Launch Wizard for SAP treats these security groups as shared resources. They are not deleted when you delete a deployment or when a deployment rolls back.

### Database security group rules
<a name="_database_security_group_rules"></a>

The database security group allows inbound traffic from all instances in the same security group (inter-database communication) and from application servers:


| Source | Protocol | Port range | 
| --- | --- | --- | 
| All instances in this security group | All | All | 
| All instances in the App security group | TCP | 1-65535 | 
| All instances in the App security group | UDP | 111 | 
| All instances in the App security group | UDP | 2049 | 
| All instances in the App security group | UDP | 4000-4002 | 

The UDP rules (111, 2049, 4000-4002) support NFS communication for shared SAP filesystems.

### Application security group rules
<a name="_application_security_group_rules"></a>

The application security group allows inbound traffic from all instances in the same group and from database servers:


| Source | Protocol | Port range | 
| --- | --- | --- | 
| All instances in this security group | All | All | 
| All instances in the DB security group | TCP | 1-65535 | 

### Web Dispatcher security group rules
<a name="_web_dispatcher_security_group_rules"></a>

When you deploy SAP Web Dispatcher, Launch Wizard for SAP creates the `WD_Security_Group` with the following inbound rules:


| Source | Protocol | Port range | 
| --- | --- | --- | 
| All instances in this security group | All | 1-65535 | 
| Input (your specified CIDR or security group) | TCP | 1-65535 | 
| SAP transport directory security group (distributed and HA) | TCP | 2049 | 

The Web Dispatcher security group allows the following outbound traffic:


| Destination | Protocol | Port range | 
| --- | --- | --- | 
| Application security group | TCP | 8000-8197 | 

### Web Dispatcher load balancer security group rules
<a name="_web_dispatcher_load_balancer_security_group_rules"></a>

When you deploy a load balancer for Web Dispatcher, Launch Wizard for SAP creates the `WD_LB_Security_Group`:

 **Inbound:** 


| Source | Protocol | Port range | 
| --- | --- | --- | 
| Input (your specified CIDR or security group) | TCP | 1-65535 | 

 **Outbound:** 


| Destination | Protocol | Port range | 
| --- | --- | --- | 
| Web Dispatcher security group | All | 8000-8097 | 
| This security group (health checks) | All | 1-65535 | 

## Bring your own security groups
<a name="_bring_your_own_security_groups"></a>

If you select existing security groups during deployment, Launch Wizard for SAP adds the following inbound rules for external connectivity. These rules allow access from the CIDR blocks or security group IDs you specify during deployment.

### Database security group
<a name="_database_security_group"></a>


| Port range | Purpose | 
| --- | --- | 
| 22 | SSH access | 
| 1128-1129 | SAP Host Agent | 
| 4300-4399 | SAP Gateway | 
| 8000-8099 | SAP ICM HTTP | 
| 8443 | SAP ICM HTTPS | 
| 30013-39913 | HANA SQL/MDX (instance 00-99) | 
| 30015-39915 | HANA indexserver (instance 00-99) | 
| 30017-39917 | HANA XS classic (instance 00-99) | 
| 30041-39941 | HANA SQL/MDX TLS (instance 00-99) | 
| 30044-39944 | HANA Web IDE (instance 00-99) | 
| 50013-59914 | SAP Start Service HTTP/HTTPS (instance 00-99) | 

### Application security group
<a name="_application_security_group"></a>


| Port range | Purpose | 
| --- | --- | 
| 22 | SSH access | 
| 3200-3399 | SAP Dispatcher (instance 00-99) | 
| 3600-3699 | SAP Message Server (instance 00-99) | 
| 4237 | SAP Enqueue Replication Server | 
| 8080 | SAP ICM HTTP | 
| 8443 | SAP ICM HTTPS | 

After deployment, you can update the security group rules to restrict port ranges and source addresses to match your specific instance numbers and access requirements.

## Creating security groups through the API
<a name="_creating_security_groups_through_the_api"></a>

When deploying through the API, you can let Launch Wizard for SAP create security groups by setting `CreateSecurityGroup` to `Yes` in the specification JSON. This is an alternative to creating security groups in advance.

```json
{
  "CreateSecurityGroup": "Yes",
  "NewDatabaseSecurityGroupName": "sap-hana-db-sg",
  "NewApplicationSecurityGroupName": "sap-app-sg",
  "NewSecurityGroupRules": "[{\"type\":\"ip\",\"value\":\"10.0.1.0/28\"},{\"type\":\"securityGroupId\",\"value\":\"sg-0abc123def456789a\"}]"
}
```

 `NewSecurityGroupRules` is a stringified JSON array. Each rule specifies either a CIDR block or an existing security group ID that should have inbound access:
+  `{"type":"ip","value":"10.0.1.0/28"}` - allow traffic from a specific CIDR (for example, your bastion or jump box subnet)
+  `{"type":"securityGroupId","value":"sg-0abc123def456789a"}` - allow traffic from instances in the specified security group

**Important**  
The rules you provide in `NewSecurityGroupRules` are applied identically to both the database and application security groups. There is no way to specify different inbound rules per security group through this parameter. Launch Wizard for SAP adds the required inter-tier rules (database to application and vice versa) automatically.  
Scope the rules to the minimum required access - for example, your bastion subnet CIDR or your corporate VPN security group. Avoid using broad CIDR ranges such as your entire VPC CIDR.

For production deployments, we recommend creating security groups in advance with the specific port rules documented above, and using `CreateSecurityGroup` set to `No` with the existing security group IDs. This gives you full control over the inbound rules for each tier. For a comprehensive list of SAP port requirements, see the [SAP TCP/IP Ports of All SAP Products](https://help.sap.com/docs/Security/575a9f0e56f34c6e8138439eefc32b16/616a3c0b1cc748238de9c0341b15c63c.html?locale=en-US) documentation.