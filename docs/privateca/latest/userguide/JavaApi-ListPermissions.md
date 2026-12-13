

# ListPermissions

The following Java sample shows how to use the [ListPermissions](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListPermissions.html) operation.

This operation lists the permissions, if any, that your private CA has assigned. Permissions, including `IssueCertificate`, `GetCertificate`, and `ListPermissions`, can be assigned to an AWS service principal with the [CreatePermission](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreatePermission.html) operation, and revoked with the [DeletePermissions](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DeletePermission.html) operation.

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ListPermissionsRequest;
import software.amazon.awssdk.services.acmpca.model.ListPermissionsResponse;

public class ListPermissions {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Create a request object and set the CA ARN.
         ListPermissionsRequest req = ListPermissionsRequest.builder()
            .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
            .build();

         // List the permissions.
         ListPermissionsResponse result = client.listPermissions(req);

         // Retrieve and display the permissions.
         System.out.println(result);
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

If the designated private CA has assigned permissions to a service principal, your output should be similar to the following:

```
ListPermissionsResponse(Permissions=[Permission(CertificateAuthorityArn=arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}, CreatedAt=2026-12-09T18:00:50.270Z, Principal=acm.amazonaws.com, SourceAccount={{111122223333}}, Actions=[GetCertificate, IssueCertificate, ListPermissions], Policy={"Version":"2012-10-17","Statement":[{"Sid":"1","Effect":"Allow","Principal":{"Service":"acm.amazonaws.com"},"Action":["acm-pca:GetCertificate","acm-pca:IssueCertificate","acm-pca:ListPermissions"],"Resource":"arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}","Condition":{"StringEquals":{"aws:SourceAccount":"{{111122223333}}"}}}]})])
```