

# IssueCertificate with the certificate in the response

The following Java sample shows how to use the `IssueCertificate` operation to issue an end-entity certificate and return it in the response. For more information about the operation, see [IssueCertificate in the AWS Private Certificate Authority API Reference](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html).

The example sets the `ReturnValues` parameter to `CERTIFICATE`, so the response contains the Amazon Resource Name (ARN) of the certificate, the certificate, and the certificate chain. The certificate chain is the certificate of the issuing certificate authority (CA) and its chain up to the root CA certificate. The example sets a universally unique identifier (UUID) as the idempotency token and prints the ARN, the certificate, and the certificate chain. It uses the `EndEntityCertificate/V1` template. For more information about all of the available templates, see [Use AWS Private CA certificate templates](UsingTemplates.md).

To use `CERTIFICATE`, you need the `acm-pca:GetCertificate` permission on the CA in addition to `acm-pca:IssueCertificate`. Without it, the request is denied. The `ReturnValues` parameter requires version 2.59.15 or later of the AWS SDK for Java 2.x.

If signing fails, the call throws `RequestFailedException`. If issuance is pending, or if another request with the same idempotency token is still running, the call throws `RequestInProgressException`. The example doesn't retry these errors. If the response contains only the certificate ARN, the example stops with an error that tells you to call `GetCertificate`.

For an example that retries errors, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md). For the default return mode, see [IssueCertificate](JavaApi-IssueCertificate.md).

```java
package com.amazonaws.samples;

import java.util.UUID;

import software.amazon.awssdk.core.SdkBytes;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateReturnValue;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

public class IssueCertificateReturnCertificate {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Specify the certificate signing request (CSR) for the certificate to be signed and issued.
         String strCSR =
         "{{-----BEGIN CERTIFICATE REQUEST-----\n}}" +
         "{{base64-encoded certificate\n}}" +
         "{{-----END CERTIFICATE REQUEST-----\n}}";

         // Set the validity period for the certificate to be issued.
         Validity validity = Validity.builder()
             .value(3650L)
             .type(ValidityPeriodType.DAYS)
             .build();

         // Create a certificate request:
         IssueCertificateRequest req = IssueCertificateRequest.builder()
             // Set the CA ARN.
             .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
             .csr(SdkBytes.fromUtf8String(strCSR))
             // Specify the template for the issued certificate.
             .templateArn("arn:aws:acm-pca:::template/{{EndEntityCertificate/V1}}")
             // Set the signing algorithm.
             .signingAlgorithm(SigningAlgorithm.SHA256_WITHRSA)
             .validity(validity)
             // Set the idempotency token. Use one token for each certificate that you intend to issue.
             .idempotencyToken(UUID.randomUUID().toString())
             // Return the issued certificate and its chain in the response, so you don't need to
             // call GetCertificate. This requires the acm-pca:GetCertificate permission on the CA
             // in addition to acm-pca:IssueCertificate. Without it, the request is denied.
             .returnValues(IssueCertificateReturnValue.CERTIFICATE)
             .build();

         // Issue the certificate. If issuance fails, the call throws a RequestFailedException.
         // If the request is still in progress, it throws a RequestInProgressException. To see
         // how to retry these errors, see the IssueCertificateWithRetry sample.
         IssueCertificateResponse result = client.issueCertificate(req);

         // Retrieve and display the certificate ARN.
         String arn = result.certificateArn();
         System.out.println(arn);

         // Make sure that the response contains the certificate.
         if (result.certificate() == null) {
            throw new IllegalStateException("IssueCertificate returned only the certificate ARN "
               + arn + ". Call GetCertificate to retrieve the certificate.");
         }

         // Display the certificate and the certificate chain.
         System.out.println(result.certificate());
         System.out.println(result.certificateChain());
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

Your output should be the certificate ARN, the certificate, and the certificate chain, similar to the following:

```
arn:aws:acm-pca:{{region}}:{{account}}:certificate-authority/{{CA_ID}}/certificate/{{certificate_ID}}
-----BEGIN CERTIFICATE----- {{base64-encoded certificate}} -----END CERTIFICATE-----
-----BEGIN CERTIFICATE----- {{base64-encoded certificate}} -----END CERTIFICATE-----
```