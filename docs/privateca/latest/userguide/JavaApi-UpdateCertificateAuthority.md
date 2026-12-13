

# UpdateCertificateAuthority

The following Java sample shows how to use the [UpdateCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_UpdateCertificateAuthority.html) operation.

The operation updates the status or configuration of a private certificate authority (CA). Your private CA must be in the `ACTIVE` or `DISABLED` state before you can update it. You can disable a private CA that is in the `ACTIVE` state or make a CA that is in the `DISABLED` state active again.

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.UpdateCertificateAuthorityRequest;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityStatus;

import software.amazon.awssdk.services.acmpca.model.CrlConfiguration;
import software.amazon.awssdk.services.acmpca.model.RevocationConfiguration;

public class UpdateCertificateAuthority {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Define the certificate revocation list configuration. If you do not want to
         // update the CRL configuration, leave the CrlConfiguration structure alone and
         // do not set it on your UpdateCertificateAuthorityRequest object.
         CrlConfiguration crlConfigure = CrlConfiguration.builder()
             .enabled(true)
             .expirationInDays(365)
             .customCname("{{your-custom-name}}")
             .s3BucketName("{{amzn-s3-demo-bucket}}")
             .build();

         // Set the CRL configuration onto your UpdateCertificateAuthorityRequest object.
         // If you do not want to change your CRL configuration, do not use the
         // revocationConfiguration method.
         RevocationConfiguration revokeConfig = RevocationConfiguration.builder()
             .crlConfiguration(crlConfigure)
             .build();

         // Create the request object.
         UpdateCertificateAuthorityRequest req = UpdateCertificateAuthorityRequest.builder()
             // Set the ARN of the private CA that you want to update.
             .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
             .revocationConfiguration(revokeConfig)
             // Set the status.
             .status(CertificateAuthorityStatus.ACTIVE)
             .build();

         // Update the CA.
         client.updateCertificateAuthority(req);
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