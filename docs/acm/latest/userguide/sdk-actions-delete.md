

# Deleting a certificate in a member account

The following Java code example shows how to use the [DeleteMemberCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_DeleteMemberCertificate.html) operation. Send certificate actions requests to your organization's inventory home Region. For more information, see [Manage an ACM certificate](acm-certificate-actions-perform.md#acm-certificate-actions-acm).

```java
package com.amazonaws.samples;

import com.amazonaws.services.certificatemanager.AWSCertificateManagerClientBuilder;
import com.amazonaws.services.certificatemanager.AWSCertificateManager;
import com.amazonaws.services.certificatemanager.model.DeleteMemberCertificateRequest;
import com.amazonaws.services.certificatemanager.model.AWSCertificateManagerException;

public class AWSCertificateManagerSample {

    public static void main(String[] args) {

        // Send requests to your organization's inventory home Region.
        AWSCertificateManager client = AWSCertificateManagerClientBuilder.standard()
            .withRegion("us-east-1")
            .build();

        // Delete the certificate.
        try {
            client.deleteMemberCertificate(new DeleteMemberCertificateRequest()
                .withCertificateArn("arn:aws:acm:us-east-1:111122223333:certificate/12345678-1234-1234-1234-123456789012"));
        } catch (AWSCertificateManagerException e) {
            System.err.println("Failed to delete the certificate: " + e.getMessage());
        }
    }
}
```