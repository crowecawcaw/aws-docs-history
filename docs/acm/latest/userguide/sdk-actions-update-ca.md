

# Updating a certificate authority in a member account

The following Java code example shows how to use the [UpdateMemberCertificateAuthority](https://docs.aws.amazon.com/acm/latest/APIReference/API_UpdateMemberCertificateAuthority.html) operation. Send certificate actions requests to your organization's inventory home Region. For more information, see [Manage an AWS Private CA certificate authority](acm-certificate-actions-perform.md#acm-certificate-actions-pca).

```java
package com.amazonaws.samples;

import com.amazonaws.services.certificatemanager.AWSCertificateManagerClientBuilder;
import com.amazonaws.services.certificatemanager.AWSCertificateManager;
import com.amazonaws.services.certificatemanager.model.UpdateMemberCertificateAuthorityRequest;
import com.amazonaws.services.certificatemanager.model.AWSCertificateManagerException;

public class AWSCertificateManagerSample {

    public static void main(String[] args) {

        // Send requests to your organization's inventory home Region.
        AWSCertificateManager client = AWSCertificateManagerClientBuilder.standard()
            .withRegion("us-east-1")
            .build();

        // Disable the certificate authority.
        try {
            client.updateMemberCertificateAuthority(new UpdateMemberCertificateAuthorityRequest()
                .withCertificateAuthorityArn("arn:aws:acm-pca:us-east-1:111122223333:certificate-authority/12345678-1234-1234-1234-123456789012")
                .withStatus("DISABLED"));
        } catch (AWSCertificateManagerException e) {
            System.err.println("Failed to update the certificate authority: " + e.getMessage());
        }
    }
}
```

In the preceding example, replace the placeholder values with your own information:
+ `{{us-east-1}}` – The AWS Region that is your organization's inventory home Region.
+ `{{111122223333}}` – The AWS account ID of the member account that owns the certificate authority.
+ `{{12345678-1234-1234-1234-123456789012}}` – The ID of the AWS Private CA certificate authority in the certificate authority ARN.