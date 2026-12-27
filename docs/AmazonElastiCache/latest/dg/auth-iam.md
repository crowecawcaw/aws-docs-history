

# Authenticating with IAM in ElastiCache

**Topics**
+ [Overview](#auth-iam-overview)
+ [Limitations](#auth-iam-limits)
+ [Setup](#auth-iam-setup)
+ [Connecting](#auth-iam-Connecting)

## Overview
<a name="auth-iam-overview"></a>

With IAM Authentication you can authenticate a connection to ElastiCache for Valkey or Redis OSS using AWS IAM identities, when your cache is configured to use Valkey or Redis OSS version 7 or above. This allows you to strengthen your security model and simplify many administrative security tasks. You can also use IAM Authentication to configure fine-grained access control for each individual ElastiCache cache and ElastiCache user, following least-privilege permissions principles. IAM Authentication for ElastiCache works by providing a short-lived IAM authentication token instead of a long-lived ElastiCache user password in the Valkey or Redis OSS `AUTH` or `HELLO` command. For more information about the IAM authentication token, refer to the [Signature Version 4 signing process](https://docs.aws.amazon.com/general/latest/gr/signature-version-4.html) in the the AWS General Reference Guide and the code example below. 

You can use IAM identities and their associated policies to further restrict Valkey or Redis OSS access. You can also grant access to users from their federated Identity providers directly to Valkey or Redis OSS caches.

To use AWS IAM with ElastiCache, you first need to create an ElastiCache user with authentication mode set to IAM. Then you can create or reuse an IAM identity. The IAM identity needs an associated policy to grant the `elasticache:Connect` action to the ElastiCache cache and ElastiCache user. Once configured, you can create an IAM authentication token using the AWS credentials of the IAM user or role. Finally you need to provide the short-lived IAM authentication token as a password in your Valkey or Redis OSS Client when connecting to your cache. A Valkey or Redis OSS client with support for credentials provider can auto-generate the temporary credentials automatically for each new connection. ElastiCache will perform IAM authentication for connection requests of IAM-enabled ElastiCache users and will validate the connection requests with IAM. 

## Limitations
<a name="auth-iam-limits"></a>

When using IAM authentication, the following limitations apply:
+ IAM authentication is available when using ElastiCache for Valkey 7.2 and above or Redis OSS version 7.0 and above.
+ IAM authentication requires in-transit encryption (TLS) to be enabled on your cache. For more information, see [ElastiCache in-transit encryption (TLS)](in-transit-encryption.md).
+ For IAM-enabled ElastiCache users the username and user id properties must be identical.
+ The IAM authentication token is valid for 15 minutes. If the connection is re-authenticated with an expired token, the authentication request will be rejected. For long-lived connections, we recommend using a Valkey or Redis OSS client that supports a credentials provider interface to automatically generate fresh tokens before expiry.
+ An IAM authenticated connection to ElastiCache for Valkey or Redis OSS will automatically be disconnected after 12 hours. The connection can be prolonged for 12 hours by sending an `AUTH` or `HELLO` command with a new IAM authentication token.
+ IAM re-authentication (`AUTH` or `HELLO` commands) is not supported inside `MULTI`/`EXEC` or Lua script blocks. However, you can run regular data commands inside `MULTI`/`EXEC` blocks on an IAM-authenticated connection.
+ Currently, IAM authentication supports the following global condition context keys:
  + When using IAM authentication with serverless caches with a VPC endpoint, `aws:VpcSourceIp`, `aws:SourceVpc`, `aws:SourceVpce`, `aws:CurrentTime`, `aws:EpochTime`, and `aws:ResourceTag/%s` (from associated serverless caches and users) are supported.
  + When using IAM authentication with replication groups, `aws:SourceIp` and `aws:ResourceTag/%s` (from associated replication groups and users) are supported.

  For more information about global condition context keys, see [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) in the IAM User Guide.

**Note**  
Cache names are converted to lowercase at cache creation time. Ensure authenticating code supplies the cache name in lowercase to avoid authentication errors.

## Setup
<a name="auth-iam-setup"></a>

To setup IAM authentication:

1. Create a cache

   ```
   aws elasticache create-serverless-cache \
     --serverless-cache-name cache-01  \
     --description "ElastiCache IAM auth application" \
     --engine redis
   ```

1. Create an IAM trust policy document, as shown below, for your role that allows your account to assume the new role. Save the policy to a file named *trust-policy.json*.

------
#### [ JSON ]

   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Effect": "Allow",
               "Principal": {
                   "AWS": "arn:aws:iam::{{123456789012}}:role/{{my-application-role}}"
               },
               "Action": "sts:AssumeRole"
           }
       ]
   }
   ```

**Note**  
Replace `{{my-application-role}}` with the IAM role or user that needs to connect to your cache. Use a least-privilege principal rather than the account root to limit which identities can assume this role.

------

1. Create an IAM policy document, as shown below. Save the policy to a file named *policy.json*.

------
#### [ JSON ]

****  

   ```json
   {
     "Version":"2012-10-17",		 	 	 
     "Statement": [
       {
         "Effect" : "Allow",
         "Action" : [
           "elasticache:Connect"
         ],
         "Resource" : [
           "arn:aws:elasticache:us-east-1:123456789012:serverlesscache:cache-01",
           "arn:aws:elasticache:us-east-1:123456789012:user:iam-user-01"
         ]
       }
     ]
   }
   ```

------

1. Create an IAM role.

   ```
   aws iam create-role \
   --role-name "elasticache-iam-auth-app" \
   --assume-role-policy-document file://trust-policy.json
   ```

1. Create the IAM policy.

   ```
   aws iam create-policy \
     --policy-name "elasticache-allow-all" \
     --policy-document file://policy.json
   ```

1. Attach the IAM policy to the role.

   ```
   aws iam attach-role-policy \
    --role-name "elasticache-iam-auth-app" \
    --policy-arn "arn:aws:iam::123456789012:policy/elasticache-allow-all"
   ```

1. Create a new IAM-enabled user.

   ```
   aws elasticache create-user \
     --user-name iam-user-01 \
     --user-id iam-user-01 \
     --authentication-mode Type=iam \
     --engine redis \
     --access-string "on ~* +@all"
   ```

1. Create a user group and attach the user.

   ```
   aws elasticache create-user-group \
     --user-group-id iam-user-group-01 \
     --engine redis \
     --user-ids default iam-user-01
   
   aws elasticache modify-serverless-cache \
     --serverless-cache-name cache-01  \
     --user-group-id iam-user-group-01
   ```

**Note**  
Caches with a public endpoint require a user group where all users use IAM authentication. ElastiCache provides a default user (`default.iam-user`) and user group (`default.iam-user-group`) that you can use to get started.

## Connecting
<a name="auth-iam-Connecting"></a>

### Connecting with GLIDE
<a name="auth-iam-glide"></a>

GLIDE 2.2 and later include built-in IAM authentication support. You configure your AWS credentials, and GLIDE handles token generation, caching, and refresh automatically. For installation instructions, see the [GLIDE documentation](https://glide.valkey.io) on the GLIDE website.

**Python**

```python
from glide import (
    GlideClusterClient, GlideClusterClientConfiguration, NodeAddress,
    ServerCredentials, IamAuthConfig, ServiceType,
)

config = GlideClusterClientConfiguration(
    addresses=[NodeAddress("my-cache-x2e9hv.serverless.use1.cache.amazonaws.com", 6379)],
    credentials=ServerCredentials(
        username="my-iam-user",
        iam_config=IamAuthConfig(
            cluster_name="my-cache",
            service=ServiceType.ELASTICACHE,
            region="us-east-1",
        ),
    ),
    use_tls=True,
)

client = await GlideClusterClient.create(config)
await client.set("key", "value")
result = await client.get("key")
print(result)  # b"value"
```

**Java**

```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.IamAuthConfig;
import glide.api.models.configuration.ServiceType;
import glide.api.models.configuration.ServerCredentials;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.NodeAddress;

import java.util.List;
import java.util.Collections;

List<NodeAddress> nodes = Collections.singletonList(
    NodeAddress.builder()
        .host("my-cache-x2e9hv.serverless.use1.cache.amazonaws.com")
        .port(6379)
        .build()
);

IamAuthConfig iamConfig = IamAuthConfig.builder()
    .clusterName("my-cache")
    .service(ServiceType.ELASTICACHE)
    .region("us-east-1")
    .build();

GlideClusterClientConfiguration config = GlideClusterClientConfiguration.builder()
    .addresses(nodes)
    .credentials(ServerCredentials.builder()
        .username("my-iam-user")
        .iamConfig(iamConfig)
        .build())
    .useTLS(true)
    .build();

GlideClusterClient client = GlideClusterClient.createClient(config).get();
client.set("key", "value").get();
String result = client.get("key").get();
System.out.println(result);  // "value"
```

### Connecting with the Developer Toolkit for ElastiCache
<a name="auth-iam-toolkit"></a>

The Developer Toolkit for ElastiCache (`developer-toolkit-elasticache`) is a standalone Python library and CLI that generates IAM authentication tokens. Use it with a Python Valkey or Redis OSS client library, such as valkey-py.

```bash
pip install developer-toolkit-elasticache
```

**Python with valkey-py**

```python
import valkey
from valkey.credentials import CredentialProvider
from developer_toolkit_elasticache import ElastiCacheIAMAuthTokenProvider

class ElastiCacheCredentialProvider(CredentialProvider):
    def __init__(self, auth):
        self._auth = auth
    def get_credentials(self):
        return self._auth.user_id, self._auth.get_token()

auth = ElastiCacheIAMAuthTokenProvider(
    serverless_cache_name="my-cache",
    user_id="my-iam-user",
    region="us-east-1",
)

# For a node-based cluster, use replication_group_id instead:
# auth = ElastiCacheIAMAuthTokenProvider(
#     replication_group_id="my-cluster",
#     user_id="my-iam-user",
#     region="us-east-1",
# )

client = valkey.ValkeyCluster(
    host="my-cache-x2e9hv.serverless.use1.cache.amazonaws.com",
    port=6379,
    ssl=True,
    credential_provider=ElastiCacheCredentialProvider(auth),
)

client.set("key", "value")
result = client.get("key")
print(result)  # b"value"
```

The Developer Toolkit does not automatically refresh tokens. IAM authentication tokens are valid for 15 minutes, so your application must generate a new token before the current token expires.

**CLI with the Developer Toolkit**

To generate a token from the command line:

```bash
developer-toolkit-elasticache generate_iam_auth_token \
    --serverless-cache-name my-cache \
    --user-id my-iam-user \
    --region us-east-1
```

To connect with valkey-cli or redis-cli, set the authentication environment variable and connect:

```bash
export VALKEYCLI_AUTH=$(developer-toolkit-elasticache generate_iam_auth_token \
    --serverless-cache-name my-cache \
    --user-id my-iam-user \
    --region us-east-1)

valkey-cli -c -h my-cache-x2e9hv.serverless.use1.cache.amazonaws.com \
    -p 6379 \
    --tls \
    --user my-iam-user
```

`VALKEYCLI_AUTH` requires valkey-cli 9.0 or later. For redis-cli, use `REDISCLI_AUTH` instead of `VALKEYCLI_AUTH`.

For source code and additional examples, see the [Developer Toolkit for ElastiCache](https://github.com/aws/developer-toolkit-elasticache) repository on GitHub.

### Connect with token as password
<a name="auth-iam-manual-sigv4"></a>

Use this approach when your client library doesn't generate IAM authentication tokens. You generate the token yourself and provide it as the password when you connect. The token is an AWS SigV4 presigned request with the scheme removed. For more information, see [AWS SigV4 presigned request](https://docs.aws.amazon.com/general/latest/gr/sigv4-signed-request-examples.html).

To build the token, presign a request with the following properties:
+ The request is `GET http://{{cache-name}}/`. Here, {{cache-name}} is the replication group ID or serverless cache name in lowercase.
+ The query string contains `Action=connect` and `User={{user-id}}`. Here, {{user-id}} is the ID of the IAM-enabled ElastiCache user. For a serverless cache, the query string also contains `ResourceType=ServerlessCache`. Don't add this parameter for a replication group, because ElastiCache rejects the token.
+ The request is signed with SigV4, with the signature in the query string. The signature uses the service name `elasticache`, the AWS Region of the cache, and an expiration of 900 seconds or less. Only the `host` header is signed.

The token is the signed URL without the `http://` prefix. It has the following format:

```
{{cache-name}}/?Action=connect&User={{user-id}}&ResourceType=ServerlessCache&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential={{...}}&X-Amz-Date={{...}}&X-Amz-Expires=900&X-Amz-SignedHeaders=host&X-Amz-Security-Token={{...}}&X-Amz-Signature={{...}}
```

To connect, send the token as the password in the `AUTH` or `HELLO` command. The username must match the `User` value in the token. The query parameters can appear in a different order, and `X-Amz-Security-Token` appears only when you sign with temporary credentials.

The following sections show how to generate and use the token with Java and with Python.

The Java examples in this topic use the AWS SDK for Java 2.x, Lettuce, and Guava. Add the following Maven dependencies to your project:
+ `software.amazon.awssdk:auth` and `software.amazon.awssdk:http-auth-aws`
+ `io.lettuce:lettuce-core`
+ `com.google.guava:guava` (used only by the credentials provider example)

The following example generates a token and uses it as the password.

```java
import io.lettuce.core.RedisClient;
import io.lettuce.core.RedisURI;
import io.lettuce.core.api.StatefulRedisConnection;
import software.amazon.awssdk.auth.credentials.AwsCredentialsProvider;
import software.amazon.awssdk.auth.credentials.DefaultCredentialsProvider;

String userId = "{{insert user id}}";
String cacheName = "{{insert cache name}}";
boolean isServerless = {{true}};
String region = "{{insert region}}";
String host = "{{insert cache endpoint}}";
int port = 6379;
boolean ssl = true;

// Create a default AWS credentials provider.
// It looks for AWS credentials in the default credential provider chain.
AwsCredentialsProvider awsCredentialsProvider = DefaultCredentialsProvider.create();

// Create an IAM authentication token request and sign it with the AWS credentials.
// The pre-signed request URL is the IAM authentication token.
IAMAuthTokenRequest iamAuthTokenRequest = new IAMAuthTokenRequest(userId, cacheName, region, isServerless);
String iamAuthToken = iamAuthTokenRequest.toSignedRequestUri(awsCredentialsProvider.resolveCredentials());

// Construct the connection URI with the IAM authentication token as the password
RedisURI redisURI = RedisURI.builder()
    .withHost(host)
    .withPort(port)
    .withSsl(ssl)
    .withAuthentication(userId, iamAuthToken)
    .build();

// Create a new Lettuce client
RedisClient client = RedisClient.create(redisURI);
StatefulRedisConnection<String, String> connection = client.connect();
```

Below is the definition for `IAMAuthTokenRequest`.

```java
import java.net.URI;
import java.time.Duration;
import software.amazon.awssdk.auth.credentials.AwsCredentials;
import software.amazon.awssdk.http.SdkHttpMethod;
import software.amazon.awssdk.http.SdkHttpRequest;
import software.amazon.awssdk.http.auth.aws.signer.AwsV4FamilyHttpSigner;
import software.amazon.awssdk.http.auth.aws.signer.AwsV4HttpSigner;
import software.amazon.awssdk.http.auth.spi.signer.SignedRequest;

public class IAMAuthTokenRequest {
    private static final SdkHttpMethod REQUEST_METHOD = SdkHttpMethod.GET;
    private static final String REQUEST_PROTOCOL = "http://";
    private static final String PARAM_ACTION = "Action";
    private static final String PARAM_USER = "User";
    private static final String PARAM_RESOURCE_TYPE = "ResourceType";
    private static final String RESOURCE_TYPE_SERVERLESS_CACHE = "ServerlessCache";
    private static final String ACTION_NAME = "connect";
    private static final String SERVICE_NAME = "elasticache";
    private static final Duration TOKEN_EXPIRY_DURATION = Duration.ofSeconds(900);

    private final String userId;
    private final String cacheName;
    private final String region;
    private final boolean isServerless;

    public IAMAuthTokenRequest(String userId, String cacheName, String region, boolean isServerless) {
        this.userId = userId;
        this.cacheName = cacheName;
        this.region = region;
        this.isServerless = isServerless;
    }

    public String toSignedRequestUri(AwsCredentials credentials) {
        SdkHttpRequest request = getSignableRequest();
        SdkHttpRequest signedRequest = sign(request, credentials);
        return signedRequest.getUri().toString().replace(REQUEST_PROTOCOL, "");
    }

    private SdkHttpRequest getSignableRequest() {
        SdkHttpRequest.Builder builder = SdkHttpRequest.builder()
            .method(REQUEST_METHOD)
            .uri(getRequestUri())
            .appendRawQueryParameter(PARAM_ACTION, ACTION_NAME)
            .appendRawQueryParameter(PARAM_USER, userId);
        if (isServerless) {
            builder.appendRawQueryParameter(PARAM_RESOURCE_TYPE, RESOURCE_TYPE_SERVERLESS_CACHE);
        }
        return builder.build();
    }

    private URI getRequestUri() {
        return URI.create(String.format("%s%s/", REQUEST_PROTOCOL, cacheName));
    }

    private SdkHttpRequest sign(SdkHttpRequest request, AwsCredentials credentials) {
        AwsV4HttpSigner signer = AwsV4HttpSigner.create();
        SignedRequest signedRequest = signer.sign(r -> r.identity(credentials)
            .request(request)
            .putProperty(AwsV4HttpSigner.SERVICE_SIGNING_NAME, SERVICE_NAME)
            .putProperty(AwsV4HttpSigner.REGION_NAME, region)
            .putProperty(AwsV4HttpSigner.AUTH_LOCATION, AwsV4FamilyHttpSigner.AuthLocation.QUERY_STRING)
            .putProperty(AwsV4HttpSigner.EXPIRATION_DURATION, TOKEN_EXPIRY_DURATION));
        return signedRequest.request();
    }
}
```

### Connect with credentials provider
<a name="auth-iam-credentials-provider"></a>

The code below shows how to authenticate with ElastiCache using the IAM authentication credentials provider.

```java
import io.lettuce.core.RedisClient;
import io.lettuce.core.RedisCredentialsProvider;
import io.lettuce.core.RedisURI;
import io.lettuce.core.api.StatefulRedisConnection;
import software.amazon.awssdk.auth.credentials.AwsCredentialsProvider;
import software.amazon.awssdk.auth.credentials.DefaultCredentialsProvider;

String userId = "{{insert user id}}";
String cacheName = "{{insert cache name}}";
boolean isServerless = {{true}};
String region = "{{insert region}}";
String host = "{{insert cache endpoint}}";
int port = 6379;
boolean ssl = true;

// Create a default AWS credentials provider.
// It looks for AWS credentials in the default credential provider chain.
AwsCredentialsProvider awsCredentialsProvider = DefaultCredentialsProvider.create();

// Create an IAM authentication token request. Once this request is signed it can be used as an
// IAM authentication token for ElastiCache.
IAMAuthTokenRequest iamAuthTokenRequest = new IAMAuthTokenRequest(userId, cacheName, region, isServerless);

// Create a credentials provider that generates IAM authentication tokens.
RedisCredentialsProvider redisCredentialsProvider = new RedisIAMAuthCredentialsProvider(
    userId, iamAuthTokenRequest, awsCredentialsProvider);
    
// Construct the connection URI with the IAM authentication credentials provider
RedisURI redisURI = RedisURI.builder()
    .withHost(host)
    .withPort(port)
    .withSsl(ssl)
    .withAuthentication(redisCredentialsProvider)
    .build();

// Create a new Lettuce client
RedisClient client = RedisClient.create(redisURI);
StatefulRedisConnection<String, String> connection = client.connect();
```

The following example shows a Lettuce credentials provider that wraps the `IAMAuthTokenRequest` class. The provider generates a new token when needed. It reuses each token for 10 minutes, which is less than the 15-minute token expiration.

```java
import com.google.common.base.Suppliers;
import io.lettuce.core.RedisCredentials;
import io.lettuce.core.RedisCredentialsProvider;
import java.time.Duration;
import java.util.function.Supplier;
import reactor.core.publisher.Mono;
import software.amazon.awssdk.auth.credentials.AwsCredentialsProvider;

public class RedisIAMAuthCredentialsProvider implements RedisCredentialsProvider {
    // Reuse a token for up to 10 minutes, before its 15-minute expiry.
    private static final Duration TOKEN_CACHE_DURATION = Duration.ofMinutes(10);

    private final AwsCredentialsProvider awsCredentialsProvider;
    private final String userId;
    private final IAMAuthTokenRequest iamAuthTokenRequest;
    private final Supplier<String> iamAuthTokenSupplier;

    public RedisIAMAuthCredentialsProvider(String userId,
        IAMAuthTokenRequest iamAuthTokenRequest,
        AwsCredentialsProvider awsCredentialsProvider) {
        this.userId = userId;
        this.awsCredentialsProvider = awsCredentialsProvider;
        this.iamAuthTokenRequest = iamAuthTokenRequest;
        this.iamAuthTokenSupplier = Suppliers.memoizeWithExpiration(this::getIamAuthToken, TOKEN_CACHE_DURATION);
    }

    @Override
    public Mono<RedisCredentials> resolveCredentials() {
        return Mono.fromSupplier(() -> RedisCredentials.just(userId, iamAuthTokenSupplier.get()));
    }

    private String getIamAuthToken() {
        return iamAuthTokenRequest.toSignedRequestUri(awsCredentialsProvider.resolveCredentials());
    }
}
```

### Connect with Python and botocore
<a name="auth-iam-python-botocore"></a>

The following Python example generates the token with botocore and connects with valkey-py. The example requires Python 3.9 or later. To install the dependencies, run the following command.

```bash
pip install botocore valkey
```

The `ElastiCacheIAMProvider` class is a valkey-py credentials provider. The client calls `get_credentials` for each new connection, so each connection gets a new token.

```python
from urllib.parse import urlencode

import botocore.session
import valkey
from botocore.auth import SigV4QueryAuth
from botocore.awsrequest import AWSRequest
from valkey.credentials import CredentialProvider

TOKEN_EXPIRY_SECONDS = 900


class ElastiCacheIAMProvider(CredentialProvider):
    def __init__(self, user_id, cache_name, region, is_serverless=False):
        self.user_id = user_id
        self.cache_name = cache_name
        self.region = region
        self.is_serverless = is_serverless
        self.session = botocore.session.get_session()

    def get_token(self):
        query = {"Action": "connect", "User": self.user_id}
        if self.is_serverless:
            query["ResourceType"] = "ServerlessCache"
        url = f"http://{self.cache_name}/?{urlencode(query)}"
        request = AWSRequest(method="GET", url=url)
        credentials = self.session.get_credentials().get_frozen_credentials()
        SigV4QueryAuth(credentials, "elasticache", self.region, expires=TOKEN_EXPIRY_SECONDS).add_auth(request)
        return request.url.removeprefix("http://")

    def get_credentials(self):
        return self.user_id, self.get_token()


# Serverless cache: use the cluster client
provider = ElastiCacheIAMProvider(
    user_id="{{my-iam-user}}",
    cache_name="{{my-cache}}",
    region="{{us-east-1}}",
    is_serverless=True,
)
client = valkey.ValkeyCluster(
    host="{{my-cache-x2e9hv.serverless.use1.cache.amazonaws.com}}",
    port=6379,
    ssl=True,
    credential_provider=provider,
)

# Replication group with cluster mode disabled: set is_serverless=False,
# use the replication group ID as cache_name, and connect with valkey.Valkey
# to the primary endpoint.

client.set("key", "value")
print(client.get("key"))  # b"value"
```

In the example, replace {{my-iam-user}} with your IAM-enabled user ID and {{my-cache}} with your cache name. Replace {{us-east-1}} with the Region of your cache, and the host with your cache endpoint.

To use redis-py instead, install `redis`, subclass `redis.credentials.CredentialProvider`, and create a `redis.RedisCluster` or `redis.Redis` client.