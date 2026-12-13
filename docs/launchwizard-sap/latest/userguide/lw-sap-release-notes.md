

# Release notes

The following table describes important changes to AWS Launch Wizard for SAP.


| Date | Description | More information | 
| --- | --- | --- | 
| December 31, 2099 | Launch Wizard for SAP now supports launching SAP HANA database instances into Amazon EC2 On-Demand Capacity Reservations, by Capacity Reservation ID or Capacity Reservation group. |  [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations)  | 
| November 18, 2026 | Launch Wizard for SAP now supports Red Hat Enterprise Linux (RHEL) for SAP Solutions 10.0 for SAP HANA high availability and SAP application on SAP HANA high availability deployment patterns. |  [Supported versions](lw-sap-supported-versions.md#lw-sap-supported-versions-os)  | 
| November 18, 2026 | RHEL 10 high availability deployments use SAP HANA Controller and simple mount cluster configuration, aligned with current vendor recommendations. |  [Supported versions](lw-sap-supported-versions.md#lw-sap-supported-versions-os)  | 
| November 18, 2026 | Launch Wizard for SAP now redirects SAP installation temporary files from `/tmp` to `/usr/sap/tmp` for compatibility with Center for Internet Security (CIS)-hardened Amazon Machine Images (AMIs). |  [Deployment decisions](lw-sap-planning-decisions.md)  | 
| June 12, 2024 | Launch Wizard for SAP now supports deploying workloads using the `CreateDeployment` API operation. For details, see [Additional API details](lw-sap-deploy-api-reference.md). |  [Deploy using the API](lw-sap-deploy-app-hana-single.md#lw-sap-deploy-app-hana-single-api)  | 
| April 30, 2024 | Launch Wizard for SAP now supports SAP Web Dispatcher as an optional component for application on SAP HANA deployments. |  [SAP Web Dispatcher](lw-sap-supported-versions.md#lw-sap-supported-versions-webdisp)  | 
| March 11, 2024 | Launch Wizard for SAP now supports S/4HANA 2023 and S/4HANA Foundation 2023. |  [SAP applications on SAP HANA](lw-sap-supported-versions.md#lw-sap-supported-versions-apps-hana)  | 
| January 26, 2024 | Launch Wizard for SAP is now available in the Asia Pacific (Melbourne), Europe (Spain), and Europe (Zurich) Regions. |  [Regions](lw-sap-supported-versions.md#lw-sap-supported-versions-regions)  | 
| December 22, 2023 | Launch Wizard for SAP now supports deploying SAP systems with SAP ASE database. |  [Applications on SAP ASE](lw-sap-deploy-app-ase.md)  | 
| November 8, 2023 | Launch Wizard for SAP APIs are now available for creating and managing SAP deployments. |  [Deploy using the API](lw-sap-deploy-app-hana-single.md#lw-sap-deploy-app-hana-single-api)  | 
| August 30, 2021 | Launch Wizard for SAP integration with AWS Service Catalog for creating products from successful deployments. |  [Manage deployments](lw-sap-manage.md)  | 
| March 5, 2021 | Launch Wizard for SAP now supports retaining resources on deployment failure for troubleshooting. |  [Deployment decisions](lw-sap-planning-decisions.md)  | 
| February 26, 2021 | Launch Wizard for SAP now supports specifying private IP addresses for EC2 instances. |  [Single instance deployment](lw-sap-deploy-app-hana-single.md)  | 
| February 1, 2021 | Launch Wizard for SAP now supports SUSE and Red Hat high availability configurations for SAP applications. |  [High availability deployment](lw-sap-deploy-app-hana-ha.md)  | 
| December 16, 2020 | Launch Wizard for SAP now supports installing SAP applications using customer-provided SAP software. |  [Single instance deployment](lw-sap-deploy-app-hana-single.md)  | 
| November 17, 2020 | Launch Wizard for SAP now supports custom pre- and post-deployment configuration scripts. |  [Deployment decisions](lw-sap-planning-decisions.md)  | 
| October 15, 2020 | Launch Wizard for SAP now supports deploying SAP applications on a single instance. |  [Single instance deployment](lw-sap-deploy-app-hana-single.md)  | 
| June 18, 2020 | Launch Wizard for SAP now supports Route 53 and DNS association for deployed EC2 instances. |  [Single instance deployment](lw-sap-deploy-app-hana-single.md)  | 
| May 11, 2020 | Launch Wizard for SAP now supports routing outbound internet traffic through a proxy server. |  [Proxy server](lw-sap-prerequisites-proxy.md)  | 
| April 8, 2020 | Initial release of AWS Launch Wizard for SAP. |  [What is Launch Wizard for SAP?](lw-sap-what-is.md)  | 