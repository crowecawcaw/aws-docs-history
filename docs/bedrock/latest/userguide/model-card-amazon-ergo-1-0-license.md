

# Amazon Ergo License FAQs

Last Updated: December 2, 2026

## What terms apply to Amazon Ergo?
<a name="model-card-amazon-ergo-1-0-license-terms"></a>

Amazon Ergo's weights are available on Hugging Face under the Amazon Ergo Open-Weights License, [published here](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md). You can download the model weights free of charge, run, fine-tune, modify, redistribute, and build Ergo into commercial products, as long as you follow the license and its Acceptable Use Policy.

On Amazon Bedrock, Amazon Ergo is subject to the AWS Customer Agreement, Service Terms, and related policies.

## Can I use Amazon Ergo in my commercial products?
<a name="model-card-amazon-ergo-1-0-license-commercial"></a>

Yes, you can use Amazon Ergo in commercial products and services.

## When do I need a separate agreement with Amazon?
<a name="model-card-amazon-ergo-1-0-license-separate-agreement"></a>

If you download Amazon Ergo's weights, you only need a separate written agreement when offering Amazon Ergo or a customized version as part of a Model-as-a-Service (MaaS) business, and only if you and your affiliates' combined gross revenue exceeds US$20 million in any consecutive 12-month period. MaaS means providing your customers with model access for inference or fine-tuning through an API or hosted endpoint. MaaS providers do not need a separate agreement for internal use, research, or commercial activities unrelated to the MaaS business.

## Can I run, quantize, or fine-tune Amazon Ergo outside AWS?
<a name="model-card-amazon-ergo-1-0-license-outside-aws"></a>

Yes. You can download the weights from Hugging Face free of charge and run, quantize, or fine-tune Amazon Ergo with another cloud provider or on your own infrastructure with SGLang or vLLM, subject to applicable terms (see above). For example, a company can fine-tune Amazon Ergo on its own servers using internal data, then run that version on another cloud provider. When you deploy the weights, you are responsible for testing the model and putting appropriate guardrails in place for your use case.

## Can I modify Amazon Ergo's safety behavior?
<a name="model-card-amazon-ergo-1-0-license-safety-behavior"></a>

Amazon Ergo is an open weight model, so you can fine-tune and modify it for your use case, subject to applicable terms (see above). For example, you may choose to fine-tune Amazon Ergo's safety behavior for use cases like content moderation. However, you may not modify the safety behavior to intentionally circumvent safety alignment to enable functionality disabled by Amazon. If you modify or self-host Amazon Ergo, you're responsible for evaluating and safeguarding your own deployment.