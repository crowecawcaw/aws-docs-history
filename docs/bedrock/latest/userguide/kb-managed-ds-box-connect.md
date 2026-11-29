

# Connect a Box data source

After you set up authentication and store your credentials in an AWS Secrets Manager secret, create the Box data source in your knowledge base. This page describes how to create the data source with the AWS Management Console or the API, followed by a reference for the connector parameters you can configure.

**Note**  
Complete authentication setup first. See [Set up Client Credentials Grant authentication for Box](kb-managed-box-ccg-setup.md) (recommended) or [Set up OAuth 2.0 authentication for Box](kb-managed-box-oauth2-setup.md). For these methods, you need the secret ARN. With user-managed setup (3LO), you do not need an existing secret: you sign in to Box during data source creation, and Amazon Bedrock creates the secret for you. See [User-managed setup (3LO)](kb-managed-box-3lo-setup.md).

## Create the data source
<a name="kb-managed-ds-box-create"></a>

------
#### [ Console ]

**To connect Box to your managed knowledge base**

1. Under **Data source**, provide a name for your data source.

1. Select **Box** from the data source dropdown.

1. Under **Authentication**, choose how to authenticate:
   + For user-managed setup, choose **Sign in to Box**. Optionally enter a secret name prefix first, then sign in to Box and authorize the connection. Amazon Bedrock creates the AWS Secrets Manager secret for you. For details, see [User-managed setup (3LO)](kb-managed-box-3lo-setup.md).
   + For Client Credentials Grant (CCG) or OAuth 2.0, select the authentication method and choose an existing secret. Client Credentials Grant is for crawling content across your Box enterprise; OAuth 2.0 is for crawling content for a specific user.

1. (Optional) To enable document-level access control, select **Control document access with ACLs**. This option is available only with Client Credentials Grant authentication and cannot be changed after creation. For details, see [Document-level access controls](kb-managed-ds-box-acl.md).

1. (Optional) For OAuth 2.0 and user-managed setup crawls, enter specific file and folder URLs you want to crawl.

------
#### [ API ]

To create a Box data source, send a [CreateDataSource](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent_CreateDataSource.html) request with an Agents for Amazon Bedrock build-time endpoint. The following AWS Command Line Interface example creates a data source that uses Client Credentials Grant authentication. To use OAuth 2.0 instead, change `authType` to `OAUTH2`. With `CCG` authentication, document-level access control is enabled unless you set `aclEnabled` to `false`, as the following example does. For a description of each field, see the connector parameters reference that follows.

```
aws bedrock-agent create-data-source \
 --name "{{Box-connector}}" \
 --knowledge-base-id "{{your-knowledge-base-id}}" \
 --data-source-configuration file://box-managed-connector.json
```

The `box-managed-connector.json` file contains the following:

```json
{
    "type": "MANAGED_KNOWLEDGE_BASE_CONNECTOR",
    "managedKnowledgeBaseConnectorConfiguration": {
        "connectorParameters": {
            "type": "BOX",
            "version": "1",
            "aclEnabled": false,
            "connectionConfiguration": {
                "secretArn": "{{arn:aws:secretsmanager:us-west-2:123456789012:secret:bedrock-box-ccg-creds}}",
                "authType": "CCG"
            },
            "filterConfiguration": {
                "maxFileSizeInMegaBytes": "500"
            }
        }
    }
}
```

For an OAuth 2.0 data source, set `authType` to `OAUTH2`. You can optionally add a `dataEntityConfiguration` with `inclusionFolderIds` and `inclusionFileIds` to crawl specific folders and files:

```json
{
    "type": "BOX",
    "version": "1",
    "connectionConfiguration": {
        "secretArn": "{{arn:aws:secretsmanager:us-west-2:123456789012:secret:bedrock-box-oauth2-creds}}",
        "authType": "OAUTH2"
    },
    "dataEntityConfiguration": {
        "inclusionFolderIds": ["{{123456789}}"],
        "inclusionFileIds": ["{{987654321}}"]
    }
}
```

For user-managed setup, set `authType` to `MANAGED_OAUTH2`. The `secretArn` must be a secret that Amazon Bedrock created for you through the console sign-in flow; you cannot supply your own secret. Document-level access control is not supported, so set `aclEnabled` to `false`. You can optionally add a `dataEntityConfiguration` with `inclusionFolderIds` and `inclusionFileIds` to crawl specific folders and files:

```json
{
    "type": "BOX",
    "version": "1",
    "aclEnabled": false,
    "connectionConfiguration": {
        "secretArn": "{{arn:aws:secretsmanager:us-west-2:123456789012:secret:bedrock-managedkb-oauth/default/BOXV2/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}}",
        "authType": "MANAGED_OAUTH2"
    },
    "dataEntityConfiguration": {
        "inclusionFolderIds": ["{{123456789}}"],
        "inclusionFileIds": ["{{987654321}}"]
    }
}
```

For managed knowledge bases, `CreateDataSource` is asynchronous: the data source status transitions from `CREATING` to `AVAILABLE` when the operation completes.

------

## Connector parameters
<a name="kb-managed-config-box"></a>

The data source configuration uses the following connector parameters. To connect to Box, specify `BOX` as the connector type in `connectorParameters`. For the fields that wrap `connectorParameters` (such as `deletionProtectionConfiguration` and `mediaExtractionConfiguration`), see [Connect a data source](kb-managed-connect-ds.md).

**Set `aclEnabled` explicitly**  
If you omit `aclEnabled`, the default depends on `authType`: `CCG` defaults to `true`, and both `OAUTH2` and `MANAGED_OAUTH2` default to `false`. Because ACL configuration is permanent after the data source is created, set `aclEnabled` explicitly so the data source has the access-control behavior you intend. For details, see [Document-level access controls](kb-managed-ds-box-acl.md).


**connectionConfiguration**  

| Field | Required | Description | 
| --- | --- | --- | 
| secretArn | Yes | The ARN of the AWS Secrets Manager secret containing your Box credentials. | 
| authType | Yes | The authentication type: CCG (recommended), OAUTH2, or MANAGED\_OAUTH2. See [Authentication methods](kb-managed-ds-box.md#kb-managed-box-auth-methods). | 


**dataEntityConfiguration (OAuth 2.0 and user-managed setup only)**  

| Field | Required | Description | 
| --- | --- | --- | 
| inclusionFolderIds | No | A list of folder IDs to crawl. | 
| inclusionFileIds | No | A list of file IDs to crawl. | 


**filterConfiguration (optional)**  

| Field | Required | Description | 
| --- | --- | --- | 
| maxFileSizeInMegaBytes | No | Maximum size, in megabytes, of any single file the connector ingests. Provide as a numeric string (for example, "500"). Defaults to "500". | 


**aclEnabled (optional)**  

| Field | Required | Description | 
| --- | --- | --- | 
| aclEnabled | No | Whether to enable document-level access control. Defaults to true with CCG authentication and false with OAUTH2 or MANAGED\_OAUTH2. ACL requires CCG authentication. You cannot change this setting after you create the data source. For details, see [Document-level access controls](kb-managed-ds-box-acl.md). | 

## Change the authentication method
<a name="kb-managed-ds-box-change-auth"></a>

You can change a data source's authentication method (for example, from OAuth 2.0 to Client Credentials Grant) by updating the data source with the new `authType` and a secret that contains the matching credentials, using the [UpdateDataSource](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent_UpdateDataSource.html) operation or the AWS Management Console. If you change to `MANAGED_OAUTH2`, the secret must be one that Amazon Bedrock created for you through the console sign-in flow, so sign in to Box to create it first. The document-level access control setting is fixed when you create a data source, so to add or remove ACLs you must create a new data source.

## Next steps
<a name="kb-managed-ds-box-connect-next"></a>

After you create the data source, sync it to ingest content into your knowledge base. For details, see [Sync a data source](kb-managed-sync.md). To filter query results by user permissions, see [Document-level access controls](kb-managed-ds-box-acl.md).