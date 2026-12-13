

# Create and activate a root CA programmatically

This Java sample shows how to activate a root CA using the following AWS Private CA API actions:
+ [CreateCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthority.html)
+ [GetCertificateAuthorityCsr](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetCertificateAuthorityCsr.html)
+ [IssueCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html)
+ [ImportCertificateAuthorityCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ImportCertificateAuthorityCertificate.html)

To issue the certificate, the example calls a helper class that returns the certificate in the response and retries errors. To compile the example, add that class to your project. For more information about the class, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md).

```java
package com.amazonaws.samples;

import software.amazon.awssdk.core.SdkBytes;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.ASN1Subject;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityConfiguration;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityType;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityResponse;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityRequest;
import software.amazon.awssdk.services.acmpca.model.CrlConfiguration;
import software.amazon.awssdk.services.acmpca.model.KeyAlgorithm;
import software.amazon.awssdk.services.acmpca.model.RevocationConfiguration;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;

import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrRequest;
import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrResponse;
import software.amazon.awssdk.services.acmpca.model.ImportCertificateAuthorityCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

public class RootCAActivation {
    public static void main(String[] args) throws Exception {

        // Define a CA subject.
        ASN1Subject subject = ASN1Subject.builder()
            .organization("{{Example Organization}}")
            .organizationalUnit("{{Example}}")
            .country("{{US}}")
            .state("{{Virginia}}")
            .locality("{{Arlington}}")
            .commonName("{{www.example.com}}")
            .build();

        // Define the CA configuration.
        CertificateAuthorityConfiguration configCA = CertificateAuthorityConfiguration.builder()
            .keyAlgorithm(KeyAlgorithm.RSA_2048)
            .signingAlgorithm(SigningAlgorithm.SHA256_WITHRSA)
            .subject(subject)
            .build();

        // Define a certificate revocation list configuration.
        CrlConfiguration crlConfigure = CrlConfiguration.builder()
            .enabled(true)
            .expirationInDays(365)
            .customCname(null)
            .s3BucketName("{{amzn-s3-demo-bucket}}")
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
            .revocationConfiguration(revokeConfig)
            .idempotencyToken("123987")
            .certificateAuthorityType(CAtype)
            .build();

        // Create the private CA.
        CreateCertificateAuthorityResponse createCAResult = client.createCertificateAuthority(createCARequest);

        // Retrieve the ARN of the private CA.
        String rootCAArn = createCAResult.certificateAuthorityArn();
        System.out.println("Root CA Arn: " + rootCAArn);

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

    private static String IssueCertificate(String rootCAArn, String csr, AcmPcaClient client) throws InterruptedException {

        // Set the validity period for the certificate to be issued.
        Validity validity = Validity.builder()
            .value(3650L)
            .type(ValidityPeriodType.DAYS)
            .build();

        // Create a certificate request:
        IssueCertificateRequest issueRequest = IssueCertificateRequest.builder()
            // Set the CA ARN.
            .certificateAuthorityArn(rootCAArn)
            // Set the template ARN.
            .templateArn("arn:aws:acm-pca:::template/RootCACertificate/V1")
            .csr(SdkBytes.fromUtf8String(csr))
            // Set the signing algorithm.
            .signingAlgorithm(SigningAlgorithm.SHA256_WITHRSA)
            .validity(validity)
            .build();

        // Issue the certificate. The IssueCertificateWithRetry sample sets ReturnValues to
        // CERTIFICATE, so the response contains the certificate and you don't need to call
        // GetCertificate. It also sets the idempotency token and retries the request.
        IssueCertificateResponse issueResult = IssueCertificateWithRetry.issueCertificate(client, issueRequest);

        // Retrieve and display the certificate ARN.
        String rootCertificateArn = issueResult.certificateArn();
        System.out.println("Root Certificate Arn: " + rootCertificateArn);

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

        System.out.println("Root CA certificate successfully imported.");
        System.out.println("Root CA activated successfully.");
    }
}
```