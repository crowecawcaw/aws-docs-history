

# Deployment via AWS CloudFormation

You deploy the AWS for SAP Model Context Protocol (MCP) Server onto Amazon Bedrock AgentCore Runtime by using an AWS CloudFormation template. The template creates all required resources for you, including the AgentCore runtime, Identity and Access Management (IAM) roles, and networking configuration.

Before you begin, ensure you have completed the necessary setup detailed in the [Getting Started](getting-started.md) section.

## Summary of prerequisites
<a name="summary-of-prerequisites"></a>
+  **IAM Roles** with sufficient privileges to create CloudFormation stacks and the resources defined within the stack.
+  **VPC** with private subnets and security groups already configured in your target AWS Region.
+  **Network connectivity** from selected subnets to your SAP system (via Direct Connect, VPN, or internal routing).
+  ** AWS Secrets Manager secret** containing SAP or OAuth credentials.
+  **Private IdP** if your VPC-hosted SAP system (Application Server/Gateway) is used as an IdP, you must choose an Amazon VPC Lattice connectivity mode (managed or self-managed). For self-managed mode, pre-create a VPC Lattice resource configuration before deployment. For more information, see [Connect to private identity providers](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-private-idp.html).

## Deployment Steps
<a name="deployment-steps"></a>

### Step 1: Launch the CloudFormation stack
<a name="step-1-launch"></a>

1. Sign in to the {aws-management-console}.

1. Navigate to **CloudFormation** → **Stacks** → **Create stack** → **With new resources (standard)**.

1. Under **Specify template**, select **Amazon S3 URL** and enter:

   ```text
   https://awsforsap-mcp-server-setup-{region}.s3.{region}.amazonaws.com/cfn-launch-template/latest/AwsForSapMcpServerStack.template.json
   ```

   Example:

   ```text
   https://awsforsap-mcp-server-setup-us-east-1.s3.us-east-1.amazonaws.com/cfn-launch-template/latest/AwsForSapMcpServerStack.template.json
   ```

1. Choose **Next**.

### Step 2: Specify stack details
<a name="step-2-stack-details"></a>

Provide a **Stack name** following these rules:
+ Must start with a letter (a–z, A–Z).
+ Can contain letters, numbers, and hyphens only.
+ Maximum 128 characters.

Example: `aws-for-sap-mcp-server` 

### Step 3: Configure Parameters
<a name="step-3-parameters"></a>

 **General configuration** 


| Parameter | Parameter Label | Description | Example | 
| --- | --- | --- | --- | 
|  `UniqueId`  | Unique Identifier | Short unique identifier for stack resources. Max 8 characters, lowercase alphanumeric. Used to namespace all resources within the stack. |  `mcp01`  | 

 **SAP system configuration** 


| Parameter | Parameter Label | Description | Example | 
| --- | --- | --- | --- | 
|  `SapSystemType`  | SAP System Type | The SAP system that the MCP Server connects to. Valid values: `S4HANA`, `ECC`, `SUCCESSFACTORS`. Default: `S4HANA`. |  `SUCCESSFACTORS`  | 
|  `SapBaseUrl`  | SAP Base OData Endpoint | The URL structure must match the default value in the following format. Use the OData path only if you want to use the SAP standard catalog for discovery. For more information, see [Service discovery configuration](#deploy-service-discovery). |  `https://<your-domain>/sap/opu/odata/sap/`  | 
|  `SapClientNumber`  | SAP Client Number | The client ID of the SAP system. `default` uses the default client associated with the SAP system; we recommend explicitly specifying the client number. Not applicable to `SUCCESSFACTORS`. |  `default`  | 
|  `McpServerODataVersion`  | OData Version | OData version to use against the SAP standard catalog. `V2` (default) or `V4`. Ignored if `McpServerUseSapCatalog` is set to `false`. See [Service discovery configuration](#deploy-service-discovery) for prefix-filter requirements. |  `V2`  | 

 **Outbound authentication configuration** 

The MCP Server supports the following authentication flows for connecting to SAP. Choose the one that matches your SAP system setup.


| Parameter | Parameter Label | Description | BASIC | M2M | USER\_FEDERATION | ON\_BEHALF\_OF\_TOKEN\_EXCHANGE | 
| --- | --- | --- | --- | --- | --- | --- | 
|  `AuthFlow`  | Authentication Flow | Authentication flow to use: `BASIC`, `M2M`, `USER_FEDERATION`, or `ON_BEHALF_OF_TOKEN_EXCHANGE`. | ✓ | ✓ | ✓ | ✓ | 
|  `SapCredentialsSecret`  | Auth Credentials Secret Name |  AWS Secrets Manager secret name containing SAP credentials (BASIC) or OAuth client credentials. | Required | Required | Required | Required | 
|  `SapAuthorizeUrl`  | Authorization Endpoint | OAuth2 authorization URL. | — | Required | Required | Required for Okta and PingOne | 
|  `SapTokenUrl`  | Token Endpoint | OAuth2 token URL. | — | Required | Required | Required for Okta and PingOne | 
|  `OauthScopes`  | Scope(s) | OAuth scopes for SAP access. | — | Required | Required | Required | 
|  `OboAudience`  | On-Behalf-Of Audience | The audience to request in the on-behalf-of token exchange, such as `api://sap-api`. Okta or PingOne on-behalf-of only; otherwise leave as `None`. | — | — | — | Required for Okta and PingOne | 
|  `AppCallbackEndpoint`  | Application Callback Endpoint | Client application callback URL. | — | — | Required | — | 

 **Inbound Authentication Configuration** 


| Parameter | Parameter Label | Description | Notes | 
| --- | --- | --- | --- | 
|  `InboundAuthProvider`  | Inbound Authentication Provider | Identity provider for validating incoming requests to the MCP Server. | Allowed values: `Cognito`, `EntraId`, `Okta`, `PingOne`. Default: `Cognito`  | 
|  `DiscoveryUrl`  | Discovery Url | URL to fetch authorization server metadata for JWT validation. | Required for an external IdP; not needed for Cognito | 
|  `AllowedAudiences`  | Allowed Audiences | Audience values validated in incoming JWT tokens. | Required for an external IdP; not needed for Cognito | 

**Note**  
 `DiscoveryUrl` and `AllowedAudiences` are only required when using an external identity provider. Leave these fields empty if using Cognito.

 **MCP Server configuration** 


| Parameter | Parameter Label | Description | Allowed Values | Default | 
| --- | --- | --- | --- | --- | 
|  `McpServerLogLevel`  | MCP Server Log Level | Server log level. |  `DEBUG`, `INFO`, `WARNING`, `ERROR`  |  `INFO`  | 

 **MCP Server permissions** 

Control which operations the MCP Server is permitted to perform against your SAP system. Start with the minimum permissions required.


| Parameter | Parameter Label | Default | Dependency | 
| --- | --- | --- | --- | 
|  `McpServerReadEnabled`  | Enable Read Access |  `TRUE`  | — | 
|  `McpServerWriteEnabled`  | Enable Write Access |  `FALSE`  | — | 
|  `McpServerCreateEnabled`  | Enable Create Access |  `FALSE`  | Requires `McpServerWriteEnabled=true`  | 
|  `McpServerUpdateEnabled`  | Enable Update Access |  `FALSE`  | Requires `McpServerWriteEnabled=true`  | 
|  `McpServerDeleteEnabled`  | Enable Delete Access |  `FALSE`  | Requires `McpServerWriteEnabled=true`  | 
|  `McpServerFunctionImportEnabled`  | Enable Function Import |  `FALSE`  | — | 

**Note**  
 `McpServerCreateEnabled`, `McpServerUpdateEnabled`, and `McpServerDeleteEnabled` have no effect unless `McpServerWriteEnabled` is set to `true`.

<a name="deploy-service-discovery"></a> **Service discovery configuration** 


| Parameter | Parameter Label | Description | Default | 
| --- | --- | --- | --- | 
|  `McpServerUseSapCatalog`  | Use SAP Catalog | Whether to fetch the service catalog from SAP. If `false`, uses only the custom catalog (`McpServerCustomCatalogBucketUri` is then required). |  `true`  | 
|  `McpServerCustomCatalogODataVersion`  | Custom Catalog OData Version | OData version for the custom catalog: `V2`, `V4`, or `MIXED` (custom catalog contains both V2 and V4 services). Ignored if a custom catalog is not being used. See [Custom catalog configuration](configuration-reference.md#custom-catalog-config) for `catalog.json` details. |  `V2`  | 
|  `McpServerCustomCatalogBucketUri`  | Custom Catalog S3 Bucket URI | S3 URI of a bucket containing a `catalog.json` describing custom services (for example, `s3://awsforsap-mcp-server-mycatalog`). Bucket name must start with `awsforsap-mcp-server-`. `McpServerCustomCatalogODataVersion` declares the protocol shape of the services in this catalog. Leave as `None` if you rely only on the SAP standard catalog. |  `None`  | 
|  `McpServerServiceHintsS3Uri`  | Service Hints S3 Bucket URI | S3 bucket URL for the MCP Server to access custom Service Hints (for example, `s3://awsforsap-mcp-server-*/path`). Leave as `None` if not used. |  `None`  | 
|  `McpServerAllowedServicePrefixes`  | Allowed Service Prefixes | Comma-separated list of service prefixes for allowlisting (for example, `API_`, `ZUI_`). Use `*` to allow all services. Leave as `None` to use the MCP Server default. Works on V2 or V4. If `McpServerODataVersion` is `V4`, you must set this or `McpServerAllowedGroupPrefixes`. Mutually exclusive with `McpServerAllowedGroupPrefixes`. |  `None`  | 
|  `McpServerAllowedGroupPrefixes`  | Allowed Group Prefixes | Comma-separated list of group prefixes for allowlisting (for example, `UI_`, `API_`). Leave as `None` to use the MCP Server default. Requires `McpServerODataVersion=V4`. Mutually exclusive with `McpServerAllowedServicePrefixes`. |  `None`  | 

**Note**  
When `SapSystemType=SUCCESSFACTORS`, the SAP standard catalog is not supported. You must set `McpServerUseSapCatalog=false` and provide a custom catalog through `McpServerCustomCatalogBucketUri`. See [Custom catalog configuration](configuration-reference.md#custom-catalog-config) for `catalog.json` details.

 **Network configuration** 


| Parameter | Parameter Label | Description | 
| --- | --- | --- | 
|  `McpServerVpcSecurityGroup`  | VPC Security Groups | Comma-separated list of VPC security group IDs. The security group must allow outbound traffic to your SAP system on the `SapBaseUrl` port. If traffic is routed through a load balancer (ALB/NLB), allow traffic on the associated listener port instead. | 
|  `McpServerNetworkSubnets`  | VPC Subnets | Comma-separated list of private subnet IDs where AgentCore launches its ENIs. These subnets must have network connectivity to the SAP system. | 

 **Subnet selection guidance:** 
+ The subnets for the AWS for SAP MCP Server must use an Availability Zone that is supported by AgentCore. See [AgentCore supported Availability Zones](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-vpc.html#agentcore-supported-azs).
+ If your SAP system runs in a multi-AZ high-availability setup, ensure the network route from the selected subnets to the SAP virtual IP always resolves to the active system.
+ If traffic is routed through an Elastic Load Balancer (ALB/NLB), ensure the subnets can reach the ELB’s resolved IPs.

### Step 4: Configure stack options
<a name="step-4-stack-options"></a>

On the **Configure stack options** page you can optionally add tags, set IAM permissions, and configure stack failure behavior. For most deployments, the defaults are sufficient.

Choose **Next**.

### Step 5: Review and Deploy
<a name="step-5-review"></a>

1. Review all parameters on the summary page.

1. If prompted, acknowledge the IAM capabilities checkbox: **"I acknowledge that AWS CloudFormation might create IAM resources"**.

1. Choose **Submit**.

### Step 6: Monitor Deployment
<a name="step-6-monitor"></a>

1. Navigate to **CloudFormation** → **Stacks** and select your stack.

1. Open the **Events** tab to monitor progress.

1. When the status shows `CREATE_COMPLETE`, the MCP Server is deployed and ready.

**Note**  
If the stack reaches `ROLLBACK_COMPLETE`, check the Events tab for the root cause error, correct the parameter values, and redeploy.

## Example: Basic Authentication Deployment (SAP SuccessFactors)
<a name="deploy-basic-auth"></a>

The MCP Server connects to SAP SuccessFactors with Basic Authentication only. The following command deploys the AWS for SAP MCP Server against SuccessFactors. SuccessFactors does not use `SapClientNumber`, and the SAP standard catalog is not supported, so `McpServerUseSapCatalog` must be `false` and a custom catalog must be supplied through `McpServerCustomCatalogBucketUri`. Replace the placeholder values with your actual configuration:

```bash
aws cloudformation create-stack \
  --stack-name <your-stack-name> \
  --template-url https://awsforsap-mcp-server-setup-<region>.s3.<region>.amazonaws.com/cfn-launch-template/latest/AwsForSapMcpServerStack.template.json \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=UniqueId,ParameterValue=<your-unique-id> \
    ParameterKey=SapSystemType,ParameterValue=SUCCESSFACTORS \
    ParameterKey=SapBaseUrl,ParameterValue=<your-successfactors-base-url> \
    ParameterKey=AuthFlow,ParameterValue=BASIC \
    ParameterKey=SapCredentialsSecret,ParameterValue=<your-secret-name> \
    ParameterKey=McpServerLogLevel,ParameterValue=INFO \
    ParameterKey=McpServerReadEnabled,ParameterValue=true \
    ParameterKey=McpServerWriteEnabled,ParameterValue=false \
    ParameterKey=McpServerCreateEnabled,ParameterValue=false \
    ParameterKey=McpServerUpdateEnabled,ParameterValue=false \
    ParameterKey=McpServerDeleteEnabled,ParameterValue=false \
    ParameterKey=McpServerUseSapCatalog,ParameterValue=false \
    ParameterKey=McpServerCustomCatalogBucketUri,ParameterValue=s3://awsforsap-mcp-server-<your-catalog-bucket> \
    ParameterKey=McpServerCustomCatalogODataVersion,ParameterValue=V2 \
    ParameterKey=McpServerVpcSecurityGroup,ParameterValue="sg-1234567" \
    ParameterKey=McpServerNetworkSubnets,ParameterValue="subnet-1234567"
```

**Note**  
For Basic Authentication with Cognito as the inbound provider, `DiscoveryUrl` and `AllowedAudiences` are not required.

## Example: Machine-to-Machine (M2M) Authentication Deployment
<a name="deploy-m2m-auth"></a>

For machine-to-machine OAuth authentication, include the additional OAuth parameters:

```bash
aws cloudformation create-stack \
  --stack-name <your-stack-name> \
  --template-url https://awsforsap-mcp-server-setup-<region>.s3.<region>.amazonaws.com/cfn-launch-template/latest/AwsForSapMcpServerStack.template.json \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=UniqueId,ParameterValue=<your-unique-id> \
    ParameterKey=SapBaseUrl,ParameterValue=<your-sap-base-url> \
    ParameterKey=SapSystemType,ParameterValue=S4HANA \
    ParameterKey=SapClientNumber,ParameterValue=<your-client-number> \
    ParameterKey=InboundAuthProvider,ParameterValue=<your-idp-provider> \
    ParameterKey=DiscoveryUrl,ParameterValue=<your-discovery-url> \
    ParameterKey=AllowedAudiences,ParameterValue=<your-allowed-audiences> \
    ParameterKey=AuthFlow,ParameterValue=M2M \
    ParameterKey=SapCredentialsSecret,ParameterValue=<your-secret-name> \
    ParameterKey=SapAuthorizeUrl,ParameterValue=<your-sap-authorize-url> \
    ParameterKey=SapTokenUrl,ParameterValue=<your-sap-token-url> \
    ParameterKey=OauthScopes,ParameterValue=<your-oauth-scopes> \
    ParameterKey=McpServerLogLevel,ParameterValue=INFO \
    ParameterKey=McpServerReadEnabled,ParameterValue=true \
    ParameterKey=McpServerWriteEnabled,ParameterValue=false \
    ParameterKey=McpServerCreateEnabled,ParameterValue=false \
    ParameterKey=McpServerUpdateEnabled,ParameterValue=false \
    ParameterKey=McpServerDeleteEnabled,ParameterValue=false \
    ParameterKey=McpServerFunctionImportEnabled,ParameterValue=false \
    ParameterKey=UseSapCatalog,ParameterValue=true \
    ParameterKey=McpServerCustomCatalogBucketUri,ParameterValue=None \
    ParameterKey=McpServerServiceHintsS3Uri,ParameterValue=None \
    ParameterKey=AllowedServicePrefixes,ParameterValue=None \
    ParameterKey=McpServerVpcSecurityGroup,ParameterValue=<your-security-group-id> \
    ParameterKey=McpServerNetworkSubnets,ParameterValue=<your-subnet-ids>
```

**Note**  
 `DiscoveryUrl` and `AllowedAudiences` are required when using any inbound auth provider other than Cognito.

## Example: User Federation Authentication Deployment
<a name="deploy-user-federation-auth"></a>

```bash
aws cloudformation create-stack \
  --stack-name <your-stack-name> \
  --template-url https://awsforsap-mcp-server-setup-<region>.s3.<region>.amazonaws.com/cfn-launch-template/latest/AwsForSapMcpServerStack.template.json \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=UniqueId,ParameterValue=<your-unique-id> \
    ParameterKey=SapBaseUrl,ParameterValue=<your-sap-base-url> \
    ParameterKey=SapSystemType,ParameterValue=S4HANA \
    ParameterKey=SapClientNumber,ParameterValue=<your-client-number> \
    ParameterKey=InboundAuthProvider,ParameterValue=<your-idp-provider> \
    ParameterKey=DiscoveryUrl,ParameterValue=<your-discovery-url> \
    ParameterKey=AllowedAudiences,ParameterValue=<your-allowed-audiences> \
    ParameterKey=AuthFlow,ParameterValue=USER_FEDERATION \
    ParameterKey=SapAuthorizeUrl,ParameterValue=<your-sap-authorize-url> \
    ParameterKey=SapTokenUrl,ParameterValue=<your-sap-token-url> \
    ParameterKey=OauthScopes,ParameterValue=<your-oauth-scopes> \
    ParameterKey=AppCallbackEndpoint,ParameterValue=<your-callback-url> \
    ParameterKey=McpServerLogLevel,ParameterValue=INFO \
    ParameterKey=McpServerReadEnabled,ParameterValue=true \
    ParameterKey=McpServerWriteEnabled,ParameterValue=false \
    ParameterKey=McpServerCreateEnabled,ParameterValue=false \
    ParameterKey=McpServerUpdateEnabled,ParameterValue=false \
    ParameterKey=McpServerDeleteEnabled,ParameterValue=false \
    ParameterKey=McpServerFunctionImportEnabled,ParameterValue=false \
    ParameterKey=UseSapCatalog,ParameterValue=true \
    ParameterKey=McpServerCustomCatalogBucketUri,ParameterValue=None \
    ParameterKey=McpServerServiceHintsS3Uri,ParameterValue=None \
    ParameterKey=AllowedServicePrefixes,ParameterValue=None \
    ParameterKey=McpServerVpcSecurityGroup,ParameterValue=<your-security-group-id> \
    ParameterKey=McpServerNetworkSubnets,ParameterValue=<your-subnet-ids>
```

**Note**  
 `USER_FEDERATION` does not require `SapCredentialsSecret`. `AppCallbackEndpoint` is required for this flow only.

## Example: On-Behalf-Of Token Exchange Deployment (Entra ID)
<a name="deploy-obo-token-exchange-auth"></a>

```bash
aws cloudformation create-stack \
  --stack-name <your-stack-name> \
  --template-url https://awsforsap-mcp-server-setup-<region>.s3.<region>.amazonaws.com/cfn-launch-template/latest/AwsForSapMcpServerStack.template.json \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=UniqueId,ParameterValue=<your-unique-id> \
    ParameterKey=SapBaseUrl,ParameterValue=<your-sap-base-url> \
    ParameterKey=SapSystemType,ParameterValue=S4HANA \
    ParameterKey=SapClientNumber,ParameterValue=<your-client-number> \
    ParameterKey=InboundAuthProvider,ParameterValue=EntraId \
    ParameterKey=DiscoveryUrl,ParameterValue=<your-discovery-url> \
    ParameterKey=AllowedAudiences,ParameterValue=<your-allowed-audiences> \
    ParameterKey=AuthFlow,ParameterValue=ON_BEHALF_OF_TOKEN_EXCHANGE \
    ParameterKey=SapCredentialsSecret,ParameterValue=<your-secret-name> \
    ParameterKey=OauthScopes,ParameterValue=<your-oauth-scopes> \
    ParameterKey=McpServerLogLevel,ParameterValue=INFO \
    ParameterKey=McpServerReadEnabled,ParameterValue=true \
    ParameterKey=McpServerWriteEnabled,ParameterValue=false \
    ParameterKey=McpServerCreateEnabled,ParameterValue=false \
    ParameterKey=McpServerUpdateEnabled,ParameterValue=false \
    ParameterKey=McpServerDeleteEnabled,ParameterValue=false \
    ParameterKey=McpServerFunctionImportEnabled,ParameterValue=false \
    ParameterKey=UseSapCatalog,ParameterValue=true \
    ParameterKey=McpServerCustomCatalogBucketUri,ParameterValue=None \
    ParameterKey=McpServerServiceHintsS3Uri,ParameterValue=None \
    ParameterKey=AllowedServicePrefixes,ParameterValue=None \
    ParameterKey=McpServerVpcSecurityGroup,ParameterValue=<your-security-group-id> \
    ParameterKey=McpServerNetworkSubnets,ParameterValue=<your-subnet-ids>
```

**Note**  
 `ON_BEHALF_OF_TOKEN_EXCHANGE` requires `SapCredentialsSecret`, `DiscoveryUrl`, `AllowedAudiences`, and `OauthScopes`.  
This flow does not use the Application Callback Endpoint parameter. With Entra ID, you also don’t need `SapAuthorizeUrl` or `SapTokenUrl`. With Okta or PingOne, `SapAuthorizeUrl`, `SapTokenUrl`, and `OboAudience` are required (see [the Okta example](#deploy-okta-obo-token-exchange-auth) and [the PingOne example](#deploy-pingone-obo-token-exchange-auth)).

## Example: On-Behalf-Of Token Exchange Deployment (Okta)
<a name="deploy-okta-obo-token-exchange-auth"></a>

The following command deploys the MCP Server with Okta inbound authentication and the On-Behalf-Of Token Exchange flow. Replace the placeholder values with your own.

```bash
aws cloudformation create-stack \
  --stack-name <your-stack-name> \
  --template-url https://awsforsap-mcp-server-setup-<region>.s3.<region>.amazonaws.com/cfn-launch-template/latest/AwsForSapMcpServerStack.template.json \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=UniqueId,ParameterValue=<your-unique-id> \
    ParameterKey=SapBaseUrl,ParameterValue=<your-sap-base-url> \
    ParameterKey=SapSystemType,ParameterValue=S4HANA \
    ParameterKey=SapClientNumber,ParameterValue=<your-client-number> \
    ParameterKey=InboundAuthProvider,ParameterValue=Okta \
    ParameterKey=DiscoveryUrl,ParameterValue=https://<your-okta-domain>/oauth2/<authorization-server-id>/.well-known/openid-configuration \
    'ParameterKey=AllowedAudiences,ParameterValue="<your-allowed-audiences>"' \
    ParameterKey=AuthFlow,ParameterValue=ON_BEHALF_OF_TOKEN_EXCHANGE \
    ParameterKey=SapCredentialsSecret,ParameterValue=<your-secret-name> \
    ParameterKey=SapAuthorizeUrl,ParameterValue=https://<your-okta-domain>/oauth2/<sap-trusted-server-id>/v1/authorize \
    ParameterKey=SapTokenUrl,ParameterValue=https://<your-okta-domain>/oauth2/<sap-trusted-server-id>/v1/token \
    ParameterKey=OauthScopes,ParameterValue=<your-oauth-scopes> \
    ParameterKey=OboAudience,ParameterValue=<your-sap-token-audience> \
    ParameterKey=McpServerLogLevel,ParameterValue=INFO \
    ParameterKey=McpServerVpcSecurityGroup,ParameterValue=<your-security-group-id> \
    'ParameterKey=McpServerNetworkSubnets,ParameterValue="<your-subnet-ids>"'
```

## Example: On-Behalf-Of Token Exchange Deployment (PingOne)
<a name="deploy-pingone-obo-token-exchange-auth"></a>

The following command deploys the MCP Server with PingOne inbound authentication and the On-Behalf-Of Token Exchange flow. Replace the placeholder values with your own. Take the URLs from your PingOne environment’s discovery document; the host depends on your PingOne region.

```bash
aws cloudformation create-stack \
  --stack-name <your-stack-name> \
  --template-url https://awsforsap-mcp-server-setup-<region>.s3.<region>.amazonaws.com/cfn-launch-template/latest/AwsForSapMcpServerStack.template.json \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=UniqueId,ParameterValue=<your-unique-id> \
    ParameterKey=SapBaseUrl,ParameterValue=<your-sap-base-url> \
    ParameterKey=SapSystemType,ParameterValue=S4HANA \
    ParameterKey=SapClientNumber,ParameterValue=<your-client-number> \
    ParameterKey=InboundAuthProvider,ParameterValue=PingOne \
    ParameterKey=DiscoveryUrl,ParameterValue=https://auth.pingone.<region-domain>/<environment-id>/as/.well-known/openid-configuration \
    'ParameterKey=AllowedAudiences,ParameterValue="<your-mcp-resource-audience>"' \
    ParameterKey=AuthFlow,ParameterValue=ON_BEHALF_OF_TOKEN_EXCHANGE \
    ParameterKey=SapCredentialsSecret,ParameterValue=<your-secret-name> \
    ParameterKey=SapAuthorizeUrl,ParameterValue=https://auth.pingone.<region-domain>/<environment-id>/as/authorize \
    ParameterKey=SapTokenUrl,ParameterValue=https://auth.pingone.<region-domain>/<environment-id>/as/token \
    ParameterKey=OauthScopes,ParameterValue=<your-sap-resource-scope> \
    ParameterKey=OboAudience,ParameterValue=<your-sap-resource-audience> \
    ParameterKey=McpServerLogLevel,ParameterValue=INFO \
    ParameterKey=McpServerVpcSecurityGroup,ParameterValue=<your-security-group-id> \
    'ParameterKey=McpServerNetworkSubnets,ParameterValue="<your-subnet-ids>"'
```

## Example: OData V4 Deployment
<a name="deploy-v4-mode"></a>

The following command deploys the AWS for SAP MCP Server in OData V4 mode using Machine-to-Machine (M2M) authentication and group prefix filtering.

```bash
aws cloudformation create-stack \
  --stack-name <your-stack-name> \
  --template-url https://awsforsap-mcp-server-setup-<region>.s3.<region>.amazonaws.com/cfn-launch-template/latest/AwsForSapMcpServerStack.template.json \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=UniqueId,ParameterValue=<your-unique-id> \
    ParameterKey=SapBaseUrl,ParameterValue=<your-sap-base-url> \
    ParameterKey=SapSystemType,ParameterValue=S4HANA \
    ParameterKey=SapClientNumber,ParameterValue=<your-client-number> \
    ParameterKey=McpServerODataVersion,ParameterValue=V4 \
    ParameterKey=InboundAuthProvider,ParameterValue=<your-idp-provider> \
    ParameterKey=DiscoveryUrl,ParameterValue=<your-discovery-url> \
    ParameterKey=AllowedAudiences,ParameterValue=<your-allowed-audiences> \
    ParameterKey=AuthFlow,ParameterValue=M2M \
    ParameterKey=SapCredentialsSecret,ParameterValue=<your-secret-name> \
    ParameterKey=SapAuthorizeUrl,ParameterValue=<your-sap-authorize-url> \
    ParameterKey=SapTokenUrl,ParameterValue=<your-sap-token-url> \
    ParameterKey=OauthScopes,ParameterValue=<your-oauth-scopes> \
    ParameterKey=McpServerLogLevel,ParameterValue=INFO \
    ParameterKey=McpServerReadEnabled,ParameterValue=true \
    ParameterKey=McpServerWriteEnabled,ParameterValue=false \
    ParameterKey=McpServerCreateEnabled,ParameterValue=false \
    ParameterKey=McpServerUpdateEnabled,ParameterValue=false \
    ParameterKey=McpServerDeleteEnabled,ParameterValue=false \
    ParameterKey=McpServerFunctionImportEnabled,ParameterValue=false \
    ParameterKey=McpServerUseSapCatalog,ParameterValue=true \
    ParameterKey=McpServerCustomCatalogBucketUri,ParameterValue=None \
    ParameterKey=McpServerServiceHintsS3Uri,ParameterValue=None \
    ParameterKey=McpServerAllowedServicePrefixes,ParameterValue=None \
    ParameterKey=McpServerAllowedGroupPrefixes,ParameterValue=<your-group-prefixes> \
    ParameterKey=McpServerVpcSecurityGroup,ParameterValue=<your-security-group-id> \
    ParameterKey=McpServerNetworkSubnets,ParameterValue=<your-subnet-ids>
```

## What to expect
<a name="deploy-expected-outcome"></a>

After a successful deployment, you have a Bedrock AgentCore runtime with AWS for SAP MCP Server installed. Your MCP clients (AI agents) can communicate with the server over Streamable HTTP through the AgentCore invocation endpoint. You can find the invocation endpoint in the CloudFormation stack **Outputs** tab after the stack reaches `CREATE_COMPLETE`.

## Troubleshooting deployment failures
<a name="deploy-troubleshooting"></a>

If the CloudFormation stack creation fails (status `CREATE_FAILED` or `ROLLBACK_COMPLETE`), open the AWS CloudFormation console, select your stack, and choose the **Events** tab. The events list shows each resource creation attempt in chronological order. Look for the first event with a `CREATE_FAILED` status to identify the root cause. Common failure reasons include invalid parameter values or insufficient IAM permissions.

 **Private IdP connectivity failure:** If the stack fails while creating the OAuth credential provider or the Runtime, check that the specified subnets can reach the IdP’s discovery and token endpoints over HTTPS. Verify that the security groups permit outbound traffic on the IdP’s port. For managed Lattice, also verify that the deployer has `iam:CreateServiceLinkedRole` permission. For more information, see [Troubleshooting](troubleshooting.md).