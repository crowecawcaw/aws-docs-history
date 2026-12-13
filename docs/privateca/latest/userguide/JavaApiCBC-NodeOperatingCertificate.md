

# Create a Node Operational Certificate (NOC)

This Java sample shows how to use the [BlankEndEntityCertificate\_CriticalBasicConstraints\_APIPassthrough/V1](template-definitions.md#BlankEndEntityCertificate_CriticalBasicConstraints_APIPassthrough) template to create a [Matter](https://buildwithmatter.com) Node Operational Certificate. You must generate a Base64-encoded KeyUsage value and pass it through a CustomExtension.

The example calls the following AWS Private CA API action:
+ [IssueCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html)

To issue the certificate, the example calls a helper class that returns the certificate in the response and retries errors. To compile the example, add that class to your project. For more information about the class, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md).

If you encounter problems, see [Troubleshoot AWS Private CA Matter-compliant certificate errors](TroubleshootPcaMatter.md) in the Troubleshooting section.

```java
package com.amazonaws.samples.matter;

import com.amazonaws.samples.IssueCertificateWithRetry;

import software.amazon.awssdk.core.SdkBytes;

import java.util.Arrays;
import java.util.Base64;
import java.util.List;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.ASN1Subject;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ApiPassthrough;
import software.amazon.awssdk.services.acmpca.model.CustomAttribute;
import software.amazon.awssdk.services.acmpca.model.CustomExtension;
import software.amazon.awssdk.services.acmpca.model.Extensions;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

import org.bouncycastle.asn1.x509.ExtendedKeyUsage;
import org.bouncycastle.asn1.x509.KeyPurposeId;
import org.bouncycastle.asn1.x509.KeyUsage;
import org.bouncycastle.jce.X509KeyUsage;

import lombok.SneakyThrows;

public class IssueNodeOperatingCertificate {
   @SneakyThrows
   private static String generateExtendedKeyUsageValue() {
      KeyPurposeId[] keyPurposeIds = new KeyPurposeId[] { KeyPurposeId.id_kp_clientAuth, KeyPurposeId.id_kp_serverAuth };
      ExtendedKeyUsage eku = new ExtendedKeyUsage(keyPurposeIds);
      byte[] ekuBytes = eku.getEncoded();
      return Base64.getEncoder().encodeToString(ekuBytes);
   }

   @SneakyThrows
   private static String generateKeyUsageValue() {
      KeyUsage keyUsage = new KeyUsage(X509KeyUsage.digitalSignature);
      byte[] kuBytes = keyUsage.getEncoded();
      return Base64.getEncoder().encodeToString(kuBytes);
   }

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Specify the certificate signing request (CSR) for the certificate to be signed and issued.
         String strCSR =
         "-----BEGIN CERTIFICATE REQUEST-----\n" +
         "base64-encoded certificate\n" +
         "-----END CERTIFICATE REQUEST-----\n";

         // Set the validity period for the certificate to be issued.
         Validity validity = Validity.builder()
             .value(10L)
             .type(ValidityPeriodType.DAYS)
             .build();

         // Define custom attributes
         List<CustomAttribute> customAttributes = Arrays.asList(
            CustomAttribute.builder()
               .objectIdentifier("1.3.6.1.4.1.37244.1.1")
               .value("DEDEDEDE00010001")
               .build(),
            CustomAttribute.builder()
               .objectIdentifier("1.3.6.1.4.1.37244.1.5")
               .value("FAB000000000001D")
               .build()
         );

         // Define a cert subject.
         ASN1Subject subject = ASN1Subject.builder()
             .customAttributes(customAttributes)
             .build();

         // Generate Base64 encoded extension value for KeyUsage
         String base64EncodedKUValue = generateKeyUsageValue();

         // Generate custom extension
         CustomExtension customKeyUsageExtension = CustomExtension.builder()
             .objectIdentifier("2.5.29.15")
             .value(base64EncodedKUValue)
             .critical(true)
             .build();

         // Generate Base64 encoded extension value for ExtendedKeyUsage
         String base64EncodedEKUValue = generateExtendedKeyUsageValue();

         CustomExtension customExtendedKeyUsageExtension = CustomExtension.builder()
             // ExtendedKeyUsage Extension OID.
             .objectIdentifier("2.5.29.37")
             .value(base64EncodedEKUValue)
             .critical(true)
             .build();

         // Set KeyUsage and ExtendedKeyUsage extension to api-passthrough
         Extensions extensions = Extensions.builder()
             .customExtensions(Arrays.asList(customKeyUsageExtension, customExtendedKeyUsageExtension))
             .build();

         ApiPassthrough apiPassthrough = ApiPassthrough.builder()
             .subject(subject)
             .extensions(extensions)
             .build();

         // Create a certificate request:
         IssueCertificateRequest req = IssueCertificateRequest.builder()
             // Set the CA ARN.
             .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
             .csr(SdkBytes.fromUtf8String(strCSR))
             // Specify the template for the issued certificate.
             .templateArn("arn:aws:acm-pca:::template/BlankEndEntityCertificate_CriticalBasicConstraints_APIPassthrough/V1")
             // Set the signing algorithm.
             .signingAlgorithm(SigningAlgorithm.SHA256_WITHECDSA)
             .validity(validity)
             .apiPassthrough(apiPassthrough)
             .build();

         // Issue the certificate. The IssueCertificateWithRetry sample sets ReturnValues to
         // CERTIFICATE, so the response contains the certificate and you don't need to call
         // GetCertificate. It also sets the idempotency token and retries the request.
         IssueCertificateResponse result = IssueCertificateWithRetry.issueCertificate(client, req);

         // Retrieve and display the certificate ARN.
         String arn = result.certificateArn();
         System.out.println(arn);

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