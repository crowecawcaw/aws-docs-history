

# Metadata forms

In AWS Glue Data Catalog, a metadata form adds structured fields to a table or a column. AWS Context receives each metadata form that is attached to a table or a column in the connection’s scope, together with the form’s content. The form’s fields aren’t added to the table or column as properties, and a field that refers to another asset doesn’t create a relationship between the assets.

For more information about metadata forms, see [Attaching forms](https://docs.aws.amazon.com/glue/latest/dg/catalog-metadata-forms.html) in the * AWS Glue User Guide*.