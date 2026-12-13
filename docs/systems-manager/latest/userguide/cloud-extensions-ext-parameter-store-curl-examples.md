

# Examples with curl for the Parameter Store extension in AWS Systems Manager Cloud Extensions

Use curl to read parameters through the Parameter Store extension on localhost. The following examples read the parameters `/my-app/db-host` and `/my-app/api-url`, which are `String` parameters, and `/my-app/db-password`, which is a `SecureString` parameter. Replace them with the names of your own parameters. Run the examples on the compute where the runtime runs, while the runtime serves the extension. The examples use jq to format the JSON output.

curl signs each request with the `--aws-sigv4` option. You set the headers and the JSON body of the operation yourself. First, set the following variables:

```bash
E=http://localhost:5333/parameterstore
R=us-east-1
K="$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY"
```

Set `R` to the AWS Region where the runtime runs. `K` holds the credentials that sign the requests. With runtime credentials, which are the default, use the AWS credentials of the Lambda function or the container. In Lambda, the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` environment variables hold the credentials of the function. If the profile uses an extension key, set `K` to the access key ID and the secret key of the profile instead:

```bash
K="{{extension-access-key-id}}:{{extension-secret-key}}"
```

If the authentication of the profile is `none`, leave out the `--aws-sigv4` and `--user` options.

**Get one parameter (GetParameter)**

```bash
curl -s "$E" --aws-sigv4 "aws:amz:$R:ssm" --user "$K" \
  -H "X-Amz-Target: AmazonSSM.GetParameter" \
  -H "Content-Type: application/x-amz-json-1.1" \
  -d '{"Name": "/my-app/db-host"}' | jq
```

**Get several parameters (GetParameters)**

```bash
curl -s "$E" --aws-sigv4 "aws:amz:$R:ssm" --user "$K" \
  -H "X-Amz-Target: AmazonSSM.GetParameters" \
  -H "Content-Type: application/x-amz-json-1.1" \
  -d '{"Names": ["/my-app/db-host", "/my-app/api-url"]}' | jq
```

**Read a SecureString decrypted**

```bash
curl -s "$E" --aws-sigv4 "aws:amz:$R:ssm" --user "$K" \
  -H "X-Amz-Target: AmazonSSM.GetParameter" \
  -H "Content-Type: application/x-amz-json-1.1" \
  -d '{"Name": "/my-app/db-password", "WithDecryption": true}' | jq
```

Without `"WithDecryption": true`, the extension returns the encrypted value of a SecureString.

**Read a version**

```bash
curl -s "$E" --aws-sigv4 "aws:amz:$R:ssm" --user "$K" \
  -H "X-Amz-Target: AmazonSSM.GetParameter" \
  -H "Content-Type: application/x-amz-json-1.1" \
  -d '{"Name": "/my-app/db-host:1"}' | jq
```

The response includes `"Selector": ":1"`.

**See the error headers**

To see the status and the headers of an error, add the `-i` option and leave out `jq`. The following request reads a parameter that doesn't exist:

```bash
curl -s -i "$E" --aws-sigv4 "aws:amz:$R:ssm" --user "$K" \
  -H "X-Amz-Target: AmazonSSM.GetParameter" \
  -H "Content-Type: application/x-amz-json-1.1" \
  -d '{"Name": "/my-app/does-not-exist"}'
```

The response has the status `400 Bad Request`, the header `X-Amzn-Errortype: ParameterNotFound`, and the body `{"__type":"ParameterNotFound","message":"service returned ParameterNotFound"}`.

The extension caches errors for **Cache TTL** seconds. If you read a parameter before you create it, the extension returns `ParameterNotFound` until the time to live (TTL) expires.