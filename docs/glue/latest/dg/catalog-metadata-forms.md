

# Attaching forms

You can standardize metadata by defining form types, which are reusable, structured schema templates. The schema can then be populated by attaching instances of these forms to assets.

## Defining form types
<a name="catalog-metadata-forms-defining"></a>

------
#### [ AWS Management Console ]

**To define a form type**

1. In the navigation pane, under **Data Catalog**, choose **Business context**, then the **Metadata forms** tab.

1. Choose **Create metadata form**.

1. Enter a **Technical name** (the form type name used with the API), and choose **Next**.

1. Add the fields you want to capture. For each field, enter a **Display name**, a **Technical name**, and a **Field type** (String, Integer, Long, Float, Double, Boolean, Date, or Glossary), and then choose **Next**. You can also add fields after you create the form.

1. Review, and create the form.

------
#### [ AWS CLI ]

A form type defines a schema using Smithy IDL syntax. The following naming rules apply:
+ A form type name can have 1 to 128 characters. It must start with an uppercase letter and can contain letters, numbers, and underscores.
+ A schema uses Smithy IDL and can have up to 100,000 characters.
+ An attachment name can have 1 to 256 characters. It must start with a letter and can contain letters, numbers, and underscores.

The following schema defines a `DataResidency` form type:

```
structure DataResidency {
    region: String
    complianceFramework: String
    retentionDays: Integer
}
```

The following schema defines a `DataClassification` form type. The column examples later in this topic use this form type:

```
structure DataClassification {
    classification: String
    sensitivity: String
}
```

<a name="catalog-metadata-forms-put-form-type"></a>

**To create a form type**

Use `PutFormType` to create or update a form type.

The following command creates the `DataResidency` form type:

```bash
aws glue put-form-type \
    --name DataResidency \
    --schema 'structure DataResidency {
    region: String
    complianceFramework: String
    retentionDays: Integer
}'
```

Example output:

```json
{
    "Id": "DataResidency",
    "Name": "DataResidency",
    "Schema": "structure DataResidency {\n    region: String\n    complianceFramework: String\n    retentionDays: Integer\n}"
}
```

The following command creates the `DataClassification` form type:

```bash
aws glue put-form-type \
    --name DataClassification \
    --schema 'structure DataClassification {
    classification: String
    sensitivity: String
}'
```

<a name="catalog-metadata-forms-get-form-type"></a>

**To retrieve a form type**

```bash
aws glue get-form-type --identifier DataResidency
```

------

## Attaching forms to assets
<a name="catalog-metadata-forms-attaching"></a>

------
#### [ AWS Management Console ]

**To attach a form to an asset**

1. In **Catalog explorer**, open the asset.

1. On the **Overview** tab, under **Metadata forms**, choose **Attach metadata form**.

1. Choose the form, enter its values, and attach it.

------
#### [ AWS CLI ]

You can get an asset's identifier from the `SearchAssets` or `GetAsset` response. For more information, see [Semantic search for AWS Glue Data Catalog](catalog-semantic-search.md).

<a name="catalog-metadata-forms-put-attachment"></a>

**To attach a form to an asset**

Use `PutAttachment` with the asset identifier, attachment name, form type identifier, and JSON content that conforms to the schema.

```bash
aws glue put-attachment \
    --asset-identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions \
    --attachment-name residencyInfo \
    --form-type-identifier DataResidency \
    --content '{"region":"us-east-1","complianceFramework":"SOC2","retentionDays":730}'
```

If an attachment with the same name already exists on the asset, `PutAttachment` overwrites it.

<a name="catalog-metadata-forms-get-asset-attachments"></a>

**To view an asset's forms and attachments**

Use `GetAsset` to retrieve an asset along with its forms and attachments.

The following command retrieves an asset:

For an asset that represents an AWS resource, such as an AWS Glue table, the asset identifier is the resource's ARN. A resource name alone doesn't work. For assets you create, such as reference links, use the identifier you chose.

```bash
aws glue get-asset --identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions
```

Example output:

```json
{
    "Id": "arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions",
    "Name": "sales_transactions",
    "AssetTypeId": "amazon.glue::Table",
    "Attachments": {
        "residencyInfo": {
            "FormTypeId": "DataResidency",
            "Content": "{\"region\":\"us-east-1\",\"complianceFramework\":\"SOC2\",\"retentionDays\":730}"
        }
    },
    "IterableForms": {
        "columns": {"FormTypeId": "amazon.glue::GlueColumn"}
    }
}
```

<a name="catalog-metadata-forms-put-attachment-item"></a>

**To attach a form to a column**

You can attach a form to a single column of an asset.

Each column is a single item of the `columns` iterable form, with the column name as the item identifier. The iterable form name depends on the asset type. AWS Glue tables use `columns`. OpenSearch indexes, Amazon MSK topics, and AWS Glue schemas use `fields`. `GetAsset` returns the iterable forms available on an asset in its `IterableForms` field.

The following command attaches a form to a specific column:

```bash
aws glue put-attachment \
    --asset-identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions \
    --iterable-form-name columns \
    --item-identifier customer_email \
    --attachment-name sensitivity \
    --form-type-identifier DataClassification \
    --content '{"classification":"PII","sensitivity":"HIGH"}'
```

After you attach the form, use `SearchAssets` to discover the asset by any searchable fields on the form.

------

## Listing form types
<a name="catalog-metadata-forms-listing"></a>

Use `ListFormTypes` to list the form types in your account.

```bash
aws glue list-form-types --max-results 20
```

Example output:

```json
{
    "Items": [
        {"Id": "DataResidency", "Name": "DataResidency", "UpdatedAt": "2026-10-02T17:45:10.000Z"},
        {"Id": "DataClassification", "Name": "DataClassification", "UpdatedAt": "2026-10-02T17:45:10.000Z"}
    ]
}
```

**Note**  
Built-in form types, for example `amazon.glue::Table`, also appear in the list. Built-in form types don't have an `UpdatedAt` value.

## Retrieving column metadata
<a name="catalog-metadata-forms-retrieving-columns"></a>

After you attach forms to columns, you can retrieve column metadata in the following ways.

### To list columns for an asset
<a name="catalog-metadata-forms-list-iterable"></a>

Use `ListIterableForms` to list the columns of an asset.

```bash
aws glue list-iterable-forms \
    --asset-identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions \
    --iterable-form-name columns \
    --max-results 20
```

### To retrieve specific columns with their forms
<a name="catalog-metadata-forms-batch-get"></a>

Use `BatchGetIterableForms` to retrieve columns and attached forms in a single request. You can pass up to 100 item identifiers per request.

```bash
aws glue batch-get-iterable-forms \
    --asset-identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions \
    --iterable-form-name columns \
    --item-identifiers customer_email email
```

Example output:

```JSON
{
    "Items": [
        {
            "ItemId": "arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions#customer_email",
            "ItemName": "customer_email",
            "GlossaryTerms": ["d7xm3np5rk2w9j"],
            "Forms": {},
            "Attachments": {
                "sensitivity": {"FormTypeId": "DataClassification", "Content": "{\"classification\":\"PII\",\"sensitivity\":\"HIGH\"}"}
            }
        },
        {
            "ItemId": "arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions#email",
            "ItemName": "email",
            "Forms": {},
            "Attachments": {}
        }
    ],
    "Errors": []
}
```

`GlossaryTerms` lists the glossary term IDs associated with the column. For more information, see [Business glossaries for AWS Glue Data Catalog](catalog-business-glossaries.md).

## Deleting attachments and form types
<a name="catalog-metadata-forms-deleting"></a>

You can delete a single attachment or an entire form type.

### To delete an attachment
<a name="catalog-metadata-forms-delete-attachment"></a>

Use `DeleteAttachment` to remove a form from an asset.

```bash
aws glue delete-attachment \
    --asset-identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions \
    --attachment-name residencyInfo
```

### To delete an attachment from a specific column
<a name="catalog-metadata-forms-delete-attachment-item"></a>

To remove a form attached to a single column, run the following command. Pass the iterable form name, item identifier, and attachment name:

```bash
aws glue delete-attachment \
    --asset-identifier arn:aws:glue:us-east-1:123456789012:table/mydb/sales_transactions \
    --iterable-form-name columns \
    --item-identifier customer_email \
    --attachment-name sensitivity
```

### To delete a form type
<a name="catalog-metadata-forms-delete-form-type"></a>

```bash
aws glue delete-form-type --identifier DataResidency
```