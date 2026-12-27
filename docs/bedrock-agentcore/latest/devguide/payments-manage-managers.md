

# Manage Payment Managers and connectors

After you create a Payment Manager and add connectors, you can check their lifecycle states, and get, list, and delete Payment Managers and connectors.

## Payment Manager lifecycle states
<a name="payments-setup-pm-lifecycle"></a>

After creation, the Payment Manager transitions through the following states:


| State | Description | 
| --- | --- | 
|  `CREATING`  | Initial state during provisioning. | 
|  `READY`  | Payment Manager is operational and accepting connector configurations. | 
|  `UPDATING`  | A configuration change is being applied. | 
|  `DELETING`  | Deletion is in progress. | 
|  `CREATE_FAILED`  | Provisioning failure. | 
|  `UPDATE_FAILED`  | Update operation failure. | 
|  `DELETE_FAILED`  | Delete operation failure. | 

## Payment Connector lifecycle states
<a name="payments-setup-connector-lifecycle"></a>

A Payment Connector transitions through the following states. The `PENDING_AUTHENTICATION`, `PROVISIONING`, `AUTHENTICATION_EXPIRED`, and `AUTHENTICATION_FAILED` states apply to the Coinbase **Quick create** flow.


| State | Description | 
| --- | --- | 
|  `CREATING`  | Initial state while the connector is being provisioned. | 
|  `PENDING_AUTHENTICATION`  | Quick create only. The connector is waiting for you to authorize through Coinbase using the returned `authorizationUrl`. | 
|  `PROVISIONING`  | Quick create only. Authorization succeeded and the service is provisioning the credential provider. | 
|  `READY`  | The connector is operational and can process payments. | 
|  `UPDATING`  | A configuration change is being applied. | 
|  `DELETING`  | Deletion is in progress. | 
|  `AUTHENTICATION_EXPIRED`  | Quick create only. The `authorizationUrl` expired (about 10 minutes) before authorization completed. Re-create the connector to get a fresh URL. | 
|  `AUTHENTICATION_FAILED`  | Quick create only. Authorization through Coinbase did not complete successfully. | 
|  `AWS_MARKETPLACE_SUBSCRIPTION_REQUIRED`  | Coinbase requires an active AWS Marketplace subscription. Subscribe to the **Coinbase Wallets for AgentCore payments** listing and retry. | 
|  `CREATE_FAILED`  | Provisioning failure. | 
|  `UPDATE_FAILED`  | Update operation failure. | 
|  `DELETE_FAILED`  | Delete operation failure. | 

## Get a Payment Manager
<a name="payments-setup-pm-get"></a>

**Example**  

------
#### [ AgentCore CLI ]

```bash
agentcore payment manager get --id <paymentManagerId>
```
For a Payment Manager in your project, run `agentcore status --json`. The Payment Manager ID is the last segment of its `arn`, and the connector IDs are under its `children`.

------
#### [ AgentCore SDK ]

```python
from bedrock_agentcore.payments.client import PaymentClient

payment_client = PaymentClient(region_name="us-east-1")
response = payment_client.get_payment_manager(
    payment_manager_id="<paymentManagerId>"
)
print(f"Status: {response['status']}")
```

------
#### [  AWS CLI ]

```bash
aws bedrock-agentcore-control get-payment-manager \
  --payment-manager-id <paymentManagerId> \
  --region us-east-1
```

------
#### [  AWS SDK ]

```python
import boto3

client = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

response = client.get_payment_manager(
    paymentManagerId="<paymentManagerId>"
)
print(f"Status: {response['status']}")
```

------

## List Payment Managers
<a name="_list_payment_managers"></a>

**Example**  

------
#### [ AgentCore CLI ]

```bash
agentcore payment manager list
```

------
#### [ AgentCore SDK ]

```python
from bedrock_agentcore.payments.client import PaymentClient

payment_client = PaymentClient(region_name="us-east-1")
response = payment_client.list_payment_managers()
for pm in response['paymentManagers']:
    print(f"{pm['name']} - {pm['status']}")
```

------
#### [  AWS CLI ]

```bash
aws bedrock-agentcore-control list-payment-managers \
  --region us-east-1
```

------
#### [  AWS SDK ]

```python
import boto3

client = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

response = client.list_payment_managers()
for pm in response['paymentManagers']:
    print(f"{pm['name']} - {pm['status']}")
```

------

## Delete a Payment Manager
<a name="_delete_a_payment_manager"></a>

**Example**  

------
#### [ AgentCore CLI ]

```bash
agentcore remove payment-manager --name MyPaymentManager
agentcore remove credential --name CoinbaseCreds
agentcore deploy
```
Removing the Payment Manager also removes its connectors. If you added a payment credential for a manual connector, remove it too (`CoinbaseCreds` or `PrivyCreds`). Quick create adds no credential to your project, so skip that command. The `remove` commands update local configuration. The follow-up `deploy` tears down the payment infrastructure in your account.

------
#### [ AgentCore SDK ]

```python
from bedrock_agentcore.payments.client import PaymentClient

payment_client = PaymentClient(region_name="us-east-1")
payment_client.delete_payment_manager(
    payment_manager_id="<paymentManagerId>"
)
```

------
#### [  AWS CLI ]

```bash
aws bedrock-agentcore-control delete-payment-manager \
  --payment-manager-id <paymentManagerId> \
  --region us-east-1
```

------
#### [  AWS SDK ]

```python
import boto3

client = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

client.delete_payment_manager(
    paymentManagerId="<paymentManagerId>"
)
```

------

## Get a payment connector
<a name="payments-setup-connector-get"></a>

The response includes the connector’s status and provider type. It doesn’t include credential values.

**Example**  

------
#### [ AgentCore CLI ]

```bash
agentcore payment connector get \
  --manager-id <paymentManagerId> \
  --connector-id <paymentConnectorId>
```

------
#### [ AgentCore SDK ]

```python
from bedrock_agentcore.payments.client import PaymentClient

payment_client = PaymentClient(region_name="us-east-1")
response = payment_client.get_payment_connector(
    payment_manager_id="<paymentManagerId>",
    payment_connector_id="<paymentConnectorId>"
)
print(f"{response['name']} ({response['providerType']}) - {response['status']}")
```

------
#### [  AWS CLI ]

```bash
aws bedrock-agentcore-control get-payment-connector \
  --payment-manager-id <paymentManagerId> \
  --payment-connector-id <paymentConnectorId> \
  --region us-east-1
```

------
#### [  AWS SDK ]

```python
import boto3

client = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

response = client.get_payment_connector(
    paymentManagerId="<paymentManagerId>",
    paymentConnectorId="<paymentConnectorId>"
)
print(f"{response['name']} ({response['type']}) - {response['status']}")
```

------

## List payment connectors
<a name="payments-setup-connector-list"></a>

**Example**  

------
#### [ AgentCore CLI ]

```bash
agentcore payment connector list --manager-id <paymentManagerId>
```

------
#### [ AgentCore SDK ]

```python
from bedrock_agentcore.payments.client import PaymentClient

payment_client = PaymentClient(region_name="us-east-1")
response = payment_client.list_payment_connectors(
    payment_manager_id="<paymentManagerId>"
)
for connector in response['paymentConnectors']:
    print(f"{connector['name']} ({connector['providerType']}) - {connector['status']}")
```

------
#### [  AWS CLI ]

```bash
aws bedrock-agentcore-control list-payment-connectors \
  --payment-manager-id <paymentManagerId> \
  --region us-east-1
```

------
#### [  AWS SDK ]

```python
import boto3

client = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

response = client.list_payment_connectors(
    paymentManagerId="<paymentManagerId>"
)
for connector in response['paymentConnectors']:
    print(f"{connector['name']} ({connector['type']}) - {connector['status']}")
```

------

## Delete a payment connector
<a name="payments-setup-connector-delete"></a>

If you created the connector’s payment auth (payment credential provider) yourself, deleting the connector doesn’t delete it. If no other connector uses the payment auth, delete it separately in AgentCore Identity.

**Example**  

------
#### [ AgentCore CLI ]

```bash
agentcore remove payment-connector --name MyConnector --manager MyPaymentManager
agentcore deploy
```
The `remove` command updates local configuration. The follow-up `deploy` deletes the connector in your account.

------
#### [ AgentCore SDK ]

```python
from bedrock_agentcore.payments.client import PaymentClient

payment_client = PaymentClient(region_name="us-east-1")
payment_client.delete_payment_connector(
    payment_manager_id="<paymentManagerId>",
    payment_connector_id="<paymentConnectorId>"
)
```

------
#### [  AWS CLI ]

```bash
aws bedrock-agentcore-control delete-payment-connector \
  --payment-manager-id <paymentManagerId> \
  --payment-connector-id <paymentConnectorId> \
  --region us-east-1
```

------
#### [  AWS SDK ]

```python
import boto3

client = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

client.delete_payment_connector(
    paymentManagerId="<paymentManagerId>",
    paymentConnectorId="<paymentConnectorId>"
)
```

------