

# Listing findings for an inventory certificate

The following Java code example shows how to use the [ListInventoryFindings](https://docs.aws.amazon.com/acm/latest/APIReference/API_ListInventoryFindings.html) operation. For more information, see [Review certificate findings](acm-inventory-search.md#acm-inventory-findings).

```java
package com.amazonaws.samples;

import com.amazonaws.services.certificatemanager.AWSCertificateManagerClientBuilder;
import com.amazonaws.services.certificatemanager.AWSCertificateManager;
import com.amazonaws.services.certificatemanager.model.ListInventoryFindingsRequest;
import com.amazonaws.services.certificatemanager.model.ListInventoryFindingsResult;
import com.amazonaws.services.certificatemanager.model.AWSCertificateManagerException;

public class AWSCertificateManagerSample {

    public static void main(String[] args) {

        // Send requests to your organization's home Region.
        AWSCertificateManager client = AWSCertificateManagerClientBuilder.standard()
            .withRegion("us-east-1")
            .build();

        // Create the request.
        ListInventoryFindingsRequest req = new ListInventoryFindingsRequest()
            .withCertificateIdentifier("4dbdc28afef36601b8392355eaac300afabdaed5951ddecdbef751e0c89afb81");

        // List the findings.
        try {
            ListInventoryFindingsResult result = client.listInventoryFindings(req);
            System.out.println(result.getFindings());
        } catch (AWSCertificateManagerException e) {
            System.err.println("Failed to list the findings: " + e.getMessage());
        }
    }
}
```