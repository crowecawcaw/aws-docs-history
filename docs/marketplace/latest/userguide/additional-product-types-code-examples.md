

# Code examples

RTB Fabric module products and ECR Public products use contract pricing only and aren't metered. AWS RTB Fabric and Amazon ECR Public check the buyer's entitlement, so you don't report usage for these products. If your systems enforce the purchased quantity, you can use the `GetEntitlements` code example to check entitlements. SSE Connect pay-as-you-go products report metered usage with the AWS Marketplace Metering Service, so you can use the `BatchMeterUsage` code example to report usage.

For information about setting up the AWS CLI, along with credentials, see [Configuring the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html) in the *AWS Command Line Interface User Guide*. If you're new to the AWS Python SDK, see the Boto 3 [Quickstart](https://boto3.readthedocs.io/en/latest/guide/quickstart.html).

**Topics**
+ [`BatchMeterUsage` code example](#additional-product-types-batchmeterusage-example)
+ [`GetEntitlements` code example](#additional-product-types-getentitlements-example)

## `BatchMeterUsage` code example
<a name="additional-product-types-batchmeterusage-example"></a>

The following code example is relevant for pay-as-you-go products. The Python example sends a metering record to AWS Marketplace to charge your customers for pay-as-you-go fees. Each usage record includes the buyer's `LicenseArn` and `CustomerAWSAccountId` and doesn't include a product code. You get the `LicenseArn` and `CustomerAWSAccountId` by calling the `ResolveCustomer` operation with the registration token that the SSE Connect service team sends you.

```python
# NOTE: Your application will need to aggregate usage for the
#       customer for the hour and set the quantity as seen below.
#       AWS Marketplace can only accept records for up to 6 hours in the past.
#
# LicenseArn and CustomerAWSAccountId come from calling
# ResolveCustomer with the SSE Connect registration token.
# Don't include a product code in the request.

# Import AWS Python SDK
import boto3
from datetime import datetime, timezone

usageRecord = [{
    'LicenseArn': 'arn:aws:license-manager::123456789012:license:l-exampleLicense12345',
    'Timestamp': datetime.now(timezone.utc).replace(minute=0, second=0, microsecond=0),
    'CustomerAWSAccountId': '111122223333',
    'Dimension': 'string',
    'Quantity': 123
}]

marketplaceClient = boto3.client('meteringmarketplace', region_name='us-east-1')

response = marketplaceClient.batch_meter_usage(
    UsageRecords=usageRecord
)
```

For more information about `BatchMeterUsage`, see [BatchMeterUsage](https://docs.aws.amazon.com/marketplacemetering/latest/APIReference/API_BatchMeterUsage.html) in the *AWS Marketplace Metering Service API Reference*.

### Example – BatchMeterUsage response
<a name="additional-product-types-batchmeterusage-example-response"></a>

```python
{
    'Results': [
        {
            'UsageRecord': {
                'Timestamp': datetime(2015, 1, 1),
                'CustomerAWSAccountId': 'string',
                'Dimension': 'string',
                'Quantity': 123,
                'LicenseArn': 'string'
            },
            'MeteringRecordId': 'string',
            'Status': 'Success' | 'CustomerNotSubscribed' | 'DuplicateRecord'
        },
    ],
    'UnprocessedRecords': [
        {
            'Timestamp': datetime(2015, 1, 1),
            'CustomerAWSAccountId': 'string',
            'Dimension': 'string',
            'Quantity': 123,
            'LicenseArn': 'string'
        }
    ]
}
```

## `GetEntitlements` code example
<a name="additional-product-types-getentitlements-example"></a>

The following code example is relevant for contract agreements. The Python example verifies that a customer has an active entitlement and returns the purchased quantity.

```python
# Import AWS Python SDK
import boto3

marketplaceClient = boto3.client('marketplace-entitlement', region_name='us-east-1')

# Filter entitlements for a specific buyer
#
# productCode is available from describe-entity after you release
# the product to the Limited state
entitlement = marketplaceClient.get_entitlements({
    'ProductCode': 'productCode',
    'Filter' : {
        # Option 1: Using CustomerAWSAccountId (preferred)
        'CUSTOMER_AWS_ACCOUNT_ID': [
            'awsAccountId',
        ]
        # Option 2: Using LICENSE_ARN (to get entitlements for the license)
        # 'LICENSE_ARN': [
        #     'licenseARN',
        # ]
    },
    'NextToken' : 'string',
    'MaxResults': 123
})

# TODO: Verify the dimension a customer is subscribed to and the quantity,
# if applicable
```

For more information about `GetEntitlements`, see [GetEntitlements](https://docs.aws.amazon.com/marketplaceentitlement/latest/APIReference/API_GetEntitlements.html) in the *AWS Marketplace Entitlement Service API Reference*.

### Example – GetEntitlements response
<a name="additional-product-types-getentitlements-example-response"></a>

The returned value corresponds to the dimensions created when you created the product in AWS Partner Central or with the Catalog APIs.

```json
{
   "Entitlements": [
      {
         "CustomerIdentifier": "string",
         "CustomerAWSAccountId": "string",
         "Dimension": "string",
         "ExpirationDate": number,
         "ProductCode": "string",
         "LicenseArn": "string",
         "Value": {
            "BooleanValue": boolean,
            "DoubleValue": number,
            "IntegerValue": number,
            "StringValue": "string"
         }
      }
   ],
   "NextToken": "string"
}
```