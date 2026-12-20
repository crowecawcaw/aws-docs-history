

# Configure

Suppose you want two applications to call Claude through an alias named `claude-fast`. One gateway policy can give both applications that name while setting different access rules and spending limits for each caller.

1. **Identify the caller.** Choose the credential your applications send and map caller attributes to labels. For example, map `aws:PrincipalArn` to `caller_id` to distinguish applications that use different IAM roles.

1. **Define the alias and its targets.** Map `claude-fast` to the model and declare the providers that can serve it. Use target filtering if a caller should have access to only some targets. For a Amazon Bedrock provider, check that the caller can use the model's inference profile in the provider's geography. This also applies to a backup provider.

1. **Decide how to handle failure.** To retry a transient failure on the same provider, configure retries on that provider. To send a failed request to the same model on a backup provider, configure a failover routing rule. Both behaviors are off by default.

Validate the policy with `CreateGatewayPolicyVersion` and `dryRun`. A dry run can return HTTP 202 with validation errors, so inspect `errors` and `warnings`. After resolving errors, create the version, wait for `READY`, and activate it. Send a request as each application to verify its access to the alias. If you need to roll back, activate the previous version.

**Topics**
+ [How gateway policies work](gateway-policies.md)
+ [Control model access](gateway-model-access.md)
+ [Route requests through a gateway](gateway-routing.md)
+ [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md)