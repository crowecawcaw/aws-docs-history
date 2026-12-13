

# Service quotas

## Quotas to verify
<a name="lw-sap-prerequisites-quotas-check"></a>

Before deploying, check that your account has sufficient quota for the following resources in your target Region:


| Service | Quota | Typical SAP requirement | 
| --- | --- | --- | 
| Amazon EC2 | Running On-Demand instances (per instance family) | 2 to 6 instances per deployment | 
| Amazon EBS | General Purpose SSD (gp3) volume storage | 500 GB to 5 TB per SAP HANA deployment | 
| Amazon EBS | Provisioned IOPS SSD (io2) volume storage | If using io2 for SAP HANA log volumes | 
| Amazon EFS | File systems per account | One per SAP landscape (shared transport) | 
| Elastic IP addresses | EIPs per Region | Zero (overlay IPs do not use EIPs) | 
| VPC | Security groups per VPC | One to three per deployment | 
|  AWS CloudFormation | Stacks per account | One per deployment | 

## Requesting quota increases
<a name="lw-sap-prerequisites-quotas-request"></a>

If your current quotas are insufficient:

1. Open the [Service Quotas console](https://console.aws.amazon.com/servicequotas).

1. Choose the service (for example, Amazon EC2).

1. Find the relevant quota and choose **Request increase on account-level**.

1. Enter the new value and submit.

Quota increase requests for EC2 instances can take one to two business days to process. Submit requests before your planned deployment date.

## Launch Wizard for SAP service quotas
<a name="lw-sap-prerequisites-quotas-reference"></a>

For Launch Wizard for SAP-specific quotas (maximum concurrent deployments, maximum deployments per account), see [AWS Launch Wizard endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/launchwizard.html) in the AWS General Reference.