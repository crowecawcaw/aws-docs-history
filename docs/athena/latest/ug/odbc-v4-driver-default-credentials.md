

# Default credentials

The driver uses the AWS SDK for C\+\+ default credentials provider chain when `AuthenticationType=Default Credentials` is selected. For information about credential providers, see [Using AWS SDK for C\+\+ credential providers](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/credproviders.html).

## Authentication type
<a name="odbc-v4-driver-default-credentials-authentication"></a>



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| AuthenticationType | Required | IAM Credentials | AuthenticationType=Default Credentials; | 

The driver also accepts `Default` as a shorter form of `Default Credentials`.