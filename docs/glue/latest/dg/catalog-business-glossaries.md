

# Business glossaries for AWS Glue Data Catalog

A business glossary is a container for controlled vocabulary terms that define business concepts within your organization. You can associate glossary terms with Data Catalog assets to enrich them with business meaning and improve discoverability through semantic search.

## Creating a glossary
<a name="catalog-business-glossaries-create"></a>

------
#### [ AWS Management Console ]

**To create a glossary**

1. In the navigation pane, under **Data Catalog**, choose **Business context**.

1. On the **Business glossaries** tab, choose **Create**, **Create glossary**.

1. Enter a **Glossary name**, and choose **Create glossary**.

------
#### [ AWS CLI ]

Use `CreateGlossary` to create a business glossary.

A glossary name can be 1 to 256 characters. A description can be up to 2,048 characters. Data Catalog generates the glossary ID.

```bash
aws glue create-glossary \
    --name "Finance Data Definitions" \
    --description "Standardized financial terms used across reporting and analytics"
```

Example output:

```JSON
{
    "Id": "c9vq7sh2fk4t2h",
    "Name": "Finance Data Definitions",
    "Description": "Standardized financial terms used across reporting and analytics"
}
```

------

## Creating glossary terms
<a name="catalog-business-glossaries-create-term"></a>

------
#### [ AWS Management Console ]

**To create glossary terms**

1. On the **Business glossaries** tab, choose the glossary, and then choose **Create term**.

1. Enter a name, and create the term.

1. (Optional) Open the term and choose **Add README** to document usage guidelines.

------
#### [ AWS CLI ]

Use `CreateGlossaryTerm` to add terms to a glossary.

A term name can be 1 to 256 characters. A short description can be up to 1,024 characters, and a long description can be up to 4,096 characters. Data Catalog generates the term ID.

```bash
aws glue create-glossary-term \
    --glossary-identifier c9vq7sh2fk4t2h \
    --name "Active User" \
    --short-description "A user with at least one login in the last 30 days" \
    --long-description "An account that has logged in at least once within the trailing 30-day window. Used as the standard engagement metric across all product teams."
```

Example output:

```JSON
{
    "Id": "d7xm3np5rk2w9j",
    "GlossaryId": "c9vq7sh2fk4t2h",
    "Name": "Active User",
    "ShortDescription": "A user with at least one login in the last 30 days",
    "LongDescription": "An account that has logged in at least once within the trailing 30-day window. Used as the standard engagement metric across all product teams."
}
```

------

## Associating glossary terms with assets
<a name="catalog-business-glossaries-associate"></a>

------
#### [ AWS Management Console ]

**To associate glossary terms with assets**

1. In the navigation pane, choose **Catalog explorer**, and open the asset.

1. On the **Overview** tab, under **Terms**, choose **Add terms**, and choose the terms.

------
#### [ AWS CLI ]

Use `AssociateGlossaryTerms` to associate terms with Data Catalog assets.

**Note**  
Each `AssociateGlossaryTerms` or `DisassociateGlossaryTerms` request accepts 1 to 10 glossary term IDs. This applies to both asset-level and column-level requests.  
You can associate at most 10 glossary terms with an asset and 5 with a column. These limits count only terms associated directly, not terms referenced from forms.

```bash
aws glue associate-glossary-terms \
    --asset-identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions \
    --glossary-term-identifiers d7xm3np5rk2w9j j6rm4xv9np8w3t
```

Example output:

```JSON
{
    "AssetId": "arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions",
    "GlossaryTerms": ["d7xm3np5rk2w9j", "j6rm4xv9np8w3t"]
}
```

In both the associate and disassociate responses, the `GlossaryTerms` list is the full set of terms now associated with the asset or column. This list is not limited to the terms in your request.

------

To edit or delete a glossary or term in the console, open it and choose Edit or Delete.

## Removing glossary term associations
<a name="catalog-business-glossaries-disassociate"></a>

------
#### [ AWS Management Console ]

**To remove glossary terms from an asset**

1. In **Catalog explorer**, open the asset.

1. On the **Overview** tab, under **Terms**, remove the term.

------
#### [ AWS CLI ]

Use `DisassociateGlossaryTerms` to remove term associations from an asset.

```bash
aws glue disassociate-glossary-terms \
    --asset-identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions \
    --glossary-term-identifiers d7xm3np5rk2w9j j6rm4xv9np8w3t
```

Example output. After you remove the last term, `GlossaryTerms` is empty:

```JSON
{
    "AssetId": "arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions",
    "GlossaryTerms": []
}
```

------

## Associating glossary terms with a single column
<a name="catalog-business-glossaries-associate-item"></a>

You can scope a glossary term association to a single item of an iterable form instead of the entire asset. For example, you can scope the association to one column of a table. To do this, pass `--iterable-form-name` and `--item-identifier` alongside the asset identifier. Each column is a single item of the `columns` iterable form, and the column name is the item identifier.

The iterable form name depends on the asset type. AWS Glue tables use `columns`. Amazon OpenSearch Service indexes, Amazon MSK topics, and AWS Glue schemas use `fields`. For more information, see [Attaching forms](catalog-metadata-forms.md).

The same per-request term limit applies to column-level requests. For more information, see the note in [Associating glossary terms with assets](#catalog-business-glossaries-associate).

```bash
aws glue associate-glossary-terms \
    --asset-identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions \
    --iterable-form-name columns \
    --item-identifier customer_email \
    --glossary-term-identifiers d7xm3np5rk2w9j
```

The response echoes the iterable form name and item identifier along with the column's current term list:

```JSON
{
    "AssetId": "arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions",
    "IterableFormName": "columns",
    "ItemId": "customer_email",
    "GlossaryTerms": ["d7xm3np5rk2w9j"]
}
```

To remove a term from a column, use the `disassociate-glossary-terms` command with the same `--iterable-form-name` and `--item-identifier` parameters. Terms associated at the asset level and terms associated on individual columns are independent.

```bash
aws glue disassociate-glossary-terms \
    --asset-identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions \
    --iterable-form-name columns \
    --item-identifier customer_email \
    --glossary-term-identifiers d7xm3np5rk2w9j
```

## Updating glossaries and terms
<a name="catalog-business-glossaries-update"></a>

Updates take effect immediately and appear in search results.

**To update a glossary**  
Use `UpdateGlossary`:

```bash
aws glue update-glossary \
    --identifier c9vq7sh2fk4t2h \
    --name "Enterprise Finance Glossary" \
    --description "Updated standardized financial terms for enterprise reporting"
```

**To update a glossary term**  
Use `UpdateGlossaryTerm`:

```bash
aws glue update-glossary-term \
    --identifier d7xm3np5rk2w9j \
    --name "Monthly Active User" \
    --short-description "A user with at least one login in the last 30 days"
```

To keep the current value of an optional field such as `Description`, `ShortDescription`, or `LongDescription`, omit it from the request. To clear the field, pass an empty string. For example, the following command clears a term's long description:

```bash
aws glue update-glossary-term \
    --identifier d7xm3np5rk2w9j \
    --long-description ""
```

## Deleting glossaries and terms
<a name="catalog-business-glossaries-delete"></a>

You must delete all terms from a glossary before you can delete the glossary. If the glossary still contains terms, `DeleteGlossary` fails with `ConflictException`.

**To delete a glossary term**  
Use `DeleteGlossaryTerm`:

```bash
aws glue delete-glossary-term \
    --identifier d7xm3np5rk2w9j
```

**To delete a glossary**  
Use `DeleteGlossary` after removing all terms:

```bash
aws glue delete-glossary \
    --identifier c9vq7sh2fk4t2h
```

## Listing glossaries and terms
<a name="catalog-business-glossaries-list"></a>

Both `ListGlossaries` and `ListGlossaryTerms` support pagination with `MaxResults` and `NextToken`. `MaxResults` accepts a value from 1 to 100.

**To list all glossaries**  
Run the following command:

```bash
aws glue list-glossaries \
    --max-results 10
```

Example output:

```JSON
{
    "Items": [
        {
            "Id": "c9vq7sh2fk4t2h",
            "Name": "Finance Data Definitions",
            "Description": "Standardized financial terms used across reporting and analytics",
            "CreatedAt": "2026-11-29T18:30:00.000Z",
            "UpdatedAt": "2026-11-29T18:30:00.000Z"
        },
        {
            "Id": "f8yn2bx7jl5r4k",
            "Name": "Marketing Glossary",
            "Description": "Standardized marketing terms used across campaign reporting",
            "CreatedAt": "2026-11-29T18:30:00.000Z",
            "UpdatedAt": "2026-11-29T18:30:00.000Z"
        }
    ]
}
```

**To list terms in a glossary**  
Run the following command:

```bash
aws glue list-glossary-terms \
    --glossary-identifier c9vq7sh2fk4t2h \
    --max-results 10
```

Example output:

```JSON
{
    "Items": [
        {
            "Id": "d7xm3np5rk2w9j",
            "Name": "Active User",
            "ShortDescription": "A user with at least one login in the last 30 days",
            "CreatedAt": "2026-11-29T18:30:00.000Z",
            "UpdatedAt": "2026-11-29T18:30:00.000Z"
        },
        {
            "Id": "j6rm4xv9np8w3t",
            "Name": "EBITDA",
            "ShortDescription": "Earnings before interest, taxes, depreciation, and amortization",
            "CreatedAt": "2026-11-29T18:30:00.000Z",
            "UpdatedAt": "2026-11-29T18:30:00.000Z"
        }
    ]
}
```

## Retrieving glossary and term details
<a name="catalog-business-glossaries-get"></a>

**To retrieve a glossary**  
Run the following command:

```bash
aws glue get-glossary \
    --identifier c9vq7sh2fk4t2h
```

Example output:

```JSON
{
    "Id": "c9vq7sh2fk4t2h",
    "Name": "Finance Data Definitions",
    "Description": "Standardized financial terms used across reporting and analytics",
    "CreatedAt": "2026-11-29T18:30:00.000Z",
    "UpdatedAt": "2026-11-29T18:30:00.000Z"
}
```

**To retrieve a glossary term**  
Run the following command:

```bash
aws glue get-glossary-term \
    --identifier d7xm3np5rk2w9j
```

Example output:

```JSON
{
    "Id": "d7xm3np5rk2w9j",
    "GlossaryId": "c9vq7sh2fk4t2h",
    "Name": "Active User",
    "ShortDescription": "A user with at least one login in the last 30 days",
    "LongDescription": "An account that has logged in at least once within the trailing 30-day window. Used as the standard engagement metric across all product teams.",
    "CreatedAt": "2026-11-29T18:30:00.000Z",
    "UpdatedAt": "2026-11-29T18:30:00.000Z"
}
```