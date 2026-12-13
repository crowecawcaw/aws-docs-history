

# ListTags

The following Java sample shows how to use the [ListTags](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListTags.html) operation.

This operation lists the tags, if any, that are associated with your private CA. Tags are labels that you can use to identify and organize your CAs. Each tag consists of a key and an optional value. Call the [TagCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_TagCertificateAuthority.html) operation to add one or more tags to your CA. Call the [UntagCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_UntagCertificateAuthority.html) operation to remove tags. 

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ListTagsRequest;
import software.amazon.awssdk.services.acmpca.model.ListTagsResponse;

public class ListTags {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Create a request object and set the CA ARN.
         ListTagsRequest req = ListTagsRequest.builder()
             .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
             .build();

         // List the tags
         ListTagsResponse result = client.listTags(req);

         // Retrieve and display the tags.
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

If you have any tags to list, your output should be similar to the following:

```
ListTagsResponse(Tags=[Tag(Key=Purpose, Value=WebServices), Tag(Key=Administrator, Value=Mary Major)])
```