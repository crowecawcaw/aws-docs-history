

# Operating system images

 **Topics** 
+  [Understanding the image options](#lw-sap-prerequisites-os-images-understanding) 
+  [Marketplace images](#lw-sap-prerequisites-os-images-marketplace) 
+  [Custom AMIs (Bring Your Own Image)](#lw-sap-prerequisites-os-images-byoi) 

## Understanding the image options
<a name="lw-sap-prerequisites-os-images-understanding"></a>

When you create a deployment, Launch Wizard for SAP presents a dropdown list of operating system images. Each entry follows a naming convention that indicates the vendor, version, licensing model, and whether SAP-specific packages are included.

### Image naming convention
<a name="_image_naming_convention"></a>

The image names in the Launch Wizard for SAP dropdown use the following pattern:

 **SUSE Linux Enterprise Server:** 
+  `SuSE-Linux-15-SPX-For-SAP-HVM` - On-demand Marketplace image with SAP and HA packages (subscription required)
+  `SuSE-Linux-15-SPX-For-SAP-BYOS-HVM` - BYOS image with SAP and HA packages (bring your own SUSE subscription)
+  `SuSE-Linux-15-SPX-HVM` - On-demand Marketplace image without SAP-specific packages (subscription required)

 **Red Hat Enterprise Linux:** 
+  `Red-Hat-Enterprise-Linux-X.Y-For-SAP-HA-US-HVM` - On-demand Marketplace image with SAP and HA packages (subscription required)
+  `Red-Hat-Enterprise-Linux-X.Y-BYOS` - BYOS image (bring your own Red Hat subscription)

### Licensing models
<a name="_licensing_models"></a>


| Suffix | What it means | 
| --- | --- | 
|  `For-SAP-HVM` / `For-SAP-HA-US-HVM`  |  **On-demand (Marketplace).** You subscribe to the image in AWS Marketplace. The operating system license is included in the hourly EC2 instance price. The image includes SAP-specific tuning and HA cluster packages. | 
|  `For-SAP-BYOS-HVM` / `BYOS`  |  **Bring Your Own Subscription.** You bring an existing vendor subscription (SUSE SCC or Red Hat Cloud Access). The EC2 instance cost does not include an OS license. Use this if your organisation already has a volume license agreement. | 
|  `HVM` (no `For-SAP` or `BYOS`) |  **Standard on-demand (Marketplace).** The image does not include SAP-specific tuning or HA cluster packages. Suitable for non-production or non-HA deployments where you do not need vendor SAP support. | 

### Which image to choose
<a name="_which_image_to_choose"></a>

Consult the relevant SAP Notes and your SAP support agreements to determine which operating system version is appropriate for your deployment. For systems that require high availability, or that need to match a production system where high availability is configured, use a `For-SAP` image. These images include the HA cluster packages and access to the HA-specific package repositories that Launch Wizard for SAP requires to configure Pacemaker.

## Marketplace images
<a name="lw-sap-prerequisites-os-images-marketplace"></a>

Before your first deployment with an on-demand Marketplace image, you must subscribe to it in AWS Marketplace. Subscription is free - you only pay for the EC2 instance usage. Without an active subscription, Launch Wizard for SAP cannot launch instances from the image and the entry will not appear in the dropdown.

### Subscribing to an image
<a name="_subscribing_to_an_image"></a>

1. Open the AWS Marketplace page for the image:
   +  [SUSE Linux Enterprise Server for SAP Applications](https://aws.amazon.com/marketplace/search/results?searchTerms=SUSE+SAP) 
   +  [Red Hat Enterprise Linux for SAP Solutions](https://aws.amazon.com/marketplace/search/results?searchTerms=rhel+sap) 

1. Choose **Continue to Subscribe**.

1. Accept the terms and wait for the subscription to become active (usually a few seconds).

You only need to subscribe once per image per account. For Red Hat, a single subscription covers all minor versions. For SUSE, each service pack (for example, SLES 15 SP5 and SLES 15 SP6) is a separate Marketplace product and requires its own subscription.

### BYOS images
<a name="_byos_images"></a>

BYOS images do not require a Marketplace subscription. Instead, you register the instance with your vendor subscription:
+  **SUSE** - Provide your SUSE Customer Center (SCC) registration code. Launch Wizard for SAP asks for this during the deployment wizard and registers the instance automatically.
+  **Red Hat** - Register with Red Hat Cloud Access through your Red Hat account. Ensure the instance can reach the Red Hat CDN for package access.

Launch Wizard for SAP does not manage vendor subscriptions for BYOS images. You are responsible for ensuring the instance can access the vendor package repositories after registration.

For a complete list of SAP-certified operating systems on AWS, including versions not yet available in Launch Wizard for SAP, see [SAP-certified operating systems](https://docs.aws.amazon.com/sap/latest/reference/certified-operating-systems.html) in the *SAP on AWS Reference Guide*.

### Finding the AMI ID for API deployments
<a name="lw-sap-prerequisites-os-images-ami-lookup"></a>

When deploying through the console, Launch Wizard for SAP resolves the AMI ID automatically from the operating system you select. When deploying through the API, you must provide the `DatabaseAmiId` yourself.

Use the AWS CLI to find the correct AMI in your target Region:

 **SUSE Linux Enterprise Server for SAP Applications:** 

```bash
aws ec2 describe-images \
    --owners 679593333241 \
    --filters "Name=name,Values=suse-sles-sap-15-sp6-v*-hvm-ssd-x86_64*" \
              "Name=state,Values=available" \
    --query 'Images | sort_by(@, &CreationDate) | [-1].[ImageId, Name]' \
    --output text --region <your-region>
```

 **Red Hat Enterprise Linux for SAP Solutions:** 

```bash
aws ec2 describe-images \
    --owners 309956199498 \
    --filters "Name=name,Values=RHEL-SAP-<version>_HVM-*-x86_64*" \
              "Name=state,Values=available" \
    --query 'Images | sort_by(@, &CreationDate) | [-1].[ImageId, Name]' \
    --output text --region <your-region>
```

Replace `<version>` with the RHEL version (for example, `10.0`, `9.4`, `8.8`).

## Custom AMIs (Bring Your Own Image)
<a name="lw-sap-prerequisites-os-images-byoi"></a>

You can use a custom AMI instead of a Marketplace image. In Launch Wizard for SAP, select the BYOS entry that matches your AMI’s OS version, then provide your AMI ID. This is useful for applying organisational hardening, pre-installing agents, or using a specific patch baseline.

### Requirements
<a name="_requirements"></a>

Your custom AMI must meet the following requirements:


| Requirement | Details | 
| --- | --- | 
| Root volume | Minimum 50 GB. If your AMI has a root volume smaller than 50 GB, Launch Wizard for SAP creates a 50 GB root volume. If your AMI has a root volume larger than 50 GB, Launch Wizard for SAP uses that size. | 
| OS version | Must match the version you select in the Launch Wizard for SAP dropdown (for example, a SLES 15 SP6 AMI for a `SuSE-Linux-15-SP6-For-SAP-BYOS-HVM` deployment) | 
| Package repositories | Vendor repositories must be accessible (SUSE SCC or Red Hat CDN). Launch Wizard for SAP installs packages during deployment. | 
| Standard utilities | Do not remove `tar`, `gzip`, `python3`, `zypper` or `yum`, `systemctl`, `cloud-init`  | 
| SSM Agent |  AWS Systems Manager Agent must be installed and enabled | 
| Cloud-init | Must be installed and configured to run on boot | 
| Network | Do not hardcode network configuration. Launch Wizard for SAP configures networking at deployment time. | 
| Kernel parameters | Can be pre-configured, but Launch Wizard for SAP applies SAP-required kernel parameters during deployment and overrides conflicts | 

### Additional requirements for HA deployments
<a name="_additional_requirements_for_ha_deployments"></a>

For high availability patterns, your image must provide access to the HA package repositories. Launch Wizard for SAP installs and configures the cluster during deployment, but the repositories that contain the packages must be accessible from the instance.
+  **SUSE** - The SUSE HA Extension repository must be enabled. This repository provides Pacemaker, Corosync, the SAP HANA system replication resource agents, and the AWS fence agent.
+  **RHEL** - The High Availability repository must be enabled. This repository provides Pacemaker, Corosync, the SAP HANA and SAP application resource agents, and the AWS fence agent.

**Note**  
Marketplace `For-SAP` images include these repositories by default. If you use a custom AMI, you must ensure the HA repositories are enabled and accessible.

### Validating your custom AMI
<a name="_validating_your_custom_ami"></a>

Before using a custom AMI with Launch Wizard for SAP:

1. Launch an EC2 instance from the AMI in your target subnet.

1. Verify SSM Agent connects (instance appears in AWS Systems Manager Fleet Manager).

1. Verify package repositories are accessible (`zypper refresh` or `yum repolist`).

1. Verify cloud-init runs successfully on boot (`cloud-init status`).

1. For HA images, verify cluster packages are available (`crm --version` or `pcs --version`).

1. Terminate the test instance.