

# Getting started with AWS Certificate Manager certificates

ACM manages public, private, and imported certificates. Certificates are used to establish secure communications across the internet or within an internal network. You can request a publicly trusted certificate directly from ACM (an "ACM certificate"), import a publicly trusted certificate issued by a third party. You can also request an Amazon N2 certificate for authentication between workloads. For more information, see [Amazon N2 certificates](acm-amazon-n2-certificates.md). Self-signed certificates are also supported. To provision your organization's internal PKI, you can issue ACM certificates signed by a private certificate authority (CA) created and managed by [AWS Private CA](https://docs.aws.amazon.com/privateca/latest/userguide/PcaWelcome.html). The CA may either reside in your account or be shared with you by a different account. 

You can also automate public certificate issuance using the Automated Certificate Management Environment (ACME) protocol for workloads running on customer-managed infrastructure. For more information, see [ACME certificate automation](acm-acme.md).

If you use AWS Organizations, an ACM plan lets you see the certificates across your organization's accounts and Regions in one inventory, review their findings, and act on them from one account. To set up a plan, see [(Optional) Set up an ACM plan for your organization](setup.md#setup-acm-plan).

**Note**  
To automate public certificate issuance and renewal outside integrated services such as on Amazon EC2 instances, use the ACME protocol. For more information, see [ACME certificate automation](acm-acme.md). Alternatively, if you cannot use ACME, you can automate exportable certificates issued from ACM through [AWS Workload Credentials Provider](acm-certificate-automation.md).

**Note**  
Because certificates signed by a private CA are not trusted by default, administrators must install them in client trust stores.

To begin issuing certificates, sign into the AWS Management Console and open the ACM console at [https://console.aws.amazon.com/acm/home](https://console.aws.amazon.com/acm/home). If the introductory page appears, choose **Get Started**. Otherwise, use the navigation pane: **Dashboard**, **Certificates**, **ACME**, **Private CAs**, and **Settings**.

If your organization has an ACM plan, choose **Dashboard** for an overview of your organization's certificates, or **Certificates** to search them. From the management account or the delegated administrator, these pages show your organization's certificate inventory. To change its settings, choose **Settings**.

**Topics**
+ [Set up to use AWS Certificate Manager](setup.md)