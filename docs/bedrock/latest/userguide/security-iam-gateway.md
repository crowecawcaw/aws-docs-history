

# Grant an application access to a Bedrock gateway

To let an application call a Amazon Bedrock model through a gateway with an `AWS_IAM` authorizer, grant `bedrock:InvokeModel` on the gateway ARN, the inference profile, and each foundation model the request can reach. If the application can list models but receives HTTP 403 when it sends a prompt, check permissions on all three resources.
+ To list models, grant `bedrock:ListGatewayModels` on the gateway ARN.
+ For streaming, also grant `bedrock:InvokeModelWithResponseStream` on the model resources.
+ For OpenAI Responses, also grant `bedrock:InvokeModel` on the caller's default project.
+ If the application authenticates with a Amazon Bedrock API key, grant `bedrock:CallWithBearerToken` on `*`.

For a caller in another AWS account, the caller's identity policy and the gateway's resource-based policy must both allow access to the gateway. See [Share a gateway with another account](gateway-iam.md#gateway-iam-cross-account).

To require applications to use a gateway, restrict direct inference on both the Amazon Bedrock Runtime and `bedrock-mantle` endpoints. For an example caller policy and the deny statements that enforce this restriction, see [Application or developer (invoker)](gateway-iam.md#gateway-iam-invoker).