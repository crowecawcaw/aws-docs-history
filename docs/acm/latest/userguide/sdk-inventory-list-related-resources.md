

# Listing related resources for an inventory certificate

The following Java code example shows how to use the [ListInventoryRelatedResources](https://docs.aws.amazon.com/acm/latest/APIReference/API_ListInventoryRelatedResources.html) operation. For more information, see [Find the ACM and AWS Private CA resources for a certificate](acm-inventory-search.md#acm-inventory-related-resources).

```java
package com.amazonaws.samples;

import com.amazonaws.services.certificatemanager.AWSCertificateManagerClientBuilder;
import com.amazonaws.services.certificatemanager.AWSCertificateManager;
import com.amazonaws.services.certificatemanager.model.ListInventoryRelatedResourcesRequest;
import com.amazonaws.services.certificatemanager.model.ListInventoryRelatedResourcesResult;
import com.amazonaws.services.certificatemanager.model.AWSCertificateManagerException;

public class AWSCertificateManagerSample {

    public static void main(String[] args) {

        // Send requests to your organization's home Region.
        AWSCertificateManager client = AWSCertificateManagerClientBuilder.standard()
            .withRegion("us-east-1")
            .build();

        // Create the request.
        ListInventoryRelatedResourcesRequest req = new ListInventoryRelatedResourcesRequest()
            .withCertificateIdentifier("e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855")
            .withMaxResults(25);

        // List the related resources.
        try {
            ListInventoryRelatedResourcesResult result = client.listInventoryRelatedResources(req);
            System.out.println(result.getRelatedResources());
        } catch (AWSCertificateManagerException e) {
            System.err.println("Failed to list the related resources: " + e.getMessage());
        }
    }
}
```