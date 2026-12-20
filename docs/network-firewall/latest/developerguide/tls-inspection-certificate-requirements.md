

# Using SSL/TLS certificates with TLS inspection configurations in AWS Network Firewall

Network Firewall integrates with AWS Certificate Manager (ACM) to make it easy to manage the certificates that you're using to decrypt and re-encrypt your firewall's SSL/TLS traffic. To get started with TLS inspection configurations, you must first import or issue certificates to ACM, and then associate the certificates with your TLS inspection configuration. You can configure certificates for inbound or outbound inspection, or both. To view the maximum number of certificates that you can use, see [AWS Network Firewall quotas](quotas.md). This section discusses how to use SSL/TLS certificates with TLS inspection configurations.

## General requirements for TLS inspection
<a name="tls-inspection-general-certificate-requirements"></a>

The following are general requirements for the certificates that are used for TLS inspection.

**Certificate chain order**  
Imported SSL/TLS certificates require all of the intermediate certificates in the certificate chain that's in the **.pem** file, beginning with the certificate authority (CA) that signed the certificate that you are importing. Typically, you can find a file on the CA website that lists intermediate and root certificates in the proper chained order. The following is an example:

```
-----BEGIN CERTIFICATE-----
Intermediate certificate 2
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
Intermediate certificate 1
-----END CERTIFICATE-----
```

**Supported certificates**  
Network Firewall supports all of the algorithms and key sizes that are supported by AWS Certificate Manager (ACM), and also supports wildcard certificates. If you import a certificate into ACM and associate it with your TLS inspection configuration for inbound inspection, a chain that ends in a cross-signed root certificate can result in asynchronous and synchronous failures. For more information, see [Server certificates - Inbound SSL/TLS inspection](#tls-inspection-certificate-requirements-inbound-inspection). For information about ACM supported algorithms, key sizes, and wildcard certificates, see [ACM certificate characteristics](https://docs.aws.amazon.com/acm/latest/userguide/acm-certificate.html) in the *AWS Certificate Manager User Guide*.

If a certificate that's associated with your TLS inspection configuration expires or is deleted, you experience client-side errors in the traffic that Network Firewall processes. Replace certificates that will expire soon to avoid client-side errors.

## Server certificates - Inbound SSL/TLS inspection
<a name="tls-inspection-certificate-requirements-inbound-inspection"></a>

To configure inbound TLS inspection, you must first issue or import a certificate in AWS Certificate Manager (ACM) for each domain that you want Network Firewall to inspect. After you issue or import the certificates in ACM, you can associate the certificates with your TLS inspection configuration.

For more information about working with certificates in ACM, see [Request a public certificate](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-request-public.html) or [Importing certificates](https://docs.aws.amazon.com/acm/latest/userguide/import-certificate.html) in the *AWS Certificate Manager User Guide*.

Inbound inspection involves two certificates: the certificate that you associate with your TLS inspection configuration, which Network Firewall presents to clients, and the certificate that the destination server presents, which Network Firewall verifies. The following requirements apply to each.

**Certificate associated with TLS inspection configuration**  
The following requirements apply to the certificate that you issue or import in ACM and associate with your TLS inspection configuration:
+ You can use either a public or private certificate. Clients must trust the certificate authority (CA) that issued it.
+ If you import the certificate into ACM, the certificate chain must end with a self-signed root certificate. You can't use a certificate whose chain ends with a cross-signed root certificate.

**Note**  
You can use certificates issued by ACM, even though ACM public certificates are cross-signed.

**Deleted or expired certificates**  
Network Firewall doesn't support the Online Certificate Status Protocol (OCSP) MustStaple TLS extension. Network Firewall also doesn't validate the expiration status of server certificates that are associated with a TLS inspection configuration. Validate the status of your server certificates and use a valid certificate at all times.

**Destination server certificate**  
The following requirements apply to the certificate that the destination server presents:
+ Network Firewall verifies the certificate that the destination server presents. Use a server certificate issued by a CA on the [Mozilla Included CA Certificate List](https://wiki.mozilla.org/CA/Included_Certificates).
+ Network Firewall doesn't support destination servers that use a certificate signed by a private CA.

## CA certificate - Outbound SSL/TLS inspection
<a name="tls-inspection-certificate-requirements-outbound-inspection"></a>

To configure outbound TLS inspection, you must first import a certificate authority (CA) certificate into AWS Certificate Manager (ACM). After you import the CA certificate in ACM, you can associate the CA certificate with your TLS inspection configuration. Network Firewall uses the CA certificate to generate a server certificate, which the service uses to establish trust between the client and the server.

For more information about working with certificates in ACM, see [Importing certificates](https://docs.aws.amazon.com/acm/latest/userguide/import-certificate.html) in the *AWS Certificate Manager User Guide*.

The following requirements are specific to CA certificates that are used for outbound SSL/TLS inspection.

**Supported certificates**  
You can use CA certificates that are imported into ACM for outbound inspection—including private certificates—but you can't generate intermediate CA certificates using ACM. However, Network Firewall doesn't support TLS traffic to or from destination servers that use a server certificate signed by a private CA. In other words, Network Firewall does certificate verification of downstream server certificates to allow TLS traffic where server certificates are signed by public well-known roots contained on the [Mozilla Included CA Certificate List ](https://wiki.mozilla.org/CA/Included_Certificates). You can't reference a certificate ARN from AWS Private Certificate Authority directly in your TLS inspection configuration, which accepts only ACM ARNs. However, you can use a subordinate CA issued by AWS Private Certificate Authority for outbound inspection if you first import it into ACM with its private key and certificate chain, and then reference the ACM ARN. For the steps, see [Creating a certificate for TLS inspection with AWS Private CA](#tls-certificate-via-pca).

**Revoked certificates**  
For outbound TLS, you can enable certificate revocation checks, which allows Network Firewall to check revocation status with Online Certificate Status Protocol (OCSP) and Certificate Revocation List (CRL) on behalf of clients. For more information see [Checking certificate revocation status](#tls-inspection-check-certificate-revocation-status).

## Checking certificate revocation status
<a name="tls-inspection-check-certificate-revocation-status"></a>

For outbound inspection, Network Firewall can check whether the server or intermediate certificate that the server presents in the TLS connection has a revoked or unknown status. When you enable this option, Network Firewall checks the revocation status using the Online Certificate Status Protocol (OCSP) and Certificate Revocation List (CRL) endpoints. These endpoints are specified in the certificate authority (CA) certificate that's downloaded from the server in the SSL/TLS connection. Network Firewall caches the CRL and OCSP responses.

Revocation checking applies to outbound inspection only, and relies on the certificate authority (CA) certificate that you configure for outbound inspection. Inbound server-certificate traffic is never revocation-checked.

If the certificate has a revoked or unknown status, Network Firewall handles the outbound traffic based on the actions that you set when you configure the revocation status checks.

**Actions**  
When the certificate has a revoked or unknown status, you can choose from the following actions. These actions configure how Network Firewall processes traffic when it determines that the certificate that's presented by the server in the SSL/TLS connection has an unknown or revoked status.
+ **Pass** – Allows the connection to continue, and pass subsequent packets to the stateful engine for inspection.
+ **Drop** – Network Firewall closes the connection and drops subsequent packets for that connection.
+ **Reject** – Network Firewall sends a TCP reject packet back to your client. The service closes the connection and drops subsequent packets for that connection. This option is available only for TCP traffic.

**Note**  
For a Next Generation policy, certificate revocation checking still applies when the policy is in monitor mode. If you set the action for a revoked or unknown status to any value other than **Pass**—that is, **Drop** or **Reject**—the firewall can still drop or reject those connections in monitor mode, even though monitor mode otherwise doesn't block traffic. To keep monitor mode from blocking any traffic, set this action to **Pass**. For more information, see [Policy mode: enforce and monitor](firewall-policy-v2-policy-mode.md).

Keep the following considerations in mind when turning on certificate revocation check:

**Caching**  
Network Firewall caches the revocation check status to serve responses faster than the CRL and OCSP servers can. The cache duration depends on the revocation check status, which improves the accuracy of the certificate revocation status checks.

**Latency**  
When you turn on certificate revocation checking for outbound TLS inspection, expect additional latency when you initially connect to a new domain over a firewall instance. This is specific to outbound TLS inspection only. Conduct your own testing using your rulesets to ensure that the service meets your performance expectations.

**Logging**  
You can get logs for certificate revocation check failures. To do this, configure TLS logging for your firewall's stateful engine. The revocation status and the action taken appear in the `revocation_check` field of the TLS log, not in the alert log. For additional information, see [Logging for TLS inspection in AWS Network Firewall](tls-inspection-logging.md). For information about enabling logging, see [Logging network traffic from AWS Network Firewall](firewall-logging.md). 

**Unsupported features**  
Revocation status checking doesn't include support for the following:
+ Configurations for salted or nonce OCSP responses.
+ Network Firewall supports OCSP checks using a different signer key, but doesn't support CRL checks using a different signer key.
+ Delegated OCSP checks.
+ Delta Certificate Revocation Lists (CRLs).
+ File Transfer Protocol (FTP) and Lightweight Directory Access Protocol (LDAP) CRL URLs.
+ OCSP and CRL checks requiring referenced parameters from issuer certificates.
+ OCSP stapling.

For information about troubleshooting issues related to certificate revocation, see [Troubleshooting TLS inspection in AWS Network Firewall](troubleshooting-tls-inspection.md).

## Creating a certificate for TLS inspection with AWS Private CA
<a name="tls-certificate-via-pca"></a>

You can use AWS Private CA to create certificates for TLS inspection. This procedure shows you how to create a subordinate CA certificate, signed by AWS Private CA and imported into ACM, that works with Network Firewall TLS inspection.

**Prerequisites**  
Before you begin, verify that you have the following:
+ A certificate authority (CA) with ACTIVE status in AWS Private CA
+ OpenSSL installed on your system

**To create a certificate for TLS inspection**

1. Create an OpenSSL configuration file named `openssl_temp.cnf`. Use the following template and modify the values for your environment. The `req_ext` section must have `basicConstraints` enabled. Adjust the `pathlen` value based on your Public Key Infrastructure (PKI) structure.

   ```
   [ req ]
   default_bits = 2048
   prompt = no
   default_md = sha256
   distinguished_name = dn
   req_extensions = req_ext
   
   [ dn ]
   C = US
   ST = Your-State
   L = Your-City
   O = Your-Organization
   OU = Your-Organizational-Unit
   CN = <domain name here>
   
   [ req_ext ]
   basicConstraints = critical, CA:TRUE, pathlen:0
   keyUsage = critical, digitalSignature, keyEncipherment, keyCertSign, cRLSign
   extendedKeyUsage = critical, serverAuth, clientAuth
   subjectAltName = @alt_names
   
   [ alt_names ]
   DNS.1 = <DNS Name here>
   ```

1. Generate a private key using OpenSSL.

   ```
   openssl genrsa -out key.pem 2048
   ```

1. Create a Certificate Signing Request (CSR) using your configuration file.

   ```
   openssl req -new -sha256 -key key.pem -nodes -out req.csr -config openssl_temp.cnf
   ```

1. Sign the certificate with AWS Private CA. Replace the placeholder values with your actual ARN and region. Adjust the template ARN if your `pathlen` value differs.

   ```
   aws acm-pca issue-certificate --certificate-authority-arn <pca_arn> --csr fileb://req.csr --signing-algorithm SHA256WITHRSA --validity Value=365,Type="DAYS" --template-arn arn:aws:acm-pca:::template/BlankSubordinateCACertificate_PathLen0_CSRPassthrough/V1 --region <region> --output json
   ```

1. Export the signed certificate from AWS Private CA. Use the certificate ARN from the previous step.

   ```
   aws acm-pca get-certificate --certificate-arn <cert_arn_from_previous_step> --certificate-authority-arn <pca_arn> --region <region> --output json | jq -r '.Certificate, .CertificateChain'
   ```

1. Upload the certificate to AWS Certificate Manager (ACM). The command output provides two certificate sections in PEM format. Use the first section as the certificate body, the second section as the certificate chain, and the `key.pem` file from step 2 as the private key.

   ```
   -----BEGIN CERTIFICATE-----
   <Certificate body>
   -----END CERTIFICATE-----
   -----BEGIN CERTIFICATE-----
   <Certificate chain>
   -----END CERTIFICATE-----
   ```