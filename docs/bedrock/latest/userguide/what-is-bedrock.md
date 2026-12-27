

# Overview

Amazon Bedrock is a fully managed service that provides secure, enterprise-grade access to [high-performing foundation models](models.md) from leading AI companies, enabling you to build and scale generative AI applications.

## Quickstart
<a name="quickstart"></a>

Read the [Quickstart](getting-started.md) to write your first API call using Amazon Bedrock in under five minutes. For new applications, we recommend the [`bedrock-runtime`](endpoints.md) endpoint.

------
#### [ Messages API ]

```python
from anthropic import Anthropic
from aws_bedrock_token_generator import provide_token

token = provide_token(region="us-east-1")

client = Anthropic(
    base_url="https://bedrock-runtime.us-east-1.amazonaws.com/anthropic",
    api_key=token,
)

response = client.messages.create(
    model="global.anthropic.claude-opus-4-7",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Can you explain the features of Amazon Bedrock?"}]
)
print(response)
```

------
#### [ Responses API ]

```python
from openai import OpenAI

client = OpenAI()

response = client.responses.create(
    model="global.openai.gpt-5.6-sol",
    input="Can you explain the features of Amazon Bedrock?"
    )
print(response)
```

------
#### [ Chat Completions API ]

```python
from openai import OpenAI

client = OpenAI()

response = client.chat.completions.create(
    model="global.openai.gpt-5.6-sol",
    messages=[{"role": "user", "content": "Can you explain the features of Amazon Bedrock?"}]
    )
print(response)
```

------
#### [ Converse API ]

```python
import boto3

client = boto3.client('bedrock-runtime', region_name='us-east-1')
response = client.converse(
    modelId='anthropic.claude-opus-4-7',
    messages=[
        {
            'role': 'user',
            'content': [{'text': 'Can you explain the features of Amazon Bedrock?'}]
        }
    ]
)
print(response)
```

------
#### [ Invoke API ]

```python
import json
import boto3

client = boto3.client('bedrock-runtime', region_name='us-east-1')
response = client.invoke_model(
    modelId='anthropic.claude-opus-4-7',
    body=json.dumps({
            'anthropic_version': 'bedrock-2023-05-31',
            'messages': [{ 'role': 'user', 'content': 'Can you explain the features of Amazon Bedrock?'}],
            'max_tokens': 1024
    })
 )
 print(json.loads(response['body'].read()))
```

------

## Supported models
<a name="featured-models"></a>

Amazon Bedrock supports [100\+ foundation models](models.md) from industry-leading providers, including Amazon, Anthropic, DeepSeek, Moonshot AI, MiniMax, OpenAI, and xAI.


|  |  |  |  |  |  |  | 
| --- |--- |--- |--- |--- |--- |--- |
| ![Amazon logo.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/what-is/nova2pro.png)**Ergo** | ![Anthropic logo.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/models/claude.png)**Claude** | ![DeepSeek logo.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/what-is/deepseek.png)**DeepSeek** | ![Moonshot AI logo.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/what-is/kimik2.5.png)**Kimi** | ![MiniMax logo.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/what-is/minimax2.1.png)**MiniMax** | ![OpenAI logo.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/models/openai.png)**OpenAI** | ![xAI logo.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/models/xai.png)**xAI** | 

## What's new?
<a name="whats-new"></a>
+ **Anthropic Claude Opus 5.6 and Claude Sonnet 5.6 are available** (December 21, 2026). See the [Claude Opus 5.6 model card](model-card-anthropic-claude-opus-5-6.md) and the [Claude Sonnet 5.6 model card](model-card-anthropic-claude-sonnet-5-6.md) for supported APIs, features, and Regions.
+ [Amazon Bedrock Gateway and smart routing enter gated preview](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/) (December 1, 2026). Use Gateway to control model access, enforce spending limits, and monitor inference across Amazon Bedrock and supported external model providers. With smart routing, you can send simpler requests to lower-cost models and evaluate routing decisions in shadow mode before switching live traffic. Both previews are available to select customers.
+ **Claude 5.5 models expand inference options in India, Japan, and the UK** (December 7–15, 2026). Use Claude Haiku 5.5 from Mumbai or Hyderabad with the [India geographic inference profile](https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-claude-haiku-india-cris/), or Claude Sonnet 5.5 from Tokyo or Osaka with the [Japan geographic inference profile](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-sonnet-5-5-japan-cris/). Each profile keeps inference within its respective country. In [Europe (London)](https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-claude-55-uk-london/), both models support in-Region inference, which keeps processing in `eu-west-2`.
+ [OpenAI GPT-6.3 Astra is generally available](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-gpt-6-3-astra-on-amazon-bedrock/) (December 11, 2026). Use GPT-6.3 Astra on Amazon Bedrock for complex coding, visual design, and document analysis. See the [GPT-6.3 Astra model card](model-card-openai-gpt-6-3-astra.md) for supported APIs, endpoints, and Regions.
+ [GLM 5.4 from Z.ai is generally available](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/) (December 4, 2026). Eligible enterprise customers can use GLM 5.4 through US and Global cross-Region inference profiles. The model supports a one-million-token context window and three reasoning settings for balancing latency and token use.
+ [Claude Managed Agents for Amazon Bedrock enters preview](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) (December 1, 2026). Build long-running Claude agents that call tools and execute code in your AWS account. Control access to agents and sessions with IAM, and monitor their activity with CloudTrail and CloudWatch.

## Start building
<a name="start-building"></a>


|  |  | 
| --- |--- |
|  ![Cloud icon with bidirectional arrows indicating sync or data transfer.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/what-is/apis.jpg)  | Explore the [APIs](apis.md) and [Endpoints](endpoints.md) supported by Amazon Bedrock. | 
|  ![Wrench and screwdriver icon on purple background.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/what-is/build.jpg)  | Build using the [Making inference requests](inference.md) operations provided by Amazon Bedrock. | 
|  ![Amazon Bedrock model customization options including fine-tuning, continued pre-training, and distillation.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/what-is/customize.png)  | [Customize your model to improve its performance for your use case](custom-models.md) | 