

# Reference links for AI agents

**Note**  
Reference links were called skill assets during the preview. Skill assets that you created during the preview appear as reference links.

<a name="catalog-reference-links-overview"></a>

Reference links are catalog assets that point to a URI location containing context that AI agents use when working with your data. The URI can reference an accessible location, such as a Markdown file in Amazon S3, a document in a Git repository, or a wiki page. In this location, you store organizational and domain knowledge, references, and instructions specific to one or more datasets.

Common uses for linked content include:
+ Organizational context (for example, which teams own which data domains, how teams define key metrics, and what business processes produce the data)
+ Data usage rules and constraints specific to your organization
+ Common query patterns and SQL examples for your datasets

The following example shows the linked content stored in `sales-tables-guide.md`.

```markdown
# Sales tables guide
Each row in sales_transactions is one line item, not one order.
An active user is a customer with at least one login in the last 30 days.
Treat customer_email as PII. Don't select it in shared reports.
```

The linked document can be a plain Markdown file and doesn't need a special format. Keep it short and specific, and state rules and definitions explicitly.

You associate reference links with data assets using the `catalog::RelatedTo` form. When an agent retrieves an asset, it finds the associated reference link IDs, fetches the reference link, and loads the URI content into its reasoning context.

## Creating and associating a reference link
<a name="catalog-reference-links-create"></a>

### Step 1: Create the reference link
<a name="catalog-reference-links-create-link"></a>

------
#### [ AWS Management Console ]

**To create a reference link**

1. In the navigation pane, under **Data Catalog**, choose **Business context**, then the **Reference links** tab.

1. Choose **Add reference link**.

1. Enter a **Name** and a **Technical name**.

1. For **Source type**, choose **S3 bucket** and enter the S3 source, or choose **Other URI** and enter the URI.

1. (Optional) Under **Associate assets**, choose the assets. Choose **Add reference link**.

------
#### [ AWS CLI ]

```bash
aws glue put-asset \
    --asset-type-identifier amazon::ReferenceLink \
    --identifier sales-tables-guide \
    --name sales-tables-guide \
    --description "How to query the sales tables." \
    --forms '{"amazon::ReferenceLink":{"FormTypeIdentifier":"amazon::ReferenceLink","Content":"{\"uri\":\"s3://amzn-s3-demo-bucket/guides/sales-tables-guide.md\"}"}}'
```

**Note**  
Asset identifiers are unique. If an asset with the same identifier already exists, `put-asset` overwrites it. The identifier can't start with `amazon.` or be an ARN.

The following is example output.

```json
{
    "Id": "sales-tables-guide",
    "Name": "sales-tables-guide",
    "Description": "How to query the sales tables.",
    "AssetTypeId": "amazon::ReferenceLink",
    "CreatedAt": "2026-10-02T17:45:10.000Z",
    "Forms": {
        "amazon::ReferenceLink": {
            "FormTypeId": "amazon::ReferenceLink",
            "Content": "{\"uri\":\"s3://amzn-s3-demo-bucket/guides/sales-tables-guide.md\"}"
        }
    }
}
```

------

### Step 2: Associate the reference link with an asset
<a name="catalog-reference-links-create-associate"></a>

------
#### [ AWS Management Console ]

**To associate a reference link with an asset**

1. In **Catalog explorer**, open the asset, and choose the **Reference links** tab.

1. Choose **Associate reference link**, and choose the reference link.

------
#### [ AWS CLI ]

```bash
aws glue put-attachment \
    --asset-identifier "arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions" \
    --attachment-name relatedTo \
    --form-type-identifier "catalog::RelatedTo" \
    --content '{"relatedTo":["sales-tables-guide"]}'
```

The following is example output.

```json
{
    "AssetId": "arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions",
    "AttachmentName": "relatedTo",
    "FormTypeId": "catalog::RelatedTo"
}
```

**Note**  
`PutAttachment` replaces an attachment that has the same name. To link several reference links to an asset, list them all in one `relatedTo` list, including any that are already linked.

------

You can also associate assets from the Reference links tab of the Business context page by choosing Associate assets.

## How relationships are defined
<a name="catalog-reference-links-relationships"></a>

A relationship connects two assets that belong together, such as a reference link and the asset it provides context for. When an agent or a search retrieves one asset, the relationship lets it find the other, so the context in the reference link travels with the asset. Relationships use the built-in `catalog::RelatedTo` form. Because the relationship surfaces on both assets, a search for either asset also returns the other.

```json
{ "relatedTo": ["<related-asset-id>"] }
```

Attach inline when creating the asset (`PutAsset --forms`) or afterward (`PutAttachment`).

## Searching for reference links
<a name="catalog-reference-links-list"></a>

```bash
aws glue search-assets \
    --filter-clause '{"AttributeFilter":{"Attribute":"AssetTypeId","Comparator":"EQUALS","Value":{"StringValue":"amazon::ReferenceLink"}}}' \
    --max-results 20
```

The following is example output.

```json
{
    "Items": [
        {
            "Id": "sales-tables-guide",
            "Name": "sales-tables-guide",
            "Description": "How to query the sales tables.",
            "CreatedAt": "2026-10-02T17:45:10.000Z",
            "UpdatedAt": "2026-10-02T17:45:10.000Z",
            "AssetTypeId": "amazon::ReferenceLink"
        }
    ]
}
```

## Viewing a reference link
<a name="catalog-reference-links-view"></a>

------
#### [ AWS Management Console ]

**To view reference links**

1. Open the **Business context** page and choose the **Reference links** tab to see all reference links.

1. To see the reference links associated with an asset, open the asset in **Catalog explorer** and choose its **Reference links** tab.

------
#### [ AWS CLI ]

```bash
aws glue get-asset \
    --identifier sales-tables-guide
```

The following is example output.

```json
{
    "Id": "sales-tables-guide",
    "Name": "sales-tables-guide",
    "Description": "How to query the sales tables.",
    "CreatedAt": "2026-10-02T17:45:10.000Z",
    "UpdatedAt": "2026-10-02T17:45:10.000Z",
    "AssetTypeId": "amazon::ReferenceLink",
    "GlossaryTerms": [],
    "Forms": {
        "amazon::ReferenceLink": {
            "FormTypeId": "amazon::ReferenceLink",
            "Content": "{\"uri\":\"s3://amzn-s3-demo-bucket/guides/sales-tables-guide.md\"}"
        }
    },
    "Attachments": {},
    "IterableForms": {}
}
```

------

## Deleting a reference link
<a name="catalog-reference-links-delete"></a>

------
#### [ AWS Management Console ]

**To remove a reference link from an asset**

1. In **Catalog explorer**, open the asset and choose its **Reference links** tab.

1. Select the reference link, and then choose **Remove link**.

**To delete a reference link**

1. Open the **Business context** page and choose the **Reference links** tab.

1. Select the reference link, and then choose **Delete link**.

------
#### [ AWS CLI ]

```bash
aws glue delete-asset \
    --identifier sales-tables-guide
```

------

**Note**  
Deleting a reference link does not delete the content at the referenced URI.

## Built-in reference links
<a name="catalog-reference-links-builtin"></a>

There are two kinds of reference links: reference links that you create, which `SearchAssets` returns, and built-in reference links, which AWS provides. Built-in reference links are read-only, `SearchAssets` doesn't return them, and you read them with `GetAsset` by ID.
+ `amazon.referencelink::querying-aws-s3`
+ `amazon.referencelink::querying-aws-cloudwatch`
+ `amazon.referencelink::querying-aws-sagemaker-catalog`

The following example reads a built-in reference link.

```bash
aws glue get-asset --identifier amazon.referencelink::querying-aws-s3
```

## Considerations
<a name="catalog-reference-links-considerations"></a>

The following considerations apply when you work with reference links:
+ Linked content doesn't update automatically. When you rename columns, deprecate tables, or change how metrics are defined, update the linked content to match.
+ Agents must have read access to the reference link URI (for example, `s3:GetObject` for Amazon S3 URIs).
+ Keep linked content concise to minimize context window usage.