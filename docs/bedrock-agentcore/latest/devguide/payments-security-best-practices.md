

# Security in Amazon Bedrock AgentCore payments

The following best practices can help you prevent security incidents when using Amazon Bedrock AgentCore payments. Preventative controls stop unsafe actions before they happen. Detective controls surface unexpected activity so you can respond to it.

The preventative and detective controls apply to both kinds of payments. Practices for only one kind are in [Security for paying for resources](#payments-security-resources) and [Security for agentic e-commerce](#payments-agentic-commerce-security).

## Preventative controls
<a name="payments-security-preventative"></a>

Use these controls to constrain what your agent can do and to keep sensitive material out of its reach.

### Enforce least privilege with separate IAM roles
<a name="payments-security-least-privilege"></a>

AgentCore payments separates the control plane from the data plane by using distinct IAM roles. Set up IAM permissions based on the persona that matches each role. With this pattern, no single role can both raise a budget and spend against it.


| \# | Role | Purpose | 
| --- | --- | --- | 
| 1 |  `ControlPlaneRole`  | Administers the service. | 
| 2 |  `ManagementRole`  | Configures sessions. This role is explicitly denied `ProcessPayment`. | 
| 3 |  `ProcessPaymentRole`  | Executes payments. | 
| 4 |  `ResourceRetrievalRole`  | Service-assumed. Fetches session and credential state. | 
| 5 |  `AWSMarketplaceManageSubscriptions` (on `ControlPlaneRole`) | For Coinbase, subscribes the account to the Marketplace listing. An AWS managed policy on the administrator, not a separate assumable role. | 
| 6 |  `AgentCheckoutRole` and `CheckoutBackendRole`  | For agentic e-commerce payments only. The agent creates and tracks payment intents. A deterministic checkout backend starts checkout, authorizes, and captures. For details, see [Agentic e-commerce payment permissions](payments-iam-roles.md#payments-iam-checkout). | 

For more information, see [IAM roles for AgentCore payments](payments-iam-roles.md).

### Store credentials in AgentCore Identity
<a name="payments-security-credentials"></a>

Never embed wallet or payment service provider credentials in agent code or environment variables.
+ Store wallet provider credentials (Coinbase CDP or Stripe (Privy)) as a `PaymentCredentialProvider` in AgentCore Identity. Store payment service provider credentials for agentic e-commerce (Amazon Pay, Stripe, or PayPal) the same way.
+ The service retrieves them at runtime by using `ResourceRetrievalRole`.
+ Rotate credentials on the provider’s recommended schedule. If a credential is compromised, revoke it immediately.
+ For a Coinbase connector created with **Quick create**, the credentials are service-managed. Rotate them with `RotatePaymentConnectorCredentials` instead of generating keys in the Coinbase Developer Platform. For more information, see [Rotate service-managed connector credentials](payments-wallet-setup.md#payments-rotate-connector-credentials).

For more information, see [AgentCore Identity](identity.md).

### Set the UserId header correctly
<a name="payments-security-userid-header"></a>

On an IAM-configured inbound authorization payment manager, your backend asserts the `X-Amzn-Bedrock-AgentCore-Payments-User-Id` header, and AgentCore payments does **not** verify it. You are responsible for setting this value correctly.

AgentCore payments verifies the IAM caller and the JWT (when using OAuth), but the correctness of the `UserId` header on API calls is your responsibility. Do not let end users or agents influence this header directly.

### Secure multi-tenant deployments
<a name="payments-security-multi-tenant"></a>

For multi-tenant deployments that serve multiple end users, use the `CUSTOM_JWT` (OAuth) authorization type in the payment manager. This provides the service with a verified end-user identity. With the IAM-configured payment manager, AgentCore payments does not verify end-user identity.

**Warning**  
When you authenticate data plane requests with OAuth (`CUSTOM_JWT`), IAM policies don’t restrict which data plane operations the caller can use. A valid token can call every data plane operation, such as `CreatePaymentSession` or `CapturePaymentIntent`. Make sure that your identity provider issues tokens only to trusted principals. For example, don’t give an agent a token that lets it start its own payment sessions. If you need to restrict data plane operations for each caller, use `AWS_IAM` authorization and IAM roles instead.

### Scope tool access with Policy in AgentCore
<a name="payments-security-policy"></a>

For tool-level authorization, expose paid endpoints through Amazon Bedrock AgentCore Gateway. Every call through the Gateway is intercepted by Policy in AgentCore, a Cedar-based engine that evaluates the request—including the agent’s identity, the tool name, and the parameters—and decides whether to allow it.

Policy and payment sessions cover different decisions:
+  **Policy** controls *who* calls *which tool* with *what parameters*.
+  **Payment sessions** control *how much* can be spent and *for how long*.

Together, they give you orthogonal levers for tool access and spend amount.
+ Write Cedar policies scoped by agent identity, user group, and request parameters.
+ Deny access to high-cost tools for agents that don’t require them.
+ Review and audit policies regularly as your tool catalog changes.

For more information, see [Policy in AgentCore](policy.md).

### Secure network access
<a name="payments-security-network"></a>
+ Use VPC endpoints to keep traffic off the public internet.
+ Apply endpoint policies and IAM conditions (`aws:sourceVpc`, `aws:sourceVpce`) to restrict origins.
+ Enable AWS CloudTrail for all AgentCore payments API calls.

### Design for payment failure and rollback
<a name="payments-security-failure"></a>
+ Implement idempotency to prevent duplicate payments on retries.
+ Handle payment failures with clear fallback behavior. Don’t retry indefinitely.
+ Monitor for partial failures and implement compensating transactions.

## Detective controls
<a name="payments-security-detective"></a>

Use these controls to observe payment activity and surface anomalies so you can respond to them.

### Enable observability and audit logging
<a name="payments-security-observability"></a>

AgentCore payments provides automatic observability through Amazon CloudWatch:
+  **Vended logs** – Every data plane call is logged (who, what, how much, and to whom).
+  **Vended spans** – Full payment lifecycle traces are available in AWS X-Ray.
+ Set alarms for anomalous spending patterns, such as payments to unlisted addresses, an unusually large number of distinct recipients, or sudden address changes for known merchants.
+ Retain logs according to your compliance requirements.
+ Don’t rely on agent code to log its own actions.

For payment service provider connectors (Amazon Pay, Stripe, and PayPal), also do the following:
+ Set alarms on `BuyerApprovalCount` by `BuyerApprovalStatus`. A rise in `BUYER_APPROVAL_REJECTED` or `BUYER_APPROVAL_EXPIRED` can mean that your agent builds carts that buyers don’t expect.
+ Set alarms on `PaymentIntentCount` by `PaymentIntentStatus`, for example a rise in `FAILED`.
+ Log AWS CloudTrail data events for `CreateBuyerApprovalUrl`. Each event shows which principal created an approval URL. To receive these events, add a data event selector for the `AWS::BedrockAgentCore::Payments` resource type to a trail. Review the events for principals other than your agent or your checkout backend.

For more information, see [Observability with Amazon CloudWatch](payments-observability.md).

### Regularly review configurations
<a name="payments-security-review"></a>
+ Audit budgets and reduce limits for agents that underspend.
+ Review Cedar policies and IAM roles quarterly.
+ Monitor wallet provider dashboards for unexpected delegation or funding activity.
+ For agentic e-commerce, review the permissions of your Stripe restricted key, the PayPal REST apps that have access, and the MWS authorizations for your Amazon Pay merchant account.

## Security for paying for resources
<a name="payments-security-resources"></a>

Follow these practices when your agent pays for resources with a stablecoin wallet or AWS Billing.

### Require explicit end-user consent and delegation
<a name="payments-security-consent"></a>

Funding and delegation are two separate end-user decisions, and both are made out-of-band from the agent:
+  **Funding** – The end user deposits funds through the wallet provider portal. The agent has no API access to funding and must never prompt for it or auto-initiate it.
+  **Delegation** – The end user grants permission through Coinbase Spend Permissions or Privy Delegated Actions. Do not assume delegation is permanent, because users can revoke it at any time. Handle revoked delegation gracefully.

### Keep the agent isolated from payment instruments
<a name="payments-security-isolation"></a>

The agent must never access card numbers, CVV values, bank details, or wallet private keys. The agent’s view stops at "a permission to spend from a user-owned wallet."
+ Wallet keys are held by the provider in self-custody—not by AWS or the developer.
+ Never pass payment instrument details through prompts, tool inputs, or context windows.

### Use payment sessions with budget limits and TTL
<a name="payments-security-sessions"></a>

Every payment runs inside a payment session that has a maximum spend amount and an expiry time. The infrastructure layer enforces these limits, so prompt injection and model non-determinism cannot override them.
+ Set `maxSpendAmount` to the minimum needed for the task, and set a short TTL.
+ Start with conservative budgets and raise them only as the agent proves reliable.
+ Failed signings automatically roll back budget deductions.

For more information, see [Create a payment session](payments-create-session.md).

### Validate and restrict payTo addresses
<a name="payments-security-payto"></a>

The `payTo` address specifies the recipient wallet. AgentCore payments does not enforce `payTo` restrictions server-side, so your application must validate the address before calling the `ProcessPayment` API.
+  **Maintain an allowlist** of pre-verified merchant addresses, and reject unknown addresses.
+  **Never let the model generate payTo addresses.** They must come from a trusted source, such as an x402 payment request or a verified registry.
+  **Validate against the expected merchant** when processing x402 responses.
+  **Prefer AgentCore Gateway** for endpoint discovery, because it provides verified `payTo` addresses through the x402 Bazaar.
+  **Apply Cedar policies** to constrain which addresses an agent can pay.
+  **Don’t cache addresses across sessions.** Always use the current merchant-provided address, validated against your allowlist.
+  **Recipient screening.** Session limits bound how much an agent can spend, not who it can pay. Use a wallet policy to deny payments to specific recipients. For Stripe (Privy), follow the [sanctions screening for payments](https://docs.privy.io/recipes/agent-integrations/x402-sanctions-screening) guidance on the Privy website. Coinbase automatically screens all transactions against the OFAC sanctions list.
+  **Use wallet provider policies** to restrict wallet actions such as signing and transfer. For more information, see the [Stripe (Privy) policies documentation](https://docs.privy.io/controls/policies/overview) on the Privy website and the [Coinbase security and policies documentation](https://docs.cdp.coinbase.com/wallets/security-and-policies/security-overview) on the Coinbase website.

## Security for agentic e-commerce
<a name="payments-agentic-commerce-security"></a>

### Secure agentic e-commerce payments
<a name="payments-security-agentic-commerce"></a>

When your agent takes payments for agentic e-commerce through a payment service provider, such as Amazon Pay, Stripe, or PayPal, follow these practices. Also follow the [buyer approval integration rules](payments-buyer-approval.md#payments-buyer-approval-rules).
+  **Treat buyer approval as your record, not as buyer authentication.** Buyer approval fixes the terms of a payment, but any client that has the approval URL can confirm it. AgentCore payments doesn’t verify that your buyer, or any person, approved. If you need that proof, authenticate the buyer yourself before you show the widget. For more information, see [What buyer approval covers](payments-buyer-approval.md#payments-buyer-approval-trust).
+  **Keep card data out of your agent.** The buyer enters payment details only in the payment service provider’s own form or button. Your agent and your backend use payment intent IDs, and never receive card data.
+  **Keep browser values away from your agent.** `InitiatePaymentIntent` returns values that only your checkout page needs, such as the Stripe `clientSecret` or `setupCheckoutUrl`. Send them to the page. Don’t write them to logs, and don’t put them in the agent’s context.
+  **Set return URLs in your server configuration.** For Amazon Pay and for `SETUP`, the payment service provider sends the buyer to `checkoutDetails.returnUrl` after checkout. For the Stripe Payment Element, Stripe uses the `return_url` that your page passes to `confirmPayment`. Set both to a fixed URL on your own site. Don’t use a URL from model output or from the request.
+  **Use one stable, opaque user ID for each buyer.** A payment intent belongs to the user ID that created it. A call with a different user ID returns an `AccessDeniedException`. AgentCore payments also uses the user ID to find the saved payment methods of a buyer, such as the Stripe customer. Buyers who share a user ID also share payment intents and saved payment methods. Scope each agent session to one user ID, and set the header in your tool code from the signed-in buyer’s session, not from model output. For more information, see [Set the UserId header correctly](#payments-security-userid-header).
+  **Build the cart from your catalog, not from model output.** Set the line items and prices in your tool code from your own catalog. A prompt injection, such as text in a product review, can tell the agent to add an item or raise a quantity. The buyer sees the stored terms in the approval widget, and the approval applies only to that version of the payment intent. A changed cart needs a new approval.
+  **Cap the amount with Policy in AgentCore.** Expose the payment tool through AgentCore Gateway, and give the agent’s role access to the gateway only, not to AgentCore payments. Policy in AgentCore checks only calls that go through the gateway. Add a Cedar `forbid` rule for amounts above your limit. A `forbid` rule overrides any `permit` rule, and an evaluation error denies the call. Declare the amount as a `number` in the tool schema, so Cedar compares it as a `decimal`. Test new rules in `LOG_ONLY` mode before you switch to `ENFORCE`. For more information, see [Scope tool access with Policy in AgentCore](#payments-security-policy).
+  **Check the status on your server before you fulfill.** The Buyer Approval SDK result comes from the buyer’s browser. Before you ship, call `GetPaymentIntent` from your backend. Confirm that the status is `CAPTURED`, or `AUTHORIZED` for a hold that you capture later.
+  **Give your agent payments only through tools.** The agent runtime role gets no payment permissions. Your tool code calls `CreatePaymentIntent` and `GetPaymentIntent`, and sets the user ID, the Payment Manager, and the connector itself. IAM can’t restrict those values, so the tool code must.
+  **Keep approval, money movement, and cancellation in your merchant backend.** Run `CreateBuyerApprovalUrl`, `InitiatePaymentIntent`, `AuthorizePaymentIntent`, `CapturePaymentIntent`, and `CancelPaymentIntent` in a backend that the agent never calls. Send the approval URL only to your checkout page. Any client that has the URL can confirm the approval. This split needs an `AWS_IAM` Payment Manager. With `CUSTOM_JWT`, IAM policies don’t restrict operations. For example roles, see [Agentic e-commerce payment permissions](payments-iam-roles.md#payments-iam-checkout).
+  **Limit who can capture.** For a `SETUP` payment intent, any caller with `CapturePaymentIntent` permission can charge the saved payment method up to `totalAmount`. The buyer doesn’t need to be present. Grant `CapturePaymentIntent` only to the backend that fulfills orders.
+  **Scope your payment service provider credentials.** Give the Stripe restricted key only the access that AgentCore payments needs. For the access list, see [Set up Stripe](payments-stripe.md). For Amazon Pay, the MWS authorization token works only with the AgentCore payments developer ID. To stop all Amazon Pay payments, remove AgentCore payments from **MWS Authorizations** in Seller Central.
+  **Get refunds and disputes from your payment service provider.** Refunds, disputes, and other events go from your payment service provider to your own webhook. AgentCore payments doesn’t relay them. Verify each webhook event with the signature check that your payment service provider provides. Your payment service provider’s own fraud checks, 3-D Secure, and chargeback handling still apply.