

# Listing where an inventory certificate is deployed

The following Java code example shows how to use the [ListInventoryUsages](https://docs.aws.amazon.com/acm/latest/APIReference/API_ListInventoryUsages.html) operation. It pages through every usage. For more information, see [Find where a certificate is deployed](acm-inventory-search.md#acm-inventory-usages).

```java
package com.amazonaws.samples;

import com.amazonaws.services.certificatemanager.AWSCertificateManagerClientBuilder;
import com.amazonaws.services.certificatemanager.AWSCertificateManager;
import com.amazonaws.services.certificatemanager.model.ListInventoryUsagesRequest;
import com.amazonaws.services.certificatemanager.model.ListInventoryUsagesResult;
import com.amazonaws.services.certificatemanager.model.AWSCertificateManagerException;

public class AWSCertificateManagerSample {

    public static void main(String[] args) {

        // Send requests to your organization's home Region.
        AWSCertificateManager client = AWSCertificateManagerClientBuilder.standard()
            .withRegion("us-east-1")
            .build();

        // Create the request.
        ListInventoryUsagesRequest req = new ListInventoryUsagesRequest()
            .withCertificateIdentifier("e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855")
            .withMaxResults(25);

        // Page through the usages until a response has no NextToken.
        String nextToken = null;
        try {
            do {
                ListInventoryUsagesResult result = client.listInventoryUsages(req.withNextToken(nextToken));
                System.out.println(result.getUsages());
                nextToken = result.getNextToken();
            } while (nextToken != null);
        } catch (AWSCertificateManagerException e) {
            System.err.println("Failed to list the usages: " + e.getMessage());
        }
    }
}
```