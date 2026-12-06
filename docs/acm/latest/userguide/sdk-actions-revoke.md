

# Revoking a certificate in a member account

The following Java code example shows how to use the [RevokeMemberCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_RevokeMemberCertificate.html) operation. Send certificate actions requests to your organization's inventory home Region. For more information, see [Manage an ACM certificate](acm-certificate-actions-perform.md#acm-certificate-actions-acm).

```java
package com.amazonaws.samples;

import com.amazonaws.services.certificatemanager.AWSCertificateManagerClientBuilder;
import com.amazonaws.services.certificatemanager.AWSCertificateManager;
import com.amazonaws.services.certificatemanager.model.RevokeMemberCertificateRequest;
import com.amazonaws.services.certificatemanager.model.AWSCertificateManagerException;

public class AWSCertificateManagerSample {

    public static void main(String[] args) {

        // Send requests to your organization's inventory home Region.
        AWSCertificateManager client = AWSCertificateManagerClientBuilder.standard()
            .withRegion("us-east-1")
            .build();

        // Revoke the certificate.
        try {
            client.revokeMemberCertificate(new RevokeMemberCertificateRequest()
                .withCertificateArn("arn:aws:acm:us-east-1:111122223333:certificate/12345678-1234-1234-1234-123456789012")
                .withRevocationReason("KEY_COMPROMISE"));
        } catch (AWSCertificateManagerException e) {
            System.err.println("Failed to revoke the certificate: " + e.getMessage());
        }
    }
}
```