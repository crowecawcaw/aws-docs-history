

# GetCertificate

The following Java sample shows how to use the [GetCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetCertificate.html) operation.

The operation retrieves a certificate from your private CA. The ARN of the certificate is returned when you call the [IssueCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html) operation. You must specify both the ARN of your private CA and the ARN of the issued certificate when calling the `GetCertificate` operation. You can retrieve the certificate if it is in the `ISSUED` state. You can call the [CreateCertificateAuthorityAuditReport](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthorityAuditReport.html) operation to create a report that contains information about all of the certificates issued and revoked by your private CA.

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.GetCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.GetCertificateResponse;

public class GetCertificate {

   public static void main(String[] args) throws Exception{

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Create a request object.
         GetCertificateRequest req = GetCertificateRequest.builder()
            // Set the certificate ARN.
            .certificateArn("arn:aws:acm-pca:{{region}}:{{account}}:certificate-authority/{{CA_ID}}/certificate/{{certificate_ID}}")
            // Set the certificate authority ARN.
            .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
            .build();

         // Wait until the certificate is issued. If the waiter fails or times out,
         // it throws an SdkClientException.
         client.waiter().waitUntilCertificateIssued(req);

         // Retrieve the certificate and certificate chain.
         GetCertificateResponse result = client.getCertificate(req);

         // Get the certificate and certificate chain and display the result.
         String strCert = result.certificate();
         System.out.println(strCert);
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

Your output should be a certificate chain similar to the following for the certificate authority (CA) and certificate that you specified. 

```
-----BEGIN CERTIFICATE----- {{base64-encoded certificate}} -----END CERTIFICATE-----

-----BEGIN CERTIFICATE----- {{base64-encoded certificate}} -----END CERTIFICATE-----

-----BEGIN CERTIFICATE----- {{base64-encoded certificate}} -----END CERTIFICATE-----
```