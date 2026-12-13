

# Prerequisites for AgentCore payments

Complete the prerequisites on this page before you use AgentCore payments. The following prerequisites apply to both kinds of payments:
+ An AWS account and credentials
+ The AWS SDK
+ The IAM roles for AgentCore payments
+ (Optional) An identity provider for JWT authorization

For AWS Billing connectors, you also need the AWS Marketplace service-linked role. Each provider’s own setup is on the provider setup pages, listed in [Provider setup](#payments-prereq-provider-credentials).

## AWS account and credentials
<a name="payments-prereq-account"></a>

You need an AWS account with credentials configured. To configure credentials, install and use the AWS Command Line Interface by following the steps at [Getting started with the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

```bash
# Verify installation
aws --version  # Should show version 2.x
```

## Python and AWS SDK
<a name="payments-prereq-python"></a>

To access your AWS credentials and configure them for use with SDKs, follow the steps at [Using IAM Identity Center to authenticate AWS SDK and Tools](https://docs.aws.amazon.com/sdkref/latest/guide/access-sso.html). If you plan to use the AWS Python SDK (Boto3) to interact with AgentCore payments programmatically:

1. Install **Python 3.10\+**.

1. Install the AWS SDK: `pip install boto3` 

1. Verify your credentials are configured: `aws sts get-caller-identity` 

For more information on how to set up and use the AWS SDK, see [AWS Builder Tools](https://aws.amazon.com/developer/tools/).

## Provider setup
<a name="payments-prereq-provider-credentials"></a>

Each kind of payment needs a provider account. You set up the provider after you create a Payment Manager:
+  **Pay for resources with a stablecoin wallet** — A Coinbase CDP or Privy account. For the credentials, the Coinbase AWS Marketplace subscription, and the connector, see [Set up your wallet provider](payments-wallet-setup.md).
+  **Pay for resources with AWS Billing** — No provider credentials. Your account needs the AWS Marketplace service-linked role, described in the next section.
+  **Accept payments for agentic e-commerce** — An Amazon Pay, Stripe, or PayPal account, and a checkout page with the Buyer Approval SDK, described in the next section. For the values that each payment service provider needs, see [Set up a payment auth and connector for your payment service provider](payments-agentic-commerce-setup.md).

### Payment service provider credentials
<a name="payments-prereq-agentic-commerce"></a>

To accept payments for agentic e-commerce, you need an account with a payment service provider: Amazon Pay, Stripe, or PayPal. You also need a checkout web page that shows the provider’s payment form or button, and that shows the buyer approval widget with the Buyer Approval SDK ([`@aws/buyer-approval-sdk-agentcore-payments`](https://www.npmjs.com/package/@aws/buyer-approval-sdk-agentcore-payments) on npm). For more information, see [Get buyer approval for a payment intent](payments-buyer-approval.md). For the values that each payment service provider needs and where to find them, see [Set up Amazon Pay](payments-amazon-pay.md), [Set up Stripe](payments-stripe.md), or [Set up PayPal](payments-paypal.md).

## AWS Billing service-linked role
<a name="payments-prereq-aws-billing"></a>

An AWS Billing connector **requires** the AWS Marketplace service-linked role `AWSServiceRoleForMarketplaceAgenticCommerce` in your AWS account. Without it, you can’t create an AWS Billing connector. The role doesn’t apply to stablecoin wallet or payment service provider connectors.

 **What the role is:** A service-linked role that AWS Marketplace uses to bill the AWS Marketplace purchases that your agents make to your AWS account. The role trusts the service principal `agentcore-payments.marketplace.amazonaws.com`, and its ARN is `arn:aws:iam::<account-id>:role/aws-service-role/agentcore-payments.marketplace.amazonaws.com/AWSServiceRoleForMarketplaceAgenticCommerce`. AgentCore payments binds this role to the connector for you, so you don’t pass it in the request. For more information about this role, see [Service-linked role for Amazon Bedrock AgentCore payments](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-service-linked-role-agentic-commerce.html) in the * AWS Marketplace Buyer Guide*.

 **Who needs it:** You create the role once for each AWS account that owns a Payment Manager with an AWS Billing connector. The identity that creates the role needs the `iam:CreateServiceLinkedRole` permission. The identity that creates the connector needs the `iam:GetRole` permission on the role, because `CreatePaymentConnector` reads the role with the caller’s credentials. For the policy, see [Administrator permissions](payments-iam-roles.md#payments-iam-admin).

 **To create the role:** In the console, when you choose ** AWS billing for AWS Marketplace** for a connector and the role doesn’t exist, choose **Create role**. With the AWS CLI, run the following command:

```bash
aws iam create-service-linked-role --aws-service-name agentcore-payments.marketplace.amazonaws.com
```

If the role already exists, the command returns an error that says the role name has been taken. In that case, you don’t need to take any action.

 **To verify the role:** Run the following command. The response shows the role and its path `/aws-service-role/agentcore-payments.marketplace.amazonaws.com/`:

```bash
aws iam get-role --role-name AWSServiceRoleForMarketplaceAgenticCommerce
```

If the role is missing when you create an AWS Billing connector, `CreatePaymentConnector` fails with a `ValidationException` that includes the command to create the role. If the caller can’t read the role, it fails with an `AccessDeniedException` that names the missing `iam:GetRole` permission.

## (Optional) Identity provider for JWT authorization
<a name="payments-prereq-jwt"></a>

If you plan to use JWT authorization for inbound access to your Payment Manager (to enable consumers to access the Payment Manager using non-IAM identities), set up Amazon Cognito or your own identity provider before creating the Payment Manager:

1.  **Create a Cognito User Pool** (or use your existing identity provider).

1.  **Register an App Client** and note the Client ID.

1.  **Create a test user** with a username and password.

Alternatively, you can choose **Quick create configurations with Cognito** during Payment Manager creation, and AgentCore payments creates the authorization configurations on your behalf.

For detailed instructions, see [Configure inbound JWT authorizer](inbound-jwt-authorizer.md).