

# Activate a Product Attestation Authority (PAA)

This Java sample shows how to use the [RootCACertificate\_APIPassthrough/V1 definition](template-definitions.md#RootCACertificate_APIPassthrough) template to create and install a [Matter](https://buildwithmatter.com) Root CA (PAA) certificate for product attestation. The AuthorityKeyIdentifier (AKI) extension is optional for PAAs. To set an AKI, you must generate a Base64-encoded AKI value and pass it through a CustomExtension.

The example calls the following AWS Private CA API actions:
+ [CreateCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthority.html)
+ [GetCertificateAuthorityCsr](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetCertificateAuthorityCsr.html)
+ [IssueCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html)
+ [ImportCertificateAuthorityCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ImportCertificateAuthorityCertificate.html)

To issue the certificate, the example calls a helper class that returns the certificate in the response and retries errors. To compile the example, add that class to your project. For more information about the class, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md).

If you encounter problems, see [Troubleshoot AWS Private CA Matter-compliant certificate errors](TroubleshootPcaMatter.md) in the Troubleshooting section.

```java
package com.amazonaws.samples.matter;

import com.amazonaws.samples.IssueCertificateWithRetry;

import software.amazon.awssdk.core.SdkBytes;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.ASN1Subject;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ApiPassthrough;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityConfiguration;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityType;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityResponse;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityRequest;
import software.amazon.awssdk.services.acmpca.model.CrlConfiguration;
import software.amazon.awssdk.services.acmpca.model.CrlDistributionPointExtensionConfiguration;
import software.amazon.awssdk.services.acmpca.model.CustomAttribute;
import software.amazon.awssdk.services.acmpca.model.CustomExtension;
import software.amazon.awssdk.services.acmpca.model.Extensions;
import software.amazon.awssdk.services.acmpca.model.KeyAlgorithm;
import software.amazon.awssdk.services.acmpca.model.RevocationConfiguration;
import software.amazon.awssdk.services.acmpca.model.S3ObjectAcl;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;

import java.io.ByteArrayInputStream;
import java.io.InputStreamReader;
import java.util.Arrays;
import java.util.Base64;
import java.util.List;

import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrRequest;
import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrResponse;
import software.amazon.awssdk.services.acmpca.model.ImportCertificateAuthorityCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

import org.bouncycastle.asn1.x509.SubjectPublicKeyInfo;
import org.bouncycastle.cert.jcajce.JcaX509ExtensionUtils;
import org.bouncycastle.openssl.PEMParser;
import org.bouncycastle.pkcs.PKCS10CertificationRequest;
import org.bouncycastle.util.io.pem.PemReader;

import lombok.SneakyThrows;

public class ProductAttestationAuthorityActivation {
    public static void main(String[] args) throws Exception {

        // Define custom attributes
        List<CustomAttribute> customAttributes = Arrays.asList(
            CustomAttribute.builder()
                .objectIdentifier("2.5.4.3") // CommonName
                .value("Matter Test PAA")
                .build(),
            CustomAttribute.builder()
                .objectIdentifier("1.3.6.1.4.1.37244.2.1") // Vendor ID
                .value("FFF1")
                .build()
        );

        // Define a CA subject.
        ASN1Subject subject = ASN1Subject.builder()
            .customAttributes(customAttributes)
            .build();

        // Define the CA configuration.
        CertificateAuthorityConfiguration configCA = CertificateAuthorityConfiguration.builder()
            .keyAlgorithm(KeyAlgorithm.EC_PRIME256_V1)
            .signingAlgorithm(SigningAlgorithm.SHA256_WITHECDSA)
            .subject(subject)
            .build();

        // Define a CRL distribution point extension configuration
        CrlDistributionPointExtensionConfiguration CDPConfigure = CrlDistributionPointExtensionConfiguration.builder()
            .omitExtension(true)
            .build();

        // Define a certificate revocation list configuration.
        CrlConfiguration crlConfigure = CrlConfiguration.builder()
            .enabled(true)
            .expirationInDays(365)
            .customCname(null)
            .s3BucketName("amzn-s3-demo-bucket")
            .s3ObjectAcl(S3ObjectAcl.BUCKET_OWNER_FULL_CONTROL)
            .crlDistributionPointExtensionConfiguration(CDPConfigure)
            .build();

        // Define a certificate authority type
        CertificateAuthorityType CAtype = CertificateAuthorityType.ROOT;

        // ** Execute core code samples for Root CA activation in sequence **
        // Create a client that you can use to make requests. The client uses the default
        // credential provider chain and the default Region provider chain.
        try (AcmPcaClient client = AcmPcaClient.builder().build()) {
            String rootCAArn = CreateCertificateAuthority(configCA, crlConfigure, CAtype, client);
            String csr = GetCertificateAuthorityCsr(rootCAArn, client);
            String rootCertificate = IssueCertificate(rootCAArn, csr, client);
            ImportCertificateAuthorityCertificate(rootCertificate, rootCAArn, client);
        } catch (AcmPcaException e) {
            // Display the error message and the request ID. Include the request ID
            // when you contact AWS Support.
            System.err.println(e.awsErrorDetails().errorMessage());
            System.err.println("Request ID: " + e.requestId());
            throw e;
        }
    }

    private static String CreateCertificateAuthority(CertificateAuthorityConfiguration configCA, CrlConfiguration crlConfigure, CertificateAuthorityType CAtype, AcmPcaClient client) {
        RevocationConfiguration revokeConfig = RevocationConfiguration.builder()
            .crlConfiguration(crlConfigure)
            .build();

        // Create the request object.
        CreateCertificateAuthorityRequest createCARequest = CreateCertificateAuthorityRequest.builder()
            .certificateAuthorityConfiguration(configCA)
            .idempotencyToken("123987")
            .certificateAuthorityType(CAtype)
            .revocationConfiguration(revokeConfig)
            .build();

        // Create the private CA.
        CreateCertificateAuthorityResponse createCAResult = client.createCertificateAuthority(createCARequest);

        // Retrieve the ARN of the private CA.
        String rootCAArn = createCAResult.certificateAuthorityArn();
        System.out.println("Product Attestation Authority (PAA) Arn: " + rootCAArn);

        return rootCAArn;
    }

    private static String GetCertificateAuthorityCsr(String rootCAArn, AcmPcaClient client) {

        // Create the CSR request object and set the CA ARN.
        GetCertificateAuthorityCsrRequest csrRequest = GetCertificateAuthorityCsrRequest.builder()
            .certificateAuthorityArn(rootCAArn)
            .build();

        // Wait until the CSR is created. If the waiter fails or times out,
        // it throws an SdkClientException.
        client.waiter().waitUntilCertificateAuthorityCSRCreated(csrRequest);

        // Retrieve the CSR.
        GetCertificateAuthorityCsrResponse csrResult = client.getCertificateAuthorityCsr(csrRequest);

        // Retrieve and display the CSR.
        String csr = csrResult.csr();
        System.out.println(csr);

        return csr;
    }

    @SneakyThrows
    private static String generateAuthorityKeyIdentifier(final String csrPEM) {
        PKCS10CertificationRequest csr = getPKCS10CertificationRequest(csrPEM);
        SubjectPublicKeyInfo spki = csr.getSubjectPublicKeyInfo();

        JcaX509ExtensionUtils extensionUtils = new JcaX509ExtensionUtils();
        byte[] akiBytes = extensionUtils.createAuthorityKeyIdentifier(spki).getEncoded();

        return Base64.getEncoder().encodeToString(akiBytes);
    }

    @SneakyThrows
    private static PKCS10CertificationRequest getPKCS10CertificationRequest(final String csrPEM) {
        ByteArrayInputStream bais = new ByteArrayInputStream(csrPEM.getBytes());
        PemReader pemReader = new PemReader(new InputStreamReader(bais));
        PEMParser parser = new PEMParser(pemReader);
        Object o = parser.readObject();
        if (o instanceof PKCS10CertificationRequest) {
            return (PKCS10CertificationRequest) o;
        }
        return null;
    }

    private static String IssueCertificate(String rootCAArn, String csr, AcmPcaClient client) throws InterruptedException {

        // Set the validity period for the certificate to be issued.
        Validity validity = Validity.builder()
            .value(3650L)
            .type(ValidityPeriodType.DAYS)
            .build();

        // Generate Base64 encoded extension value for AuthorityKeyIdentifier
        String base64EncodedExtValue = generateAuthorityKeyIdentifier(csr);

        // Generate custom extension
        CustomExtension customExtension = CustomExtension.builder()
            // AuthorityKeyIdentifier Extension OID
            .objectIdentifier("2.5.29.35")
            .value(base64EncodedExtValue)
            .build();

        // Add custom extension to api-passthrough
        Extensions extensions = Extensions.builder()
            .customExtensions(Arrays.asList(customExtension))
            .build();
        ApiPassthrough apiPassthrough = ApiPassthrough.builder()
            .extensions(extensions)
            .build();

        // Create a certificate request:
        IssueCertificateRequest issueRequest = IssueCertificateRequest.builder()
            // Set the CA ARN.
            .certificateAuthorityArn(rootCAArn)
            // Set the template ARN.
            .templateArn("arn:aws:acm-pca:::template/RootCACertificate_APIPassthrough/V1")
            .csr(SdkBytes.fromUtf8String(csr))
            // Set the signing algorithm.
            .signingAlgorithm(SigningAlgorithm.SHA256_WITHECDSA)
            .validity(validity)
            .apiPassthrough(apiPassthrough)
            .build();

        // Issue the certificate. The IssueCertificateWithRetry sample sets ReturnValues to
        // CERTIFICATE, so the response contains the certificate and you don't need to call
        // GetCertificate. It also sets the idempotency token and retries the request.
        IssueCertificateResponse issueResult = IssueCertificateWithRetry.issueCertificate(client, issueRequest);

        // Retrieve and display the certificate ARN.
        String rootCertificateArn = issueResult.certificateArn();
        System.out.println("Product Attestation Authority (PAA) Certificate Arn: " + rootCertificateArn);

        // Retrieve and display the certificate.
        String rootCertificate = issueResult.certificate();
        System.out.println(rootCertificate);

        return rootCertificate;
    }

    private static void ImportCertificateAuthorityCertificate(String rootCertificate, String rootCAArn, AcmPcaClient client) {

        // Create the request object and set the signed certificate and CA ARN.
        // A root CA certificate has no certificate chain.
        ImportCertificateAuthorityCertificateRequest importRequest =
            ImportCertificateAuthorityCertificateRequest.builder()
                .certificate(SdkBytes.fromUtf8String(rootCertificate))
                // Set the certificate authority ARN.
                .certificateAuthorityArn(rootCAArn)
                .build();

        // Import the certificate.
        client.importCertificateAuthorityCertificate(importRequest);

        System.out.println("Product Attestation Authority (PAA) certificate successfully imported.");
        System.out.println("Product Attestation Authority (PAA) activated successfully.");
    }
}
```