

# ImportCertificateAuthorityCertificate

The following Java sample shows how to use the [ImportCertificateAuthorityCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ImportCertificateAuthorityCertificate.html) operation.

This operation imports your signed private CA certificate into AWS Private CA. Before you can call this operation, you must create the private certificate authority by calling the [CreateCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthority.html) operation. You must then generate a certificate signing request (CSR) by calling the [GetCertificateAuthorityCsr](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetCertificateAuthorityCsr.html) operation. Take the CSR to your on-premises CA and use your root certificate or a subordinate certificate to sign it. Create a certificate chain and copy the signed certificate and the certificate chain to your working directory. 

```java
package com.amazonaws.samples;

import software.amazon.awssdk.core.SdkBytes;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ImportCertificateAuthorityCertificateRequest;

public class ImportCertificateAuthorityCertificate {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Set the signed certificate.
         String strCertificate =
               "{{-----BEGIN CERTIFICATE-----\n}}" +
               "{{base64-encoded certificate\n}}" +
               "{{-----END CERTIFICATE-----\n}}";

         // Set the certificate chain.
         String strCertificateChain =
               "{{-----BEGIN CERTIFICATE-----\n}}" +
               "{{base64-encoded certificate\n}}" +
               "{{-----END CERTIFICATE-----\n}}";

         // Create the request object and set the signed certificate, chain and CA ARN.
         ImportCertificateAuthorityCertificateRequest req =
               ImportCertificateAuthorityCertificateRequest.builder()
                  .certificate(SdkBytes.fromUtf8String(strCertificate))
                  .certificateChain(SdkBytes.fromUtf8String(strCertificateChain))
                  // Set the certificate authority ARN.
                  .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
                  .build();

         // Import the certificate.
         client.importCertificateAuthorityCertificate(req);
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