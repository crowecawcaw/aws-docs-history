

# DescribeCertificateAuthority

The following Java sample shows how to use the [DescribeCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DescribeCertificateAuthority.html) operation.

The operation lists information about your private certificate authority (CA). You must specify the ARN (Amazon Resource Name) of the private CA. The output contains the status of your CA. This can be any of the following: 
+ `CREATING` – AWS Private CA is creating your private certificate authority.
+ `PENDING_CERTIFICATE` – The certificate is pending. You must use your on-premises root or subordinate CA to sign your private CA CSR and then import it into PCA. 
+ `ACTIVE` – Your private CA is active.
+ `DISABLED` – Your private CA has been disabled.
+ `EXPIRED` – Your private CA certificate has expired.
+ `FAILED` – Your private CA cannot be created.
+ `DELETED` – Your private CA is within the restoration period, after which it will be permanently deleted.

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthority;
import software.amazon.awssdk.services.acmpca.model.DescribeCertificateAuthorityRequest;
import software.amazon.awssdk.services.acmpca.model.DescribeCertificateAuthorityResponse;

public class DescribeCertificateAuthority {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Create a request object
         DescribeCertificateAuthorityRequest req = DescribeCertificateAuthorityRequest.builder()
            // Set the certificate authority ARN.
            .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
            .build();

         // Create a result object.
         DescribeCertificateAuthorityResponse result = client.describeCertificateAuthority(req);

         // Retrieve and display information about the CA.
         CertificateAuthority PCA = result.certificateAuthority();
         String strPCA = PCA.toString();
         System.out.println(strPCA);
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