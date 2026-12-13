

# Create a document signer certificate

This Java sample shows how to use the [BlankEndEntityCertificate\_APIPassthrough/V1](template-definitions.md#BlankEndEntityCertificate_APIPassthrough) template to create a [ISO/IEC mDL standard](https://www.iso.org/standard/69084.html)-compliant document signer certificate. You must generate base64-encoded values for `KeyUsage`, `IssuerAlternativeName`, and `CRLDistributionPoint` and pass them through `CustomExtensions`.

The example calls the following AWS Private CA API action:
+ [IssueCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html)

To issue the certificate, the example calls a helper class that returns the certificate in the response and retries errors. To compile the example, add that class to your project. For more information about the class, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md).

```java
package com.amazonaws.samples.mdl;

import com.amazonaws.samples.IssueCertificateWithRetry;

import software.amazon.awssdk.core.SdkBytes;

import java.util.Arrays;
import java.util.Base64;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.ASN1Subject;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ApiPassthrough;
import software.amazon.awssdk.services.acmpca.model.ExtendedKeyUsage;
import software.amazon.awssdk.services.acmpca.model.CustomExtension;
import software.amazon.awssdk.services.acmpca.model.Extensions;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

import org.bouncycastle.asn1.x509.GeneralNames;
import org.bouncycastle.asn1.x509.GeneralName;
import org.bouncycastle.asn1.x509.CRLDistPoint;
import org.bouncycastle.asn1.x509.DistributionPoint;
import org.bouncycastle.asn1.x509.DistributionPointName;
import org.bouncycastle.asn1.x509.KeyUsage;
import org.bouncycastle.jce.X509KeyUsage;

public class IssueDocumentSignerCertificate {
    public static void main(String[] args) throws Exception {

        // Create a client that you can use to make requests. The client uses the default
        // credential provider chain and the default Region provider chain.
        try (AcmPcaClient client = AcmPcaClient.builder().build()) {

            // Specify the ARN of the certificate authority (CA) that issues the certificate.
            String caArn = null;
            if (caArn == null) throw new Exception("Certificate authority ARN cannot be null");

            // Specify the certificate signing request (CSR) for the certificate to be signed and issued.
            // Format: "-----BEGIN CERTIFICATE REQUEST-----\n" +
            //         "base64-encoded certificate\n" +
            //         "-----END CERTIFICATE REQUEST-----\n";
            String strCSR = null;
            if (strCSR == null) throw new Exception("CSR string cannot be null");

            // Set the validity period for the certificate to be issued.
            Validity validity = Validity.builder()
                    .value(365L)
                    .type(ValidityPeriodType.DAYS)
                    .build();

            // Define a cert subject.
            ASN1Subject subject = ASN1Subject.builder()
                    .country("US") // mDL spec requires ISO 3166-1-alpha-2 country code, for example "US"
                    .commonName("mDL Test DS")
                    .build();

            // Generate Base64 encoded extension value for KeyUsage
            KeyUsage keyUsage = new KeyUsage(X509KeyUsage.digitalSignature);
            byte[] kuBytes = keyUsage.getEncoded();
            String base64EncodedKUValue = Base64.getEncoder().encodeToString(kuBytes);

            CustomExtension customKeyUsageExtension = CustomExtension.builder()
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

            // Generate EKU
            ExtendedKeyUsage eku = ExtendedKeyUsage.builder()
                    .extendedKeyUsageObjectIdentifier("1.0.18013.5.1.2") // EKU value reserved for mDL DS
                    .build();

            // Set KeyUsage, ExtendedKeyUsage, IssuerAlternativeName, CRL Distribution Point extensions to api-passthrough
            Extensions extensions = Extensions.builder()
                    .customExtensions(Arrays.asList(customKeyUsageExtension, ianCustomExtension, cdpCustomExtension))
                    .extendedKeyUsage(Arrays.asList(eku))
                    .build();
            ApiPassthrough apiPassthrough = ApiPassthrough.builder()
                    .subject(subject)
                    .extensions(extensions)
                    .build();

            // Create a certificate request:
            IssueCertificateRequest req = IssueCertificateRequest.builder()
                    .certificateAuthorityArn(caArn)
                    .templateArn("arn:aws:acm-pca:::template/BlankEndEntityCertificate_APIPassthrough/V1")
                    .signingAlgorithm(SigningAlgorithm.SHA256_WITHECDSA)
                    .csr(SdkBytes.fromUtf8String(strCSR))
                    .validity(validity)
                    .apiPassthrough(apiPassthrough)
                    .build();

            // Issue the certificate. The IssueCertificateWithRetry sample sets ReturnValues to
            // CERTIFICATE, so the response contains the certificate and you don't need to call
            // GetCertificate. It also sets the idempotency token and retries the request.
            IssueCertificateResponse result = IssueCertificateWithRetry.issueCertificate(client, req);

            // Retrieve and display the certificate ARN.
            String arn = result.certificateArn();
            System.out.println("mDL DS Certificate Arn: " + arn);

            // Retrieve and display the certificate and the certificate chain.
            String certificate = result.certificate();
            System.out.println(certificate);

            String certificateChain = result.certificateChain();
            System.out.println(certificateChain);
        } catch (AcmPcaException e) {
            // Display the error message and the request ID. Include the request ID
            // when you contact AWS Support.
            System.err.println(e.awsErrorDetails().errorMessage());
            System.err.println("Request ID: " + e.requestId());
            throw e;
        }
    }
}
```