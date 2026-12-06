

# AWS Certificate Manager concepts

This section provides definitions of concepts used by AWS Certificate Manager.

**Topics**
+ [Automated Certificate Management Environment (ACME)](#concept-acme)
+ [ACM Certificate](#concept-acm-cert)
+ [ACM Plan](#concept-acm-plan)
+ [ACM Root CAs](#ACM-root-CAs)
+ [Apex Domain](#concept-apex)
+ [Asymmetric Key Cryptography](#concept-asymmetric)
+ [Certificate actions for organizations](#concept-certificate-actions)
+ [Certificate Authority](#concept-ca)
+ [Certificate Chain](#concept-certificate-chain)
+ [Certificate Health](#concept-certificate-health)
+ [Certificate Identifier](#concept-certificate-identifier)
+ [Certificate inventory for organizations](#concept-certificate-inventory)
+ [Certificate Series](#concept-certificate-series)
+ [Certificate Transparency Logging](#concept-transparency)
+ [Delegated Administrator](#concept-delegated-administrator)
+ [Domain Name System](#concept-dns)
+ [Domain Names](#concept-dn)
+ [Encryption and Decryption](#concept-encrypt)
+ [Expiry Notification](#concept-expiry-notification)
+ [Finding](#concept-finding)
+ [Fully Qualified Domain Name (FQDN)](#concept-fqdn)
+ [Home Region](#concept-home-region)
+ [Hypertext Transfer Protocol (HTTP)](#concept-http)
+ [Inventory Scope](#concept-inventory-scope)
+ [Issuance Type](#concept-issuance-type)
+ [Member Operation](#concept-member-operation)
+ [Public Key Infrastructure (PKI)](#concept-pki)
+ [Related Resource](#concept-related-resource)
+ [Root Certificate](#concept-root)
+ [Secure Sockets Layer (SSL)](#concept-ssl)
+ [Secure HTTPS](#concept-https)
+ [SSL Server Certificates](#concept-sslcert)
+ [Symmetric Key Cryptography](#concept-symmetric)
+ [Telemetry](#concept-telemetry)
+ [Transport Layer Security (TLS)](#concept-tls)
+ [Trust](#concept-trust)
+ [Trusted Access](#concept-trusted-access)
+ [Usage](#concept-usage)
+ [Wildcard Certificate](#concept-wildcard)
+ [AWS Workload Credentials Provider](#concept-workload-credentials-provider)

## Automated Certificate Management Environment (ACME)
<a name="concept-acme"></a>

The Automated Certificate Management Environment (ACME) is a protocol defined in RFC 8555 for automating certificate issuance and lifecycle management through machine-to-machine communication between certificate requesters (called ACME clients) and Certificate Authorities. ACME eliminates manual steps in certificate provisioning by enabling clients such as Certbot and cert-manager to request, validate, and install certificates without human intervention.

ACM provides a managed ACME server implementation for automating public certificate issuance on customer-managed infrastructure. For more information, see [ACME certificate automation](acm-acme.md).

## ACM Certificate
<a name="concept-acm-cert"></a>

ACM generates X.509 version 3 certificates. Each public certificate is valid for 198 days and contains the following extensions. The validity of an Amazon N2 certificate depends on its root hierarchy. For more information, see [Validity period](acm-amazon-n2-characteristics.md#amazon-n2-validity). 
+ **Basic Constraints**- specifies whether the subject of the certificate is a certification authority (CA)
+ **Authority Key Identifier**- enables identification of the public key corresponding to the private key used to sign the certificate. 
+ **Subject Key Identifier**- enables identification of certificates that contain a particular public key. 
+ **Key Usage**- defines the purpose of the public key embedded in the certificate. 
+ **Extended Key Usage**- specifies one or more purposes for which the public key may be used in addition to the purposes specified by the **Key Usage** extension. 
**Important**  
Effective June 11, 2025 AWS Certificate Manager no longer issues certificates with the "TLS Web Client Authentication" (clientAuth) extended key usage (EKU) to align with new browser requirements for website certificates. This applies to ACM public certificates. To obtain a certificate that carries the clientAuth EKU for authentication between workloads, request an Amazon N2 certificate. For more information, see [Amazon N2 certificates](acm-amazon-n2-certificates.md).
+ **CRL Distribution Points**- specifies where CRL information can be obtained. 

The plaintext of an ACM-issued certificate resembles the following example:

```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            f2:16:ad:85:d8:42:d1:8a:3f:33:fa:cc:c8:50:a8:9e
    Signature Algorithm: sha256WithRSAEncryption
        Issuer: O=Example CA
        Validity
            Not Before: Jan 30 18:46:53 2018 GMT
            Not After : Jan 31 19:46:53 2018 GMT
        Subject: C=US, ST=VA, L=Herndon, O=Amazon, OU=AWS, CN=example.com
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
                Modulus:
                    00:ba:a6:8a:aa:91:0b:63:e8:08:de:ca:e7:59:a4:
                    69:4c:e9:ea:26:04:d5:31:54:f5:ec:cb:4e:af:27:
                    e3:94:0f:a6:85:41:6b:8e:a3:c1:c8:c0:3f:1c:ac:
                    a2:ca:0a:b2:dd:7f:c0:57:53:0b:9f:b4:70:78:d5:
                    43:20:ef:2c:07:5a:e4:1f:d1:25:24:4a:81:ab:d5:
                    08:26:73:f8:a6:d7:22:c2:4f:4f:86:72:0e:11:95:
                    03:96:6d:d5:3f:ff:18:a6:0b:36:c5:4f:78:bc:51:
                    b5:b6:36:86:7c:36:65:6f:2e:82:73:1f:c7:95:85:
                    a4:77:96:3f:c0:96:e2:02:94:64:f0:3a:df:e0:76:
                    05:c4:56:a2:44:72:6f:8a:8a:a1:f3:ee:34:47:14:
                    bc:32:f7:50:6a:e9:42:f5:f4:1c:9a:7a:74:1d:e5:
                    68:09:75:19:4b:ac:c6:33:90:97:8c:0d:d1:eb:8a:
                    02:f3:3e:01:83:8d:16:f6:40:39:21:be:1a:72:d8:
                    5a:15:68:75:42:3e:f0:0d:54:16:ed:9a:8f:94:ec:
                    59:25:e0:37:8e:af:6a:6d:99:0a:8d:7d:78:0f:ea:
                    40:6d:3a:55:36:8e:60:5b:d6:0d:b4:06:a3:ac:ab:
                    e2:bf:c9:b7:fe:22:9e:2a:f6:f3:42:bb:94:3e:b7:
                    08:73
                Exponent: 65537 (0x10001)
        X509v3 extensions:
            X509v3 Basic Constraints:
                CA:FALSE
            X509v3 Authority Key Identifier:
                keyid:84:8C:AC:03:A2:38:D9:B6:81:7C:DF:F1:95:C3:28:31:D5:F7:88:42
            X509v3 Subject Key Identifier:
                97:06:15:F1:EA:EC:07:83:4C:19:A9:2F:AF:BA:BB:FC:B2:3B:55:D8
            X509v3 Key Usage: critical
                Digital Signature, Key Encipherment
            X509v3 Extended Key Usage:
                TLS Web Server Authentication
            X509v3 CRL Distribution Points:
                Full Name:
                  URI:http://example.com/crl

    Signature Algorithm: sha256WithRSAEncryption
         69:03:15:0c:fb:a9:39:a3:30:63:b2:d4:fb:cc:8f:48:a3:46:
         69:60:a7:33:4a:f4:74:88:c6:b6:b6:b8:ab:32:c2:a0:98:c6:
         8d:f0:8f:b5:df:78:a1:5b:02:18:72:65:bb:53:af:2f:3a:43:
         76:3c:9d:d4:35:a2:e2:1f:29:11:67:80:29:b9:fe:c9:42:52:
         cb:6d:cd:d0:e2:2f:16:26:19:cd:f7:26:c5:dc:81:40:3b:e3:
         d1:b0:7e:ba:80:99:9a:5f:dd:92:b0:bb:0c:32:dd:68:69:08:
         e9:3c:41:2f:15:a7:53:78:4d:33:45:17:3e:f2:f1:45:6b:e7:
         17:d4:80:41:15:75:ed:c3:d4:b5:e3:48:8d:b5:0d:86:d4:7d:
         94:27:62:84:d8:98:6f:90:1e:9c:e0:0b:fa:94:cc:9c:ee:3a:
         8a:6e:6a:9d:ad:b8:76:7b:9a:5f:d1:a5:4f:d0:b7:07:f8:1c:
         03:e5:3a:90:8c:bc:76:c9:96:f0:4a:31:65:60:d8:10:fc:36:
         44:8a:c1:fb:9c:33:75:fe:a6:08:d3:89:81:b0:6f:c3:04:0b:
         a3:04:a1:d1:1c:46:57:41:08:40:b1:38:f9:57:62:97:10:42:
         8e:f3:a7:a8:77:26:71:74:c2:0a:5b:9e:cc:d5:2c:c5:27:c3:
         12:b9:35:d5
```

## ACM Plan
<a name="concept-acm-plan"></a>

An ACM plan turns on organization-wide certificate management for an organization in AWS Organizations. With a plan, the organization's management account or its delegated administrator can see the organization's certificates in one inventory and act on them in any account. The management account holds the plan, and it applies to the whole organization. ACM offers two plans, Essentials and Pro, which differ in what the inventory collects. You choose a plan in the ACM console, or with `InventoryTier` in `PutInventoryConfiguration`. Without a plan, the inventory doesn't collect certificates. For more information, see [ACM plans](acm-plans.md) and [(Optional) Set up an ACM plan for your organization](setup.md#setup-acm-plan).

## ACM Root CAs
<a name="ACM-root-CAs"></a>

The public end-entity certificates issued by ACM derive their trust from the following Amazon root CAs:



|  Distinguished name  | Encryption algorithm | 
| --- | --- | 
| CN=Amazon Root CA 1,O=Amazon,C=US | 2048-bit RSA (RSA\_2048) | 
| CN=Amazon Root CA 2,O=Amazon,C=US | 4096-bit RSA (RSA\_4096) | 
| CN=Amazon Root CA 3,O=Amazon,C=US | Elliptic Prime Curve 256 bit (EC\_prime256v1) | 
| CN=Amazon Root CA 4,O=Amazon,C=US | Elliptic Prime Curve 384 bit (EC\_secp384r1) | 

The default root of trust for ACM-issued certificates is CN=Amazon Root CA 1,O=Amazon,C=US, which offers 2048-bit RSA security. The other roots are reserved for future use. Amazon Root CA 1 to 4 are cross-signed by the Starfield Services Root Certificate Authority certificate. Amazon N2 certificates chain to separate roots. For more information, see [Amazon N2 roots and trust](acm-amazon-n2-certificates.md#acm-amazon-n2-trust).

For more information, see [Amazon Trust Services](https://www.amazontrust.com/repository/).

## Apex Domain
<a name="concept-apex"></a>

See [Domain Names](#concept-dn).

## Asymmetric Key Cryptography
<a name="concept-asymmetric"></a>

Unlike [Symmetric Key Cryptography](#concept-symmetric), asymmetric cryptography uses different but mathematically related keys to encrypt and decrypt content. One of the keys is public and is typically made available in an X.509 v3 certificate. The other key is private and is stored securely. The X.509 certificate binds the identity of a user, computer, or other resource (the certificate subject) to the public key. 

ACM certificates are X.509 SSL/TLS certificates that bind the identity of your website and the details of your organization to the public key that is contained in the certificate. ACM uses your AWS KMS key to encrypt the private key. For more information, see [Security for certificate private keys](data-protection.md#kms).

## Certificate actions for organizations
<a name="concept-certificate-actions"></a>

Certificate actions for organizations is a capability of ACM. With it, an AWS Organizations management account or its delegated administrator can renew, revoke, delete, restore, and update existing ACM certificates and AWS Private CA resources in the accounts in the organization. It's a separate opt-in from certificate inventory. For more information, see [Manage certificates across your organization](acm-certificate-actions.md).

## Certificate Authority
<a name="concept-ca"></a>

A certificate authority (CA) is an entity that issues digital certificates. Commercially, the most common type of digital certificate is based on the ISO X.509 standard. The CA issues signed digital certificates that affirm the identity of the certificate subject and bind that identity to the public key contained in the certificate. A CA also typically manages certificate revocation.

## Certificate Chain
<a name="concept-certificate-chain"></a>

A certificate chain is the ordered list of certificates that links a certificate to a trusted [root certificate](#concept-root). The chain starts with the certificate, includes each intermediate CA certificate that signed the one before it, and ends at the root. A client that verifies a certificate builds this chain and checks each signature in it. When you get or export an ACM certificate, ACM returns its certificate chain with it. For a private certificate, the chain comes from the AWS Private CA certificate authority hierarchy that issued it.

## Certificate Health
<a name="concept-certificate-health"></a>

In certificate inventory, a certificate's health is the highest severity among the open [findings](#concept-finding) of the certificate series it's current in: critical, high, medium, low, or informational. A certificate with no open findings is healthy. A certificate that no rule applies to, for example because no ACM certificate holds it now, has a health of not applicable. Until its findings are evaluated, a certificate's health is not evaluated. You can search, sort, and count certificates by health.

## Certificate Identifier
<a name="concept-certificate-identifier"></a>

In certificate inventory, a certificate identifier is the Secure Hash Algorithm 256-bit (SHA-256) hash of a certificate's Distinguished Encoding Rules (DER)-encoded bytes, written as 64 lowercase hexadecimal characters. The same certificate has the same identifier in every account and Region. For more information, see [Certificate identifiers](acm-inventory.md#acm-inventory-identifiers).

## Certificate inventory for organizations
<a name="concept-certificate-inventory"></a>

Certificate inventory for organizations is a capability of ACM that gives an organization in AWS Organizations one read-only view of the certificates observed across its accounts and Regions. Each certificate that it observes has an inventory record, which is an observation rather than an AWS resource. For more information, see [Certificate inventory for organizations](acm-inventory.md).

## Certificate Series
<a name="concept-certificate-series"></a>

In certificate inventory, a certificate series is the set of certificates that one ACM certificate holds over its life. Each renewal or reimport adds a certificate to the series and replaces the one before it, while the ACM certificate keeps the same ARN. The inventory records each certificate in the series separately, and reports whether the ACM certificate holds it now or has replaced it. Findings are evaluated on the series, so a finding describes the ACM certificate rather than one certificate in it. For more information, see [Find the ACM and AWS Private CA resources for a certificate](acm-inventory-search.md#acm-inventory-related-resources).

## Certificate Transparency Logging
<a name="concept-transparency"></a>

To guard against SSL/TLS certificates that are issued by mistake or by a compromised CA, some browsers require that public certificates issued for your domain be recorded in a certificate transparency log. The domain name is recorded. The private key is not. Certificates that are not logged typically generate an error in the browser. 

You can monitor the logs to make sure that only certificates you have authorized have been issued for your domain. You can use a service such as [Certificate Search](https://crt.sh/) to check the logs. 

Before the Amazon CA issues a publicly trusted SSL/TLS certificate for your domain, it submits the certificate to at least three certificate transparency log servers. These servers add the certificate to their public databases and return a signed certificate timestamp (SCT) to the Amazon CA. The CA then embeds the SCT in the certificate, signs the certificate, and issues it to you. The timestamps are included with other X.509 extensions. 

```
 X509v3 extensions:

   CT Precertificate SCTs:
     Signed Certificate Timestamp:
       Version   : v1(0)
         Log ID    : {{BB:D9:DF:...8E:1E:D1:85}}
         Timestamp : Apr 24 23:43:15.598 2018 GMT
         Extensions: none
         Signature : ecdsa-with-SHA256
                     {{30:45:02:...18:CB:79:2F}}
     Signed Certificate Timestamp:
       Version   : v1(0)
         Log ID    : {{87:75:BF:...A0:83:0F}}
         Timestamp : Apr 24 23:43:15.565 2018 GMT
         Extensions: none
         Signature : ecdsa-with-SHA256
                     {{30:45:02:...29:8F:6C}}
```

All ACM public certificates are automatically recorded in certificate transparency logs. Per browser policy requirements, you cannot opt out of certificate transparency logging. ACM does not record Amazon N2 certificates in certificate transparency logs. For more information, see [Certificate transparency logging](acm-amazon-n2-characteristics.md#amazon-n2-transparency). 

## Delegated Administrator
<a name="concept-delegated-administrator"></a>

In AWS Organizations, a delegated administrator is a member account that the management account registers to administer a service for the organization. For an ACM plan, you register a delegated administrator for the service principal `inventory.acm.amazonaws.com`. The delegated administrator can then use certificate inventory and, when it's turned on, certificate actions, the same as the management account. Only the management account can start, change, or cancel the plan. For more information, see [Who can use certificate inventory](acm-inventory.md#acm-inventory-who).

## Domain Name System
<a name="concept-dns"></a>

The Domain Name System (DNS) is a hierarchical distributed naming system for computers and other resources connected to the internet or a private network. DNS is primarily used to translate textual domain names, such as `aws.amazon.com`, into numerical IP (Internet Protocol) addresses of the form `111.122.133.144`. The DNS database for your domain, however, contains a number of records that can be used for other purposes. For example, with ACM you can use a CNAME record to validate that you own or control a domain when you request a certificate. For more information, see [AWS Certificate Manager DNS validation](dns-validation.md). 

## Domain Names
<a name="concept-dn"></a>

A domain name is a text string such as `www.example.com` that can be translated by the Domain Name System (DNS) into an IP address. Computer networks, including the internet, use IP addresses rather than text names. A domain name consists of distinct labels separated by periods: 

**TLD**  
The rightmost label is called the top-level domain (TLD). Common examples include `.com`, `.net`, and `.edu`. Also, the TLD for entities registered in some countries is an abbreviation of the country name and is called a country code. Examples include `.uk` for the United Kingdom, `.ru` for Russia, and `.fr` for France. When country codes are used, a second-level hierarchy for the TLD is often introduced to identify the type of the registered entity. For example, the `.co.uk` TLD identifies commercial enterprises in the United Kingdom. 

**Apex domain**  
The apex domain name includes and expands on the top-level domain. For domain names that include a country code, the apex domain includes the code and the labels, if any, that identify the type of the registered entity. The apex domain does not include subdomains (see the following paragraph). In `www.example.com`, the name of the apex domain is `example.com`. In `www.example.co.uk`, the name of the apex domain is `example.co.uk`. Other names that are often used instead of apex include base, bare, root, root apex, or zone apex. 

**Subdomain**  
Subdomain names precede the apex domain name and are separated from it and from each other by a period. The most common subdomain name is `www`, but any name is possible. Subdomain names can also have multiple levels. For example, in `jake.dog.animals.example.com`, the subdomains are `jake`, `dog`, and `animals` in that order. 

**Superdomain**  
The domain to which a subdomain belongs.

**FQDN**  
A fully qualified domain name (FQDN) is the complete DNS name for a computer, website, or other resource connected to a network or to the internet. For example `aws.amazon.com` is the FQDN for Amazon Web Services. An FQDN includes all domains up to the top–level domain. For example, `[subdomain1].[subdomain2]...[subdomainn].[apex domain].[top–level domain]` represents the general format of an FQDN.

**PQDN**  
A domain name that is not fully qualified is called a partially qualified domain name (PQDN) and is ambiguous. A name such as `[subdomain1.subdomain2.]` is a PQDN because the root domain cannot be determined. 

## Encryption and Decryption
<a name="concept-encrypt"></a>

Encryption is the process of providing data confidentiality. Decryption reverses the process and recovers the original data. Unencrypted data is typically called plaintext whether it is text or not. Encrypted data is typically called ciphertext. HTTPS encryption of messages between clients and servers uses algorithms and keys. Algorithms define the step-by-step procedure by which plaintext data is converted into ciphertext (encryption) and ciphertext is converted back into the original plaintext (decryption). Keys are used by algorithms during the encryption or decryption process. Keys can be either private or public.

## Expiry Notification
<a name="concept-expiry-notification"></a>

In certificate inventory, expiry notifications tell your organization about certificates that are about to expire, across all the accounts and Regions in the inventory scope. ACM publishes them to an Amazon SNS topic in the management account and the home Region. You choose when they start, 7, 30, 60, or 90 days before a certificate expires, and whether each certificate is notified once, daily, or weekly. Expiry notifications are separate from the Amazon EventBridge events that ACM sends in each account. For more information, see [Get notified before certificates expire](acm-inventory-setup.md#acm-inventory-expiry-notifications).

## Finding
<a name="concept-finding"></a>

In certificate inventory, a finding is a problem that the inventory records on a certificate that it observes, such as an ACM certificate that ACM hasn't renewed on time, or an expired certificate that's still in use. Each finding has a type and a severity. Findings are evaluated on a [certificate series](#concept-certificate-series). For more information, see [Review certificate findings](acm-inventory-search.md#acm-inventory-findings).

## Fully Qualified Domain Name (FQDN)
<a name="concept-fqdn"></a>

See [Domain Names](#concept-dn).

## Home Region
<a name="concept-home-region"></a>

In certificate inventory, the home Region is the one Region where your organization sends all certificate inventory requests. Your first inventory configuration sets it, and you can't change it. For more information, see [Home Region](acm-inventory.md#acm-inventory-home-region).

## Hypertext Transfer Protocol (HTTP)
<a name="concept-http"></a>

The Hypertext Transfer Protocol (HTTP) is the foundation of data communication on the World Wide Web. It's an application-layer protocol that enables the exchange of various content types. HTTP operates on a client-server model, where web browsers typically act as clients requesting resources from web servers. As a stateless protocol, HTTP treats each request independently, without retaining information from previous requests.

In the context of ACM, HTTP can be used for domain validation when issuing SSL/TLS certificates. This process involves ACM sending specific HTTP requests to verify domain ownership. The server's ability to respond correctly to these requests demonstrates control over the domain.

Unlike DNS-validated certificates, you can't issue HTTP-validated certificates directly from ACM. Instead, these certificates are automatically issued and managed as part of the CloudFront provisioning process. Customers can use ACM to view, monitor, and manage these certificates, but the initial issuance is handled by the integration between ACM and CloudFront.

While HTTP is widely used, it's important to note that it transmits data in plain text. For secure communication, HTTPS (HTTP Secure) is used, which encrypts the data using SSL/TLS protocols. For more information on secure communications, see [Secure HTTPS](#concept-https).

## Inventory Scope
<a name="concept-inventory-scope"></a>

In certificate inventory, the inventory scope is the set of accounts and Regions that the inventory collects certificates from. The account scope selects all accounts, or includes or excludes organizational units (OUs) and accounts. The regional scope selects all Regions, or includes or excludes specific Regions. For more information, see [Choose which accounts to collect from](acm-inventory-setup.md#acm-inventory-account-scope) and [Choose which Regions to collect from](acm-inventory-setup.md#acm-inventory-regional-scope).

## Issuance Type
<a name="concept-issuance-type"></a>

In certificate inventory, a certificate's issuance type says how it was issued or brought into AWS:
+ Issued by ACM as a public certificate.
+ Issued by ACM from a AWS Private CA certificate authority. ACM manages and renews it.
+ Issued directly by a AWS Private CA certificate authority, without ACM, for example through `IssueCertificate`. ACM doesn't manage or renew it.
+ Issued elsewhere and imported into ACM.
+ Issued elsewhere and observed in use on a host, without being held in ACM.

You can search and count certificates by issuance type. For more information, see [Search and investigate inventory certificates](acm-inventory-search.md).

## Member Operation
<a name="concept-member-operation"></a>

In certificate actions, a member operation is an ACM operation that acts on one ACM or AWS Private CA resource in an account in your organization, such as `RenewMemberCertificate`. You name the resource by its ARN, and ACM performs the action in the resource's account and Region through a service-linked role in that account. For more information, see [Perform certificate actions across your organization](acm-certificate-actions-perform.md).

## Public Key Infrastructure (PKI)
<a name="concept-pki"></a>

Public Key Infrastructure (PKI) is a system of processes, technologies, and policies that enables secure communication over public networks. In the context of ACM, PKI plays a crucial role in the issuance, management, and validation of digital certificates. PKI uses a pair of cryptographic keys: a public key that is freely distributed, and a private key that is kept secret by the owner. This system allows for secure data transmission, digital signatures, and authentication of digital entities.

ACM implements several key components of PKI. It acts as a Certificate Authority (CA), a trusted third party that issues digital certificates, binding public keys to entities such as domains or organizations. ACM issues X.509 certificates, which contain information about the entity, its public key, and the certificate's validity period. It also handles the complete lifecycle of certificates, including issuance, renewal, and revocation. To ensure the legitimacy of certificate requests, ACM supports various methods to validate domain ownership, such as DNS validation and HTTP validation.

By leveraging PKI, ACM enables secure HTTPS connections, digital signatures, and encrypted communication for AWS resources and applications. This infrastructure is essential for maintaining the confidentiality, integrity, and authenticity of data transmitted over the internet. For more information on how ACM implements PKI, see [Getting started with AWS Certificate Manager certificates](gs.md).

## Related Resource
<a name="concept-related-resource"></a>

In certificate inventory, a related resource is an ACM certificate, a AWS Private CA certificate, or a AWS Private CA certificate authority that an inventory record corresponds to. Unlike the inventory record, a related resource has an ARN, so it's what you act on with certificate actions. One inventory record can have several related resources, for example when you import the same certificate into more than one account. For more information, see [Find the ACM and AWS Private CA resources for a certificate](acm-inventory-search.md#acm-inventory-related-resources).

## Root Certificate
<a name="concept-root"></a>

A certificate authority (CA) typically exists within a hierarchical structure that contains multiple other CAs with clearly defined parent-child relationships between them. Child or subordinate CAs are certified by their parent CAs, creating a certificate chain. The CA at the top of the hierarchy is referred to as the root CA, and its certificate is called the root certificate. This certificate is typically self-signed. 

## Secure Sockets Layer (SSL)
<a name="concept-ssl"></a>

Secure Sockets Layer (SSL) and Transport Layer Security (TLS) are cryptographic protocols that provide communication security over a computer network. TLS is the successor of SSL. They both use X.509 certificates to authenticate the server. Both protocols negotiate a symmetric key between the client and the server that is used to encrypt data flowing between the two entities. 

## Secure HTTPS
<a name="concept-https"></a>

HTTPS stands for HTTP over SSL/TLS, a secure form of HTTP that is supported by all major browsers and servers. All HTTP requests and responses are encrypted before being sent across a network. HTTPS combines the HTTP protocol with symmetric, asymmetric, and X.509 certificate-based cryptographic techniques. HTTPS works by inserting a cryptographic security layer below the HTTP application layer and above the TCP transport layer in the Open Systems Interconnection (OSI) model. The security layer uses the Secure Sockets Layer (SSL) protocol or the Transport Layer Security (TLS) protocol. 

## SSL Server Certificates
<a name="concept-sslcert"></a>

HTTPS transactions require server certificates to authenticate a server. A server certificate is an X.509 v3 data structure that binds the public key in the certificate to the subject of the certificate. An SSL/TLS certificate is signed by a certificate authority (CA) and contains the name of the server, the validity period, the public key, the signature algorithm, and more. 

## Symmetric Key Cryptography
<a name="concept-symmetric"></a>

Symmetric key cryptography uses the same key to both encrypt and decrypt digital data. See also [Asymmetric Key Cryptography](#concept-asymmetric). 

## Telemetry
<a name="concept-telemetry"></a>

In ACM, telemetry is information that the AWS Workload Credentials Provider sends to AWS Workload Telemetry about the certificates on your hosts, for certificate inventory. The provider sends two types, and you turn each one on separately. Discovery reports the certificates and TLS settings that the ports you configure return. Automation reports the result of each certificate refresh. The provider sends nothing until you turn a type on, and it never sends private keys. For more information, see [AWS Workload Credentials Provider](acm-certificate-automation.md).

## Transport Layer Security (TLS)
<a name="concept-tls"></a>

See [Secure Sockets Layer (SSL)](#concept-ssl).

## Trust
<a name="concept-trust"></a>

In order for a web browser to trust the identity of a website, the browser must be able to verify the website's certificate. Browsers, however, trust only a small number of certificates known as CA root certificates. A trusted third party, known as a certificate authority (CA), validates the identity of the website and issues a signed digital certificate to the website's operator. The browser can then check the digital signature to validate the identity of the website. If validation is successful, the browser displays a lock icon in the address bar.

## Trusted Access
<a name="concept-trusted-access"></a>

In AWS Organizations, trusted access lets a service perform tasks in the accounts in your organization. Certificate inventory requires trusted access for the service principal `inventory.acm.amazonaws.com`. If you turn trusted access off, certificate actions stop until you turn it back on. For more information, see [Prerequisites](acm-inventory-setup.md#acm-inventory-prerequisites).

## Usage
<a name="concept-usage"></a>

In certificate inventory, a usage is a place where a certificate is observed in use, such as an Application Load Balancer or a Amazon CloudFront distribution that ACM reports as using the certificate. Each usage shows when the inventory last observed the certificate there. An Amazon EC2 instance, Amazon ECS task, or Amazon EKS pod where the AWS Workload Credentials Provider reports the certificate is also a usage. For more information, see [Find where a certificate is deployed](acm-inventory-search.md#acm-inventory-usages).

## Wildcard Certificate
<a name="concept-wildcard"></a>

A wildcard certificate secures multiple subdomains at the same level by using an asterisk (`*`) in the leftmost position of the domain name. For example, a certificate for `*.example.com` protects `login.example.com` and `test.example.com`. A wildcard protects only one subdomain level: it does not protect the [apex domain](#concept-dn) `example.com`, or multi-level subdomains such as `test.login.example.com`.

## AWS Workload Credentials Provider
<a name="concept-workload-credentials-provider"></a>

The AWS Workload Credentials Provider is an open source provider that you run on your hosts. It automates deploying exportable ACM certificates to your hosts. It runs on Amazon EC2 instances, in containers on Amazon ECS and Amazon EKS, and on on-premises servers. On Amazon EC2, Amazon ECS, and Amazon EKS, with telemetry turned on, it also reports the certificates it finds and deploys, so that your inventory can include them. For more information, see [AWS Workload Credentials Provider](acm-certificate-automation.md).