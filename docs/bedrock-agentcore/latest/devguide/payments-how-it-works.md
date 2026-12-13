

# How AgentCore payments works

Amazon Bedrock AgentCore payments supports two kinds of payments. Both use the same Payment Manager and connectors, credential storage in AgentCore Identity, and observability in Amazon CloudWatch. The rest of the flow differs:


|  | Paying for resources | Accepting payments for agentic e-commerce | 
| --- | --- | --- | 
| Who pays | Your agent pays merchants for APIs, Model Context Protocol (MCP) servers, and web content, on behalf of an end user. | A buyer pays you, the merchant, in your agent’s checkout. | 
| What’s used | A payment session with a spending limit, and a payment instrument: a stablecoin wallet, or the service-managed AWS Billing instrument. | A payment intent, buyer approval, and your Amazon Pay, Stripe, or PayPal account. | 
| Flow | The merchant returns `402 Payment Required`, and AgentCore payments pays with x402 or the Machine Payments Protocol (MPP). | Your agent creates a payment intent, the buyer approves it and checks out, and your backend authorizes and captures the payment. | 
| Where to start |  [Pay for APIs and content](payments-processing.md)  |  [Accept payments for agentic e-commerce](payments-agentic-commerce.md)  | 

## Shared components
<a name="payments-how-it-works-shared"></a>

Both kinds of payments use the following components.

### PaymentManager
<a name="payments-how-it-works-payment-manager"></a>

A PaymentManager is the top-level resource that coordinates payment operations for your AWS account. It represents the configuration boundary for how your agents authenticate and interact with external wallet and payment service providers. When you create a PaymentManager, you specify an authorizer type and an IAM role, and the service provisions a corresponding workload identity in AgentCore Identity. For example, a developer building a research agent that accesses premium data sources would create a single PaymentManager and attach one or more PaymentConnectors to it. A merchant whose shopping agent takes payments from buyers would attach an Amazon Pay, Stripe, or PayPal connector to its PaymentManager.

Each PaymentManager:
+ Has a unique identifier and ARN
+ Uses either `AWS_IAM` or `CUSTOM_JWT` authorization for data plane operations
+ Manages one or more PaymentConnectors as child resources

PaymentManager lifecycle states include:
+  `CREATING` — Initial state during provisioning
+  `READY` — Operational and accepting connector configurations
+  `UPDATING` — A configuration change is being applied
+  `DELETING` — Deletion is in progress
+  `CREATE_FAILED` — Provisioning failure
+  `UPDATE_FAILED` — Update operation failure
+  `DELETE_FAILED` — Delete operation failure

You create a PaymentManager with the [CreatePaymentManager](payments-getting-started.md#payments-create-manager) operation. For the complete list of PaymentManager operations, see the [Payments API reference](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreatePaymentManager.html).

### PaymentConnector
<a name="payments-how-it-works-payment-connector"></a>

Use a PaymentConnector to integrate your PaymentManager with a wallet or payment service provider. The provider is a stablecoin wallet provider such as Coinbase or Stripe (Privy), AWS Billing, or a payment service provider for agentic e-commerce, such as Amazon Pay. Each wallet connector and each payment service provider connector references a credential provider stored in AgentCore Identity, using existing secure connection and storage for your API keys and secrets. An AWS Billing connector doesn’t use a credential provider. Instead, it uses the AWS Marketplace service-linked role in your account to make AWS Marketplace purchases on your behalf.

The following table lists the connector types:


| Connector type | Used for | Credentials | Provisioning | 
| --- | --- | --- | --- | 
|  [`CoinbaseCDP`](https://docs.cdp.coinbase.com/embedded-wallets/welcome)  | Paying for resources with a Coinbase stablecoin wallet | Coinbase CDP API key and Wallet secret, in a payment auth | Quick create (recommended) or manual | 
|  [`StripePrivy`](https://docs.privy.io/basics/get-started/organization)  | Paying for resources with a Stripe (Privy) stablecoin wallet | Privy app credentials and authorization key, in a payment auth | Manual | 
|  `AwsBilling`  | Paying AWS Marketplace sellers through AWS Billing. See [Pay with AWS Billing](payments-process-payment.md#payments-process-payment-aws-billing). | None. Uses the AWS Marketplace service-linked role in your account. | Not applicable | 
|  [`AmazonPay`](payments-amazon-pay.md)  | Accepting payments for agentic e-commerce through Amazon Pay | Merchant ID, store ID, and MWS authorization token, in a payment auth | Manual | 
|  [`Stripe`](payments-stripe.md)  | Accepting payments for agentic e-commerce through Stripe | Restricted API key, in a payment auth | Manual | 
|  [`PayPal`](payments-paypal.md)  | Accepting payments for agentic e-commerce through PayPal | Client ID and client secret, in a payment auth | Manual | 

Key connector characteristics:
+ Each PaymentConnector belongs to exactly one PaymentManager
+ For wallet connectors and payment service provider connectors, credentials are stored in AWS Secrets Manager through AgentCore Identity and referenced by ARN; AWS Billing connectors don’t use credentials
+ A PaymentManager can have at most one AWS Billing connector
+ Connectors share the base lifecycle states with PaymentManagers (`CREATING`, `READY`, `UPDATING`, `DELETING`, `CREATE_FAILED`, `UPDATE_FAILED`, `DELETE_FAILED`). Coinbase connectors can also report `AWS_MARKETPLACE_SUBSCRIPTION_REQUIRED` when the account has no active AWS Marketplace subscription. Coinbase Quick create connectors can also report additional states (`PENDING_AUTHENTICATION`, `PROVISIONING`, `AUTHENTICATION_EXPIRED`, `AUTHENTICATION_FAILED`) — see the following section.

You create a connector with the [CreatePaymentConnector](payments-getting-started.md#payments-create-manager-connectors) operation. For the complete list of connector operations, see the [Payments API reference](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreatePaymentConnector.html).

#### Quick create and Manual provisioning
<a name="payments-how-it-works-provision-modes"></a>

You provision a connector’s credentials in one of two ways. The mode you can use depends on the provider.

 **Quick create (recommended)** — Quick create is available for Coinbase connectors only. You authorize the connection through Coinbase with a one-time OAuth consent, and the service then provisions and stores the Coinbase credential provider for you. You create the connector with `provisionMode` set to `QUICK_CREATE` and an empty credential list. The connector enters `PENDING_AUTHENTICATION` and returns an `authorizationUrl`. After you authorize at that URL, the service provisions the credentials and the connector becomes `READY`. The `authorizationUrl` is valid for about 10 minutes. If it lapses before you authorize, the connector moves to `AUTHENTICATION_EXPIRED` and you re-create it.

 **Manual** — With manual provisioning, you bring your own provider API credentials. The credentials are stored as a PaymentCredentialProvider, and the connector references that provider by ARN. The `StripePrivy`, `AmazonPay`, `Stripe`, and `PayPal` connector types support manual provisioning only. AWS Billing connectors don’t use credentials, so you create them without a credential provider configuration.

During Quick create, a connector can report these additional statuses:
+  `PENDING_AUTHENTICATION` — Waiting for you to authorize at the `authorizationUrl`.
+  `PROVISIONING` — The service is provisioning and storing the credential provider after you authorize.
+  `AUTHENTICATION_EXPIRED` — The `authorizationUrl` lapsed before you authorized. Re-create the connector to get a fresh URL.
+  `AUTHENTICATION_FAILED` — Authorization did not complete successfully.

For step-by-step instructions, see [the quick start](payments-getting-started.md). For Amazon Pay, Stripe, and PayPal connectors, see [Set up a payment auth and connector for your payment service provider](payments-agentic-commerce-setup.md).

### Credential management
<a name="payments-how-it-works-credential-management"></a>

AgentCore payments integrates with [AgentCore Identity](identity.md) to securely manage wallet provider and payment service provider credentials. AWS Billing connectors use no credentials. When you create a PaymentConnector, the service references a PaymentCredentialProvider in AgentCore Identity. The PaymentCredentialProvider stores vendor-specific credentials in AWS Secrets Manager. For wallet connectors, these are Coinbase CDP API keys and wallet secrets, or Privy app credentials and authorization keys. For payment service provider connectors, these are a Stripe restricted key, a PayPal client ID and client secret, or an Amazon Pay MWS authorization token. At runtime, the Payments service retrieves authentication tokens through the `GetResourcePaymentToken` Identity data plane API. What it gets depends on the provider:
+ Coinbase CDP and Privy: the wallet credentials, which AgentCore payments uses to sign the transaction through the wallet provider.
+ Stripe: your restricted API key.
+ PayPal: a short-lived PayPal access token. AgentCore Identity gets the token from PayPal with your client ID and client secret, so the client secret doesn’t leave AgentCore Identity.
+ Amazon Pay: a signature for each Amazon Pay request, made with the AgentCore payments Solution Provider key, and your MWS authorization token. Amazon Pay doesn’t use a short-lived token. The MWS authorization token works until you remove AgentCore payments from **MWS Authorizations** in Seller Central.

### Authentication and security
<a name="payments-how-it-works-auth-security"></a>

AgentCore payments implements authentication and authorization at multiple layers. For more details, refer to [IAM roles and permissions](payments-iam-roles.md).

## Paying for resources
<a name="payments-how-it-works-paying"></a>

When your agent pays for resources, it uses the following resources and flow.

### Resources: payment sessions and instruments
<a name="payments-how-it-works-sessions-instruments"></a>

Payment sessions represent individual payment contexts between an agent and an end user. Each session has configurable payment limits (`maxSpendAmount`, `currency`) and an expiry time, providing spending control per interaction. When the session expires or the payment limit is reached, further payment requests within that session are denied.

Payment instruments represent the end user’s payment credentials, such as a crypto wallet address. Each instrument is associated with a specific blockchain network and has an `INITIATED`, `ACTIVE`, `FAILED`, or `DELETED` status. AWS Billing payments use the service-managed instrument ID `aws.agentcorepayments.awsbilling.v1` instead of an instrument that you create.

At runtime, your application creates the payment instrument and a payment session with the agent developer permissions (ManagementRole), which can’t execute payments. The agent then calls `ProcessPayment` with the payment execution permissions (ProcessPaymentRole) when it encounters a paid resource. For the roles, see [IAM roles for AgentCore payments](payments-iam-roles.md). The service orchestrates the full payment lifecycle (payment limit check, secure connection to wallet, and transaction signing across both x402 v1 and v2 and the Machine Payments Protocol (MPP)) through the configured PaymentConnector.

For more information about data plane operations, see [Processing payments](payments-process-payment.md). For the complete API schemas, see [CreatePaymentSession](https://docs.aws.amazon.com/bedrock-agentcore/latest/APIReference/API_CreatePaymentSession.html), [CreatePaymentInstrument](https://docs.aws.amazon.com/bedrock-agentcore/latest/APIReference/API_CreatePaymentInstrument.html), and [ProcessPayment](https://docs.aws.amazon.com/bedrock-agentcore/latest/APIReference/API_ProcessPayment.html) in the API Reference.

### Before the first payment: fund the wallet
<a name="payments-how-it-works-funding-wallet"></a>

Before an agent can pay from a stablecoin wallet, you create a wallet connector, and the end user funds the wallet. After you create a stablecoin wallet payment instrument, it starts with 0 USDC. The agent does not have permissions to transact through the instrument unless the customer explicitly grants them. The following steps describe how to fund the wallet:

 AWS Billing payments have no wallet to fund. Before the first AWS Billing payment, you create the AWS Marketplace service-linked role and an AWS Billing connector. For more information, see [How AWS Billing payments differ](payments-processing.md#payments-processing-aws-billing).

#### Coinbase
<a name="payments-how-it-works-funding-coinbase"></a>

1.  **Launch Coinbase-powered frontend** — Deploy Coinbase’s wallet hub in your service. The [Coinbase AgentCore template on GitHub](https://github.com/coinbase/cdp-agentcore-template) provides a template frontend for Agent Developers integrating AWS AgentCore SDK with Coinbase to allow users to login, connect agents, and onramp funds. Alternatively, in the response body of the `CreatePaymentInstrument` API, fetch the redirect URL from `paymentInstrument.paymentInstrumentDetails.embeddedCryptoWallet.redirectUrl` to access Coinbase WalletHub directly.

1.  **Wallet top-up** — Once the user is logged in to the wallet hub, they can top up their wallet using crypto-to-crypto transfer or through traditional payment methods like Credit cards (limited availability due to geographical restrictions), Debit cards, Apple Pay, Google Pay, or ACH

1.  **Grant permissions to agent** — Within the same wallet hub, the user can grant or revoke permissions to the agent, which allows or denies the agent to operate on the user’s newly created crypto wallet.

#### Stripe (Privy)
<a name="payments-how-it-works-funding-stripe-privy"></a>

1.  **Launch Privy-powered frontend** — Deploy Privy’s wallet hub in your service. The [Privy AgentCore SDK on GitHub](https://github.com/privy-io/aws-agentcore-sdk) provides a template frontend for Agent Developers integrating AWS AgentCore SDK with Privy to allow users to login, connect agents, and onramp funds.

1.  **Wallet top-up** — Once the user is logged in to the wallet hub, they can top up their wallet using crypto-to-crypto transfer or through traditional payment methods like Credit cards (limited availability due to geographical restrictions), Debit cards, Apple Pay, Google Pay, or ACH

1.  **Grant permissions to agent** — Within the same wallet hub, the user can grant permissions to the agent, which allows the agent to operate on the user’s newly created crypto wallet.

### Payment flow
<a name="payments-how-it-works-payment-flow"></a>

The following steps describe the runtime flow when an agent accesses a paid resource using the x402 protocol. For the Machine Payments Protocol (MPP) and AWS Billing, see the differences after the steps.

1.  **Tool invocation** — The agent invokes a paid tool or endpoint (for example, `GET /premium-data`) either through AgentCore Gateway or by direct invocation.

1.  **Payment required** — The merchant responds with HTTP `402 Payment Required`, including a payment payload that specifies the amount, recipient, asset, and network. The payload’s scheme is `exact` for a fixed amount, or `upto` for a metered amount up to a maximum. For more information, see [Schemes](payments-process-payment.md#payments-process-payment-x402-schemes).

1.  **Payment limit check** — AgentCore payments checks the active session’s spending against the configured limits. If the transaction would exceed the limits, the request is denied.

1.  **Payment signing** — AgentCore payments retrieves wallet credentials from AgentCore Identity, constructs the payment proof, and signs the transaction through the configured external partner.

1.  **Retry with payment** — The agent retries the original request with the signed payment payload in the `X-PAYMENT` header.

1.  **Verification and settlement** — The merchant verifies the payment proof and settles the transaction on-chain. Upon successful verification, the merchant returns the requested content.

1.  **State update** — AgentCore payments commits the transaction and updates the session spending ledger. If any step fails, the payment limit reservation is released and the transaction is recorded as `FAILED`.

When the agent uses the Machine Payments Protocol (MPP) instead of x402, the flow is the same except for the challenge and credential headers. With MPP, the merchant returns the payment challenge in the `WWW-Authenticate: Payment` header rather than an x402 payload. The agent then retries the original request with the signed credential in the `Authorization` header rather than the `X-PAYMENT` header.

An AWS Billing payment uses the x402 flow with a service-managed payment instrument. Instead of a signed wallet transaction, AgentCore payments returns a payment token, and AWS Billing bills the charge to your AWS account. For more information, see [Pay with AWS Billing](payments-process-payment.md#payments-process-payment-aws-billing).

### Paid APIs, MCP servers, and content
<a name="payments-how-it-works-connecting-paid"></a>

 [AgentCore Gateway](gateway.md) lets you connect to paid MCP servers and API endpoints, ensuring your agents have secure access to them. You can also use the pre-existing integration of [Coinbase x402 Bazaar](gateway-target-integrations.md#gateway-target-integrations-supported-apis-coinbase-bazaar) through AgentCore Gateway to discover thousands of existing paid MCP tools.

 [AgentCore Browser](browser-tool.md) enables agents to autonomously access paywalled websites that support x402, securely through the AgentCore Browser and payments combination.

## Accepting payments for agentic e-commerce
<a name="payments-how-it-works-accepting"></a>

When you accept payments for agentic e-commerce, you use the following resources and flow. Funds move from the buyer to you through your payment service provider, outside AWS.

### Resources: payment intents
<a name="payments-how-it-works-intent-resources"></a>

Each purchase is a payment intent. A payment intent holds the checkout details (the merchant, the line items, and the total), the connector, and the capture strategy: `INSTANT`, `FUTURE`, or `SETUP`. Agentic e-commerce payments don’t use payment sessions or payment instruments. For more information, see [Concepts for agentic e-commerce](payments-concepts.md#payments-concepts-agentic-commerce).

### Before the first payment
<a name="payments-how-it-works-intent-before"></a>

Before the first payment, you add an Amazon Pay, Stripe, or PayPal connector to the Payment Manager, and you build a checkout web page. The page shows your payment service provider’s payment form or button, and the buyer approval widget from the Buyer Approval SDK. For more information, see [Set up a payment auth and connector for your payment service provider](payments-agentic-commerce-setup.md) and [Get buyer approval for a payment intent](payments-buyer-approval.md).

### Payment flow
<a name="payments-how-it-works-checkout-flow"></a>

The following steps describe the runtime flow when your agent takes a payment for agentic e-commerce through a payment service provider connector. Your agent’s tools create the payment intent. Your merchant backend, which the agent never calls, gets buyer approval, starts checkout, and moves money. Both run in your environment. Funds move from the buyer to you through your payment service provider, outside AWS.

1.  **Create the payment intent** — Your agent calls a checkout tool, and the tool code calls `CreatePaymentIntent` with the connector, the checkout details, and the capture strategy. AgentCore payments doesn’t call the payment service provider. The status is `CREATED`.

1.  **Buyer approval** — The agent hands the buyer off to your checkout page. Your backend calls `CreateBuyerApprovalUrl` and sends the URL to the page, which shows the buyer approval widget. When the buyer approves, AgentCore payments records a signed payment mandate for that version of the payment intent. AWS CloudTrail records each `CreateBuyerApprovalUrl` call with the principal that made it.

1.  **Initiate** — Your backend calls `InitiatePaymentIntent`. AgentCore payments retrieves your payment service provider credentials from AgentCore Identity, starts a checkout with the payment service provider, and returns the data that your page needs, in `partnerIntentData`. The status is `INITIATED`.

1.  **Buyer checkout** — The buyer completes checkout on your page in the payment service provider’s payment form or window, such as the Stripe Payment Element, the Amazon Pay button, or the PayPal checkout. With Stripe, your own button can submit the Payment Element. Payment details go only to the payment service provider.

1.  **Authorize** — Your backend calls `AuthorizePaymentIntent`. AgentCore payments confirms the payment with the payment service provider. The status is `CAPTURED` for `INSTANT`, or `AUTHORIZED` for `FUTURE`.

1.  **Capture or cancel** — For `FUTURE`, your backend calls `CapturePaymentIntent` to collect the funds. To release them, call `CancelPaymentIntent`. After a partial capture, the status is `PARTIALLY_CAPTURED`.

### Payment intent statuses
<a name="payments-how-it-works-intent-statuses"></a>

A payment intent moves through the following statuses:


| Status | Meaning | 
| --- | --- | 
|  `CREATED`  |  `CreatePaymentIntent` stored the payment intent. AgentCore payments hasn’t called the payment service provider yet. | 
|  `INITIATED`  |  `InitiatePaymentIntent` started checkout with the payment service provider, and the buyer pays on your page. For an `INSTANT` payment whose capture is still `CAPTURE_PENDING`, the payment intent stays `INITIATED` until a later `AuthorizePaymentIntent` call refreshes it. | 
|  `AUTHORIZED`  | For `FUTURE`, `AuthorizePaymentIntent` confirmed the hold. Call `CapturePaymentIntent` to collect the funds. | 
|  `PARTIALLY_CAPTURED`  | Part of the authorized amount (`FUTURE`) or of the maximum amount (`SETUP`) is captured. | 
|  `CAPTURED`  | The full amount is captured. For `INSTANT`, `AuthorizePaymentIntent` ends here. | 
|  `CANCELLED`  |  `CancelPaymentIntent` canceled the payment intent. Final. | 
|  `FAILED`  | A decline or a terminal payment service provider error. Final. | 

A `SETUP` payment intent (Stripe only) skips `AuthorizePaymentIntent`, and you charge the saved payment method with `CapturePaymentIntent`. Instead of `INITIATED` and `AUTHORIZED`, it uses these statuses for the saved payment method:


| Status | Meaning | 
| --- | --- | 
|  `SAVE_PENDING`  |  `InitiatePaymentIntent` created a Stripe Checkout Session in setup mode, and the buyer is saving a payment method. No money moves. | 
|  `SAVED`  | The buyer saved a payment method. Charge it with `CapturePaymentIntent`. | 
|  `SAVE_FAILED`  | The buyer abandoned the save page. | 
|  `REAUTH_REQUIRED`  | The first charge needs 3-D Secure. Final. | 
|  `PAYMENT_DECLINED`  | The card declined the first charge. Final. | 

For more information, see [Save a payment method for later charges](payments-agentic-commerce-save-payment-method.md).

## Observability
<a name="payments-how-it-works-observability"></a>

 [Observability with Amazon CloudWatch](payments-observability.md) provides visibility across the entire payment lifecycle, delivering detailed logs, real-time dashboards, and actionable metrics that enable developers to monitor transaction success rates, track spending patterns, diagnose errors, and optimize payment performance.