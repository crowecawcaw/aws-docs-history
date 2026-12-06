

# Data Catalog settings

The **Catalog settings** page in the AWS Glue console contains settings for the Data Catalog in your account and Region. The page has the following tabs:
+ **Permissions** – The resource policy that controls fine-grained access to the Data Catalog.
+ **Encryption** – Encryption settings for Data Catalog metadata and connection passwords, and the encryption status of the search index and business context.
+ **System tables** – Account-level settings that export catalog metadata to read-only Apache Iceberg system tables in Amazon S3 Tables. For more information, see [Use AWS Glue Data Catalog system tables](catalog-system-tables.md).

**To change the fine-grained access control of the Data Catalog**

1. Sign in to the AWS Management Console and open the AWS Glue console at [https://console.aws.amazon.com/glue/](https://console.aws.amazon.com/glue/).

1. In the navigation pane, under **Data Catalog**, choose **Catalog settings**.

1. Choose the **Permissions** tab.

1. In the **Permissions** section, add the policy statement to change fine-grained access control of the Data Catalog for your account. Only one policy at a time can be attached to a Data Catalog. You can paste a JSON resource policy into this control. For more information, see [Resource-based policies within AWS Glue](security_iam_service-with-iam.md#security_iam_service-with-iam-resource-based-policies).

1.  Choose **Save** to update your Data Catalog with any changes you made. 

**To change encryption settings**

1. Sign in to the AWS Management Console and open the AWS Glue console at [https://console.aws.amazon.com/glue/](https://console.aws.amazon.com/glue/).

1. In the navigation pane, under **Data Catalog**, choose **Catalog settings**.

1. Choose the **Encryption** tab.

1. Under **Encryption options**, choose an encryption option.
   +  **Metadata encryption** – Select this check box to encrypt the metadata in your Data Catalog. Metadata is encrypted at rest using the AWS Key Management Service (AWS KMS) key that you specify. For more information, see [Encrypting your Data Catalog](encrypt-glue-data-catalog.md). 

     For **Key type**, choose **Customer managed key** or **AWS managed key (aws/glue)**. Semantic search and business context require a customer managed key. For the full steps, see [Enabling encryption](encrypt-glue-data-catalog.md#enable-encryption).
   +  **Encrypt connection passwords** – Select this check box to encrypt passwords in the AWS Glue connection object when the connection is created or updated. Passwords are encrypted using the AWS KMS key that you specify. When passwords are returned, they are encrypted. This option is a global setting for all AWS Glue connections in the Data Catalog. If you clear this check box, previously encrypted passwords remain encrypted using the key that was used when they were created or updated. For more information about AWS Glue connections, see [Connecting to data](glue-connections.md). 

     For **AWS KMS key for password encryption**, choose an AWS KMS key or enter an ARN. To create a key, choose **Create an AWS KMS key**. Enter the ARN in the form ` arn:aws:kms:{{region}}:{{account-id}}:key/{{key-id}} `. You can also provide the ARN as a key alias, such as ` arn:aws:kms:{{region}}:{{account-id}}:alias/{{alias-name}} `. 
**Important**  
 If this option is selected, any user or role that creates or updates a connection must have `kms:Encrypt` permission on the specified KMS key. 

     For more information, see [Encrypting connection passwords](encrypt-connection-passwords.md).

1. Choose **Save**.

The **Search index and business context encryption** section on the **Encryption** tab shows the encryption status and the AWS KMS key. For more information, see [Encrypting semantic search and business context](encrypt-glue-data-catalog.md#encrypt-context-search).

To export catalog metadata to system tables, use the **System tables** tab. For the console steps, see [Turning system tables on and off](catalog-system-tables.md#catalog-export-turning-on-off).

 You can also use AWS Glue API operations to put, get, and delete resource policies. For more information, see [Security APIs in AWS Glue](aws-glue-api-jobs-security.md). 