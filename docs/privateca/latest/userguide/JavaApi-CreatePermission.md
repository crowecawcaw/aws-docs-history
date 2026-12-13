

# CreatePermission

The following Java sample shows how to use the [CreatePermission](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreatePermission.html) operation.

The operation assigns access permissions from a private CA to a designated AWS service principal. Services can be given permission to create and retrieve certificates from a private CA, as well as list the active permissions that the private CA has granted. In order to automatically renew certificates through ACM, you must assign all possible permissions (`IssueCertificate`, `GetCertificate`, and `ListPermissions`) from the CA to the ACM service principal (`acm.amazonaws.com`). You can find a CA's ARN by calling the [ListCertificateAuthorities](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListCertificateAuthorities.html) function.

Once a permission is created, you can inspect it with the [ListPermissions](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListPermissions.html) function or delete it with the [DeletePermission](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DeletePermission.html) function.

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ActionType;
import software.amazon.awssdk.services.acmpca.model.CreatePermissionRequest;
import software.amazon.awssdk.services.acmpca.model.CreatePermissionResponse;

import java.util.ArrayList;

public class CreatePermission {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Set the permissions to give the user.
         ArrayList<ActionType> permissions = new ArrayList<>();
         permissions.add(ActionType.ISSUE_CERTIFICATE);
         permissions.add(ActionType.GET_CERTIFICATE);
         permissions.add(ActionType.LIST_PERMISSIONS);

         // Create a request object.
         CreatePermissionRequest req =
             CreatePermissionRequest.builder()
                //  Set the certificate authority ARN.
                .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
                .actions(permissions)
                // Set the AWS principal.
                .principal("{{acm.amazonaws.com}}")
                .build();

         // Create a result object.
         CreatePermissionResponse result = client.createPermission(req);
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