

# Revoking an issued certificate in a member account

The following Java code example shows how to use the [RevokeMemberIssuedCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_RevokeMemberIssuedCertificate.html) operation. Send certificate actions requests to your organization's inventory home Region. For more information, see [Revoke a certificate issued by AWS Private CA](acm-certificate-actions-perform.md#acm-certificate-actions-revoke-issued).

```java
package com.amazonaws.samples;

import com.amazonaws.services.certificatemanager.AWSCertificateManagerClientBuilder;
import com.amazonaws.services.certificatemanager.AWSCertificateManager;
import com.amazonaws.services.certificatemanager.model.RevokeMemberIssuedCertificateRequest;
import com.amazonaws.services.certificatemanager.model.AWSCertificateManagerException;

public class AWSCertificateManagerSample {

    public static void main(String[] args) {

        // Send requests to your organization's inventory home Region.
        AWSCertificateManager client = AWSCertificateManagerClientBuilder.standard()
            .withRegion("us-east-1")
            .build();

        // Revoke the issued certificate.
        try {
            client.revokeMemberIssuedCertificate(new RevokeMemberIssuedCertificateRequest()
                .withCertificateAuthorityArn("arn:aws:acm-pca:us-east-1:111122223333:certificate-authority/12345678-1234-1234-1234-123456789012")
                .withCertificateSerial("01:23:45:67:89:ab:cd:ef")
                .withRevocationReason("KEY_COMPROMISE"));
        } catch (AWSCertificateManagerException e) {
            System.err.println("Failed to revoke the issued certificate: " + e.getMessage());
        }
    }
}
```

In the preceding example, replace the placeholder values with your own information:
+ `{{us-east-1}}` – The AWS Region that is your organization's inventory home Region.
+ `{{111122223333}}` – The AWS account ID of the member account that owns the certificate authority.
+ `{{12345678-1234-1234-1234-123456789012}}` – The ID of the AWS Private CA certificate authority in the certificate authority ARN.
+ `{{01:23:45:67:89:ab:cd:ef}}` – The serial number of the certificate that you want to revoke.
+ `{{KEY_COMPROMISE}}` – The reason for revoking the certificate.