

# Getting the certificate inventory configuration

The following Java code example shows how to use the [GetInventoryConfiguration](https://docs.aws.amazon.com/acm/latest/APIReference/API_GetInventoryConfiguration.html) operation. Send certificate inventory requests to your organization's home Region. For more information, see [Check configuration and provisioning status](acm-inventory-setup.md#acm-inventory-status).

```java
package com.amazonaws.samples;

import com.amazonaws.services.certificatemanager.AWSCertificateManagerClientBuilder;
import com.amazonaws.services.certificatemanager.AWSCertificateManager;
import com.amazonaws.services.certificatemanager.model.GetInventoryConfigurationRequest;
import com.amazonaws.services.certificatemanager.model.GetInventoryConfigurationResult;
import com.amazonaws.services.certificatemanager.model.AWSCertificateManagerException;

public class AWSCertificateManagerSample {

    public static void main(String[] args) {

        // Send requests to your organization's home Region.
        AWSCertificateManager client = AWSCertificateManagerClientBuilder.standard()
            .withRegion("us-east-1")
            .build();

        // Read the inventory configuration.
        try {
            GetInventoryConfigurationResult result =
                client.getInventoryConfiguration(new GetInventoryConfigurationRequest());
            System.out.println(result.getConfiguration());
        } catch (AWSCertificateManagerException e) {
            System.err.println("Failed to read the inventory configuration: " + e.getMessage());
        }
    }
}
```