

# Restoring a certificate authority in a member account

The following Java code example shows how to use the [RestoreMemberCertificateAuthority](https://docs.aws.amazon.com/acm/latest/APIReference/API_RestoreMemberCertificateAuthority.html) operation. Send certificate actions requests to your organization's inventory home Region. For more information, see [Manage an AWS Private CA certificate authority](acm-certificate-actions-perform.md#acm-certificate-actions-pca).

```java
package com.amazonaws.samples;

import com.amazonaws.services.certificatemanager.AWSCertificateManagerClientBuilder;
import com.amazonaws.services.certificatemanager.AWSCertificateManager;
import com.amazonaws.services.certificatemanager.model.RestoreMemberCertificateAuthorityRequest;
import com.amazonaws.services.certificatemanager.model.AWSCertificateManagerException;

public class AWSCertificateManagerSample {

    public static void main(String[] args) {

        // Send requests to your organization's inventory home Region.
        AWSCertificateManager client = AWSCertificateManagerClientBuilder.standard()
            .withRegion("us-east-1")
            .build();

        // Restore the certificate authority.
        try {
            client.restoreMemberCertificateAuthority(new RestoreMemberCertificateAuthorityRequest()
                .withCertificateAuthorityArn("arn:aws:acm-pca:us-east-1:111122223333:certificate-authority/12345678-1234-1234-1234-123456789012"));
        } catch (AWSCertificateManagerException e) {
            System.err.println("Failed to restore the certificate authority: " + e.getMessage());
        }
    }
}
```