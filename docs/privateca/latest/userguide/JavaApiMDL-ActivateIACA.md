

# Activate an issuing authority certificate authority (IACA) certificate

This Java sample shows how to use the [BlankRootCACertificate\_PathLen0\_APIPassthrough/V1 definition](template-definitions.md#BlankRootCACertificate_PathLen0_APIPassthrough) template to create and install an [ISO/IEC mDL standard](https://www.iso.org/standard/69084.html)-compliant issuing authority certificate authority (IACA) certificate. You must generate base64-encoded values for `KeyUsage`, `IssuerAlternativeName`, and `CRLDistributionPoint`, and pass them through `CustomExtensions`.

**Note**  
The IACA link certificate establishes a trust path from the old IACA root certificate to the new IACA root certificate. The issuing authority can generate and distribute an IACA link certificate during the IACA re-key process. You cannot issue an IACA link certificate by using an IACA root certificate with `pathLen=0` set.

The example calls the following AWS Private CA API actions:
+ [CreateCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthority.html)
+ [GetCertificateAuthorityCsr](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetCertificateAuthorityCsr.html)
+ [IssueCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html)
+ [ImportCertificateAuthorityCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ImportCertificateAuthorityCertificate.html)

To issue the certificate, the example calls a helper class that returns the certificate in the response and retries errors. To compile the example, add that class to your project. For more information about the class, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md).

```java
package com.amazonaws.samples.mdl;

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
import software.amazon.awssdk.services.acmpca.model.CustomExtension;
import software.amazon.awssdk.services.acmpca.model.Extensions;
import software.amazon.awssdk.services.acmpca.model.KeyAlgorithm;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;

import java.util.Arrays;
import java.util.Base64;

import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrRequest;
import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrResponse;
import software.amazon.awssdk.services.acmpca.model.ImportCertificateAuthorityCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

import org.bouncycastle.asn1.x509.GeneralNames;
import org.bouncycastle.asn1.x509.GeneralName;
import org.bouncycastle.asn1.x509.CRLDistPoint;
import org.bouncycastle.asn1.x509.DistributionPoint;
import org.bouncycastle.asn1.x509.DistributionPointName;
import org.bouncycastle.asn1.x509.KeyUsage;
import org.bouncycastle.jce.X509KeyUsage;

import lombok.SneakyThrows;

public class IssuingAuthorityCertificateAuthorityActivation {
    public static void main(String[] args) throws Exception {

        // Define a CA subject.
        ASN1Subject subject = ASN1Subject.builder()
                .country("US") // mDL spec requires ISO 3166-1-alpha-2 country code, for example "US"
                .commonName("mDL Test IACA")
                .build();

        // Define the CA configuration.
        CertificateAuthorityConfiguration configCA = CertificateAuthorityConfiguration.builder()
                .keyAlgorithm(KeyAlgorithm.EC_PRIME256_V1)
                .signingAlgorithm(SigningAlgorithm.SHA256_WITHECDSA)
                .subject(subject)
                .build();

        // Define a certificate authority type
        CertificateAuthorityType CAType = CertificateAuthorityType.ROOT;

        // Execute core code samples for Root CA activation in sequence
        // Create a client that you can use to make requests. The client uses the default
        // credential provider chain and the default Region provider chain.
        try (AcmPcaClient client = AcmPcaClient.builder().build()) {
            String rootCAArn = createCertificateAuthority(configCA, CAType, client);
            String csr = getCertificateAuthorityCsr(rootCAArn, client);
            String rootCertificate = issueCertificate(rootCAArn, csr, client);
            importCertificateAuthorityCertificate(rootCertificate, rootCAArn, client);
        } catch (AcmPcaException e) {
            // Display the error message and the request ID. Include the request ID
            // when you contact AWS Support.
            System.err.println(e.awsErrorDetails().errorMessage());
            System.err.println("Request ID: " + e.requestId());
            throw e;
        }
    }

    private static String createCertificateAuthority(CertificateAuthorityConfiguration configCA, CertificateAuthorityType CAtype, AcmPcaClient client) {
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
        System.out.println("Issuing Authority Certificate Authority (IACA) Arn: " + rootCAArn);

        return rootCAArn;
    }

    private static String getCertificateAuthorityCsr(String rootCAArn, AcmPcaClient client) {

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
        System.out.println("CSR:");
        System.out.println(csr);

        return csr;
    }

    @SneakyThrows
    private static String issueCertificate(String rootCAArn, String csr, AcmPcaClient client) throws InterruptedException {
        // Set the validity period for the certificate to be issued.
        Validity validity = Validity.builder()
                .value(3650L)
                .type(ValidityPeriodType.DAYS)
                .build();

        // Generate Base64 encoded extension value for KeyUsage
        KeyUsage keyUsage = new KeyUsage(X509KeyUsage.keyCertSign + X509KeyUsage.cRLSign);
        byte[] kuBytes = keyUsage.getEncoded();
        String base64EncodedKUValue = Base64.getEncoder().encodeToString(kuBytes);

        CustomExtension keyUsageCustomExtension = CustomExtension.builder()
                .objectIdentifier("2.5.29.15") // KeyUsage Extension OID.
                .value(base64EncodedKUValue)
                .critical(true)
                .build();

        // Generate Base64 encoded extension value for IssuerAlternativeName
        GeneralNames issuerAlternativeName = new GeneralNames(new GeneralName(GeneralName.uniformResourceIdentifier, "https://issuer-alternative-name.com"));
        String base64EncodedIANValue = Base64.getEncoder().encodeToString(issuerAlternativeName.getEncoded());

        CustomExtension ianCustomExtension = CustomExtension.builder()
                .value(base64EncodedIANValue)
                .objectIdentifier("2.5.29.18") // IssuerAlternativeName Extension OID
                .build();

        // Generate Base64 encoded extension value for CRL Distribution Point
        CRLDistPoint crlDistPoint = new CRLDistPoint(new DistributionPoint[]{new DistributionPoint(new DistributionPointName(
                new GeneralNames(new GeneralName(GeneralName.uniformResourceIdentifier, "dummycrl.crl"))), null, null)});
        String base64EncodedCDPValue = Base64.getEncoder().encodeToString(crlDistPoint.getEncoded());

        CustomExtension cdpCustomExtension = CustomExtension.builder()
                .value(base64EncodedCDPValue)
                .objectIdentifier("2.5.29.31") // CRL Distribution Point Extension OID
                .build();

        // Add custom extension to api-passthrough
        Extensions extensions = Extensions.builder()
                .customExtensions(Arrays.asList(keyUsageCustomExtension, ianCustomExtension, cdpCustomExtension))
                .build();
        ApiPassthrough apiPassthrough = ApiPassthrough.builder()
                .extensions(extensions)
                .build();

        // Create a certificate request:
        IssueCertificateRequest issueRequest = IssueCertificateRequest.builder()
                .certificateAuthorityArn(rootCAArn)
                .templateArn("arn:aws:acm-pca:::template/BlankRootCACertificate_PathLen0_APIPassthrough/V1")
                .signingAlgorithm(SigningAlgorithm.SHA256_WITHECDSA)
                // Set the CSR.
                .csr(SdkBytes.fromUtf8String(csr))
                .validity(validity)
                .apiPassthrough(apiPassthrough)
                .build();

        // Issue the certificate. The IssueCertificateWithRetry sample sets ReturnValues to
        // CERTIFICATE, so the response contains the certificate and you don't need to call
        // GetCertificate. It also sets the idempotency token and retries the request.
        IssueCertificateResponse issueResult = IssueCertificateWithRetry.issueCertificate(client, issueRequest);

        // Retrieve and display the certificate ARN.
        String rootCertificateArn = issueResult.certificateArn();
        System.out.println("mDL IACA Certificate Arn: " + rootCertificateArn);

        // Retrieve and display the certificate.
        String rootCertificate = issueResult.certificate();
        System.out.println(rootCertificate);

        return rootCertificate;
    }

    private static void importCertificateAuthorityCertificate(String rootCertificate, String rootCAArn, AcmPcaClient client) {

        // Create the request object and set the signed certificate and CA ARN.
        // A root CA certificate has no certificate chain.
        ImportCertificateAuthorityCertificateRequest importRequest =
                ImportCertificateAuthorityCertificateRequest.builder()
                        .certificateAuthorityArn(rootCAArn)
                        .certificate(SdkBytes.fromUtf8String(rootCertificate))
                        .build();

        // Import the certificate.
        client.importCertificateAuthorityCertificate(importRequest);

        System.out.println("Root CA certificate successfully imported.");
        System.out.println("Root CA activated successfully.");
    }
}
```