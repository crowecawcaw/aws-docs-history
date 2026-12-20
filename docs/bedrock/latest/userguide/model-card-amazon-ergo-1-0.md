

# Amazon Ergo-1.0

## ![Amazon logo.](https://docs.aws.amazon.com/bedrock/latest/userguide/images/models/nova2pro.png) Amazon — Ergo-1.0
<a name="model-card-amazon-ergo-1-0-header"></a>

Amazon Ergo-1.0 is an open-weight model built for agentic coding and professional work. It is designed for complex, long-running tasks. It is a mixture-of-experts transformer with 1.1 trillion total parameters and 55 billion active for each token. On Amazon Bedrock, it runs at over 400 output tokens per second and costs $1.00 per million input tokens and $3.00 per million output tokens. The weights are open, so you can also download them from Hugging Face, run Amazon Ergo-1.0 on your own hardware, and customize it with your own data. For more information about the model's development and performance, see [Ergo-1.0 announcement](https://www.aboutamazon.com/amazon-ergo).

## Model Details
<a name="model-card-amazon-ergo-1-0-details"></a>
+ **Model launch date:** December 1, 2026
+ **EOL no sooner than:** at least 45-day EOL notice will be provided
+ **Model lifecycle policy:** [Amazon Bedrock Model Lifecycle](model-lifecycle.md)
+ **Model lifecycle:** Active
+ **Context window:** 1M tokens
+ **Max output tokens:** 128K tokens (131,072)
+ **Reasoning:** Amazon Ergo-1.0 always reasons at a fixed effort level. Reasoning effort values from `low` to `max` are accepted but don't change how much the model reasons. A reasoning effort of `none` returns a 400 error.
+ **Knowledge cutoff:** June 2026
+ **End User License Agreements and Terms of Use:** your existing AWS Agreement, including AWS Service Terms
+ **Zero data retention:** On Amazon Bedrock, Amazon Ergo-1.0 runs with Zero Data Retention (ZDR) and Zero Operator Access (ZOA), so your data is never accessed or used to train models.
+ **Open weights:** The model weights for Amazon Ergo-1.0 are available on [Hugging Face](https://huggingface.co/Amazon-FMR/Ergo) for self-hosting.


| **Input modalities** | **Output modalities** | **[APIs supported](https://docs.aws.amazon.com/bedrock/latest/userguide/apis.html)** | **[Endpoints supported](https://docs.aws.amazon.com/bedrock/latest/userguide/endpoints.html)** | 
| --- | --- | --- | --- | 
| Text | Text |  + `Responses`<br />+ `Chat Completions`<br />+ `Converse`<br />+ `InvokeModel`  | bedrock-runtime | 

## Capabilities and Features
<a name="model-card-amazon-ergo-1-0-capabilities"></a>

Amazon Ergo-1.0 is built for developers and AI engineers working on software engineering tasks and AI agents. Its primary use cases are software engineering and agentic workflows, where an agent reasons through a problem, plans its actions, calls tools, and checks its own results. It's compatible with harnesses such as Claude Code (requires a LiteLLM proxy), Codex, Kiro, and OpenCode.

For setup steps, see [Use Amazon Ergo-1.0 with coding tools](model-card-amazon-ergo-1-0-coding-tools.md).

*Bedrock Features*

**Features supported using `bedrock-runtime` endpoint**


| **Supported** | **Not supported** | 
| --- | --- | 
|  + ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) [Response streaming](/bedrock/latest/APIReference/API_runtime_InvokeModelWithResponseStream.html) — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) [Implicit prompt caching](prompt-caching.html) — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) [Explicit prompt caching](prompt-caching.html) — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) [Client-side tool use](https://docs.aws.amazon.com/bedrock/latest/userguide/tool-use.html) — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) [Web-search (server-side tool)](https://docs.aws.amazon.com/bedrock/latest/userguide/web-search.html) — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) [Structured outputs](structured-output.md) — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) System prompts — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) [Invocation logs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html) — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) [Amazon Bedrock Guardrails](guardrails.html) — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) Summarized reasoning — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) [Batch inference](batch-inference.html) — Yes<br />+ ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) [Application inference profiles](cost-mgmt-application-inference-profiles.md) — Yes  |  + ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) [Knowledge Bases](knowledge-base.html) — No<br />+ ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) [Intelligent prompt routing](prompt-routing.html) — No<br />+ ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) [Count tokens](count-tokens.html) — No<br />+ ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) [Watermarking](watermarking.html) — No  | 

## Pricing
<a name="model-card-amazon-ergo-1-0-pricing"></a>

For complete pricing information, see the [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/) page. The following table shows on-demand prices per 1 million tokens.


| **Inference option** | **Input** | **Output** | **Cache read** | **Cache write (TTL 30 mins)** | 
| --- | --- | --- | --- | --- | 
| Global CRIS (Standard tier) | $1.00 | $3.00 | $0.03 | $1.25 | 
| US CRIS (Standard tier) | $1.10 | $3.30 | $0.033 | $1.375 | 

Amazon Ergo-1.0 supports Standard (on-demand), Flex, and Batch service tiers at the same rate. They are available through the same US Geo and Global cross-Region inference profiles and source Regions as Standard tier.

## Programmatic Access
<a name="model-card-amazon-ergo-1-0-programmatic-access"></a>

Use the following model IDs and endpoint URLs to access this model programmatically. Amazon Ergo-1.0 is available through US Geo and Global cross-Region inference only. In-Region inference is not supported. For more information about the available APIs and endpoints, see [APIs supported](apis.html) and [Endpoints supported](endpoints.html).


| **Endpoint** | **Model ID** | **Geo inference ID** | **Global inference ID** | 
| --- | --- | --- | --- | 
| bedrock-runtime | amazon.ergo-1.0 | us.amazon.ergo-1.0 in the US Regions | global.amazon.ergo-1.0 | 

## Regional Availability
<a name="model-card-amazon-ergo-1-0-regional-availability"></a>

***Regional availability at a glance***

Amazon Bedrock offers three inference options. **In-Region** keeps requests within a single Region for strict compliance. **Geo Cross-Region** routes across Regions within a geography while respecting data residency. **Global Cross-Region** routes anywhere worldwide when there are no residency constraints. For more information, see [Regional availability by models](models-region-compatibility.md).

Amazon Ergo-1.0 is available through US Geo cross-Region inference (using the `us.amazon.ergo-1.0` profile) and Global cross-Region inference (using the `global.amazon.ergo-1.0` profile). In-Region inference is not supported.

**Availability using the `bedrock-runtime` endpoint**


| **Region** | **In-Region** | **Geo** | **Global** | 
| --- | --- | --- | --- | 
| us-east-1 (N. Virginia) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | ✓ | 
| us-east-2 (Ohio) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | ✓ | 
| us-west-1 (N. California) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | ✓ | 
| us-west-2 (Oregon) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | ✓ | 
| ca-central-1 | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ca-west-1 (Calgary) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| eu-central-1 (Frankfurt) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| eu-central-2 (Zurich) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| eu-north-1 (Stockholm) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| eu-south-1 (Milan) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| eu-south-2 (Spain) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| eu-west-1 (Ireland) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| eu-west-2 (London) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| eu-west-3 (Paris) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-east-1 (Hong Kong) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | 
| ap-east-2 (Taipei) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-northeast-1 (Tokyo) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-northeast-2 (Seoul) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-northeast-3 (Osaka) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-south-1 (Mumbai) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-south-2 (Hyderabad) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-southeast-1 (Singapore) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-southeast-2 (Sydney) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-southeast-3 (Jakarta) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-southeast-4 (Melbourne) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-southeast-5 (Malaysia) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-southeast-6 (New Zealand) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| ap-southeast-7 (Thailand) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| il-central-1 (Tel Aviv) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| me-central-1 (UAE) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | 
| me-south-1 (Bahrain) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | 
| af-south-1 (Cape Town) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| mx-central-1 | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 
| sa-east-1 (São Paulo) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) No | ✓ | 

The destination Regions available to a geographic inference profile depend on the source Region. To retrieve the current routing configuration, call `GetInferenceProfile` from the source Region.

### Geo: US
<a name="model-card-amazon-ergo-1-0-geo-us"></a>

Geo inference ID: `us.amazon.ergo-1.0`


| **Source Region** | **Destination Regions** | 
| --- | --- | 
| us-east-1 (N. Virginia) | us-east-1 (N. Virginia), us-east-2 (Ohio), us-west-1 (N. California), us-west-2 (Oregon) | 
| us-east-2 (Ohio) | us-east-1 (N. Virginia), us-east-2 (Ohio), us-west-1 (N. California), us-west-2 (Oregon) | 
| us-west-1 (N. California) | us-east-1 (N. Virginia), us-east-2 (Ohio), us-west-1 (N. California), us-west-2 (Oregon) | 
| us-west-2 (Oregon) | us-east-1 (N. Virginia), us-east-2 (Ohio), us-west-1 (N. California), us-west-2 (Oregon) | 

## Quotas and Limits
<a name="model-card-amazon-ergo-1-0-quotas"></a>

Your AWS account has default quotas to maintain the performance of the service and ensure appropriate usage of Amazon Bedrock. See your default quotas in [Service Quotas](https://console.aws.amazon.com/servicequotas/home/services/bedrock/quotas) and request limit increases as necessary.

## Sample Code
<a name="model-card-amazon-ergo-1-0-sample-code"></a>

**Step 1 - AWS Account:** If you have an AWS account already, skip this step. If you are new to AWS, sign up for an [AWS account](https://portal.aws.amazon.com/billing/signup).

**Step 2 - API key:** Go to the [Amazon Bedrock console](https://console.aws.amazon.com/bedrock/home#/api-keys/long-term/create) and generate a long-term API key.

**Step 3 - Get the SDK:** To use this getting started guide, you must have Python already installed. Then install the relevant software depending on the APIs you are using.

------
#### [ Responses / Chat Completions API ]

```
pip install -U openai
```

------
#### [ Invoke/Converse API ]

```
pip install boto3
```

------

**Step 4 - Run your first inference request:** Save the file as `bedrock-first-request.py`

------
#### [ Responses API ]

```python
import os
from openai import OpenAI

region = "us-west-2"
client = OpenAI(
    api_key=os.environ["AWS_BEARER_TOKEN_BEDROCK"],
    base_url=f"https://bedrock-runtime.{region}.amazonaws.com/openai/v1",
)

resp = client.responses.create(
    input="Can you explain the features of Amazon Bedrock?",
    model="global.amazon.ergo-1.0",
)
print(resp.output_text)
```

------
#### [ Chat Completions API ]

```python
# pip install -U openai
import json, os
from openai import OpenAI

client = OpenAI(
    base_url="https://bedrock-runtime.us-west-2.amazonaws.com/openai/v1",
    api_key=os.environ["AWS_BEARER_TOKEN_BEDROCK"],
)
MODEL = "global.amazon.ergo-1.0"  # or us.amazon.ergo-1.0

# 1. Simple request
resp = client.chat.completions.create(
    model=MODEL,
    messages=[
        {"role": "system", "content": "You are a helpful coding assistant."},
        {"role": "user", "content": "Write a Python function that reverses a string."},
    ],
    reasoning_effort="medium",    # accepted: low | medium | high | xhigh | max; effort is fixed ("none" returns 400)
    max_completion_tokens=8192,   # reasoning uses part of this; keep >= 8192
)
print(resp.choices[0].message.content)
print(resp.usage)

# 2. Client-side tool calling (your code runs the tool)
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get the current weather for a city",
        "parameters": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    },
}]
messages = [{"role": "user", "content": "What's the weather in Seattle?"}]

resp = client.chat.completions.create(
    model=MODEL, messages=messages, tools=tools,
    reasoning_effort="medium", max_completion_tokens=8192,
)
msg = resp.choices[0].message
if msg.tool_calls:
    messages.append(msg)
    for call in msg.tool_calls:
        args = json.loads(call.function.arguments)
        result = {"city": args["city"], "temp_f": 58, "conditions": "cloudy"}
        messages.append({"role": "tool", "tool_call_id": call.id, "content": json.dumps(result)})
    resp = client.chat.completions.create(
        model=MODEL, messages=messages, tools=tools,
        reasoning_effort="medium", max_completion_tokens=8192,
    )
print(resp.choices[0].message.content)
```

------
#### [ Converse API ]

```python
import boto3

client = boto3.client('bedrock-runtime', region_name='us-west-2')
response = client.converse(
    modelId='global.amazon.ergo-1.0',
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

client = boto3.client('bedrock-runtime', region_name='us-west-2')
response = client.invoke_model(
    modelId='global.amazon.ergo-1.0',
    body=json.dumps({
            'messages': [{ 'role': 'user', 'content': 'Can you explain the features of Amazon Bedrock?'}],
            'max_tokens': 8192
    })
)
print(json.loads(response['body'].read()))
```

------

**Step 5 - Use with your preferred coding tool:** To configure Claude Code, Codex CLI, or OpenCode to use Amazon Ergo-1.0 through Amazon Bedrock, see [Use Amazon Ergo-1.0 with coding tools](model-card-amazon-ergo-1-0-coding-tools.md). For additional code samples, see [Amazon AI Samples on GitHub](https://github.com/aws-samples/amazon-ai-samples). For more information about Amazon Ergo-1.0, see the [Ergo-1.0 announcement](https://www.aboutamazon.com/amazon-ergo).