

# Request access to models

Access to many Amazon Bedrock foundation models is enabled by default with the correct AWS Marketplace permissions. To get started, simply select a model from the model catalog in the Amazon Bedrock console and open it in the playground or invoke the model using the [InvokeModel](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html) or [Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) API operations. For information about the different models supported in Amazon Bedrock, see [Amazon Bedrock foundation model information](https://docs.aws.amazon.com/bedrock/latest/userguide/foundation-models-reference.html). For information about model pricing, see [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/).

Default model access applies in all commercial AWS Regions where the model is supported. For programmatic access to third-party models, see [Manage model access using SDK and CLI](#model-access-modify). 

**Additional account-level access**  
Some models require additional account-level access. Completing model activation requirements, such as AWS Marketplace subscription and provider prerequisites, doesn't grant this additional access. Access is determined separately for each AWS account, so accounts in the same AWS Organization can have different access. If you complete the activation requirements and verify that the model is supported in the AWS Region but still receive an `AccessDeniedException`, contact [AWS Sales](https://aws.amazon.com/contact-us/sales-support/) for additional access options.

**Understanding automatic model access**  
When you invoke a third-party model for the first time in your account, Amazon Bedrock automatically initiates the subscription process in the background. During this setup period (up to 15 minutes), your API calls may succeed temporarily while the subscription is being finalized. If any prerequisites are missing, the subscription attempt fails and subsequent API calls will return `AccessDeniedException`. After granting the necessary permissions, it may take up to 2 minutes for the subscription to complete. During this time, API calls may continue to return `AccessDeniedException`. Once the subscription is complete, subsequent invocations can proceed if your account has access to the model. To avoid subscription failures, verify all prerequisites before invoking models in production.  
**Prerequisites for successful model access:**  
**AWS Marketplace permissions**: Your IAM role must have `aws-marketplace:Subscribe`, `aws-marketplace:Unsubscribe`, and `aws-marketplace:ViewSubscriptions` permissions. See [Grant IAM permissions to request access to Amazon Bedrock foundation models with a product ID](#model-access-permissions) for details.
**Anthropic models**: For Anthropic models earlier than Claude Opus 4.7, you must complete the First Time Use (FTU) form before invoking the model. This requirement does not apply to Anthropic models accessed through the `bedrock-mantle` endpoint. For more information, see [Step 2: [Anthropic models only] Put use case for first-time user](#model-access-sdk-step2).
**Valid payment method**: Your AWS account must have a valid payment method configured for AWS Marketplace purchases.
**Private offers:** Automatic subscription always uses the model's public offer, even if a private offer is pending. Usage before you accept the private offer is billed at public rates. If you expect a private offer, block the model until you accept it, as described in [Block access to a model](#model-access-prevent-usage). After you accept, remove the block when `GetFoundationModelAvailability` returns an `agreementAvailability` status of `AVAILABLE`.  
**Where the first invocation has to come from:** The invocation that initiates the subscription is authorized like any other `bedrock:InvokeModel` request, against the policies that apply to the principal making it. If those policies restrict `bedrock:InvokeModel` with condition keys, the invocation has to be made by a principal, and from a request context, that satisfies them. Otherwise it fails with `AccessDeniedException` and the subscription isn't initiated. For example, if the permission is scoped with an `IpAddress` condition on `aws:SourceIp`, make the first invocation from a host whose address the condition permits.  
The address that a host reports for itself isn't always the address that AWS records as `aws:SourceIp`, and it can differ between requests from the same host. To find the value that your condition has to permit, read the `sourceIPAddress` field of the CloudTrail event for the invocation, as described in [Monitor Amazon Bedrock API calls using CloudTrail](logging-using-cloudtrail.md). Also note that `aws:SourceIp` isn't present in the request context when the request is made through a VPC endpoint, and that network context is redacted when an AWS service calls Amazon Bedrock on your behalf. In both cases an `IpAddress` condition on that key can't be satisfied. For more information, see [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) in the *IAM User Guide*.

**Note**  
Anthropic requires first-time customers to submit use case details before invoking a model earlier than Claude Opus 4.7, once per account or once at the organization's management account. This requirement does not apply to Anthropic models accessed through the `bedrock-mantle` endpoint. You can submit use case details by selecting an Anthropic model from the model catalog in the Amazon Bedrock console or calling the `PutUseCaseForModelAccess` API command. In most cases, access to the model is granted as soon as use case details are successfully submitted. Submission doesn't always complete immediately, however. The model agreement can enter a pending state, during which invoking the model continues to return `AccessDeniedException` even though your submission succeeded. AWS sends you an email when the agreement finishes being set up. To check the state of your submission rather than waiting, call `GetFoundationModelAvailability` and read the `agreementAvailability` status, as described in [Step 4: Get foundation model availability](#model-access-sdk-step4). The form submission at the root account will be inherited by other accounts in the same AWS Organization.  
The use case form requires a description of your intended use and a website URL. If you are an individual developer or student without a company website, you can provide a personal portfolio, GitHub profile, or project URL that describes your use case.

**Note**  
For 3P models, by invoking/using the model for the first time you are agreeing to the applicable End User License Agreement. For more information, see [AWS Service Terms](https://aws.amazon.com/service-terms/) and [Serverless Third-Party Model License Agreements](https://aws.amazon.com/legal/bedrock/third-party-models/).  
If your organization must review the EULA before anyone uses a model, block the model first, as described in [Block access to a model](#model-access-prevent-usage). Remove the block after you agree to the terms.

**Topics**
+ [Request access to models using the console](#model-access-console)
+ [Grant IAM permissions to request access to Amazon Bedrock foundation models with a product ID](#model-access-permissions)
+ [Manage model access using SDK and CLI](#model-access-modify)
+ [Access Amazon Bedrock foundation models in AWS GovCloud (US)](#model-access-govcloud)

## Request access to models using the console
<a name="model-access-console"></a>

If you are signed in to the AWS Management Console, you can complete the model access requirements without using the AWS CLI or an SDK. Open the [Amazon Bedrock console](https://console.aws.amazon.com/bedrock/home) and use the following paths.
+ **Most models** – Choose **Model catalog** in the navigation pane, choose a model, and then open it in the playground. Amazon Bedrock starts the subscription for you on the first invocation, so there is no access request to submit. Your identity still needs the AWS Marketplace permissions described in [Grant IAM permissions to request access to Amazon Bedrock foundation models with a product ID](#model-access-permissions).
+ **Anthropic models** – For models earlier than Claude Opus 4.7, submit your first-time use case details before you invoke the model. Choose an Anthropic model from **Model catalog** and open it in the playground, or go to the [Anthropic providers page](https://console.aws.amazon.com/bedrock/home#/providers/anthropic), and then complete the form. If the management account for your organization has already submitted these details, you can use Anthropic models right away.
+ **AWS Marketplace permissions** – Attach the policy described in [Grant IAM permissions to request access to Amazon Bedrock foundation models with a product ID](#model-access-permissions) in the [IAM console](https://console.aws.amazon.com/iam).

**Note**  
The **Model access** page under **Bedrock configurations** applies to AWS GovCloud (US). In commercial AWS Regions, access to most models is enabled on first use and there is no access request to submit on that page. For the GovCloud procedure, see [Access Amazon Bedrock foundation models in AWS GovCloud (US)](#model-access-govcloud).

## Grant IAM permissions to request access to Amazon Bedrock foundation models with a product ID
<a name="model-access-permissions"></a>

You can manage model access permissions by creating custom IAM policies. To modify access to Amazon Bedrock foundation models, you first need to attach an identity-based IAM policy with the following [AWS Marketplace actions](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsmarketplace.html#awsmarketplace-actions-as-permissions) to the IAM role that allows access to Amazon Bedrock.

When you first invoke an Amazon Bedrock serverless model served from AWS Marketplace in an account, Bedrock attempts to automatically enable the model for your account. For this auto-enablement to work, AWS Marketplace permissions are required.

If you can’t assume AWS Marketplace permission, someone with AWS Marketplace permissions must enable the model for the account as a one-time step (either manually or through auto-enablement). After the model is enabled, you can invoke the model without needing AWS Marketplace permissions. Users don't need AWS Marketplace subscription permissions to invoke models after they've been enabled. These permissions are only required the first time a model is being used in an account.

Access to Amazon Bedrock serverless foundation models with a product ID is controlled by the following IAM actions:



| IAM action | Description | Applies to which models | 
| --- | --- | --- | 
| aws-marketplace:Subscribe | Allows an IAM entity to subscribe to AWS Marketplace products, including Amazon Bedrock foundation models. | Only Amazon Bedrock serverless models that have a product ID in AWS Marketplace. | 
| aws-marketplace:Unsubscribe | Allows an IAM identity to unsubscribe from AWS Marketplace products, including Amazon Bedrock foundation models. | Only Amazon Bedrock serverless models that have a product ID in AWS Marketplace. | 
| aws-marketplace:ViewSubscriptions | Allows an IAM identity to return a list of AWS Marketplace products, including Amazon Bedrock foundation models. | Only Amazon Bedrock serverless models that have a product ID in AWS Marketplace. | 

**Note**  
For the `aws-marketplace:Subscribe` action only, you can use the `aws-marketplace:ProductId` [condition key](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsmarketplace.html#awsmarketplace-policy-keys) to restrict subscription to specific models.

**For an IAM identity to request access to models with a product ID**  
The identity must have a policy attached that allows `aws-marketplace:Subscribe`.

**Note**  
If an identity has already subscribed to a model in one AWS Region, the model becomes available for the identity to request access in all AWS Regions in which the model is available, even if `aws-marketplace:Subscribe` is denied for other Regions.

For information on creating the policy, see [Quickstart](getting-started.md).

For the `aws-marketplace:Subscribe` action only, you can use the `aws-marketplace:ProductId` [condition key](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsmarketplace.html#awsmarketplace-policy-keys) to restrict subscription to specific models.

**Note**  
Models from the following providers aren't sold through AWS Marketplace and don't have product keys, so you can't scope the `aws-marketplace` actions to them:  
Amazon
DeepSeek
Google
Meta
MiniMax
Mistral AI
Moonshot AI
NVIDIA
Qwen
xAI
Z.AI
Some providers sell only part of their model catalog through AWS Marketplace. The following models don't have product keys even though other models from the same provider do:  
OpenAI open-weight models: gpt-oss-120b, gpt-oss-20b, gpt-oss-safeguard-120b, and gpt-oss-safeguard-20b. These models are available to all Amazon Bedrock users and don't require a AWS Marketplace subscription.
Writer Palmyra Vision 7B.
This list covers providers whose models have no product key at all. It isn't a complete list of models without a documented product ID. To check a specific model, see the **Marketplace product ID** field on its model card in [models at a glance](model-cards.md). If a model's card doesn't show that field, scope your policy by model ID instead.  
You can still block these models by denying the actions that invoke them on both the `bedrock-runtime` and `bedrock-mantle` endpoints. For an example, see [Block access to a model](#model-access-prevent-usage).

Select a section to see IAM policy examples for a specific use case:

**Topics**
+ [Prevent an identity from requesting access to a model with a product ID](#model-access-prevent-subscription)
+ [Block access to a model](#model-access-prevent-usage)
+ [Manage access across your organization](#model-access-organization)

### Prevent an identity from requesting access to a model with a product ID
<a name="model-access-prevent-subscription"></a>

To prevent an IAM entity from requesting access to a specific model that has a product ID, attach an IAM policy to the user that denies the `aws-marketplace:Subscribe` action and scope the `Condition` field to the product ID of the model.

For example, you can attach the following policy to an identity to prevent it from subscribing to the Anthropic Claude 3.5 Sonnet model:

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Deny",
            "Action": [
                "aws-marketplace:Subscribe"
            ],
            "Resource": "*",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws-marketplace:ProductId": [
                        "prod-m5ilt4siql27k"
                    ]
                }
            }
        }
    ]
}
```

------

**Note**  
This policy doesn't block the model. Amazon Bedrock subscribes the account automatically on first invocation, and a subscription in one Region applies in all Regions. To block a model, see [Block access to a model](#model-access-prevent-usage).

### Block access to a model
<a name="model-access-prevent-usage"></a>

To block a model, deny the actions that invoke it. A deny applies whether or not the account is subscribed, so you can use it before the model is first used, after you cancel a subscription, or until you accept a private offer. Attach the policy to IAM identities, or apply it as a service control policy (SCP) to accounts in your organization. SCPs don't apply to the management account, so use an IAM policy there.

Include a statement for each endpoint:
+ `bedrock-runtime` – Deny `bedrock:*` on the foundation model ARN. This covers `bedrock:InvokeModel` (also used by `Converse`), `bedrock:InvokeModelWithResponseStream` (also used by `ConverseStream`), and `bedrock:CreateModelInvocationJob` (batch inference), including requests made through inference profiles.
+ `bedrock-mantle` – Deny `bedrock-mantle:CreateInference`, `bedrock-mantle:CountTokens`, and `bedrock-mantle:CreateFineTuningJob`. These actions don't take a model ARN, so scope them with the `bedrock-mantle:Model` condition key and the model ID that the `bedrock-mantle` endpoint uses.

The following policy blocks Anthropic Claude Haiku 4.5 on both endpoints in all AWS Regions:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Deny",
            "Action": "bedrock:*",
            "Resource": "arn:aws:bedrock:*::foundation-model/anthropic.claude-haiku-4-5-20251001-v1:0"
        },
        {
            "Effect": "Deny",
            "Action": [
                "bedrock-mantle:CreateInference",
                "bedrock-mantle:CountTokens",
                "bedrock-mantle:CreateFineTuningJob"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "bedrock-mantle:Model": "anthropic.claude-haiku-4-5"
                }
            }
        }
    ]
}
```

### Manage access across your organization
<a name="model-access-organization"></a>

To share a private offer with member accounts, distribute it with License Manager grants, as described in [Manage model subscriptions across your organization](managed-entitlements.md). Grants control pricing, not access. To block member accounts, use an IAM policy or an SCP, as described in [Block access to a model](#model-access-prevent-usage). For what happens to a member account when you delete or deactivate a grant, see [Grant management](managed-entitlements-faq.md#managed-entitlements-faq-management) in the managed entitlements FAQ.

## Manage model access using SDK and CLI
<a name="model-access-modify"></a>

Model access can be managed using SDK in addition to invoking the model. Below steps can be used to create/delete model access as well as check if access already exists or not. Note this is applicable only for third-party models.

**Important**  
By invoking or using a third-party model, you are implicitly agreeing to the applicable End User License Agreement (EULA). For more information, see [Serverless Third-Party Model License Agreements](https://aws.amazon.com/legal/bedrock/third-party-models/).

Follow these steps to manage model access programmatically:
+ [Prerequisites](#model-access-sdk-prerequisites)
+ [Step 1: List foundation model agreement offers](#model-access-sdk-step1)
+ [Step 2: [Anthropic models only] Put use case for first-time user](#model-access-sdk-step2)
+ [Step 3: Create foundation model agreement](#model-access-sdk-step3)
+ [Step 4: Get foundation model availability](#model-access-sdk-step4)
+ [[Optional] Step 5: Delete foundation model agreement](#model-access-sdk-step5)

### Prerequisites
<a name="model-access-sdk-prerequisites"></a>
+ Attach the [AmazonBedrockFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonBedrockFullAccess.html) policy to the IAM user/role used for the SDK/CLI.
+ Bedrock SDK Setup: [Set up the AWS SDK for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/sdk-general-information-section.html)

  Note: Below instructions use python3 for the examples
+ If you are using the AWS CLI, these commands require AWS CLI version 2.27.42 or later. Run `aws --version` to check your version and [update if needed](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).
+ Note the modelId of the model for which the access needs to be managed.

### Step 1: List foundation model agreement offers
<a name="model-access-sdk-step1"></a>

Use this API to get the agreement offers for a particular model. This will provide the offerToken used to create model access in next steps.

Documentation
+ API: [ListFoundationModelAgreementOffers](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_ListFoundationModelAgreementOffers.html)
+ CLI Documentation: [list-foundation-model-agreement-offers](https://docs.aws.amazon.com/cli/latest/reference/bedrock/list-foundation-model-agreement-offers.html)

------
#### [ AWS CLI ]

```
aws bedrock list-foundation-model-agreement-offers --model-id <ModelId>
```

------
#### [ Python ]

```python
# Placeholder for modelId
model_id = "<enter model id here>" 
# Placeholder for offerId
offer_id = "<enter offer id here>"
try:
    # offerType= "ALL" means both public and private offers, if offerType isn't defined, the default would be "PUBLIC"
    model_agreement_offers_response = bedrock_client.list_foundation_model_agreement_offers(modelId=model_id,offerType="ALL")
    print(model_agreement_offers_response)
except ClientError as e:
    print(f"Failed to list foundation model offers for modelId: {model_id} due to the following error: {e}")
```

------

### Step 2: [Anthropic models only] Put use case for first-time user
<a name="model-access-sdk-step2"></a>

Used to put the first-time user use-case form required for some Anthropic models. This is a prerequisite for gaining access to those models in the account. This API is only required one time per account or per AWS organization across all commercial regions, with the exception of opt-in regions where this form needs to be filled again. This requirement does not apply to Anthropic models accessed through the `bedrock-mantle` endpoint.

**Note**  
Starting with Claude Opus 4.7, Anthropic models don't require the FTU form. It's still required for earlier models, including Claude Sonnet 4.6, Claude Opus 4.6, Claude Haiku 4.5, and the Claude 3.x models.

Documentation
+ API: [PutUseCaseForModelAccess](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutUseCaseForModelAccess.html)
+ CLI Documentation: [put-use-case-for-model-access](https://docs.aws.amazon.com/cli/latest/reference/bedrock/put-use-case-for-model-access.html)

------
#### [ AWS CLI ]

```
aws bedrock put-use-case-for-model-access \
  --form-data <Base64EncodedFormData>
```

------
#### [ Python ]

```python
# Placeholder for form data, replace the names
COMPANY_NAME = "<enter company name here>"
COMPANY_WEBSITE = "<enter company website here>"
INTENDED_USERS = "1" #for external users
INDUSTRY_OPTION = "<enter industry option here>"
OTHER_INDUSTRY_OPTION = "<enter other industry option here>"
USE_CASES = "<enter use cases here>"
form_data = {
    "companyName": COMPANY_NAME,
    "companyWebsite": COMPANY_WEBSITE,
    "intendedUsers": INTENDED_USERS,
    "industryOption": INDUSTRY_OPTION,
    "otherIndustryOption": OTHER_INDUSTRY_OPTION,
    "useCases": USE_CASES
}
form_data_json = json.dumps(form_data)
model_access_response = bedrock_client.put_use_case_for_model_access(formData=form_data_json)
```

------

For CLI, the form data is base64 encoded json of the form below.

```json
{
    "companyName": COMPANY_NAME,
    "companyWebsite": COMPANY_WEBSITE,
    "intendedUsers": INTENDED_USERS,
    "industryOption": INDUSTRY_OPTION,
    "otherIndustryOption": OTHER_INDUSTRY_OPTION,
    "useCases": USE_CASES
}
```
+ COMPANY\_NAME: String with maximum length of 128
+ COMPANY\_WEBSITE: String with a maximum length of 128
+ INTENDED USERS: Either 0, 1 or 2. 0: Internal, 1: External, 2: Internal\_and\_External
+ INDUSTRY\_OPTION: String with maximum length of 128
+ OTHER\_INDUSTRY\_OPTION: String with maximum length of 128
+ USE\_CASES: String with maximum length of 8192

### Step 3: Create foundation model agreement
<a name="model-access-sdk-step3"></a>

Used to create agreement (access) for the foundation model. Use the offer token and modelId from above.

Documentation
+ API: [CreateFoundationModelAgreement](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_CreateFoundationModelAgreement.html)
+ CLI Documentation: [create-foundation-model-agreement](https://docs.aws.amazon.com/cli/latest/reference/bedrock/create-foundation-model-agreement.html)

------
#### [ AWS CLI ]

```
aws bedrock create-foundation-model-agreement \
  --model-id <ModelId> \
  --offer-token <OfferToken>
```

------
#### [ Python ]

```python
offer_token= ''

for agreement_offer in model_agreement_offers_response['offers']:
    if  agreement_offer['offerId'] == offer_id:
            
            offer_token = agreement_offer['offerToken']
            print(f"offer token found. Offer token is {offer_token}")
            break


if(not offer_token):
    print(f"Offer token for  modelId: {model_id} is not found")
    
foundation_model_agreement_reponse = bedrock_client.create_foundation_model_agreement(offerToken= offer_token , modelId= model_id)
```

------

### Step 4: Get foundation model availability
<a name="model-access-sdk-step4"></a>

Used to check if the foundation model currently has access or not. Use the modelId from above.

Documentation
+ API: [GetFoundationModelAvailability](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_GetFoundationModelAvailability.html)
+ CLI Documentation: [get-foundation-model-availability](https://docs.aws.amazon.com/cli/latest/reference/bedrock/get-foundation-model-availability.html)

------
#### [ AWS CLI ]

```
aws bedrock get-foundation-model-availability \
  --model-id <ModelId>
```

------
#### [ Python ]

```python
model_availability_response = bedrock_client.get_foundation_model_availability(modelId=model_id)
```

------

**Expected response**  
`agreementAvailability` returns a `status` of `AVAILABLE` if access exists, `PENDING` if the agreement is still being set up, `NOT_AVAILABLE` if access doesn't exist, or `ERROR` if the agreement couldn't be completed. When the status is `ERROR`, the `errorMessage` field describes the problem. A status of `PENDING` can occur after you submit Anthropic use case details; invoking the model returns `AccessDeniedException` until the status becomes `AVAILABLE`.

```json
{
  "modelId": "anthropic.claude-sonnet-4-20250514-v1:0",
  "agreementAvailability": {
    "status": "AVAILABLE"
  },
  "authorizationStatus": "AUTHORIZED",
  "entitlementAvailability": "AVAILABLE",
  "regionAvailability": "AVAILABLE"
}
```

### [Optional] Step 5: Delete foundation model agreement
<a name="model-access-sdk-step5"></a>

Used to delete foundation model agreement (access). Use the modelId from above.

**Note**  
Deleting the agreement doesn't block the model, and neither does cancelling the subscription in the AWS Marketplace console. The next invocation from an identity with `aws-marketplace:Subscribe` subscribes the account again to the public offer, even if the cancelled subscription was a private offer. A cancellation takes time to propagate, and calls might succeed in the meantime. To block a model, see [Block access to a model](#model-access-prevent-usage).

Documentation
+ API: [DeleteFoundationModelAgreement](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_DeleteFoundationModelAgreement.html)
+ CLI Documentation: [delete-foundation-model-agreement](https://docs.aws.amazon.com/cli/latest/reference/bedrock/delete-foundation-model-agreement.html)

------
#### [ AWS CLI ]

```
aws bedrock delete-foundation-model-agreement \
  --model-id <ModelId>
```

------
#### [ Python ]

```python
delete_foundation_model_agreement_reponse = bedrock_client.delete_foundation_model_agreement(modelId= model_id)
```

------

## Access Amazon Bedrock foundation models in AWS GovCloud (US)
<a name="model-access-govcloud"></a>

AWS GovCloud (US) accounts are linked on a one-to-one basis with standard AWS commercial accounts. This linked commercial account is used for billing, service access, support purposes, and access to Amazon Bedrock Model Marketplace. For more information about the relationship between GovCloud and commercial accounts, see [Standard account linking in AWS GovCloud (US)](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/getting-started-standard-account-linking.html).

For third-party models, model access needs to be enabled in both the linked AWS commercial account in addition the AWS GovCloud account. For models provided by Amazon Bedrock, model access only needs to be enabled in the GovCloud account. This is a manual process.

### Enabling model access for AWS GovCloud in linked AWS commercial account (only for third-party models)
<a name="model-access-govcloud-commercial"></a>

Model access can be enabled in an AWS commercial account using 2 ways:

1. Invoke the required model for AWS commercial account in `us-east-1` or `us-west-2` region.

1. Programmatically enable access to the model using SDK/CLI for AWS commercial account in `us-east-1` or `us-west-2` region. This can be done by following the steps described in the previous sections.

**Note**  
After you enable access in the linked AWS commercial account, it can take a few minutes for the model entitlement to propagate to the associated AWS GovCloud (US) account.

### Enabling model access for AWS GovCloud account
<a name="model-access-govcloud-account"></a>

In AWS GovCloud (US), you use the **Model access** page in the Amazon Bedrock console in the `us-gov-west-1` region to enable foundation models as described below:

1. Make sure you have [permissions to request model access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html#model-access-permissions) to request access, or modify access, to Amazon Bedrock foundation models. It is recommended to attach the [AmazonBedrockFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonBedrockFullAccess.html) policy to the user/role being used.

1. Sign into the Amazon Bedrock console in the `us-gov-west-1` region at [https://console.aws.amazon.com/bedrock/](https://console.aws.amazon.com/bedrock/).

1. In the left navigation pane, under **Bedrock configurations**, choose **Model access**.

1. On the **Model access** page, choose **Modify model access**.

1. Select the models that you want the account to have access to and unselect the models that you don't want the account to have access to. You have the following options:

   1. Be sure to review the **End User License Agreement (EULA)** for terms and conditions of using a model before requesting access to it.

   1. Select the check box next to an individual model to check or uncheck it.

   1. Select the top check box to check or uncheck all models.

   1. Select how the models are grouped and then check or uncheck all the models in a group by selecting the check box next to the group. For example, you can choose to **Group by provider** and then select the check box next to **Cohere** to check or uncheck all Cohere models.

1. Choose **Next**.

1. If you add access to Anthropic models, you must describe your use case details. Choose **Submit use case details**, fill out the form, and then select **Submit form**. Notification of access is granted or denied based on your answers when completing the form for the provider.

1. Review the access changes you're making, and then read the **Terms**.

1. If you agree with the terms, choose **Submit**. The changes can take several minutes to be reflected in the console.

1. If your request is successful, the **Access status** changes to **Access granted** or **Available to request**.