

# PutPolicy

The following Java sample shows how to use the [PutPolicy](https://docs.aws.amazon.com/privateca/latest/APIReference/API_PutPolicy.html) operation.

The operation attaches a resource-based policy to a private CA, enabling cross-account sharing. When authorized by a policy, a principal residing in another AWS account can issue and renew private end-entity certificates using a private CA that it does not own. You can find the ARN of a private CA by calling the [ListCertificateAuthorities](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListCertificateAuthorities.html) action. For examples of policies, see the AWS Private CA guidance on [Resource-Based Policies](https://docs.aws.amazon.com/privateca/latest/userguide/pca-rbp.html).

Once a policy is attached to a CA, you can inspect it with the [GetPolicy](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetPolicy.html) action or delete it with the [DeletePolicy](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DeletePolicy.html) action.

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.PutPolicyRequest;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;

import java.nio.file.Files;
import java.nio.file.Paths;

public class PutPolicy {

    public static void main(String[] args) throws Exception {

        // Create a client that you can use to make requests. The client uses the default
        // credential provider chain and the default Region provider chain.
        try (AcmPcaClient client = AcmPcaClient.builder().build()) {

            // Import and set the policy.
            // This example reads the policy from the file "{{ShareResourceWithAccountPolicy.json}}" in a folder named policy.
            String policy = new String(Files.readAllBytes(Paths.get("{{policy}}", "{{ShareResourceWithAccountPolicy.json}}")));

            // Create the request object.
            PutPolicyRequest req = PutPolicyRequest.builder()
                // Set the resource ARN.
                .resourceArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
                .policy(policy)
                .build();

            // Attach the policy to the CA.
            client.putPolicy(req);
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