

# Using CreateCertificateAuthority to support Active Directory

The following Java sample shows how to create and activate a private root certificate authority (CA) that can be installed in the Enterprise NTAuth store of Microsoft Active Directory (AD). The CA subject uses custom object identifiers (OIDs). For more information and an AWS CLI example that creates an equivalent CA, see [Create a CA for Active Directory login](create-CA.md#example_6).

The sample uses the following AWS Private Certificate Authority API actions. For more information about them, see the [AWS Private Certificate Authority API Reference](https://docs.aws.amazon.com/privateca/latest/APIReference/).
+ `CreateCertificateAuthority`
+ `GetCertificateAuthorityCsr`
+ `IssueCertificate`
+ `ImportCertificateAuthorityCertificate`

To issue the root CA certificate, the sample calls a helper class that returns the certificate in the response and retries errors. To compile the sample, add that class to your project. For more information about the class, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md). The sample then imports the certificate to activate the CA.

```java
package com.amazonaws.samples.appstream;

import com.amazonaws.samples.IssueCertificateWithRetry;

import software.amazon.awssdk.core.SdkBytes;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.ASN1Subject;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityConfiguration;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityType;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityResponse;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityRequest;
import software.amazon.awssdk.services.acmpca.model.CustomAttribute;
import software.amazon.awssdk.services.acmpca.model.KeyAlgorithm;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;

import java.util.Arrays;
import java.util.List;

import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrRequest;
import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrResponse;
import software.amazon.awssdk.services.acmpca.model.ImportCertificateAuthorityCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

public class RootCAActivation {
    public static void main(String[] args) throws Exception {

        // Define custom attributes
        List<CustomAttribute> customAttributes = Arrays.asList(
            CustomAttribute.builder()
                .objectIdentifier("2.5.4.3") // OID for Common Name
                .value("root CA")
                .build(),
            CustomAttribute.builder()
                .objectIdentifier("0.9.2342.19200300.100.1.25") // OID for Domain Component
                .value("example")
                .build(),
            CustomAttribute.builder()
                .objectIdentifier("0.9.2342.19200300.100.1.25") // OID for Domain Component
                .value("com")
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

        // Define a certificate authority type
        CertificateAuthorityType CAtype = CertificateAuthorityType.ROOT;

        // ** Execute core code samples for Root CA activation in sequence **
        // Create a client that you can use to make requests. The client uses the default
        // credential provider chain and the default Region provider chain.
        try (AcmPcaClient client = AcmPcaClient.builder().build()) {
            String rootCAArn = CreateCertificateAuthority(configCA, CAtype, client);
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

    private static String CreateCertificateAuthority(CertificateAuthorityConfiguration configCA, CertificateAuthorityType CAtype, AcmPcaClient client) {
        // Create the request object.
        CreateCertificateAuthorityRequest createCARequest = CreateCertificateAuthorityRequest.builder()
            .certificateAuthorityConfiguration(configCA)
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
            .signingAlgorithm(SigningAlgorithm.SHA256_WITHECDSA)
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

Your output should be similar to the following:

```
Root CA Arn: arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}
-----BEGIN CERTIFICATE REQUEST----- {{base64-encoded request}} -----END CERTIFICATE REQUEST-----
Root Certificate Arn: arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}/certificate/{{certificate_ID}}
-----BEGIN CERTIFICATE----- {{base64-encoded certificate}} -----END CERTIFICATE-----
Root CA certificate successfully imported.
Root CA activated successfully.
```