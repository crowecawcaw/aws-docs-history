

# Supported versions for Launch Wizard for SAP

 **Topics** 
+  [Operating systems](#lw-sap-supported-versions-os) 
+  [Databases](#lw-sap-supported-versions-db) 
+  [SAP applications on SAP HANA](#lw-sap-supported-versions-apps-hana) 
+  [SAP applications on SAP ASE](#lw-sap-supported-versions-apps-ase) 
+  [SAP Web Dispatcher](#lw-sap-supported-versions-webdisp) 
+  [Regions](#lw-sap-supported-versions-regions) 

## Operating systems
<a name="lw-sap-supported-versions-os"></a>

### Red Hat Enterprise Linux
<a name="_red_hat_enterprise_linux"></a>


| Operating system | Versions | Supported deployment patterns | 
| --- | --- | --- | 
| Red Hat Enterprise Linux for SAP Solutions | 8.4, 8.6, 8.8, 8.10 | All | 
| Red Hat Enterprise Linux for SAP Solutions | 9.0, 9.2, 9.4, 9.6, 9.8 | All | 
| Red Hat Enterprise Linux for SAP Solutions | 10.0 | All except SAP ASE | 

RHEL for SAP Solutions is available on the [AWS Marketplace](https://aws.amazon.com/marketplace/search/results?searchTerms=rhel+sap) website. RHEL for SAP Solutions includes high availability packages and SAP-specific kernel tuning.

### SUSE Linux Enterprise Server
<a name="_suse_linux_enterprise_server"></a>


| Operating system | Versions | Supported deployment patterns | 
| --- | --- | --- | 
| SUSE Linux Enterprise Server for SAP Applications | 12 SP5 | All | 
| SUSE Linux Enterprise Server for SAP Applications | 15 SP4, SP5, SP6, SP7 | All | 
| SUSE Linux Enterprise Server (without "for SAP") | 12 SP5 | All except high availability | 
| SUSE Linux Enterprise Server (without "for SAP") | 15 SP5, SP6, SP7 | All except high availability | 

High availability (HA) patterns require the "for SAP Applications" variant because it includes the required HA cluster packages (Pacemaker, Corosync) and SAP HANA system replication resource agents.

### Custom AMIs
<a name="_custom_amis"></a>


| Operating system | Versions | Supported deployment patterns | 
| --- | --- | --- | 
| Bring Your Own Image (custom Amazon Machine Image) | Any supported version | All | 

For more information about supported marketplace images and custom AMI requirements, see [Operating system images](lw-sap-prerequisites-os-images.md).

## Databases
<a name="lw-sap-supported-versions-db"></a>


| Database | Version | Supported service packs | Deployment patterns | 
| --- | --- | --- | --- | 
| SAP HANA | 2.0 | SPS05 (Rev59\+), SPS06, SPS07, SPS08 | Single instance, High availability, Scale-out | 
| SAP ASE | 16 | SP04 PL04\+ | Single instance, Distributed | 

We recommend using the latest available revision or patch level. For supported combinations of database version and operating system, see [SAP Note 2235581 - SAP HANA on AWS: Supported Instance Types](https://me.sap.com/notes/2235581).

## SAP applications on SAP HANA
<a name="lw-sap-supported-versions-apps-hana"></a>


| Application | Versions | 
| --- | --- | 
| SAP S/4HANA | 1909, 2020, 2021, 2022, 2023, 2025 | 
| SAP S/4HANA Foundation | 2021, 2022, 2023, 2025 | 
| SAP BW/4HANA | 2.0, 2021, 2023 | 
| SAP NetWeaver ABAP | 7.50, 7.52 | 
| SAP Solution Manager | 7.2 | 

## SAP applications on SAP ASE
<a name="lw-sap-supported-versions-apps-ase"></a>


| Application | Versions | 
| --- | --- | 
| SAP NetWeaver ABAP | 7.50, 7.52 | 
| SAP Solution Manager | 7.2 | 

## SAP Web Dispatcher
<a name="lw-sap-supported-versions-webdisp"></a>

Launch Wizard for SAP supports SAP Web Dispatcher version 7.93. SAP Web Dispatcher is backward-compatible, so the latest version can serve all older backend systems. For more information, see [SAP Note 908097 - SAP Web Dispatcher](https://me.sap.com/notes/908097).

## Regions
<a name="lw-sap-supported-versions-regions"></a>

Launch Wizard for SAP is available in all commercial AWS Regions where the AWS Launch Wizard service is available. For the current list of supported Regions, see [AWS Launch Wizard endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/launchwizard.html) in the AWS General Reference.