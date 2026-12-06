

# Other AWS services that process your content

To provide certain features, CloudWatch Omni calls other AWS services that may process your content, including but not limited to Amazon Bedrock, Amazon Bedrock AgentCore, Amazon Transcribe, and Amazon Polly.


| Feature | Content sent | AWS service | 
| --- | --- | --- | 
| The Omni agent, AI-assisted dashboard creation, and AI-assisted summaries | Your questions and the responses, and the telemetry from your space that is used to answer them | Amazon Bedrock | 
| Prompt playground | The prompt you enter, any context you attach, and the model response | Amazon Bedrock | 
| Evaluations | The agent input, output, and trace content that is scored, and the evaluation instructions | Amazon Bedrock, Amazon Bedrock AgentCore | 
| Voice input and voice playback | The audio you record, its transcription, and the text that is read back to you | Amazon Transcribe, Amazon Polly | 

## Amazon Bedrock
<a name="omni-other-aws-services-that-process-your-content-br"></a>

The Omni agent, AI-assisted dashboard creation, and AI-assisted summaries call Amazon Bedrock from an AWS account that CloudWatch Omni owns. The prompt playground and evaluations call it with your own AWS credentials, in your own AWS account. For more information on how Amazon Bedrock handles your content, see the [Amazon Bedrock FAQs](https://aws.amazon.com/bedrock/faqs/).

For certain models, Amazon Bedrock retains model inputs and outputs for up to 30 days to detect abuse. Abuse detection is separate from service improvement and is not governed by the AI services opt-out policy. For more information, see [Amazon Bedrock abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html) in the *Amazon Bedrock User Guide*.

## Amazon Bedrock AgentCore
<a name="omni-other-aws-services-that-process-your-content-braclong"></a>

Amazon Bedrock AgentCore processes content for evaluations that run against an agent runtime. Evaluations call Amazon Bedrock AgentCore with your own credentials, in your own AWS account. For how Amazon Bedrock AgentCore handles your content, see [Data protection in Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/data-protection.html) in the *Amazon Bedrock AgentCore Developer Guide*.

## Amazon Transcribe and Amazon Polly
<a name="omni-other-aws-services-that-process-your-content-and"></a>

CloudWatch Omni calls Amazon Transcribe and Amazon Polly to process the audio and text for voice input and voice playback.

Voice input calls Amazon Transcribe from an AWS account that CloudWatch Omni owns. Under the CloudWatch Omni terms, your content processed by Amazon Transcribe is opted out of use for service improvement by default, so you don't need to opt out.

Voice input and voice playback call Amazon Polly with your own credentials, in your own AWS account. Amazon Polly may use content for service improvement, and to opt out of such use of content for service improvement, create and attach an AI services opt-out policy as described in the [*AWS Organizations User Guide*](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_ai-opt-out.html).