

# What is AWS Certificate Manager?

AWS Certificate Manager (ACM) handles the complexity of creating, storing, and renewing public and private SSL/TLS X.509 certificates and keys that protect your AWS websites and applications. You can provide certificates for your [integrated AWS services](acm-services.md) either by issuing them directly with ACM or by [importing](import-certificate.md) third-party certificates into the ACM management system. ACM certificates can secure singular domain names, multiple specific domain names, wildcard domains, or combinations of these. ACM wildcard certificates can protect an unlimited number of subdomains. You can also export both [public certificates issued as exportable](acm-exportable-certificates.md) and [certificates signed by AWS Private CA](export-private.md) to use anywhere, including Amazon EC2 instances, containers, and on-premises hosts. 

If you use AWS Organizations, an ACM plan lets you view and manage the public and private certificates across your organization's accounts and Regions from one account. Your organization's management account, or an account that it registers as a delegated administrator, can do the following:
+ See your certificates in one inventory. The inventory includes the certificates that you request from ACM, both public and private, and the certificates that you import into ACM. With the Pro plan, it also includes your AWS Private CA certificate authorities and the certificates that they issue directly. For each ACM certificate, it shows the AWS resources that use the certificate. For more information, see [Certificate inventory for organizations](acm-inventory.md).
+ Act on those certificates and certificate authorities in any account in the organization, without signing in to that account. You can renew, revoke, delete, and update ACM certificates, change the status of a AWS Private CA certificate authority, delete or restore it, and revoke the certificates that it issued. With the Pro plan, the inventory also collects your AWS Private CA resources, so you can find them there. For more information, see [Manage certificates across your organization](acm-certificate-actions.md).

ACM offers two plans, Essentials and Pro. For what each plan includes, see [ACM plans](acm-plans.md).

**Note**  
You can use ACM certificates with stand-alone web servers and other customer-managed infrastructure, including Amazon EC2 instances. For publicly trusted web certificates on these servers, use the ACME protocol to automate issuance and renewal directly on your hosts. See [ACME certificate automation](acm-acme.md). For private PKI scenarios, the following tutorial has instructions for setting up a secure server on an Amazon EC2 instance: [Configure SSL/TLS on Amazon Linux 2023](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/SSL-on-amazon-linux-2023.html).

**Topics**
+ [Supported Regions](#acm-regions)
+ [ACM plans](acm-plans.md)
+ [Pricing for AWS Certificate Manager](#acm-billing)
+ [AWS Certificate Manager concepts](acm-concepts.md)
+ [Choosing how to issue certificates with AWS](service-options.md)

## Supported Regions
<a name="acm-regions"></a>

ACM supports IPv4 and IPv6 on public endpoints. Visit [AWS Regions and Endpoints](https://docs.aws.amazon.com/general/latest/gr/rande.html#acm_region) in the *AWS General Reference* or the [AWS Region Table](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) to see the regional availability for ACM. 

Certificates in ACM are regional resources. To use a certificate with Elastic Load Balancing for the same fully qualified domain name (FQDN) or set of FQDNs in more than one AWS region, you must request or import a certificate for each region. For certificates provided by ACM, this means you must revalidate each domain name in the certificate for each region. You cannot copy a certificate between regions. 

To use an ACM certificate with Amazon CloudFront, you must request or import the certificate in the US East (N. Virginia) region. ACM certificates in this region that are associated with a CloudFront distribution are distributed to all the geographic locations configured for that distribution. 

## Pricing for AWS Certificate Manager
<a name="acm-billing"></a>

Public SSL/TLS certificates from AWS Certificate Manager are available at no additional charge, whether you use them with services integrated with ACM, export them, or issue them through the ACME protocol. You pay for the AWS resources that you create to run your website or application. For the latest ACM pricing information, see the [AWS Certificate Manager Service Pricing](https://aws.amazon.com/certificate-manager/pricing/) page on the AWS website. 

ACM plans, which add organization-wide certificate management, have their own prices. For more information, see [ACM plans](acm-plans.md).