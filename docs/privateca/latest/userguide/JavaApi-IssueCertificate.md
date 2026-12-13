

# IssueCertificate

The following Java sample shows how to use the `IssueCertificate` operation. For more information about the operation, see [IssueCertificate in the AWS Private Certificate Authority API Reference](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html).

This operation uses your private certificate authority (CA) to issue an end-entity certificate. The example uses the default return mode. It sets a universally unique identifier (UUID) as the idempotency token, and `IssueCertificate` returns the Amazon Resource Name (ARN) of the certificate. The example then waits with the `CertificateIssued` waiter, calls `GetCertificate` to retrieve the certificate, and prints the ARN, the certificate, and the certificate chain. If signing failed, the waiter throws `SdkClientException`, and the cause of that exception is a `RequestFailedException`.

To return the certificate in the response instead, see [IssueCertificate with the certificate in the response](JavaApi-IssueCertificateReturnCertificate.md). To issue a certificate with retries, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md).

**Note**  
The `IssueCertificate` operation requires you to specify a certificate template. This example uses the `EndEntityCertificate/V1` template. For information about all of the available templates, see [Use AWS Private CA certificate templates](UsingTemplates.md).

```java
package com.amazonaws.samples;

import java.util.UUID;

import software.amazon.awssdk.core.SdkBytes;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.GetCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.GetCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

public class IssueCertificate {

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

         // Set the CA ARN.
         String caArn = "arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}";

         // Create a certificate request:
         IssueCertificateRequest req = IssueCertificateRequest.builder()
             .certificateAuthorityArn(caArn)
             .csr(SdkBytes.fromUtf8String(strCSR))
             // Specify the template for the issued certificate.
             .templateArn("arn:aws:acm-pca:::template/{{EndEntityCertificate/V1}}")
             // Set the signing algorithm.
             .signingAlgorithm(SigningAlgorithm.SHA256_WITHRSA)
             .validity(validity)
             // Set the idempotency token. Use one token for each certificate that you intend to issue.
             .idempotencyToken(UUID.randomUUID().toString())
             .build();

         // Issue the certificate. By default, the response contains only the certificate ARN.
         IssueCertificateResponse result = client.issueCertificate(req);

         // Retrieve and display the certificate ARN.
         String arn = result.certificateArn();
         System.out.println(arn);

         // Retrieve the certificate with GetCertificate.
         GetCertificateRequest getRequest = GetCertificateRequest.builder()
             .certificateAuthorityArn(caArn)
             .certificateArn(arn)
             .build();

         // Wait until the certificate is issued. If issuance failed or the waiter
         // times out, the waiter throws an SdkClientException. For a failed
         // issuance, the cause is a RequestFailedException.
         client.waiter().waitUntilCertificateIssued(getRequest);

         // Retrieve the certificate.
         GetCertificateResponse getResult = client.getCertificate(getRequest);

         // Display the certificate and the certificate chain.
         System.out.println(getResult.certificate());
         System.out.println(getResult.certificateChain());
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