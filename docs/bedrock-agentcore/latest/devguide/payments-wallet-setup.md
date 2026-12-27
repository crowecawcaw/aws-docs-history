

# Set up your wallet provider

To pay for resources with a stablecoin wallet, connect your Coinbase CDP or Stripe (Privy) account to a Payment Manager. This page covers the wallet provider credentials, the payment auth in the console, more wallet connector examples, and credential rotation. For the step-by-step setup, see [Using CLI, SDK, or Boto3](payments-processing.md#payments-getting-started-manual) in [Pay for APIs and content](payments-processing.md). AWS Billing doesn’t use a wallet provider. To pay with AWS Billing, see [How AWS Billing payments differ](payments-processing.md#payments-processing-aws-billing).

**Important**  
To create a Coinbase payment connector, your account must have an active AWS Marketplace subscription to the [Coinbase Wallets for AgentCore payments](https://aws.amazon.com/marketplace/pp/prodview-ia2zd5puqyi7g) listing. With this subscription, your Coinbase wallet usage charges are consolidated into your monthly AWS bill based on Coinbase’s [pricing](https://docs.cdp.coinbase.com/wallets/pricing) on the Coinbase website. There are no additional charges or obligations for the subscription. If the subscription is missing, `CreatePaymentConnector` fails with a `SubscriptionRequiredException` (HTTP 403). This requirement applies only to Coinbase; other providers, such as Stripe (Privy), are not affected. For more information, see [Subscribe to Coinbase Wallets for AgentCore payments in AWS Marketplace](payments-marketplace-subscription.md).

## Coinbase CDP credentials
<a name="payments-prereq-coinbase"></a>

If you plan to use Coinbase CDP as your wallet provider for developer-managed wallets, obtain the following credentials from the [Coinbase Developer Platform](https://docs.cdp.coinbase.com/api-reference/v2/authentication). The [Coinbase AgentCore template on GitHub](https://github.com/coinbase/cdp-agentcore-template) provides a reference frontend for onramping funds and granting agent permissions.

**Note**  
Obtaining the credentials in this section applies to the Coinbase **manual** flow and to Stripe (Privy). If you use Coinbase **Quick create**, which is the recommended default for Coinbase, you can skip obtaining and generating Coinbase API keys. With Quick create, you authorize through Coinbase, and the service provisions the credential provider for you.

**Note**  
To use Coinbase as a wallet provider, you must also subscribe to the **Coinbase Wallets for AgentCore payments** listing in AWS Marketplace. This subscription is required for Coinbase regardless of whether you use Quick create or the manual flow. This requires the AWS managed policy [AWSMarketplaceManageSubscriptions](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSMarketplaceManageSubscriptions.html). With this subscription, your Coinbase wallet usage charges are consolidated into your monthly AWS bill based on Coinbase’s [pricing](https://docs.cdp.coinbase.com/wallets/pricing) on the Coinbase website. There are no additional charges or obligations for the subscription. For more information, see [Subscribe to Coinbase Wallets for AgentCore payments in AWS Marketplace](payments-marketplace-subscription.md).

1. Log in to the [Coinbase Developer Platform](https://portal.cdp.coinbase.com/) and create or log in to your account. Select a project.

1.  Navigate to your [**API Keys**](https://portal.cdp.coinbase.com/projects/api-keys) dashboard, choose **Create secret API Key**, and note the following values. Go back to your project.


<table>
<thead>
  <tr><th>Credential</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td> <code>API Key ID</code> </td><td>The public identifier for your CDP project</td></tr>
  <tr><td> <code>API Key Secret</code> </td><td>The private secret used to sign API requests to the CDP control plane</td></tr>
</tbody>
</table>
  
![Coinbase CDP API key generation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/images/payments/coinbase-api-key.png)

1.  Under **Products** > **Wallets** > **Non-custodial Wallet** > **Security**, choose **Generate new** under **Generate Wallet secret** and note the following value:


<table>
<thead>
  <tr><th>Credential</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td> <code>Wallet Secret</code> </td><td>A specialized secret for cryptographic wallet operations such as deriving addresses and signing transactions</td></tr>
</tbody>
</table>
  
![Coinbase CDP Wallet secret generation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/images/payments/coinbase-wallet-secret.png)

1. Under **Products** > **Wallets** > **Non-custodial Wallet** > **Security**, enable **Delegated signing**.

![Coinbase dashboard for Delegation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/images/payments/coinbase-delegation.png)


## Privy credentials
<a name="payments-prereq-privy"></a>

If you plan to use Privy for user-owned embedded wallet flows, obtain the following credentials from the [Privy Dashboard](https://docs.privy.io/authentication/overview#api-authentication). The [Privy AgentCore SDK on GitHub](https://github.com/privy-io/aws-agentcore-sdk) provides a reference frontend for onramping funds and granting agent permissions.

1. Create a **dedicated** Privy app for AgentCore operations at [dashboard.privy.io](https://dashboard.privy.io/). Do not reuse Privy apps that serve other purposes.

1. Copy the **App ID** and **App Secret** from your app settings.

1. In your Privy app, navigate to **Wallet Infrastructure** > **Authorization** and choose **New Key** to generate a P-256 key pair. Note the following values:


<table>
<thead>
  <tr><th>Credential</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td> <code>App ID</code> </td><td>Your Privy application identifier, sent as the <code>privy-app-id</code> header on API calls</td></tr>
  <tr><td> <code>App Secret</code> </td><td>Secret credential paired with the App ID, used for server-to-server Basic Auth</td></tr>
  <tr><td> <code>Authorization ID</code> (Signer ID)</td><td>The public key identifier from the generated P-256 key pair</td></tr>
  <tr><td> <code>Authorization Private Key</code> </td><td>The private key from the generated P-256 key pair, used for signing wallet operations.</td></tr>
</tbody>
</table>


![Privy key dialog for AgentCore payments](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/images/payments/privy-keys.png)


### Security best practices for Privy credentials
<a name="_security_best_practices_for_privy_credentials"></a>

 **Create a dedicated Privy app for AgentCore** 

Create a separate Privy app that is used exclusively for AgentCore payments. This reduces the scope of credentials and simplifies auditing of wallet operations.

 **Restrict secret access to AgentCore services** 

When you store your Privy `App Secret` in AgentCore Identity as a PaymentCredentialProvider, ensure that only the AgentCore payments service role can retrieve the secret. Do not grant access to the underlying secret in AWS Secrets Manager to any other IAM principals. The following resource policy on the secret restricts access to the AgentCore service role:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Deny",
            "Principal": "*",
            "Action": "secretsmanager:GetSecretValue",
            "Resource": "*",
            "Condition": {
                "StringNotEquals": {
                    "aws:PrincipalArn": "arn:aws:iam::111122223333:role/AgentCorePaymentsResourceRetrievalRole"
                }
            }
        }
    ]
}
```

**Warning**  
If Privy secrets are accessible to principals beyond the AgentCore service role, a compromised IAM identity could retrieve the secrets and execute unauthorized wallet operations outside of AgentCore’s budget enforcement and audit controls.

 **Rotate secrets regularly** 

Rotate your Privy credentials on a regular schedule to reduce the window of exposure for any compromised secret.


| Credential | Recommended rotation frequency | 
| --- | --- | 
|  `App Secret`  | Every 90 days | 
|  `Authorization Private Key`  | Every 90 days | 
|  `App ID`  | Does not require rotation (public identifier) | 
|  `Authorization ID`  | Rotates automatically when you generate a new key pair | 

To rotate credentials:

1. Generate a new key pair or App Secret in the Privy Dashboard.

1. Update the PaymentCredentialProvider in AgentCore Identity with the new values.

1. Verify that payment operations succeed with the new credentials.

1. Revoke the old credentials in the Privy Dashboard.

**Note**  
Plan for a brief overlap period where both old and new credentials are active. This prevents downtime during rotation.

### Create a payment auth in the console
<a name="payments-setup-pm-console-outbound-auth"></a>

When you choose **Create new** next to the connector’s **Payment auth** field, the **Create payment auth** panel opens. In this panel, you configure a new payment auth — a payment credential provider that is stored in AgentCore Identity.

For **Payment auth name**, enter a name. Valid characters are `a–z`, `A–Z`, `0–9`, underscore (`_`), and hyphen (`-`). The name can have up to 128 characters.

For **Payment provider**, choose **Coinbase (CDP)** or **Stripe (Privy)**. For Amazon Pay, Stripe, or PayPal, see [Set up a payment service provider connector in the console](payments-agentic-commerce-setup.md#payments-agentic-commerce-setup-console).

If you choose **Coinbase (CDP)**, choose how to provide the credentials for the payment auth:
+  **Quick create configurations - recommended** — Quick create allows you to link to your Coinbase CDP account and let AgentCore payments create the credentials for you without leaving the AgentCore console. It opens a window to sign up or sign in to your Coinbase CDP account. The service then provisions the Coinbase CDP API key and Wallet secret and stores them as a payment auth on your behalf. You do not generate or paste any keys.
+  **Use existing configurations** — Provide Coinbase CDP credentials that you generated yourself in the [Coinbase Developer Platform](https://docs.cdp.coinbase.com/api-reference/v2/authentication#1-create-client-api-key).

 **Use Quick create** 

If you select **Quick create configurations - recommended**, AgentCore payments creates the payment auth for you after you authorize access through Coinbase. Complete the following steps:

1. Select **Quick create configurations - recommended**.

1. Choose **Create payment auth**. A Coinbase window opens and displays **Coinbase connection in progress**.

1. In the Coinbase window, sign in or sign up with your email address and phone number, and then select or create a Coinbase CDP project.

1. Review the requested access, and then authorize AgentCore payments to create and manage credentials for your Coinbase CDP project.

1. When authorization finishes, the Coinbase window displays **Coinbase connected** and closes. AgentCore payments provisions the Coinbase CDP API key and Wallet secret. The service stores them securely in AWS Secrets Manager and creates the payment auth on your behalf.

**Note**  
Use Quick create with a Coinbase project that has no Wallet Secret. If the Coinbase project that you authorize already has a Wallet Secret, AgentCore payments stops without rotating it. Instead, select **Use existing configurations** and provide your credentials manually.

Because Quick create provisions the credentials for you, they are service-managed and you can replace them at any time without generating keys in Coinbase. For more information, see [Rotate service-managed connector credentials](#payments-rotate-connector-credentials).

 **Use existing configurations** 

If you select **Use existing configurations**, complete the following fields under **Payment provider configurations**, and then choose **Create payment auth**:

1. For **API key ID**, enter the unique identifier for your Coinbase CDP account credentials.

1. For **API key secret**, enter the private key used to authenticate and sign requests to Coinbase CDP.

1. For **Wallet secret**, enter the asymmetric private key used to authenticate sensitive wallet write operations.

**Important**  
If you select **Coinbase** as the provider, your account must have an active AWS Marketplace subscription to the [Coinbase Wallets for AgentCore payments](https://aws.amazon.com/marketplace/pp/prodview-ia2zd5puqyi7g) listing. This is a one-time subscription for an AWS account. With this subscription, your Coinbase wallet usage charges are consolidated into your monthly AWS bill based on Coinbase’s [pricing](https://docs.cdp.coinbase.com/wallets/pricing) on the Coinbase website. Otherwise, connector creation fails with a `SubscriptionRequiredException` (HTTP 403). If you are not subscribed, the console displays a **Subscribe to Coinbase to enable billing through AWS ** alert with a **Subscribe** button that you can use to subscribe without leaving the wizard. For more information, see [Subscribe to Coinbase Wallets for AgentCore payments in AWS Marketplace](payments-marketplace-subscription.md).

If you choose **Stripe (Privy)**, complete the following fields under **Payment provider configurations**, and then choose **Create payment auth**:

1. For **App ID**, enter the unique identifier for your Privy account credentials.

1. For **App secret**, enter the private key used to authenticate and sign requests to the Privy application.

1. For **Authorization ID**, enter the unique identifier for the authorization entity.

1. For **Authorization private key**, enter the private key used to sign authorization requests.

After the payment auth is created, the console selects it for the connector. Choose **Next**.

### More wallet connector examples
<a name="payments-wallet-setup-examples"></a>

The following examples show more ways to create wallet connectors, including Payment Managers with JWT authorization.

**Example**  

------
#### [ AgentCore CLI ]
After you add the Payment Manager (`agentcore add payment-manager`), add a connector. Use Quick create for Coinbase, or add your own Coinbase or Stripe (Privy) credentials.  
 **Coinbase, Quick create (recommended):**   
Quick create provisions the Coinbase credential provider for you, so you do not pass any API keys:  

```bash
agentcore add payment-connector \
  --manager MyPaymentManager \
  --name CoinbaseConnector \
  --quick-create

agentcore deploy
```
 `agentcore deploy` prints `Authorize payment connector "<name>": <url>`. Open the URL in a browser and authorize through Coinbase. The service then provisions the credentials and the connector reaches `READY`.  
 **Coinbase, manual setup:**   
Add a payment credential with your Coinbase CDP keys, then add a connector that uses it. Pass each secret as a `file://` path or as `-` to read it from stdin. The CLI rejects inline secret values.  

```bash
agentcore add credentials payment \
  --name CoinbaseCreds \
  --provider CoinbaseCDP \
  --api-key-id <apiKeyId> \
  --api-key-secret file://cdp-api-key-secret.txt \
  --wallet-secret file://cdp-wallet-secret.txt

agentcore add payment-connector \
  --manager MyPaymentManager \
  --name CoinbaseConnector \
  --credential CoinbaseCreds

agentcore deploy
```
 **Stripe (Privy), manual setup:**   

```bash
agentcore add credentials payment \
  --name PrivyCreds \
  --provider StripePrivy \
  --app-id <appId> \
  --app-secret file://privy-app-secret.txt \
  --authorization-private-key file://privy-authorization-private-key.txt \
  --authorization-id <authorizationId>

agentcore add payment-connector \
  --manager MyPaymentManager \
  --name PrivyConnector \
  --credential PrivyCreds

agentcore deploy
```

------
#### [ AgentCore SDK ]
The AgentCore SDK supports Coinbase **Quick create** (shown first) and manual provisioning. The manual examples that follow pass provider credentials directly. The IAM examples use the convenience method `create_payment_manager_with_connector`, which creates the Payment Manager, credential provider, and connector in a single call. This method does not accept an authorizer configuration, so the JWT examples create each resource separately.  
 **Coinbase, Quick create (recommended):**   
With Quick create, you create the connector with an empty `credential_provider_configurations` list and `provision_mode="QUICK_CREATE"`. The connector returns status `PENDING_AUTHENTICATION` and an authorization URL. After you authorize through Coinbase, the service provisions the credential provider and the connector reaches `READY`.  

```python
import time
import webbrowser

from bedrock_agentcore.payments.client import PaymentClient

payment_client = PaymentClient(region_name="us-east-1")

connector = payment_client.create_payment_connector(
    payment_manager_id="<paymentManagerId>",
    name="CoinbaseConnector",
    connector_type="CoinbaseCDP",
    credential_provider_configurations=[],
    provision_mode="QUICK_CREATE",
)

# Authorize through Coinbase using the returned URL.
webbrowser.open(connector["authorizationUrl"])

# Terminal states that mean provisioning did not succeed.
TERMINAL_FAILURES = {
    "AUTHENTICATION_EXPIRED",
    "AUTHENTICATION_FAILED",
    "AWS_MARKETPLACE_SUBSCRIPTION_REQUIRED",
    "CREATE_FAILED",
}

# Poll until the connector reaches READY or fails.
while True:
    response = payment_client.get_payment_connector(
        payment_manager_id="<paymentManagerId>",
        payment_connector_id=connector["paymentConnectorId"],
    )
    status = response["status"]
    if status == "READY":
        break
    if status in TERMINAL_FAILURES:
        raise RuntimeError(f"Connector provisioning failed: {status}")
    time.sleep(5)
```
The authorization URL is valid for about 10 minutes. If it expires, the connector transitions to `AUTHENTICATION_EXPIRED` and you re-create it.  
 **Coinbase CDP with IAM authorization:**   

```python
from bedrock_agentcore.payments.client import PaymentClient

payment_client = PaymentClient(region_name="us-east-1")

response = payment_client.create_payment_manager_with_connector(
    payment_manager_name="MyPaymentManager",
    payment_manager_description="Payment manager for my agent.",
    authorizer_type="AWS_IAM",
    role_arn="arn:aws:iam::123456789012:role/AgentCorePaymentsResourceRetrievalRole",
    payment_connector_config={
        "name": "CoinbaseConnector",
        "description": "Coinbase CDP connector",
        "payment_credential_provider_config": {
            "name": "MyCoinbaseProvider",
            "credential_provider_vendor": "CoinbaseCDP",
            "credentials": {
                "api_key_id": "your-api-key-id",
                "api_key_secret": "your-api-key-secret",
                "wallet_secret": "your-wallet-secret",
            },
        },
    },
    wait_for_ready=True,
    max_wait=300,
    poll_interval=5,
)

payment_manager = response.get("paymentManager", {})
payment_connector = response.get("paymentConnector", {})
credential_provider = response.get("credentialProvider", {})

payment_manager_arn = payment_manager.get("paymentManagerArn")
payment_connector_id = payment_connector.get("paymentConnectorId")

print(f"Payment Manager ARN: {payment_manager_arn}")
print(f"Connector ID: {payment_connector_id}")
```
 **Coinbase CDP with JWT authorization:**   

```python
from bedrock_agentcore.payments.client import PaymentClient
from bedrock_agentcore.services.identity import IdentityClient

payment_client = PaymentClient(region_name="us-east-1")
identity_client = IdentityClient(region="us-east-1")

manager = payment_client.create_payment_manager(
    name="CoinbasePaymentManagerJWT",
    description="Coinbase Payment Manager (JWT auth)",
    authorizer_type="CUSTOM_JWT",
    role_arn="arn:aws:iam::123456789012:role/AgentCorePaymentsResourceRetrievalRole",
    authorizer_configuration={
        "customJWTAuthorizer": {
            "discoveryUrl": "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_EXAMPLE/.well-known/openid-configuration",
            "allowedClients": ["your-client-id"],
        }
    },
    wait_for_ready=True,
)

provider = identity_client.create_payment_credential_provider(
    name="my-coinbase-provider-jwt",
    credential_provider_vendor="CoinbaseCDP",
    provider_configuration_input={
        "coinbaseCdpConfiguration": {
            "apiKeyId": "your-api-key-id",
            "apiKeySecret": "your-api-key-secret",
            "walletSecret": "your-wallet-secret",
        }
    },
)

connector = payment_client.create_payment_connector(
    payment_manager_id=manager["paymentManagerId"],
    name="coinbase_connector_jwt",
    description="Coinbase Connector (JWT)",
    connector_type="CoinbaseCDP",
    credential_provider_configurations=[
        {"coinbaseCDP": {"credentialProviderArn": provider["credentialProviderArn"]}}
    ],
    wait_for_ready=True,
)

manager_arn = manager["paymentManagerArn"]
connector_id = connector["paymentConnectorId"]
provider_arn = provider["credentialProviderArn"]
```
 **Stripe (Privy) with IAM authorization:**   

```python
from bedrock_agentcore.payments.client import PaymentClient

payment_client = PaymentClient(region_name="us-east-1")

response = payment_client.create_payment_manager_with_connector(
    payment_manager_name="StripePaymentManager",
    payment_manager_description="Stripe + Privy Payment Manager (IAM auth)",
    authorizer_type="AWS_IAM",
    role_arn="arn:aws:iam::123456789012:role/AgentCorePaymentsResourceRetrievalRole",
    payment_connector_config={
        "name": "stripe_privy_connector",
        "description": "Stripe + Privy Connector",
        "payment_credential_provider_config": {
            "name": "my-stripe-privy-provider",
            "credential_provider_vendor": "StripePrivy",
            "credentials": {
                "app_id": "your-privy-app-id",
                "app_secret": "your-privy-app-secret",
                "authorization_private_key": "your-authorization-private-key",
                "authorization_id": "your-authorization-id",
            },
        },
    },
    wait_for_ready=True,
)

manager_arn = response["paymentManager"]["paymentManagerArn"]
connector_id = response["paymentConnector"]["paymentConnectorId"]
provider_arn = response["credentialProvider"]["credentialProviderArn"]
```
 **Stripe (Privy) with JWT authorization:**   

```python
from bedrock_agentcore.payments.client import PaymentClient
from bedrock_agentcore.services.identity import IdentityClient

payment_client = PaymentClient(region_name="us-east-1")
identity_client = IdentityClient(region="us-east-1")

manager = payment_client.create_payment_manager(
    name="StripePaymentManagerJWT",
    description="Stripe + Privy Payment Manager (JWT auth)",
    authorizer_type="CUSTOM_JWT",
    role_arn="arn:aws:iam::123456789012:role/AgentCorePaymentsResourceRetrievalRole",
    authorizer_configuration={
        "customJWTAuthorizer": {
            "discoveryUrl": "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_EXAMPLE/.well-known/openid-configuration",
            "allowedClients": ["your-client-id"],
        }
    },
    wait_for_ready=True,
)

provider = identity_client.create_payment_credential_provider(
    name="my-stripe-privy-provider-jwt",
    credential_provider_vendor="StripePrivy",
    provider_configuration_input={
        "stripePrivyConfiguration": {
            "appId": "your-privy-app-id",
            "appSecret": "your-privy-app-secret",
            "authorizationPrivateKey": "your-authorization-private-key",
            "authorizationId": "your-authorization-id",
        }
    },
)

connector = payment_client.create_payment_connector(
    payment_manager_id=manager["paymentManagerId"],
    name="stripe_privy_connector_jwt",
    description="Stripe + Privy Connector (JWT)",
    connector_type="StripePrivy",
    credential_provider_configurations=[
        {"stripePrivy": {"credentialProviderArn": provider["credentialProviderArn"]}}
    ],
    wait_for_ready=True,
)

manager_arn = manager["paymentManagerArn"]
connector_id = connector["paymentConnectorId"]
provider_arn = provider["credentialProviderArn"]
```

------
#### [  AWS CLI ]
 **Coinbase, Quick create (recommended):**   
With Quick create, you create the connector with an empty credential-provider-configurations list and `--provision-mode QUICK_CREATE`. You do not create a credential provider first.  

```bash
aws bedrock-agentcore-control create-payment-connector \
  --payment-manager-id <paymentManagerId> \
  --name "CoinbaseConnector" \
  --type CoinbaseCDP \
  --credential-provider-configurations '[]' \
  --provision-mode QUICK_CREATE \
  --region us-east-1
```
The response has status `PENDING_AUTHENTICATION` and an `authorizationUrl`. Open the URL, authorize through Coinbase, and then poll `get-payment-connector` until the status is `READY`. The URL is valid for about 10 minutes; if it expires, the connector transitions to `AUTHENTICATION_EXPIRED` and you re-create it.  
The credentials that Quick create provisions are service-managed, so you can replace them on demand with `rotate-payment-connector-credentials`. For more information, see [Rotate service-managed connector credentials](#payments-rotate-connector-credentials).  
 **Manual flow:** With the manual flow, you create a payment credential provider and then reference its ARN when you create the connector. This is the only flow for Stripe (Privy).  
After the Payment Manager is ready, [create a payment credential provider](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-providers.html#payment-credential-provider):  
The following example creates a payment credential provider for Coinbase CDP:  

```bash
aws bedrock-agentcore-control create-payment-credential-provider \
  --name "coinbase-provider" \
  --credential-provider-vendor CoinbaseCDP \
  --provider-configuration-input '{
    "coinbaseCdpConfiguration": {
      "apiKeyId": "your-coinbase-api-key-id",
      "apiKeySecret": "your-coinbase-api-key-secret",
      "walletSecret": "your-coinbase-wallet-secret"
    }
  }' \
  --region us-east-1
```
The following example creates a payment credential provider for Stripe Privy:  

```bash
aws bedrock-agentcore-control create-payment-credential-provider \
  --name "stripe-privy-provider" \
  --credential-provider-vendor StripePrivy \
  --provider-configuration-input '{
    "stripePrivyConfiguration": {
      "appId": "your-stripe-privy-app-id",
      "appSecret": "your-stripe-privy-app-secret",
      "authorizationPrivateKey": "your-stripe-privy-authorization-private-key",
      "authorizationId": "your-stripe-privy-authorization-id"
    }
  }' \
  --region us-east-1
```
After the credential provider is ready, create a connector:  

```bash
aws bedrock-agentcore-control create-payment-connector \
  --payment-manager-id <paymentManagerId> \
  --name "CoinbaseConnector" \
  --type CoinbaseCDP \
  --credential-provider-configurations '[{
    "coinbaseCDP": {
      "credentialProviderArn": "arn:aws:bedrock-agentcore:us-east-1:123456789012:token-vault/default/paymentcredentialprovider/my-cdp-provider"
    }
  }]' \
  --region us-east-1
```

------
#### [  AWS SDK ]
 **Coinbase, Quick create (recommended):**   
With Quick create, you create the connector with an empty `credentialProviderConfigurations` list and `provisionMode="QUICK_CREATE"`. You do not create a credential provider first.  

```python
# Create a Coinbase connector with Quick create
connector = client.create_payment_connector(
    paymentManagerId=payment_manager["paymentManagerId"],
    name="CoinbaseConnector",
    type="CoinbaseCDP",
    credentialProviderConfigurations=[],
    provisionMode="QUICK_CREATE"
)

print(f"Status: {connector['status']}")
print(f"Authorization URL: {connector.get('authorizationUrl')}")
```
The connector returns status `PENDING_AUTHENTICATION` and an `authorizationUrl`. Open the URL, authorize through Coinbase, and then poll `get_payment_connector` until the status is `READY`. The URL is valid for about 10 minutes; if it expires, the connector transitions to `AUTHENTICATION_EXPIRED` and you re-create it.  
The credentials that Quick create provisions are service-managed, so you can replace them on demand with `rotate_payment_connector_credentials`. For more information, see [Rotate service-managed connector credentials](#payments-rotate-connector-credentials).  
 **Manual flow:** With the manual flow, you create a payment credential provider and then reference its ARN when you create the connector. This is the only flow for Stripe (Privy).  
After the Payment Manager reaches `READY` status, create a payment credential provider:  
The following example configures a provider for Coinbase CDP:  

```python
import boto3

client = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

coinbase_provider = client.create_payment_credential_provider(
    name="coinbase-provider",
    credentialProviderVendor="CoinbaseCDP",
    providerConfigurationInput={
        "coinbaseCdpConfiguration": {
            "apiKeyId": "your-coinbase-api-key-id",
            "apiKeySecret": "your-coinbase-api-key-secret",
            "walletSecret": "your-coinbase-wallet-secret"
        }
    }
)
```
The following example configures a provider for Stripe Privy:  

```python
import boto3

client = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

stripe_privy_provider = client.create_payment_credential_provider(
    name="stripe-privy-provider",
    credentialProviderVendor="StripePrivy",
    providerConfigurationInput={
        "stripePrivyConfiguration": {
            "appId": "your-stripe-privy-app-id",
            "appSecret": "your-stripe-privy-app-secret",
            "authorizationPrivateKey": "your-stripe-privy-authorization-private-key",
            "authorizationId": "your-stripe-privy-authorization-id"
        }
    }
)
```
After creating payment credential provider, create a connector:  

```python
# Create PaymentConnector for Coinbase CDP
payment_connector = client.create_payment_connector(
    paymentManagerId=payment_manager["paymentManagerId"],
    name="CoinbaseConnector",
    type="CoinbaseCDP",
    credentialProviderConfigurations=[
        {
            "coinbaseCDP": {
                "credentialProviderArn": "arn:aws:bedrock-agentcore:us-east-1:123456789012:token-vault/default/paymentcredentialprovider/my-cdp-provider"
            }
        }
    ]
)

print(f"Connector ID: {payment_connector['paymentConnectorId']}")
```
For Stripe (Privy), use the `stripePrivy` configuration variant:  

```python
# Create PaymentConnector for Stripe (Privy)
payment_connector = client.create_payment_connector(
    paymentManagerId=payment_manager["paymentManagerId"],
    name="StripePrivyConnector",
    type="StripePrivy",
    credentialProviderConfigurations=[
        {
            "stripePrivy": {
                "credentialProviderArn": "arn:aws:bedrock-agentcore:us-east-1:123456789012:token-vault/default/paymentcredentialprovider/my-privy-provider"
            }
        }
    ]
)
```

------

## Rotate service-managed connector credentials
<a name="payments-rotate-connector-credentials"></a>

When you create a Coinbase connector with **Quick create**, AgentCore payments issues the Coinbase CDP API key and Wallet secret for you and stores them as a payment credential provider in AgentCore Identity, which holds the secret material in AWS Secrets Manager. Because the service owns these credentials, you can replace them on demand with `RotatePaymentConnectorCredentials`, without signing in to the Coinbase Developer Platform or handling key material yourself.

A connector has two service-managed secrets, and you rotate each one for different reasons. Rotate the API key as routine maintenance. Rotate the Wallet secret only when it is compromised or lost. For more information, see [Choose which credentials to rotate](#payments-rotate-secrets).

**Note**  
Rotate credentials from the console, the AgentCore CLI (`agentcore payment connector rotate-credentials`), the AWS CLI, or the AWS SDKs.

### Check whether a connector is eligible
<a name="payments-rotate-eligibility"></a>

Rotation applies only to connectors whose credentials the service manages. The connector’s `provisionMode` field tells you which case you are in:


|  `provisionMode`  | How to rotate | 
| --- | --- | 
|  `QUICK_CREATE`  | Amazon Bedrock AgentCore provisioned the credentials, so they are service-managed. Call `RotatePaymentConnectorCredentials`. | 
|  `MANUAL`  | You provided the credentials, so you own them. Rotate them with the payment service provider first, and then call `UpdatePaymentCredentialProvider` with the new values. | 

 `GetPaymentConnector` and `ListPaymentConnectors` return `provisionMode` and are the authoritative source for it. `GetPaymentConnector` also returns `credentialsUpdatedAt`, the timestamp when the connector’s current service-managed credentials took effect. The service seeds this timestamp with the initial provisioning time and updates it on each rotation. Use it to track credential age. It is absent for `MANUAL` connectors.

In the console, `provisionMode` appears as the **Creation type** column, which shows **Quick Create** or **Manual**. You can find it in the following places:
+ On the **Payments** page, expand a Payment Manager row to list its connectors, and then check the **Creation type** column for the connector.
+ On the Payment Manager details page, in the **Payment connectors** section, check the **Creation type** column.
+ On the connector details page, in the **Payment auth** section, check **Creation type**. This section also shows **Last credentials rotated date**, which is the console equivalent of `credentialsUpdatedAt`.

### Choose which credentials to rotate
<a name="payments-rotate-secrets"></a>

For a Coinbase CDP connector, `credentialsToRotate` takes the `coinbaseCDP` member with one or both of the following secrets. The two secrets serve different purposes and carry different risk, so rotate them separately and for different reasons.


| Secret | When to rotate it | What it affects | 
| --- | --- | --- | 
|  `API_KEY`  | Rotate the Coinbase CDP API key ID and API key secret as routine maintenance, on a regular schedule, and immediately if you suspect that the key was exposed. | The API key authenticates requests to Coinbase. Amazon Bedrock AgentCore registers the replacement key before it removes the previous one, so payment processing is not interrupted. | 
|  `WALLET_SECRET`  | Rotate the Wallet secret only if it is compromised or lost. It is not part of routine maintenance. | The Wallet secret signs wallet write operations, so rotating it affects transaction signing. Coinbase replaces the Wallet secret in place rather than adding a second one, so expect up to one minute during which `ProcessPayment` calls can fail. A Coinbase CDP project has a single Wallet secret, so rotation affects every connector that uses the same project. | 

Rotation replaces the secret on the connector’s payment credential provider. Every connector that uses the same payment auth is affected, not only the connector that you named in the request.

### How rotation works
<a name="payments-rotate-how"></a>

Rotation is synchronous. The operation finishes the rotation before it returns a response, and it rotates only one set of credentials at a time for a given connector. When a secret rotates successfully, the new secret takes effect immediately and the connector stays in the `READY` state. When a secret fails to rotate, the response includes an error and the secret keeps its current value. You can retry the request.

The response returns the connector’s identifiers, its `status` (which is `READY` after a successful rotation), and `lastUpdatedAt`:

```json
{
  "paymentManagerId": "<paymentManagerId>",
  "paymentConnectorId": "<paymentConnectorId>",
  "status": "READY",
  "lastUpdatedAt": "2025-11-04T18:22:41.507000+00:00"
}
```

After a rotation, call `GetPaymentConnector` and confirm that `credentialsUpdatedAt` advanced. Then replace any copy of the previous secret that you use outside Amazon Bedrock AgentCore.

 `RotatePaymentConnectorCredentials` is idempotent. Supply a `clientToken` when you want to retry a request safely, for example from an automated rotation job. Retrying with the same token returns the result of the original rotation instead of issuing another secret.

### Rotate the API key
<a name="payments-rotate-api-key"></a>

Rotate the API key as routine maintenance. Amazon Bedrock AgentCore registers the replacement key with Coinbase before it removes the previous one, so payment processing continues while the rotation runs.

**Example**  

------
#### [ Console ]

1. Open the [Amazon Bedrock AgentCore console](https://console.aws.amazon.com/bedrock-agentcore/).

1. In the navigation pane, under **Connections**, choose **Payments**.

1. Choose the Payment Manager that owns the connector. In the **Payment connectors** section, choose the connector.

1. On the connector details page, choose **Rotate credentials**, and then choose **Rotate API secrets**.
**Note**  
 **Rotate credentials** appears only for connectors that were created with **Quick create**. If the connector uses credentials that you provided, rotate them with Coinbase instead. For more information, see [Check whether a connector is eligible](#payments-rotate-eligibility).

1. In the **Rotate API secrets** dialog box, review the warning. Rotation deletes the current API secrets and creates new ones by using the Coinbase account that you linked with this payment auth. All connectors that use this payment auth are also affected.

1. Choose **Rotate**. The console displays a message that rotation can take up to one minute. When rotation finishes, a success message confirms that the API secrets were rotated.

------
#### [  AWS CLI ]
Confirm that the connector is eligible, and note its current `credentialsUpdatedAt` value:  

```bash
aws bedrock-agentcore-control get-payment-connector \
  --payment-manager-id <paymentManagerId> \
  --payment-connector-id <paymentConnectorId> \
  --region us-east-1
```
Rotate the API key:  

```bash
aws bedrock-agentcore-control rotate-payment-connector-credentials \
  --payment-manager-id <paymentManagerId> \
  --payment-connector-id <paymentConnectorId> \
  --credentials-to-rotate '{"coinbaseCDP": {"secrets": ["API_KEY"]}}' \
  --region us-east-1
```

------
#### [ AgentCore CLI ]
After checking [connector eligibility](#payments-rotate-eligibility), rotate its service-managed API key:  

```bash
agentcore payment connector rotate-credentials \
  --manager-id <paymentManagerId> \
  --connector-id <paymentConnectorId> \
  --secrets API_KEY \
  --region us-east-1
```
 `--secrets` selects credential kinds, not new secret values. The service creates the replacement.

------
#### [  AWS SDK ]

```python
import boto3

client = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

connector = client.get_payment_connector(
    paymentManagerId="<paymentManagerId>",
    paymentConnectorId="<paymentConnectorId>"
)

# Rotation applies only to connectors with service-managed credentials.
if connector.get("provisionMode") != "QUICK_CREATE":
    raise RuntimeError(
        "This connector uses credentials that you provided. Rotate them with the "
        "payment service provider, and then call update_payment_credential_provider."
    )

response = client.rotate_payment_connector_credentials(
    paymentManagerId="<paymentManagerId>",
    paymentConnectorId="<paymentConnectorId>",
    credentialsToRotate={"coinbaseCDP": {"secrets": ["API_KEY"]}}
)

print(f"Status: {response['status']}")
print(f"Rotation completed at: {response['lastUpdatedAt']}")
```

------

### Rotate the Wallet secret
<a name="payments-rotate-wallet-secret"></a>

Rotate the Wallet secret only if it is compromised or lost. A Coinbase CDP project holds a single Wallet secret and Coinbase replaces it in place, so rotation affects transaction signing for every connector that uses the same Coinbase CDP project.

**Important**  
Expect up to one minute of downtime for the `ProcessPayment` API while the Wallet secret rotates. Plan the rotation for a period of low payment activity, and make sure that your agent handles failed payments gracefully.

**Example**  

------
#### [ Console ]

1. Open the [Amazon Bedrock AgentCore console](https://console.aws.amazon.com/bedrock-agentcore/).

1. In the navigation pane, under **Connections**, choose **Payments**.

1. Choose the Payment Manager that owns the connector. In the **Payment connectors** section, choose the connector.

1. On the connector details page, choose **Rotate credentials**, and then choose **Rotate wallet secrets**.

1. In the **Rotate wallet secrets** dialog box, review the warning. Rotation deletes the current Wallet secret and creates a new one by using the Coinbase account that you linked with this payment auth. All connectors that use this payment auth are also affected. Expect up to one minute of downtime for the `ProcessPayment` API.

1. Choose **Rotate**. The console displays a message that rotation can take up to one minute. When rotation finishes, a success message confirms that the Wallet secret was rotated.

------
#### [  AWS CLI ]

```bash
aws bedrock-agentcore-control rotate-payment-connector-credentials \
  --payment-manager-id <paymentManagerId> \
  --payment-connector-id <paymentConnectorId> \
  --credentials-to-rotate '{"coinbaseCDP": {"secrets": ["WALLET_SECRET"]}}' \
  --region us-east-1
```
Confirm that payments succeed after the rotation, because the Wallet secret signs every wallet write operation.

------
#### [ AgentCore CLI ]

```bash
agentcore payment connector rotate-credentials \
  --manager-id <paymentManagerId> \
  --connector-id <paymentConnectorId> \
  --secrets WALLET_SECRET \
  --region us-east-1
```
The same eligibility and downtime requirements apply. Confirm that payments succeed after the rotation.

------
#### [  AWS SDK ]

```python
response = client.rotate_payment_connector_credentials(
    paymentManagerId="<paymentManagerId>",
    paymentConnectorId="<paymentConnectorId>",
    credentialsToRotate={"coinbaseCDP": {"secrets": ["WALLET_SECRET"]}}
)

print(f"Status: {response['status']}")
print(f"Rotation completed at: {response['lastUpdatedAt']}")
```

------

### Rotate both secrets in one request
<a name="payments-rotate-both"></a>

You can also list both secrets in a single request. Amazon Bedrock AgentCore then rotates them one after another in the same request, starting with the API key and followed by the Wallet secret. The same downtime consideration for the Wallet secret applies.

Because the two rotations run in sequence, a failure partway through can leave the API key already rotated while the Wallet secret keeps its current value. The response reports the error. Retry the request to finish the remaining secret.

To keep the two rotations independent, send a separate request for each secret. This is what the console does.

**Example**  

------
#### [  AWS CLI ]

```bash
aws bedrock-agentcore-control rotate-payment-connector-credentials \
  --payment-manager-id <paymentManagerId> \
  --payment-connector-id <paymentConnectorId> \
  --credentials-to-rotate '{"coinbaseCDP": {"secrets": ["API_KEY", "WALLET_SECRET"]}}' \
  --region us-east-1
```

------
#### [ AgentCore CLI ]

```bash
agentcore payment connector rotate-credentials \
  --manager-id <paymentManagerId> \
  --connector-id <paymentConnectorId> \
  --secrets API_KEY WALLET_SECRET \
  --region us-east-1
```
Pass the credential kinds as space-separated values. You can add `--client-token <token>` for idempotent retries; reuse that token only when retrying the same request.

------
#### [  AWS SDK ]

```python
response = client.rotate_payment_connector_credentials(
    paymentManagerId="<paymentManagerId>",
    paymentConnectorId="<paymentConnectorId>",
    credentialsToRotate={
        "coinbaseCDP": {"secrets": ["API_KEY", "WALLET_SECRET"]}
    }
)
```

------

### Errors
<a name="payments-rotate-errors"></a>


| Error | Cause | 
| --- | --- | 
|  `ValidationException`  | The request is not valid for this connector. This includes selecting a secret that the connector does not use, passing an empty secret list, and calling the operation on a connector whose credentials you provided yourself. | 
|  `ConflictException`  | A rotation is already running for this connector, or the connector is not in a state that accepts a rotation. Wait for the connector to return to `READY` and retry. | 
|  `ResourceNotFoundException`  | The payment manager or the payment connector does not exist in this account and AWS Region. | 
|  `AccessDeniedException`  | The caller is not authorized to call `RotatePaymentConnectorCredentials` on the payment manager. See [IAM roles for AgentCore payments](payments-iam-roles.md). | 
|  `ThrottlingException`  | The request was throttled. Retry with exponential backoff. | 

For the complete request and response schema, see [RotatePaymentConnectorCredentials](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_RotatePaymentConnectorCredentials.html) in the API Reference.