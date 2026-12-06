

# Semantic search for AWS Glue Data Catalog

With semantic search, you can search the assets in your AWS Glue Data Catalog by meaning, in addition to exact keyword matching. Search matches your search text against asset names, descriptions, and the business context attached to them, such as glossary terms. Results are ranked by similarity, and you can narrow them with filters on asset type, metadata fields, and glossary terms.

## Using the SearchAssets API
<a name="catalog-semantic-search-api"></a>

The `SearchAssets` API accepts `SearchText`, `FilterClause`, or both. When you provide neither, it returns all assets. The optional parameters are `Sort`, `MaxResults`, and `NextToken`.

The following limits apply to `SearchAssets` request parameters:
+ `SearchText` accepts 1 to 1,000 characters.
+ `MaxResults` accepts 1 to 100.
+ `AndAllFilters` and `OrAnyFilters` accept 1 to 10 clauses each.
+ String filter values accept up to 256 characters.

### Text search
<a name="catalog-semantic-search-text"></a>

------
#### [ AWS Management Console ]

**To run a text search**

1. In the navigation pane, under **Data Catalog**, choose **Search**.

1. Enter a name or description of the data you want.

------
#### [ AWS CLI ]

```bash
aws glue search-assets \
    --search-text "customer purchases"
```

Example output:

```json
{
    "Items": [
        {
            "Id": "arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions",
            "Name": "sales_transactions",
            "Description": "Customer sales transactions",
            "CreatedAt": "2026-10-02T17:45:10.000Z",
            "UpdatedAt": "2026-10-02T17:45:10.000Z",
            "AssetTypeId": "amazon.glue::Table"
        }
    ]
}
```

Limit results with `--max-results`:

```bash
aws glue search-assets \
    --search-text "quarterly revenue" \
    --max-results 5
```

------

### Filtering search results
<a name="catalog-semantic-search-filters"></a>

------
#### [ AWS Management Console ]

**To filter search results**
+ Choose the filter icon, and then filter by **Metadata last updated**, **Asset type**, or **Terms**.

------
#### [ AWS CLI ]

Use `FilterClause` to narrow results with the following filter types:
+ **AttributeFilter** – Comparators: `EQUALS`, `GREATER_THAN`, `GREATER_THAN_OR_EQUALS`, `LESS_THAN`, `LESS_THAN_OR_EQUALS`, `NOT_EXISTS`.
+ **AndAllFilters** – All filters must match (logical AND).
+ **OrAnyFilters** – At least one must match (logical OR).
+ **MapFilter** – Filters on a key-value pair of a tag. Use the attribute `tags` (or `amazon::Resource.tags`). Values must be strings.

**To filter by a single attribute**  
Filter to table assets only:

```bash
aws glue search-assets \
    --search-text "revenue" \
    --filter-clause '{
        "AttributeFilter": {
            "Attribute": "AssetTypeId",
            "Comparator": "EQUALS",
            "Value": {"StringValue": "amazon.glue::Table"}
        }
    }'
```

**Find table assets updated after a date**  
Combine filters with AND logic:

```bash
aws glue search-assets \
    --search-text "customer data" \
    --filter-clause '{
        "AndAllFilters": [
            {"AttributeFilter": {"Attribute": "AssetTypeId", "Comparator": "EQUALS", "Value": {"StringValue": "amazon.glue::Table"}}},
            {"AttributeFilter": {"Attribute": "updatedAt", "Comparator": "GREATER_THAN", "Value": {"StringValue": "2026-10-01T00:00:00Z"}}}
        ]
    }'
```

**To combine filters with OR logic**  
Search for tables or reference links:

```bash
aws glue search-assets \
    --search-text "customer data" \
    --filter-clause '{
        "OrAnyFilters": [
            {"AttributeFilter": {"Attribute": "AssetTypeId", "Comparator": "EQUALS", "Value": {"StringValue": "amazon.glue::Table"}}},
            {"AttributeFilter": {"Attribute": "AssetTypeId", "Comparator": "EQUALS", "Value": {"StringValue": "amazon::ReferenceLink"}}}
        ]
    }'
```

**To filter by glossary term**  
This filter matches terms associated with the asset itself, not terms associated with its columns. Filter to assets tagged with a specific glossary term (by term ID):

```bash
aws glue search-assets \
    --search-text "financial data" \
    --filter-clause '{
        "AttributeFilter": {
            "Attribute": "glossaryTerms",
            "Comparator": "EQUALS",
            "Value": {"StringValue": "d7xm3np5rk2w9j"}
        }
    }'
```

**To use nested AND and OR filters**  
Find table or reference link assets with a specific glossary term:

```bash
aws glue search-assets \
    --search-text "customer" \
    --filter-clause '{
        "AndAllFilters": [
            {"OrAnyFilters": [
                {"AttributeFilter": {"Attribute": "AssetTypeId", "Comparator": "EQUALS", "Value": {"StringValue": "amazon.glue::Table"}}},
                {"AttributeFilter": {"Attribute": "AssetTypeId", "Comparator": "EQUALS", "Value": {"StringValue": "amazon::ReferenceLink"}}}
            ]},
            {"AttributeFilter": {"Attribute": "glossaryTerms", "Comparator": "EQUALS", "Value": {"StringValue": "d7xm3np5rk2w9j"}}}
        ]
    }'
```

**To filter by tag**  
Filter to assets that have a specific tag key and value:

```bash
aws glue search-assets \
    --filter-clause '{"MapFilter":{"Attribute":"tags","Key":"Owner","Value":{"StringValue":"data-eng"}}}'
```

------

### Sorting search results
<a name="catalog-semantic-search-sort"></a>

------
#### [ AWS Management Console ]

**To sort search results**
+ Choose an option from **Sort by**. The default is Relevance.

------
#### [ AWS CLI ]

By default, semantic search sorts results by semantic relevance. You can sort by `updatedAt` or `createdAt`. To sort by `createdAt` in ascending order:

```bash
aws glue search-assets \
    --search-text "customer purchases" \
    --sort '{"Attribute": "createdAt", "Order": "ASCENDING"}'
```

To sort by `updatedAt` in descending order:

```bash
aws glue search-assets \
    --search-text "customer purchases" \
    --sort '{"Attribute": "updatedAt", "Order": "DESCENDING"}'
```

**Note**  
When you specify a sort attribute, semantic search orders results by that attribute rather than by semantic relevance. Sorting by any attribute other than `updatedAt` or `createdAt` returns an `InvalidInputException`.

------

### Paginating search results
<a name="catalog-semantic-search-pagination"></a>

------
#### [ AWS Management Console ]

**To paginate search results**
+ Use the page arrows above the results.

------
#### [ AWS CLI ]

When results exceed `MaxResults`, the response includes a `NextToken`. Use it to retrieve additional pages.

```bash
aws glue search-assets \
    --search-text "customer data" \
    --max-results 10 \
    --next-token "eyJsYXN0RXZhbHVhdGVkS2V5Ijp7ImlkIjp7InMiOiJhMWIyYzNkNCJ9fX0="
```

Continue until the response no longer includes a `NextToken`.

------

## Running filter-only queries
<a name="catalog-semantic-search-filter-only"></a>

Use only `FilterClause` without `SearchText` to list assets without semantic ranking.

```bash
aws glue search-assets \
    --filter-clause '{"AttributeFilter": {"Attribute": "AssetTypeId", "Comparator": "EQUALS", "Value": {"StringValue": "amazon.glue::Table"}}}' \
    --max-results 20
```

**Note**  
When you omit both `SearchText` and `FilterClause`, the API returns all assets.

## Examples
<a name="catalog-semantic-search-examples"></a>

For more information about reference links, see [Reference links for AI agents](catalog-reference-links.md).

**To discover reference links for a domain**  
Find reference links related to sales data:

```bash
aws glue search-assets \
    --search-text "sales domain usage rules" \
    --filter-clause '{"AttributeFilter": {"Attribute": "AssetTypeId", "Comparator": "EQUALS", "Value": {"StringValue": "amazon::ReferenceLink"}}}'
```

**Note**  
This query returns only reference links that you create. `SearchAssets` doesn't return built-in reference links; to read one, use `GetAsset` with its ID. For more information, see [Built-in reference links](catalog-reference-links.md#catalog-reference-links-builtin).

**To combine text search and sorting**  
Get a comprehensive view of matching assets:

```bash
aws glue search-assets \
    --search-text "customer" \
    --sort '{"Attribute": "updatedAt", "Order": "DESCENDING"}' \
    --max-results 10
```