

The AWS Marketplace API Reference was restructured. For more information about the supported API operations, see the [AWS Marketplace API Reference](https://docs.aws.amazon.com/marketplace/latest/APIReference/Welcome.html).

# Access control for the AWS Marketplace Discovery API

The Discovery API uses AWS Identity and Access Management (IAM) for authentication and authorization. Any AWS customer can call the Discovery API by configuring the appropriate IAM permissions.

Users must have the following permissions to call Discovery API operations:
+ `GetListing` – Grants permission to retrieve information about a listing.
+ `GetProduct` – Grants permission to retrieve information about a product.
+ `GetOffer` – Grants permission to retrieve information about an offer.
+ `GetOfferTerms` – Grants permission to retrieve terms for an offer.
+ `GetOfferSet` – Grants permission to retrieve information about an offer set.
+ `GetPrincipalOffer` – Grants permission to retrieve information about a principal offer.
+ `GetPrincipalOfferTerms` – Grants permission to retrieve terms for a principal offer.
+ `ListPurchaseOptions` – Grants permission to list purchase options available to the buyer.
+ `ListFulfillmentOptions` – Grants permission to list fulfillment options for a product.
+ `ListListingAttributes` – Grants permission to list attributes of a listing.
+ `SearchListings` – Grants permission to search for product listings.
+ `SearchFacets` – Grants permission to retrieve facet values for filtering listings.

The `BatchGetProduct` and `BatchGetOffer` operations authorize on the corresponding single-item Get actions, `GetProduct` and `GetOffer`. For more information, see [Permissions for batch operations](#discovery-batch-operations).

## IAM permissions
<a name="discovery-iam-permissions"></a>

To call Discovery API operations, the IAM principal (user or role) must have the appropriate `aws-marketplace` permissions. The Discovery API supports resource-level permissions, so you can scope access to specific resource types in your IAM policies.

The following IAM policy grants access to all Discovery API operations with resource-level scoping:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "aws-marketplace:GetListing",
                "aws-marketplace:GetProduct",
                "aws-marketplace:GetOffer",
                "aws-marketplace:GetOfferTerms",
                "aws-marketplace:GetOfferSet",
                "aws-marketplace:GetPrincipalOffer",
                "aws-marketplace:GetPrincipalOfferTerms",
                "aws-marketplace:ListPurchaseOptions",
                "aws-marketplace:ListFulfillmentOptions",
                "aws-marketplace:ListListingAttributes",
                "aws-marketplace:SearchFacets",
                "aws-marketplace:SearchListings"
            ],
            "Resource": [
                "arn:aws:aws-marketplace:::catalog/<catalog-name>/product/*",
                "arn:aws:aws-marketplace:::catalog/<catalog-name>/listing/*",
                "arn:aws:aws-marketplace:::catalog/<catalog-name>/offer/*",
                "arn:aws:aws-marketplace:::catalog/<catalog-name>/offerSet/*",
                "arn:aws:aws-marketplace:::catalog/<catalog-name>/purchaseOption/*",
                "arn:aws:aws-marketplace:::catalog/<catalog-name>/principalOffer/*"
            ]
        }
    ]
}
```

Replace `<catalog-name>` with the appropriate catalog identifier (for example, `AWSMarketplace`).

### Resource ARN formats
<a name="discovery-resource-arn-formats"></a>

The following table shows the resource types and their ARN formats used by Discovery API operations:


| Resource type | ARN format | Used by | 
| --- | --- | --- | 
| Product | arn:aws:aws-marketplace:::catalog/{{catalog-name}}/product/{{product-id}} | GetProduct, BatchGetProduct, ListFulfillmentOptions | 
| Listing | arn:aws:aws-marketplace:::catalog/{{catalog-name}}/listing/{{listing-id}} | GetListing, ListListingAttributes, SearchListings, SearchFacets | 
| Offer | arn:aws:aws-marketplace:::catalog/{{catalog-name}}/offer/{{offer-id}} | GetOffer, GetOfferTerms, BatchGetOffer | 
| Offer Set | arn:aws:aws-marketplace:::catalog/{{catalog-name}}/offerSet/{{offerSet-id}} | GetOfferSet | 
| Purchase Option | arn:aws:aws-marketplace:::catalog/{{catalog-name}}/purchaseOption/{{purchaseOption-id}} | ListPurchaseOptions | 
| Principal Offer | arn:aws:aws-marketplace:::catalog/{{catalog-name}}/principalOffer/{{principalOffer-id}} | GetPrincipalOffer, GetPrincipalOfferTerms | 

### Scoping operations to specific resources
<a name="discovery-scoping-get-operations"></a>

For Get operations (GetListing, GetProduct, GetOffer, GetOfferTerms, GetOfferSet, GetPrincipalOffer, GetPrincipalOfferTerms) and the ListFulfillmentOptions and ListListingAttributes operations, you can scope access down to specific resource IDs instead of using a wildcard. For example, the following IAM policy restricts access to a single listing:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "aws-marketplace:GetListing",
            "Resource": "arn:aws:aws-marketplace:::catalog/AWSMarketplace/listing/{{listing-id}}"
        }
    ]
}
```

This pattern works for any Get operation, ListFulfillmentOptions, and ListListingAttributes. Replace the resource type and ID accordingly:
+ `arn:aws:aws-marketplace:::catalog/{{catalog-name}}/product/{{product-id}}`
+ `arn:aws:aws-marketplace:::catalog/{{catalog-name}}/listing/{{listing-id}}`
+ `arn:aws:aws-marketplace:::catalog/{{catalog-name}}/offer/{{offer-id}}`
+ `arn:aws:aws-marketplace:::catalog/{{catalog-name}}/offerSet/{{offerSet-id}}`
+ `arn:aws:aws-marketplace:::catalog/{{catalog-name}}/principalOffer/{{principalOffer-id}}`

The SearchListings, SearchFacets, and ListPurchaseOptions operations do not support scoping to a single resource because they operate across multiple items. Use the following wildcard ARN patterns for these operations:
+ For SearchListings and SearchFacets: `arn:aws:aws-marketplace:::catalog/{{catalog-name}}/listing/*`
+ For ListPurchaseOptions: `arn:aws:aws-marketplace:::catalog/{{catalog-name}}/purchaseOption/*`

### Permissions for batch operations
<a name="discovery-batch-operations"></a>

Batch operations authorize on the corresponding single-item Get actions. AWS Marketplace authorizes each item in a batch request separately, as if you had called the single-item Get operation for that item. If you don't have permission for any item in the request, the whole request fails with an access denied error.

#### BatchGetProduct
<a name="discovery-batch-get-product-permissions"></a>

`BatchGetProduct` requires the `aws-marketplace:GetProduct` permission on each requested product. The following IAM policy allows a principal to call `BatchGetProduct` for all products in a catalog. Replace {{catalog-name}} with the name of your catalog.

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "aws-marketplace:GetProduct",
            "Resource": "arn:aws:aws-marketplace:::catalog/<catalog-name>/product/*"
        }
    ]
}
```

This example uses a wildcard so that the principal can request any product in the catalog. To allow only specific products, list their product ARNs in `Resource` instead of the wildcard.

#### BatchGetOffer
<a name="discovery-batch-get-offer-permissions"></a>

`BatchGetOffer` requires the `aws-marketplace:GetOffer` permission on each requested offer. The following IAM policy allows a principal to call `BatchGetOffer` for all offers in a catalog. Replace {{catalog-name}} with the name of your catalog.

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "aws-marketplace:GetOffer",
            "Resource": "arn:aws:aws-marketplace:::catalog/<catalog-name>/offer/*"
        }
    ]
}
```

This example uses a wildcard so that the principal can request any offer in the catalog. To allow only specific offers, list their offer ARNs in `Resource` instead of the wildcard.

## Service-linked roles
<a name="discovery-service-linked-roles"></a>

The Discovery API does not use service-linked roles. All access is controlled through standard IAM policies.

## Cross-account access
<a name="discovery-cross-account-access"></a>

You can grant cross-account access to the Discovery API using IAM roles. Create a role in the target account with the appropriate Discovery API permissions, then assume the role from the source account.