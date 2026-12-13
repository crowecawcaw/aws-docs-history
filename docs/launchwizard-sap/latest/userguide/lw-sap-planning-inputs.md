

# Plan your deployment inputs

Launch Wizard for SAP provides default values for hostnames, SIDs, and instance numbers that are suitable for proof-of-concept or sandbox deployments. However, if you are using Launch Wizard for SAP to deploy more than one SAP landscape - or plan to in the future - it is worth defining your inputs before your first production deployment. Renaming SAP systems after installation is complex and disruptive. Defining your naming conventions and infrastructure settings before your first deployment avoids rework.

## Naming conventions
<a name="_naming_conventions"></a>

A naming standard for SAP on AWS typically covers the following elements:
+  **Hostnames** - Include identifiers for the SAP component (ASCS, APP, DB), the landscape or environment (production, quality, development), and the SAP product (ECC, S/4HANA, BW). For example, `s4pdb01` could represent S/4HANA, production, database, instance 01. Keep hostnames under 13 characters (the Launch Wizard for SAP maximum) and avoid embedding information that changes over time, such as instance types.
+  **SAP System IDs (SIDs)** - SIDs are three characters and must be unique within a transport domain. Consider encoding the product, environment, and role into the SID. For example, `EPH` for ECC production HANA, `BQS` for BW quality SAP. If you deploy both an SAP application and a HANA database on the same system, you must use different SIDs for each.
+  **SAP group ID (`SapSysGroupId`)** - The `sapsys` group ID must be consistent across all SAP systems that share filesystems (such as transport directories via Amazon EFS) or participate in HA clusters. Plan this value before your first deployment.
+  **Instance numbers** - Instance numbers (00-97) determine TCP port allocations and must be unique per host. Define a consistent numbering scheme across landscapes - for example, application server 00, ASCS 01, ERS 02, Web Dispatcher 05, HANA 09. This makes security group rules predictable and simplifies troubleshooting.
+  **Overlay IP addresses** - For high availability deployments, each cluster requires a unique overlay IP outside the VPC CIDR. Document the overlay IP allocation alongside the hostname standard.

Start with the simplest convention that supports your current landscapes and leaves room to grow. Test your convention against edge cases: a system with both ABAP and Java stacks, a quality environment that hosts multiple SIDs, or a landscape where the production HANA standby runs on quality hardware. For detailed SAP guidance on hostname resolution and virtual hostnames, refer to [SAP Note 962955 - Recommendations for SAP HANA TCP/IP hostname](https://me.sap.com/notes/962955) and [SAP Note 129997 - TCP/IP: Various Issues and Solutions for SAP Hostname](https://me.sap.com/notes/129997).

## Reusable infrastructure configurations
<a name="lw-sap-infrastructure-configs"></a>

When deploying through the Launch Wizard for SAP console, you can save your infrastructure settings as a reusable configuration. This ensures consistency between deployments in the same landscape and reduces the chance of configuration errors when adding systems such as additional application servers or quality assurance environments.

A configuration stores the VPC, subnets (including Availability Zone selection for HA patterns), security groups, key pair, SAPSYS group ID, proxy settings, and DNS/Route 53 configuration. Settings that are specific to each deployment - such as SAP SIDs, hostnames, instance numbers, instance types, storage options, S3 media location, overlay IP addresses, and backup settings - are not saved and must be entered for each deployment.

Create a new configuration during your first deployment in a landscape. For subsequent deployments in the same landscape, reuse the existing configuration. Create a new configuration when deploying into a different VPC, environment, or when different security group rules are needed.

### Create, view, and delete configurations
<a name="_create_view_and_delete_configurations"></a>

 **To create a configuration:** 

You can create an infrastructure configuration during any deployment. On the infrastructure settings step, choose **Create new** and provide your environment settings. Launch Wizard for SAP saves it for reuse.

 **To view existing configurations:** 

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard).

1. In the navigation pane, choose **Infrastructure configurations**.

1. Select a configuration to view its saved settings.

 **To delete a configuration:** 

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard).

1. In the navigation pane, choose **Infrastructure configurations**.

1. Select the configuration and choose **Delete**.

Deleting a configuration does not affect existing deployments that used it.