

# Certificate lifecycle automation

AWS Certificate Manager (ACM) can renew your certificates and deploy them where you use them. How you automate depends on where the certificate runs.


| Method | Use it when | 
| --- | --- | 
| [Managed certificate renewal in AWS Certificate Manager](managed-renewal.md) | You request a certificate from ACM. ACM issues a new certificate before the current one expires and keeps the same ARN, so you do not track expiration dates or request replacements. | 
| [Managed automation with integrated services](acm-services.md) | An integrated AWS service, such as Elastic Load Balancing or CloudFront, uses the certificate. The service uses each renewed certificate for you. | 
| [ACME certificate automation](acm-acme.md) | You need public certificates on hosts that you manage, and you can run an ACME client such as Certbot or cert-manager. The client requests, renews, and installs the certificates. | 
| [AWS Workload Credentials Provider](acm-certificate-automation.md) | You export ACM certificates to hosts that you manage and cannot use ACME. The provider deploys each renewed certificate to your hosts. | 

Automation runs in each account. If you use AWS Organizations, an ACM plan lets you check it across your organization from one account. Certificate inventory for organizations records a finding when ACM hasn't renewed a certificate on time, or when an imported or ACME certificate is about to expire. With certificate actions turned on, you can renew an ACM certificate in a member account without signing in to it. For more information, see [Review certificate findings](acm-inventory-search.md#acm-inventory-findings) and [Perform certificate actions across your organization](acm-certificate-actions-perform.md).

**Topics**
+ [Managed certificate renewal in AWS Certificate Manager](managed-renewal.md)
+ [Managed automation with integrated services](acm-services.md)
+ [ACME certificate automation](acm-acme.md)
+ [AWS Workload Credentials Provider](acm-certificate-automation.md)