

# Activate an Product Attestation Intermediate (PAI)

This Java sample shows how to use the [BlankSubordinateCACertificate\_PathLen0\_APIPassthrough/V1 definition](template-definitions.md#BlankSubordinateCACertificate_PathLen0_APIPassthrough) template to create and install a [Matter](https://buildwithmatter.com) Subordinate CA (PAI) certificate for product attestation. You must generate a Base64-encoded KeyUsage value and pass it through a CustomExtension.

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

import java.util.Arrays;
import java.util.Base64;
import java.util.List;

import org.bouncycastle.asn1.x509.KeyUsage;
import org.bouncycastle.jce.X509KeyUsage;

import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrRequest;
import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrResponse;
import software.amazon.awssdk.services.acmpca.model.ImportCertificateAuthorityCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

import lombok.SneakyThrows;

public class ProductAttestationIntermediateActivation {

    public static void main(String[] args) throws Exception {
        // Place your own Root CA ARN here.
        String paaArn = "arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}";

        // Define custom attributes
        List<CustomAttribute> customAttributes = Arrays.asList(
            CustomAttribute.builder()
                .objectIdentifier("2.5.4.3") // CommonName
                .value("Matter Test PAI")
                .build(),
            CustomAttribute.builder()
                .objectIdentifier("1.3.6.1.4.1.37244.2.1") // Vendor ID
                .value("FFF1")
                .build(),
            CustomAttribute.builder()
                .objectIdentifier("1.3.6.1.4.1.37244.2.2") // Product ID
                .value("8000")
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
        CertificateAuthorityType CAtype = CertificateAuthorityType.SUBORDINATE;

        // ** Execute core code samples for Subordinate CA activation in sequence **
        // Create a client that you can use to make requests. The client uses the default
        // credential provider chain and the default Region provider chain.
        try (AcmPcaClient client = AcmPcaClient.builder().build()) {
            String subordinateCAArn = CreateCertificateAuthority(configCA, crlConfigure, CAtype, client);
            String csr = GetCertificateAuthorityCsr(subordinateCAArn, client);
            IssueCertificateResponse issueResult = IssueCertificate(paaArn, csr, client);
            String subordinateCertificate = issueResult.certificate();
            // The certificate chain is the issuing CA's certificate and its chain up to the root CA certificate.
            String certificateChain = issueResult.certificateChain();
            ImportCertificateAuthorityCertificate(subordinateCertificate, certificateChain, subordinateCAArn, client);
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
        String subordinateCAArn = createCAResult.certificateAuthorityArn();
        System.out.println("Product Attestation Intermediate (PAI) Arn: " + subordinateCAArn);

        return subordinateCAArn;
    }

    private static String GetCertificateAuthorityCsr(String subordinateCAArn, AcmPcaClient client) {

        // Create the CSR request object and set the CA ARN.
        GetCertificateAuthorityCsrRequest csrRequest = GetCertificateAuthorityCsrRequest.builder()
            .certificateAuthorityArn(subordinateCAArn)
            .build();

        // Wait until the CSR is created. If the waiter fails or times out,
        // it throws an SdkClientException.
        client.waiter().waitUntilCertificateAuthorityCSRCreated(csrRequest);

        // Retrieve the CSR.
        GetCertificateAuthorityCsrResponse csrResult = client.getCertificateAuthorityCsr(csrRequest);

        // Retrieve and display the CSR.
        String csr = csrResult.csr();
        System.out.println("Subordinate CSR:");
        System.out.println(csr);

        return csr;
    }

    private static IssueCertificateResponse IssueCertificate(String rootCAArn, String csr, AcmPcaClient client) throws InterruptedException {

        // Set the validity period for the certificate to be issued.
        Validity validity = Validity.builder()
            // Approximately two years
            .value(730L)
            .type(ValidityPeriodType.DAYS)
            .build();

        // Generate Base64 encoded extension value for KeyUsage
        String base64EncodedKUValue = generateKeyUsageValue();

        // Generate custom extension
        CustomExtension customKeyUsageExtension = CustomExtension.builder()
            .objectIdentifier("2.5.29.15")
            .value(base64EncodedKUValue)
            .critical(true)
            .build();

        // Set KeyUsage extension to api passthrough
        Extensions extensions = Extensions.builder()
            .customExtensions(Arrays.asList(customKeyUsageExtension))
            .build();
        ApiPassthrough apiPassthrough = ApiPassthrough.builder()
            .extensions(extensions)
            .build();

        // Create a certificate request:
        IssueCertificateRequest issueRequest = IssueCertificateRequest.builder()
            // Set the issuing CA ARN.
            .certificateAuthorityArn(rootCAArn)
            // Set the template ARN.
            .templateArn("arn:aws:acm-pca:::template/BlankSubordinateCACertificate_PathLen0_APIPassthrough/V1")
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
        String subordinateCertificateArn = issueResult.certificateArn();
        System.out.println("Subordinate Certificate Arn: " + subordinateCertificateArn);

        // Retrieve and display the certificate.
        String subordinateCertificate = issueResult.certificate();
        System.out.println("Subordinate CA Certificate:");
        System.out.println(subordinateCertificate);

        // Retrieve and display the certificate chain.
        // The certificate chain is the issuing CA's certificate and its chain up to the root CA certificate.
        String certificateChain = issueResult.certificateChain();
        System.out.println("Certificate Chain:");
        System.out.println(certificateChain);

        return issueResult;
    }

    @SneakyThrows
    private static String generateKeyUsageValue() {
       KeyUsage keyUsage = new KeyUsage(X509KeyUsage.keyCertSign | X509KeyUsage.cRLSign);
       byte[] kuBytes = keyUsage.getEncoded();
       return Base64.getEncoder().encodeToString(kuBytes);
    }

    private static void ImportCertificateAuthorityCertificate(String subordinateCertificate, String certificateChain, String subordinateCAArn, AcmPcaClient client) {

        // Create the request object and set the signed certificate, chain and CA ARN.
        ImportCertificateAuthorityCertificateRequest importRequest =
            ImportCertificateAuthorityCertificateRequest.builder()
                .certificate(SdkBytes.fromUtf8String(subordinateCertificate))
                .certificateChain(SdkBytes.fromUtf8String(certificateChain))
                // Set the certificate authority ARN.
                .certificateAuthorityArn(subordinateCAArn)
                .build();

        // Import the certificate.
        client.importCertificateAuthorityCertificate(importRequest);
        System.out.println("Product Attestation Intermediate (PAI) certificate successfully imported.");
        System.out.println("Product Attestation Intermediate (PAI) activated successfully.");
    }
}
```