

# Deployment guides

The following table lists the deployment patterns available in Launch Wizard for SAP. Choose the guide that matches your target architecture.

For general API concepts that apply to all patterns, including parameter discovery, dry-run validation, and JSON specification formats, see [Additional API details](lw-sap-deploy-api-reference.md).

 **SAP HANA database** 


| Pattern | Description | 
| --- | --- | 
|  [Single instance](lw-sap-deploy-hana-single.md)  | One EC2 instance running SAP HANA database only. | 
|  [High availability](lw-sap-deploy-hana-ha.md)  | Two SAP HANA instances with Pacemaker cluster failover across Availability Zones. | 
|  [Scale-out](lw-sap-deploy-hana-scaleout.md)  | Multiple SAP HANA worker nodes with an optional standby node for large workloads. | 

 **Applications on SAP HANA** 


| Pattern | Description | 
| --- | --- | 
|  [Single instance](lw-sap-deploy-app-hana-single.md)  | SAP application server and SAP HANA database on the same EC2 instance. | 
|  [Distributed](lw-sap-deploy-app-hana-distributed.md)  | Separate EC2 instances for the SAP application server and SAP HANA database. | 
|  [High availability](lw-sap-deploy-app-hana-ha.md)  | SAP application server HA (ASCS/ERS) with SAP HANA HA, across Availability Zones. | 

 **Applications on SAP ASE** 


| Pattern | Description | 
| --- | --- | 
|  [Single instance](lw-sap-deploy-app-ase-single.md)  | SAP application server and SAP ASE database on the same EC2 instance. | 
|  [Distributed](lw-sap-deploy-app-ase-distributed.md)  | Separate EC2 instances for the SAP application server and SAP ASE database. | 

**Topics**
+ [SAP HANA database](lw-sap-deploy-hana.md)
+ [Applications on SAP HANA](lw-sap-deploy-app-hana.md)
+ [Applications on SAP ASE](lw-sap-deploy-app-ase.md)
+ [Additional API details](lw-sap-deploy-api-reference.md)