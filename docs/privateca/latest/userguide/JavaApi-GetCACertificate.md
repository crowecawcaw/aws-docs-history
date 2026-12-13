

# GetCertificateAuthorityCertificate

The following Java sample shows how to use the [GetCertificateAuthorityCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetCertificateAuthorityCertificate.html) operation.

This operation retrieves the certificate and certificate chain for your private certificate authority (CA). Both the certificate and the chain are base64-encoded strings in PEM format. The chain does not include the CA certificate. Each certificate in the chain signs the one before it.

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCertificateResponse;

public class GetCertificateAuthorityCertificate {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Create a request object
         GetCertificateAuthorityCertificateRequest req =
               GetCertificateAuthorityCertificateRequest.builder()
                  // Set the certificate authority ARN,
                  .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
                  .build();

         // Create a result object.
         GetCertificateAuthorityCertificateResponse result = client.getCertificateAuthorityCertificate(req);

         // Retrieve and display the certificate information.
         String strPcaCert = result.certificate();
         System.out.println(strPcaCert);
         String strPCACChain = result.certificateChain();
         System.out.println(strPCACChain);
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

Your output should be a certificate and chain similar to the following for the certificate authority (CA) that you specified. 

```
-----BEGIN CERTIFICATE----- {{base64-encoded certificate}} -----END CERTIFICATE-----
	
-----BEGIN CERTIFICATE----- {{base64-encoded certificate}} -----END CERTIFICATE-----
```