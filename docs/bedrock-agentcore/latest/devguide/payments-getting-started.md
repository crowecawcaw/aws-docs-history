

# AgentCore payments quick start

This quick start walks you through the setup that both kinds of payments share: you create a Payment Manager and add a payment connector. Then you continue with the quick start for the kind of payments that your agent makes or accepts.


|  | Pay for resources | Accept payments for agentic e-commerce | 
| --- | --- | --- | 
| What your agent does | Pays for APIs, Model Context Protocol (MCP) servers, and web content that use x402 or the Machine Payments Protocol (MPP). | Takes payments from buyers in your agent’s checkout. | 
| Providers | Coinbase or Stripe (Privy) stablecoin wallets, or AWS Billing. | Amazon Pay, Stripe, or PayPal. | 
| Set up your provider |  [Set up your wallet provider](payments-wallet-setup.md), or for AWS Billing, [How AWS Billing payments differ](payments-processing.md#payments-processing-aws-billing)  |  [Set up your payment service provider or wallet](payments-agentic-commerce-setup.md)  | 
| After this quick start |  [Pay for APIs and content](payments-processing.md)  |  [Accept payments for agentic e-commerce](payments-agentic-commerce.md)  | 

## Prerequisites
<a name="payments-getting-started-prereqs"></a>

Before starting, make sure you have:
+  ** AWS Account** with credentials configured (`aws configure`)
+  **Python 3.10\+** installed
+  **An AWS Region where AgentCore payments is available** — See [Supported AWS Regions](agentcore-regions.md).
+  **The IAM roles for AgentCore payments** — See [IAM roles for AgentCore payments](payments-iam-roles.md).
+  **Your provider account** — A Coinbase CDP or Privy account for stablecoin wallets, the AWS Marketplace service-linked role for AWS Billing, or an Amazon Pay, Stripe, or PayPal account for agentic e-commerce. For details, see [Prerequisites for AgentCore payments](payments-prerequisites.md).

Install the required packages:

```bash
pip install boto3 bedrock-agentcore[strands-agents] strands-agents strands-agents-tools
```

Verify your credentials are configured:

```bash
aws sts get-caller-identity
```

**Tip**  
If you have the AgentCore CLI installed (`npm install -g @aws/agentcore`), you can use it in Step 1 and Step 2.

## Step 1: Create a Payment Manager
<a name="payments-create-manager"></a>

A Payment Manager is the top-level resource that coordinates payment operations for your AWS account. When you create a Payment Manager, you specify an authorizer type and an IAM role, and the service provisions a corresponding workload identity in AgentCore Identity.

Both kinds of payments use the same Payment Manager. To pay for resources, an agent uses a Coinbase or Stripe (Privy) stablecoin wallet connector, or an AWS Billing connector. To accept payments for agentic e-commerce, you add an Amazon Pay, Stripe, or PayPal connector. A Payment Manager can have connectors of several types. Before you create it, set up the required IAM roles as described in [IAM roles for AgentCore payments](payments-iam-roles.md).

 Each example uses `AgentCorePaymentsResourceRetrievalRole` as a placeholder for the Payment Manager execution role. For the permissions, see [IAM roles for AgentCore payments](payments-iam-roles.md).

For `CUSTOM_JWT` authorization, set `discoveryUrl` and at least one of `allowedAudience`, `allowedClients`, `allowedScopes`, or `customClaims`. The AgentCore SDK examples set only `allowedClients`. The AWS CLI and AWS SDK examples show more fields. AgentCore payments checks the authorizer configuration before it creates any resource, so an invalid configuration fails right away with a `ValidationException`.

**Example**  

------
#### [ Console ]
<a name="payments-setup-pm-console-step1"></a> **Step 1: Open the Payments page**   

1. Open the [Amazon Bedrock AgentCore console](https://console.aws.amazon.com/bedrock-agentcore/).

1. In the navigation pane, under **Connections**, choose **Payments**.

1. Choose **Create payment manager**.
The console opens a wizard with three steps: **Define payment manager details**, **Add payment connector** (optional), and **Review and create**.  
<a name="payments-setup-pm-console-step2"></a> **Step 2: Define payment manager details**   

1. Under **Payment manager details**, for **Name**, enter a name for your Payment Manager. The name must start with a letter. Valid characters are `a–z`, `A–Z`, `0–9`. The name can have up to 48 characters.

1. (Optional) Expand **Additional settings**, and then enter a **Payment manager description**.

1. (Optional) To encrypt the Payment Manager with your own AWS KMS key, select **Customize encryption settings (advanced)**. For more information, see [Encryption at rest for AgentCore payments](payments-encryption.md).
<a name="payments-setup-pm-console-step3"></a> **Step 3: Configure permissions**   
On the same page, the **Permissions** section specifies the permissions for this Payment Manager and the AWS resources that the payment can access.  
For **IAM Permissions**, choose one of the following options:  
+  **Create and use a new service role** — Amazon Bedrock AgentCore payments creates a new service role on your behalf. A default service role name is generated automatically. For more information, see [Service role permissions](payments-iam-roles.md#payments-iam-service-role).
+  **Use an existing service role** — Use a service role that you have already created. If you choose this option, select a role from the dropdown list.
<a name="payments-setup-pm-console-step4"></a> **Step 4: Configure inbound authorization**   
Inbound authorization controls who can access this Payment Manager. In the **Inbound auth** section, choose one of the following options:  
 **To use IAM authorization:**   

1. Choose **Use IAM permissions**. This Payment Manager authenticates and authorizes requests using AWS Signature Version 4 (SigV4). IAM policies on each caller’s role or user determine which operations it can perform.
 **To use JWT authorization with Amazon Cognito:**   

1. Choose **Use JSON Web Tokens (JWT)**.

1. For **JWT schema configuration**, choose **Quick create configurations with Cognito - recommended**. Amazon Bedrock AgentCore payments creates the inbound authorization configurations on your behalf using Amazon Cognito as the identity provider. No additional configuration is required.
 **To use JWT authorization with an existing identity provider:**   

1. Choose **Use JSON Web Tokens (JWT)**.

1. For **JWT schema configuration**, choose **Use existing Identity provider configurations**. This option lets you bring existing inbound authorization configurations from any identity provider to enable OAuth 2.0.

1. For **Discovery URL**, enter the OpenID Connect (OIDC) or OAuth 2.0 Authorization Server Metadata (RFC 8414) discovery URL from your identity provider (for example, Okta or Cognito), typically found in that provider’s documentation. This allows your agent or tool to fetch login, downstream resource token, and verification settings. For example, `https://accounts.cognito.com/.well-known/openid-configuration`.

1. For **Allowed audiences**, enter client IDs that are registered with identity providers or any arbitrary string in the JWT audience claim that the authorizer must verify. Choose **\+ Add audience** to add additional audiences.

1. For **Allowed clients**, enter the client IDs that the authorizer accepts. The authorizer matches them against the token’s `client_id` claim. Choose **\+ Add client** to add additional clients.

1. For **Allowed scopes**, enter the required scopes. Access is allowed only if the token contains at least one of the required scopes configured here. Choose **\+ Add scope** to add additional scopes.

1. (Optional) For **Custom claims**, define rules that match specific claims in the incoming token against predefined values. For each rule, specify the claim **Name**, **String type**, **Operator**, and **Value**. Choose **\+ Add claim** to add additional claims.
Choose **Next**. To create the Payment Manager without a connector, choose **Skip to review and create** instead.  
<a name="payments-setup-pm-console-step5"></a> **Step 5: Add a payment connector (optional)**   
The service needs a connector to process payments. You can add one now, or skip this step and add connectors later, as described in [Step 2: Add a payment connector](#payments-create-manager-connectors).  

1. In the **Payment connector: New Connector** section, enter a **Name**, choose a **Payment type**, and complete the fields for your provider. The fields are the same as in [Step 2: Add a payment connector](#payments-create-manager-connectors).

1. (Optional) To add more connectors, choose **\+ Add connector**.
<a name="payments-setup-pm-console-step6"></a> **Step 6: Review and create**   

1. Review the payment manager details and the payment connector details. To change a section, choose **Edit**.

1. Choose **Create**.
After you choose **Create**, the console navigates to the Payment Manager details page. A success banner confirms that the Payment Manager was created and suggests the following next steps:  
+ Integrate the Payment Manager into your agent framework, and then set up payment sessions, spending budgets, or buyer approval based on your connectors.
+ Enable log deliveries and traces to view metrics in the observability dashboard.
The Payment Manager details page includes the **Payment manager details**, the **Payment connectors** table, and **Integration code templates**. In **Integration code templates**, choose a **Payment type** to see sample code for the AgentCore SDK, Strands Agents, and LangGraph, and for discovering paid MCP tools and endpoints.  
To add another connector later, open the Payment Manager, and in the **Payment connectors** section, choose **Add**.

------
#### [ AgentCore CLI ]
The AgentCore CLI can declare a Payment Manager and add a connector from an AgentCore project.  
To use wizards, run `agentcore add payment-manager` in a terminal to open the payment manager wizard. Run `agentcore add credentials payment` to enter provider credentials in a wizard. Then run `agentcore add payment-connector` to add a Quick create connector or reuse a payment credential. Run `agentcore deploy` afterward.  
To use flags instead, first add the Payment Manager:  

```bash
agentcore add payment-manager \
  --name MyPaymentManager \
  --default-spend-limit 10.00
```
Then add a connector in [Step 2](#payments-create-manager-connectors).

------
#### [ AgentCore SDK ]

```python
from bedrock_agentcore.payments.client import PaymentClient

payment_client = PaymentClient(region_name="us-east-1")

manager = payment_client.create_payment_manager(
    name="MyPaymentManager",
    authorizer_type="AWS_IAM",
    role_arn="<YOUR_SERVICE_ROLE_ARN>",
    wait_for_ready=True,
)
PAYMENT_MANAGER_ID = manager["paymentManagerId"]
PAYMENT_MANAGER_ARN = manager["paymentManagerArn"]
```
For a Payment Manager with JWT authorization and a wallet connector, see [More wallet connector examples](payments-wallet-setup.md#payments-wallet-setup-examples).

------
#### [  AWS CLI ]
Create a Payment Manager with IAM authorization:  

```bash
aws bedrock-agentcore-control create-payment-manager \
  --name "MyPaymentManager" \
  --authorizer-type AWS_IAM \
  --role-arn "arn:aws:iam::123456789012:role/AgentCorePaymentsResourceRetrievalRole" \
  --region us-east-1
```
Create a Payment Manager with JWT authorization:  

```bash
aws bedrock-agentcore-control create-payment-manager \
  --name "MyPaymentManager" \
  --authorizer-type CUSTOM_JWT \
  --role-arn "arn:aws:iam::123456789012:role/AgentCorePaymentsResourceRetrievalRole" \
  --authorizer-configuration '{
    "customJWTAuthorizer": {
      "discoveryUrl": "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_EXAMPLE/.well-known/openid-configuration",
      "allowedAudience": ["your-client-id"],
      "allowedClients": ["your-client-id"]
    }
  }' \
  --region us-east-1
```
The Payment Manager status starts as `CREATING` and transitions to `READY` when provisioning completes.

------
#### [  AWS SDK ]
Create a Payment Manager with IAM authorization:  

```python
import boto3

client = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

# Create PaymentManager with IAM authorization
payment_manager = client.create_payment_manager(
    name="MyPaymentManager",
    authorizerType="AWS_IAM",
    roleArn="arn:aws:iam::123456789012:role/AgentCorePaymentsResourceRetrievalRole"
)

print(f"Payment Manager ID: {payment_manager['paymentManagerId']}")
```
Create a Payment Manager with JWT authorization:  

```python
payment_manager = client.create_payment_manager(
    name="MyPaymentManager",
    authorizerType="CUSTOM_JWT",
    roleArn="arn:aws:iam::123456789012:role/AgentCorePaymentsResourceRetrievalRole",
    authorizerConfiguration={
        "customJWTAuthorizer": {
            "discoveryUrl": "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_EXAMPLE/.well-known/openid-configuration",
            "allowedAudience": ["your-client-id"],
            "allowedClients": ["your-client-id"],
            "allowedScopes": ["payments:write"],
            "customClaims": [
                {
                    "inboundTokenClaimName": "tenant_id",
                    "inboundTokenClaimValueType": "STRING",
                    "authorizingClaimMatchValue": {
                        "claimMatchValue": {"matchValueString": "your-unique-tenant-id"},
                        "claimMatchOperator": "EQUALS"
                    }
                }
            ]
        }
    }
)
```

------

## Step 2: Add a payment connector
<a name="payments-create-manager-connectors"></a>

If you added a connector when you created the Payment Manager in the console, skip to [Next steps](#payments-getting-started-continue). A payment connector links the Payment Manager to your provider. Each connector, except an AWS Billing connector, uses a payment auth that stores your provider credentials in AgentCore Identity. Connector names can contain `a–z`, `A–Z`, `0–9`, and underscore (`_`). The name must start with a letter and can have up to 48 characters.

You can add a connector in the console, or with the AgentCore CLI, the AgentCore SDK, the AWS CLI, or the AWS SDK. For the CLI and SDKs, follow the setup for your connector type:


| Connector type | Used for | Set up | 
| --- | --- | --- | 
|  `CoinbaseCDP`, `StripePrivy`  | Paying for resources with a stablecoin wallet | The connector sections of [Step 3: Create a Payment Manager and Connector](payments-processing.md#payments-getting-started-step3) in [Pay for APIs and content](payments-processing.md), and [Set up your wallet provider](payments-wallet-setup.md)  | 
|  `AwsBilling`  | Paying AWS Marketplace sellers through AWS Billing |  [Add an AWS Billing connector](#payments-getting-started-aws-billing), and [How AWS Billing payments differ](payments-processing.md#payments-processing-aws-billing)  | 
|  `AmazonPay`, `Stripe`, `PayPal`  | Accepting payments for agentic e-commerce |  [Set up a payment auth and connector for your payment service provider](payments-agentic-commerce-setup.md)  | 

 **To add a connector in the console** 

1. Open the [Amazon Bedrock AgentCore console](https://console.aws.amazon.com/bedrock-agentcore/). In the navigation pane, under **Connections**, choose **Payments**, and then open your Payment Manager.

1. In the **Payment connectors** section, choose **Add**.

1. On the **Create payment connector** page, for **Name**, enter a name for the connector.

1. For **Payment type**, choose the type for your provider, and then complete the provider fields:


<table>
<thead>
  <tr><th>Provider</th><th>Payment type</th><th>Then</th></tr>
</thead>
<tbody>
  <tr><td>Coinbase or Stripe (Privy)</td><td> <b>Stablecoin wallets for paid external APIs &amp; content</b> </td><td>For <b>Payment auth</b>, choose an existing payment auth or choose <b>Create new</b>. For Coinbase, <b>Quick create</b> is recommended. For the fields, see <a href="payments-wallet-setup.md">Set up your wallet provider</a>.</td></tr>
  <tr><td>Amazon Pay, Stripe, or PayPal</td><td> <b>Payment accounts for e-commerce</b> </td><td>For <b>Payment auth</b>, choose an existing payment auth or choose <b>Create new</b>. For the fields, see <a href="payments-agentic-commerce-setup.md#payments-agentic-commerce-setup-console">Set up a payment service provider connector in the console</a>.</td></tr>
  <tr><td> AWS Billing</td><td> <b> AWS billing for AWS Marketplace</b> </td><td>No payment auth. The console checks for the AWS Marketplace service-linked role and lets you create it. For more information, see <a href="payments-prerequisites.md#payments-prereq-aws-billing">AWS Billing service-linked role</a>.</td></tr>
</tbody>
</table>


1. Review the settings and create the connector.

When you enable AWS Billing, agents can make AWS Marketplace purchases on your behalf, without your approval, up to the session spending limit. Charges appear on your AWS bill.

If you create a Coinbase payment auth with **Quick create**, the credentials are service-managed, and you can rotate them on demand from the connector details page or with the `RotatePaymentConnectorCredentials` operation. If you provide your own credentials, you rotate them with the provider. For more information, see [Rotate service-managed connector credentials](payments-wallet-setup.md#payments-rotate-connector-credentials).

If you do not have a service role, see [IAM roles for AgentCore payments](payments-iam-roles.md) for instructions on creating one. The console can also create a role on your behalf. For the complete request and response schemas, see [CreatePaymentManager](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreatePaymentManager.html) and [CreatePaymentConnector](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreatePaymentConnector.html) in the Amazon Bedrock AgentCore Control API Reference.

### Add an AWS Billing connector
<a name="payments-getting-started-aws-billing"></a>

**Note**  
To create an AWS Billing connector, your AWS account must have the AWS Marketplace service-linked role `AWSServiceRoleForMarketplaceAgenticCommerce`. For more information about this role, see [Service-linked role for Amazon Bedrock AgentCore payments](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-service-linked-role-agentic-commerce.html) in the * AWS Marketplace Buyer Guide*. The identity that creates the connector needs the `iam:GetRole` permission on the role. An AWS Billing connector doesn’t use a credential provider, so you don’t create a payment auth for it. A Payment Manager can have at most one AWS Billing connector. For more information, see [AWS Billing service-linked role](payments-prerequisites.md#payments-prereq-aws-billing).

To let your agent discover AWS Marketplace products that it can pay for with AWS Billing, add the AWS Marketplace connector to AgentCore Gateway. For more information, see [AWS Marketplace as Connector Target](gateway-target-connector-aws-marketplace.md).

**Example**  

------
#### [ AgentCore CLI ]

```bash
agentcore add payment-connector \
  --manager MyPaymentManager \
  --name AwsBillingConnector \
  --aws-billing

agentcore deploy
```

------
#### [ AgentCore SDK ]
Omit `credential_provider_configurations`. The service uses the AWS Marketplace service-linked role in your account:  

```python
connector = payment_client.create_payment_connector(
    payment_manager_id=PAYMENT_MANAGER_ID,
    name="AwsBillingConnector",
    connector_type="AwsBilling",
    wait_for_ready=True,
)

print(f"Connector ID: {connector['paymentConnectorId']}")
```

------
#### [  AWS CLI ]
 ** AWS Billing:** An AWS Billing connector uses the AWS Marketplace service-linked role in your account instead of a credential provider. Create the service-linked role before you create the connector. For more information, see [AWS Billing service-linked role](payments-prerequisites.md#payments-prereq-aws-billing).  
The following AWS CLI command creates an AWS Billing connector. Replace `<paymentManagerId>` with your Payment Manager ID. Omit `--credential-provider-configurations`. The service binds the AWS Marketplace service-linked role for you.  

```bash
aws bedrock-agentcore-control create-payment-connector \
  --payment-manager-id <paymentManagerId> \
  --name "AwsBillingConnector" \
  --type AwsBilling \
  --region us-east-1
```
In the response, `credentialProviderConfigurations` shows the role that the service bound: a single `awsBilling` entry whose `iamRoleArn` is the ARN of the service-linked role in your account. You can’t supply this entry in the request. If the request includes it, `CreatePaymentConnector` returns a `ValidationException`.

------
#### [  AWS SDK ]
For AWS Billing, omit `credentialProviderConfigurations`. The service uses the AWS Marketplace service-linked role in your account:  

```python
# Create PaymentConnector for AWS Billing
payment_connector = client.create_payment_connector(
    paymentManagerId=payment_manager["paymentManagerId"],
    name="AwsBillingConnector",
    type="AwsBilling"
)

print(f"Connector ID: {payment_connector['paymentConnectorId']}")
```

------

## Next steps
<a name="payments-getting-started-continue"></a>

Your Payment Manager and connector are ready. To check their status, or to get, list, or delete Payment Managers later, see [Manage Payment Managers and connectors](payments-manage-managers.md). Continue with the quick start for your kind of payments:
+  **Pay for resources** — [Pay for APIs and content](payments-processing.md) walks you through the full setup: wallet provider credentials, a Payment Manager and connector, a funded wallet, a payment session, and a payment. If you already created a Payment Manager here, skip to the connector sections of its Step 3. Its examples use `us-west-2`, and this page’s examples use `us-east-1`. Use the Region where you created your Payment Manager in every call, because payment resources are Regional. AWS Billing payments skip the wallet.
+  **Accept payments for agentic e-commerce** — [Accept payments for agentic e-commerce](payments-agentic-commerce.md) walks you through creating a payment intent, getting buyer approval, checking out, and authorizing and capturing the payment. Agentic e-commerce payments don’t use payment sessions or payment instruments.

For both kinds of payments, configure log deliveries and tracing to monitor API invocations, transactions, and error rates. See [Observability](payments-observability.md).