

# System tables

The system tables API describes the data types and operations for enabling, disabling, and viewing AWS Glue system tables.

## Data types
<a name="aws-glue-api-system-tables-objects"></a>
+ [SystemTableEncryptionConfiguration structure](#aws-glue-api-system-tables-SystemTableEncryptionConfiguration)

## SystemTableEncryptionConfiguration structure
<a name="aws-glue-api-system-tables-SystemTableEncryptionConfiguration"></a>

Specifies the encryption configuration for an AWS Glue system table.

**Fields**
+ `EncryptionType` – *Required:* UTF-8 string.

  The type of encryption to use for the system table. Valid values are `SSE_S3` and `SSE_KMS`.
+ `KmsKeyArn` – UTF-8 string, not less than 1 or more than 512 bytes long, matching the [Single-line string pattern](aws-glue-api-common.md#aws-glue-api-regex-oneLine).

  The Amazon Resource Name (ARN) of the AWS KMS key used to encrypt the system table. This field is required when `EncryptionType` is `SSE_KMS`, and must not be specified when `EncryptionType` is `SSE_S3`.

## Operations
<a name="aws-glue-api-system-tables-actions"></a>
+ [GetSystemTable action (Python: get\_system\_table)](#aws-glue-api-system-tables-GetSystemTable)
+ [UpdateSystemTable action (Python: update\_system\_table)](#aws-glue-api-system-tables-UpdateSystemTable)

## GetSystemTable action (Python: get\_system\_table)
<a name="aws-glue-api-system-tables-GetSystemTable"></a>

Retrieves the status and configuration of a single AWS Glue system table for the account in the current Region.

**Request**
+ `SystemTableType` – *Required:* UTF-8 string, not less than 1 or more than 1024 bytes long.

  The type of the system table to retrieve. Valid values are `GLUE_JOB_RUNS` and `GLUE_SESSIONS`.

**Response**
+ `SystemTableType` – UTF-8 string, not less than 1 or more than 1024 bytes long.

  The type of the system table.
+ `Status` – UTF-8 string.

  The current status of the system table. Valid values are:
  + `ENABLED` – The table has been enabled, but provisioning has not yet started.
  + `IN_PROGRESS` – The table is being provisioned.
  + `ACTIVE` – The table is provisioned and data is being published to it.
  + `FAILED` – Provisioning failed. See `StatusDetails` for the reason.
  + `INACTIVE` – The table is no longer receiving data.
+ `TableArn` – UTF-8 string, not less than 1 or more than 512 bytes long, matching the [Single-line string pattern](aws-glue-api-common.md#aws-glue-api-regex-oneLine).

  The Amazon Resource Name (ARN) of the system table. This field is not returned until the table has been provisioned.
+ `StatusDetails` – UTF-8 string.

  Additional details about the status of the system table, such as the reason for a `FAILED` status.
+ `EncryptionConfiguration` – A [SystemTableEncryptionConfiguration](#aws-glue-api-system-tables-SystemTableEncryptionConfiguration) object.

  The encryption configuration of the system table.
+ `AdditionalConfiguration` – A map array of key-value pairs, not more than 100 pairs.

  Each key is a UTF-8 string, not less than 1 or more than 1024 bytes long.

  Each value is a UTF-8 string, not less than 1 or more than 16384 bytes long.

  A map of additional configuration properties for the system table.

**Errors**
+ `InvalidInputException`
+ `OperationNotSupportedException`
+ `AccessDeniedException`
+ `OperationTimeoutException`
+ `InternalServiceException`

## UpdateSystemTable action (Python: update\_system\_table)
<a name="aws-glue-api-system-tables-UpdateSystemTable"></a>

Updates the status of a single AWS Glue system table for the account in the current Region. Provisioning happens asynchronously; use `GetSystemTable` to retrieve the resulting state of the table.

**Request**
+ `SystemTableType` – *Required:* UTF-8 string, not less than 1 or more than 1024 bytes long.

  The type of the system table to update. Valid values are `GLUE_JOB_RUNS` and `GLUE_SESSIONS`.
+ `Action` – *Required:* UTF-8 string, not less than 1 or more than 1024 bytes long.

  The action to perform on the system table. Valid values are `ENABLE` and `DISABLE`.
+ `EncryptionConfiguration` – A [SystemTableEncryptionConfiguration](#aws-glue-api-system-tables-SystemTableEncryptionConfiguration) object.

  The encryption configuration to apply to the system table. This field is valid only when `Action` is `ENABLE`. If you don't specify it, the table is encrypted using `SSE_S3`.
+ `AdditionalConfiguration` – A map array of key-value pairs, not more than 100 pairs.

  Each key is a UTF-8 string, not less than 1 or more than 1024 bytes long.

  Each value is a UTF-8 string, not less than 1 or more than 16384 bytes long.

  A map of additional configuration properties to apply to the system table.

**Response**
+ *No Response parameters.*

**Errors**
+ `InvalidInputException`
+ `ConcurrentModificationException`
+ `ResourceNumberLimitExceededException`
+ `OperationNotSupportedException`
+ `AccessDeniedException`
+ `ThrottlingException`
+ `OperationTimeoutException`
+ `InternalServiceException`