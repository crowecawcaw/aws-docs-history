

# TagCertificateAuthorities

The following Java sample shows how to use the [TagCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_TagCertificateAuthority.html) operation.

This operation adds one or more tags to your private CA. Tags are labels that you can use to identify and organize your AWS resources. Each tag consists of a key and an optional value. When you call this operation, you specify the private CA by its Amazon Resource Name (ARN). You specify the tag by using a key-value pair. To identify a specific characteristic of that CA, you can apply a tag to just one private CA. Or, to filter for a common relationship among those CAs, you can apply the same tag to multiple private CAs. To remove one or more tags, use the [UntagCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_UntagCertificateAuthority.html) operation. Call the [ListTags](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListTags.html) operation to see what tags are associated with your CA.

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.TagCertificateAuthorityRequest;
import software.amazon.awssdk.services.acmpca.model.Tag;

import java.util.ArrayList;

public class TagCertificateAuthorities {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Create a tag - method 1
         Tag.Builder tagBuilder = Tag.builder();
         tagBuilder.key("{{Administrator}}");
         tagBuilder.value("{{Mary Major}}");
         Tag tag1 = tagBuilder.build();

         // Create a tag - method 2
         Tag tag2 = Tag.builder()
             .key("{{Purpose}}")
             .value("{{WebServices}}")
             .build();

         // Add the tags to a collection.
         ArrayList<Tag> tags = new ArrayList<Tag>();
         tags.add(tag1);
         tags.add(tag2);

         // Create a request object and specify the certificate authority ARN.
         TagCertificateAuthorityRequest req = TagCertificateAuthorityRequest.builder()
             .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
             .tags(tags)
             .build();

         // Add a tag
         client.tagCertificateAuthority(req);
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