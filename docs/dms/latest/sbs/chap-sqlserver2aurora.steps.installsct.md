

# Step 1: Set Up DMS Schema Conversion

DMS Schema Conversion runs in the AWS DMS console. You don’t install any software or JDBC drivers on your local computer.

Create the AWS resources that DMS Schema Conversion needs, such as a VPC, IAM roles, and an Amazon S3 bucket. For instructions on creating AWS resources, see [Step 1: Create AWS Resources](schema-conversion-sql-server-mysql-step-1.md) in the DMS Schema Conversion walkthrough.

You must create all your AWS and DMS Schema Conversion resources in an AWS Region that supports DMS Schema Conversion. For more information about supported Regions, see the [Supported Regions for DMS Schema Conversion](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_SchemaConversion.html#schema-conversion-supported-regions) in the *[.shared]`DMS` User Guide*.