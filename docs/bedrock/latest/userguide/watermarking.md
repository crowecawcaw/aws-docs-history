

# Watermarking in Amazon Bedrock

A watermark is a machine-readable signal embedded in AI-generated content. Some models in Amazon Bedrock add a watermark to the content that they generate. In text, the watermark is a statistical pattern in the model's token choices. In speech, it is a signal embedded in the media. Watermarks are not perceptible to people. Instead, detection tools, where the model provider makes them available, can identify the watermark.

## Models that add a watermark
<a name="watermarking-models"></a>

The following table lists the models available in Amazon Bedrock that add a watermark to their output. The **Default** column shows whether the watermark is on when you don't change any settings. When the default is Off, see the section for the model provider to learn how to turn on the watermark. The **Detection method** column shows how to check content for the watermark.


| Model provider | Model | Output type | Default | Detection method | 
| --- | --- | --- | --- | --- | 
| Amazon | Amazon Nova 2 Sonic | Speech | On | Contact your AWS account team | 
| Amazon | Amazon Nova 2.5 Sonic | Speech | On | Contact your AWS account team | 
| Anthropic | Claude Fable 5 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Fable 5.1 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Fable 5.2 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Haiku 4.5 † | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Haiku 5.5 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Mythos 5 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Mythos 5.1 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Mythos 5.2 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Opus 4.5 † | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Opus 4.6 † | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Opus 4.7 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Opus 4.8 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Opus 5 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Opus 5.5 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Opus 5.6 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Sonnet 4.5 † | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Sonnet 4.6 † | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Sonnet 5 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Sonnet 5.5 | Text | On | Anthropic watermark detection | 
| Anthropic | Claude Sonnet 5.6 | Text | On | Anthropic watermark detection | 
| OpenAI | GPT-5.4 | Text | Off | OpenAI text verification | 
| OpenAI | GPT-5.5 | Text | Off | OpenAI text verification | 
| OpenAI | GPT-5.6 Luna | Text | Off | OpenAI text verification | 
| OpenAI | GPT-5.6 Sol | Text | Off | OpenAI text verification | 
| OpenAI | GPT-5.6 Terra | Text | Off | OpenAI text verification | 
| OpenAI | GPT-6 Astra ‡ | Text | Off | OpenAI text verification | 
| OpenAI | GPT-6 Luna | Text | Off | OpenAI text verification | 
| OpenAI | GPT-6 Sol | Text | Off | OpenAI text verification | 
| OpenAI | GPT-6.1 Sol ‡ | Text | Off | OpenAI text verification | 
| OpenAI | GPT-6.1 Terra | Text | Off | OpenAI text verification | 
| OpenAI | GPT-6.2 Astra | Text | Off | OpenAI text verification | 
| OpenAI | GPT-6.2 Sol | Text | Off | OpenAI text verification | 
| xAI | Grok 4.3 § | Text | Off | xAI watermark detection | 
| xAI | Grok 4.6 § | Text | Off | xAI watermark detection | 
| xAI | Grok 4.7 § | Text | Off | xAI watermark detection | 

<a name="watermarking-sampling-note"></a>

† When a request sets `temperature`, `top_p`, or `top_k` to a non-default value, output from this model doesn't reliably carry the watermark.

‡ This model doesn't support the watermark on the Ultrafast speed tier.

§ Output from this model doesn't carry the watermark when a request sets `temperature` to `0`.

## Watermarking for Amazon Nova Sonic models
<a name="watermarking-nova-sonic"></a>

Amazon Nova 2 Sonic and Amazon Nova 2.5 Sonic add an inaudible watermark to all speech that they generate. The watermark is enabled by default, and you can't disable it. The text transcripts in their responses don't carry a watermark.

To request watermark detection for an audio file, contact your AWS account team. For more information about these models, see [Amazon Nova 2 Sonic](https://docs.aws.amazon.com/ai/responsible-ai/nova-2-sonic/overview.html) and [Amazon Nova 2.5 Sonic](https://docs.aws.amazon.com/ai/responsible-ai/nova-2-5-sonic/overview.html) in *AWS AI Service Cards*.

## Watermarking for Anthropic Claude models
<a name="watermarking-anthropic-claude"></a>

The Claude models in the table add a text watermark to their output. The watermark is enabled by default, and you can't disable it. You don't need to change your requests to receive it, and it doesn't change the format of the API response.

Anthropic offers watermark detection for eligible organizations. For more information about how the watermark works and how to request detection access, see [How Claude marks AI-generated content](https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content) on the Anthropic website.

## Watermarking for OpenAI models
<a name="watermarking-openai"></a>

The OpenAI GPT models in the table add a text watermark to their output when your request turns it on. The watermark is off by default.

OpenAI offers watermark detection for eligible organizations. For more information about how the watermark works and how to request detection access, see [Content provenance](https://developers.openai.com/api/docs/guides/content-provenance) on the OpenAI website.

To turn on the watermark, add the `x-openai-watermark` header with the value `true` to each request. The header works with the following APIs and their streaming operations: the Responses and Chat Completions APIs on the `bedrock-runtime` and `bedrock-mantle` endpoints, and the Converse and InvokeModel APIs on `bedrock-runtime`. For information about the APIs, base URL, and model ID for a model on each endpoint, see its card in [Models at a glance](model-cards.md).


| Header value | Result | 
| --- | --- | 
| true | The model adds the watermark to the text in its response. | 
| false, or no header | The model returns text without the watermark. | 
| true, on a model or speed tier that doesn't support the watermark | Amazon Bedrock rejects the request with a 400 error before the model generates text. | 
| Any other value, such as True or 1, or more than one x-openai-watermark header | Amazon Bedrock rejects the request with a 400 error. | 

The watermark isn't available in the AWS GovCloud (US) Regions.

### Turn on the watermark for OpenAI models with the OpenAI SDK
<a name="watermarking-openai-sdk"></a>

To add the watermark to every request that a client sends, set the header once when you create the client. The following example reads `OPENAI_BASE_URL` and `OPENAI_API_KEY` from your environment. To set these variables for either endpoint, see [Responses API](inference-responses-api.md). On `bedrock-mantle`, OpenAI GPT models use the base URL `https://bedrock-mantle.{{region}}.api.aws/openai/v1`, not `/v1`. Replace {{region}} with your AWS Region.

```python
from openai import OpenAI

# Reads OPENAI_BASE_URL and OPENAI_API_KEY from the environment.
client = OpenAI(default_headers={"x-openai-watermark": "true"})

response = client.responses.create(
    # On bedrock-mantle, use the model ID "openai.gpt-5.6-sol".
    model="us.openai.gpt-5.6-sol",
    input="Write a product description for a reusable water bottle.",
)
print(response.output_text)
```

To add the watermark to a single request instead, pass the header in the `extra_headers` argument of that call.

### Turn on the watermark for OpenAI models with the AWS SDK for Python
<a name="watermarking-openai-boto3"></a>

With the AWS SDK for Python (Boto3), register an event handler that adds the header before the SDK signs each request. The following example adds the header to every `Converse` and `ConverseStream` request that the client sends. For InvokeModel, register the same handler for `InvokeModel` and `InvokeModelWithResponseStream`.

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-east-1")


def add_watermark_header(request, **kwargs):
    request.headers["x-openai-watermark"] = "true"


client.meta.events.register("before-sign.bedrock-runtime.Converse", add_watermark_header)
client.meta.events.register("before-sign.bedrock-runtime.ConverseStream", add_watermark_header)

response = client.converse(
    modelId="us.openai.gpt-5.6-sol",
    messages=[
        {
            "role": "user",
            "content": [{"text": "Write a product description for a reusable water bottle."}],
        }
    ],
)
for block in response["output"]["message"]["content"]:
    if "text" in block:
        print(block["text"])
```

### Turn on the watermark for OpenAI models in an HTTP request
<a name="watermarking-openai-http"></a>

Add the header to the POST request for any supported API. The following example sends a Responses API request to `/openai/v1/responses`, a path that works on either endpoint. On `bedrock-mantle`, set `model` to `openai.gpt-5.6-sol`.

```bash
curl -X POST "$OPENAI_BASE_URL/responses" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "x-openai-watermark: true" \
  -d '{
    "model": "us.openai.gpt-5.6-sol",
    "input": "Write a product description for a reusable water bottle."
  }'
```

## Watermarking for xAI Grok models
<a name="watermarking-xai"></a>

The xAI Grok models in the table add a text watermark to their output when your request turns it on. The watermark is off by default.

xAI owns watermark detection, and grants access to it by application. AWS doesn't provide detection for these models. For more information about how the watermark works and how to apply for detection access, see [Output watermarking](https://docs.grok.com/developers/advanced-api-usage/watermarking) on the xAI website. The enablement steps on that page describe xAI's own console and don't apply to Amazon Bedrock. To turn on the watermark in Amazon Bedrock, use the `watermark` field as described in this section.

To turn on the watermark, set the top-level `watermark` field to `true` in the request body. The field works with the Responses API and the Chat Completions API, and their streaming operations. To find the APIs, base URL, and model ID for a model on each endpoint, see its card in [Models at a glance](model-cards.md).


| Field value | Result | 
| --- | --- | 
| true | The model adds the watermark to the text in its response. | 
| false, null, or no field | The model returns text without the watermark. | 
| Any value that isn't a Boolean, such as "true" or 1 | Amazon Bedrock rejects the request with a 400 error. | 

The response doesn't echo the `watermark` field back, and turning on the watermark doesn't change the format of the response.

**Important**  
Output doesn't carry the watermark when a request sets `temperature` to `0`, even if the request sets `watermark` to `true`. The request still succeeds. If your application depends on the watermark, don't set `temperature` to `0`.

### Turn on the watermark for Grok models with the OpenAI SDK
<a name="watermarking-xai-sdk"></a>

Because `watermark` isn't a standard field of the OpenAI APIs, pass it in the `extra_body` argument. The following example reads `OPENAI_BASE_URL` and `OPENAI_API_KEY` from your environment. To set these variables, see [Responses API](inference-responses-api.md).

```python
from openai import OpenAI

# Reads OPENAI_BASE_URL and OPENAI_API_KEY from the environment.
client = OpenAI()

response = client.responses.create(
    model="us.xai.grok-4.7",
    input="Write a product description for a reusable water bottle.",
    extra_body={"watermark": True},
)
print(response.output_text)
```

### Turn on the watermark for Grok models in an HTTP request
<a name="watermarking-xai-http"></a>

Add the field to the JSON body of the POST request for either supported API. The following example sends a Responses API request.

```bash
curl -X POST "$OPENAI_BASE_URL/responses" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "us.xai.grok-4.7",
    "input": "Write a product description for a reusable water bottle.",
    "watermark": true
  }'
```

## Limitations
<a name="watermarking-limitations"></a>

A detected watermark indicates that content was likely generated by a model that applies that watermark. A watermark is one input to customers' own transparency measures. It has the following limits:
+ A watermark does not prove who created the content, whether someone edited it, or whether the content is accurate.
+ A missing watermark does not prove that a person created the content.
+ Not every model in Amazon Bedrock adds a watermark, and editing, paraphrasing, translating, compressing, or cropping content can weaken or remove it.
+ When a model's watermark is off by default, its output carries the watermark only if the request turns the watermark on.
+ Detection is probabilistic. Detection tools can miss a watermark or incorrectly report one, and detection is less reliable for short text.
+ A watermark is not a visible label or notice.

You are responsible for the content that you generate with Amazon Bedrock and for how your application uses it. This includes evaluating and meeting any transparency obligations that might apply.