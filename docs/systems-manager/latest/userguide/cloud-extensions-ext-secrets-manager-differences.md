

# Differences between the Secrets Manager extension in AWS Systems Manager Cloud Extensions and the AWS Secrets Manager Agent

Compare the Secrets Manager extension with the AWS Secrets Manager Agent before you migrate.

The following list describes the differences:
+ Settings are JSON on the profile entry, not a TOML file. The runtime owns the port, the path, the connection limits, and the logging, so there's no `http_port`, `path_prefix`, `max_conn`, or `[logging]`. There's also no `max_roles`, `validate_credentials`, or `credentials_file_path`.
+ The endpoint is `localhost:5333/secretsmanager`, not `localhost:2773`. The path route is `/secretsmanager/secretId`, and it decodes `%2F`. The extension also serves the path `/v1/secretId` on its `vault` interface. The interface is compatible with the Vault-style path of the agent and the `X-Vault-Token` header.
+ Callers authenticate with SigV4 by default. The server-side request forgery (SSRF) token check is on by default, and you can turn it off. The token comes from a setting instead of an environment variable.
+ Error types are in the `X-Amzn-Errortype` header instead of `__type` in the body.
+ A `roleArn` that the extension can't assume returns `400`, not `403`.
+ There's no limit on assumed roles.
+ There's no `/ping` route.
+ There's no `fips` build feature. The runtime handles TLS.