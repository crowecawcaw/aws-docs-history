

# Connecting to Amazon Neptune databases using IAM authentication with Gremlin Python

## Overview
<a name="gremlin-python-iam-auth-overview"></a>

 This guide demonstrates how to connect to an Amazon Neptune database with IAM authentication enabled using the Gremlin Python driver, with Signature Version 4 authentication and the AWS SDK for Python (Boto3). 

## Prerequisites
<a name="gremlin-python-iam-auth-prereqs"></a>
+ An Amazon Neptune cluster with IAM authentication enabled.
+ Python 3.10 or later. The `gremlinpython` library aligned with TinkerPop 3.8.x requires this version.
+ The `gremlinpython` and `boto3` packages. To install them, run the following command:

  ```bash
  pip install 'gremlinpython==3.8.*' boto3
  ```
+ AWS credentials configured (via environment variables, shared credentials file, or IAM role).

## Create a basic connection
<a name="gremlin-python-iam-auth-basic-connection"></a>

 Use the following code example as guidance on how to establish basic connection with IAM authentication using the Gremlin Python driver. 

Before you run the example, make the following changes:
+ Replace {{your-cluster-endpoint}} with your full cluster endpoint, such as `my-cluster.cluster-abcdefghijkl.us-east-2.neptune.amazonaws.com`.
+ If your cluster doesn't use port 8182, replace `8182` in `conn_string` with your cluster's port.
+ Set the signing Region to the Region of your cluster. The code reads the Region from your AWS config profile or the `AWS_DEFAULT_REGION` environment variable, and uses `us-east-1` if neither is set. The code doesn't use the `AWS_REGION` environment variable. If the Region doesn't match your cluster, the connection fails with `HTTP Error code 403 - Forbidden`.

```python
from boto3 import Session
from botocore.auth import SigV4Auth
from botocore.awsrequest import AWSRequest

from gremlin_python.process.anonymous_traversal import traversal
from gremlin_python.driver.driver_remote_connection import DriverRemoteConnection

def main():
    endpoint = '{{your-cluster-endpoint}}'
    conn_string = 'wss://' + endpoint + ':8182/gremlin'
    default_region = 'us-east-1'
    service = 'neptune-db'

    credentials = Session().get_credentials()
    if credentials is None:
        raise Exception("No AWS credentials found")
    creds = credentials.get_frozen_credentials()
    # region set inside config profile or via AWS_DEFAULT_REGION environment variable will be loaded
    region = Session().region_name if Session().region_name else default_region

    request = AWSRequest(method='GET', url=conn_string, data=None)
    SigV4Auth(creds, service, region).add_auth(request)

    rc = DriverRemoteConnection(conn_string, 'g', headers=request.headers.items())
    g = traversal().with_remote(rc)

    # simple query to verify connection
    count = g.V().count().next()
    print('Vertex count: ' + str(count))

    # cleanup
    rc.close()

if __name__ == "__main__":
    main()
```