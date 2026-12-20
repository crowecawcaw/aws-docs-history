

# Daybreak for OpenAI models (preview)

**Note**  
Daybreak on Amazon Bedrock is in preview. The application steps, program behavior, and the models that each program covers might change before general availability.

OpenAI Daybreak is a cybersecurity offering for teams that perform authorized security work on systems, applications, and data that they own or are authorized to test. OpenAI built Daybreak to help these teams find vulnerabilities, test defenses, and develop and validate fixes. Approved teams get OpenAI models with fewer refusals for security work. Daybreak works alongside existing scanners and security controls and doesn't replace them. OpenAI designs Daybreak Blue to support most cybersecurity workflows and recommends that you start there. Daybreak Red adds specialized cyber models for legitimate security testing.

Amazon Bedrock supports Daybreak Trusted Access, so you can use Daybreak models within your AWS accounts. You can call Daybreak models through the same Amazon Bedrock endpoints and APIs as other OpenAI models, and your usage appears on your AWS bill. You can also control who can use the models with IAM policies and AWS Organizations service control policies (SCPs).

You can use both Daybreak Blue and Daybreak Red in Amazon Bedrock. OpenAI decides whether to approve each request for either program. The following table compares the two programs.


| Attribute | [Daybreak Blue](#daybreak-blue) | [Daybreak Red](#daybreak-red) | 
| --- | --- | --- | 
| Intended for | Defensive work, such as vulnerability triage, secure code review, malware analysis, detection engineering, incident response, and patch validation | Advanced authorized work, such as penetration testing, red teaming, exploit validation or development, and controlled vulnerability research. OpenAI offers it to approved business and enterprise organizations. | 
| How to get access | Apply with the trusted access program API | Contact your AWS account team | 
| Program ID | openai-daybreak-blue | None | 
| Approval covers | Your account or your organization | Your account or your organization | 

## Daybreak models
<a name="daybreak-models"></a>

The following table lists the Daybreak models.


| Model | Model ID | Available with | 
| --- | --- | --- | 
| [Daybreak Blue: GPT-5.6 Sol](model-card-openai-gpt-daybreak-blue-56-sol.md) | openai.gpt-daybreak-blue-5.6-sol | Daybreak Blue or Daybreak Red | 
| [Daybreak Blue: GPT-6 Sol](model-card-openai-gpt-daybreak-blue-6-sol.md) | openai.gpt-daybreak-blue-6-sol | Daybreak Blue or Daybreak Red | 
| [Daybreak Blue: GPT-6 Luna](model-card-openai-gpt-daybreak-blue-6-luna.md) | openai.gpt-daybreak-blue-6-luna | Daybreak Blue or Daybreak Red | 
| [Daybreak Red: GPT-5.6 Cyber](model-card-openai-gpt-56-cyber.md) | openai.gpt-5.6-cyber | Daybreak Red | 
| [Daybreak Red: GPT-6 Cyber](model-card-openai-gpt-6-cyber.md) | openai.gpt-6-cyber | Daybreak Red, with an additional OpenAI policy check | 

## Requirements for both programs
<a name="daybreak-requirements"></a>

An approval covers internal use by your organization only. You can't use Daybreak models in customer-facing applications, give third parties access to Daybreak models, or resell or embed Daybreak models. To offer Daybreak capabilities to your customers, contact your AWS account team about the Daybreak Partner Program.

A Daybreak approval for the OpenAI API might not automatically apply to Amazon Bedrock. If you have questions, contact your AWS account team.

For more information about OpenAI's requirements, see [OpenAI Daybreak - Trusted Access](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access) on the OpenAI website.

## Data retention for Daybreak models
<a name="daybreak-data-retention"></a>

Daybreak doesn't change the data retention that applies to your use of a model. If a model supports zero data retention (ZDR) and you're enrolled in [OpenAI ZDR](openai-zdr.md), ZDR continues to apply when you use that model with Daybreak. Likewise, if a model supports [Private Safety Processing (PSP)](openai-private-safety-processing.md) and AWS has enrolled your account in PSP, PSP continues to apply when you use that model with Daybreak. ZDR isn't available for GPT-6 Cyber, so to use it, enroll in PSP or set your data retention mode to `aws_review`. For more information about data retention, see [Data retention](data-retention.md).

## Daybreak Blue
<a name="daybreak-blue"></a>

### Before you apply
<a name="daybreak-blue-before"></a>

If you already have access to Daybreak Blue on Amazon Bedrock, you don't need to apply again through the trusted access program API. To check whether you already have access, run step 1 of the procedure in [Apply for Daybreak Blue](#daybreak-blue-apply). If you have access to Daybreak Red, you can already use the Daybreak Blue models and don't need to apply for Daybreak Blue.

Before you start an application, confirm the following:
+ You meet the [Prerequisites](trusted-access-programs.md#tap-prerequisites) for starting an application with a provider, including outbound identity federation.
+ The AWS account that is billed for your usage (for an organization, the management account) has AWS Business Support, AWS Business Support\+, or a higher support plan.

### Apply for Daybreak Blue
<a name="daybreak-blue-apply"></a>

The following procedure applies to an AWS account and requires AWS CLI version 2.42.0 or later. To apply for an organization, use the commands in [Opting in to a program](trusted-access-programs.md#tap-opt-in). The AWS CLI examples are formatted for Unix, Linux, and macOS.

**To apply for Daybreak Blue and opt in (AWS CLI)**

1. Run the following command to check your status. The command calls [GetTrustedAccessProgram](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_GetTrustedAccessProgram.html).

   ```bash
   aws bedrock get-trusted-access-program --program-identifier openai-daybreak-blue
   ```

   If `status` is `requestable`, go to step 2. If it's `eligible` or `disabled`, go to step 5. If it's `enabled`, you already have access. If it's `revoked`, you can't opt in. Contact your AWS account team.

1. Run the following command to start an application. The command calls [StartTrustedAccessProgramAccountApplication](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_StartTrustedAccessProgramAccountApplication.html).

   ```bash
   aws bedrock start-trusted-access-program-account-application \
       --program-identifier openai-daybreak-blue
   ```

   If the command returns a `ValidationException` error that tells you to contact your AWS account team, you can't apply for Daybreak Blue through the API. To apply, contact your AWS account team.

1. Open the `enrollmentUrl` from the response. This URL opens the OpenAI application form. Paste the complete `applicationToken` value into the form, and then submit the form. If the token expires before you submit the form, repeat step 2 to get a new token.

1. Wait for OpenAI to review your application, and then repeat step 1 to check your status. If OpenAI approves your application, the `status` value changes to `eligible`. If OpenAI declines your application, the `status` value remains `requestable`, and the `statusReason` value provides more information.

1. Run the following command to opt in. The command calls [PutTrustedAccessProgramAccountEnrollment](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutTrustedAccessProgramAccountEnrollment.html).

   ```bash
   aws bedrock put-trusted-access-program-account-enrollment \
       --program-identifier openai-daybreak-blue \
       --opt-in enabled
   ```

1. Repeat step 1, and confirm that `status` is `enabled`.

When `status` is `enabled`, your account can use the Daybreak Blue models.

### Stop using Daybreak Blue
<a name="daybreak-blue-stop"></a>

To stop using Daybreak Blue, opt out of the program. Opting out doesn't affect your approval, so you can opt in again later without reapplying. If you also have access to Daybreak Red, the Daybreak Blue models remain available to you through Daybreak Red.

Run the following command to opt your account out of Daybreak Blue.

```bash
aws bedrock put-trusted-access-program-account-enrollment \
    --program-identifier openai-daybreak-blue \
    --opt-in disabled
```

If you opted in for an organization, opt out at that scope. For instructions on opting out of a program, see [Opting out of a program](trusted-access-programs.md#tap-opt-out).

If OpenAI withdraws its approval, the `status` value changes to `revoked`, and you can no longer access the Daybreak Blue models. For more information, contact your AWS account team.

## Daybreak Red
<a name="daybreak-red"></a>

You must request Daybreak Red through your AWS account team.

**To request Daybreak Red**

1. Contact your AWS account team.

1. Wait for your AWS account team to send your request to OpenAI for review. If OpenAI approves your request, AWS turns on Daybreak Red for the accounts that you specified. You don't need to opt in.

1. To confirm that you have access, call [GetFoundationModel](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_GetFoundationModel.html) with the ID of a Daybreak Red model, or call [ListFoundationModels](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_ListFoundationModels.html), in a Region where the model is available. You can also call `GET /v1/models` on the `bedrock-mantle` endpoint and check that the Daybreak Red model IDs appear in the response. For more information, see [Get list of models](models-get-info.md).

### Stop using Daybreak Red
<a name="daybreak-red-stop"></a>

To opt out of Daybreak Red, contact your AWS account team. If OpenAI withdraws its approval, you can no longer access the Daybreak Red models, including any Daybreak Blue models that you access through Daybreak Red.

## Control access to Daybreak models
<a name="daybreak-access"></a>

To prevent member accounts in your organization from opting in to Daybreak Blue, use the service control policy (SCP) in [Example: Deny opting in to trusted access programs](trusted-access-programs.md#tap-scp-example), and set the `Resource` element to `arn:aws:bedrock::aws:trusted-access-program/openai-daybreak-blue`. SCPs don't affect users and roles in the management account, so use IAM policies to control who can opt in there. This SCP doesn't block access that AWS turns on through your AWS account team, such as Daybreak Red. To block access to Daybreak models on the `bedrock-runtime` endpoint, deny their model IDs in an IAM policy or an SCP. For examples, see [Identity-based policy examples for Amazon Bedrock](security_iam_id-based-policy-examples.md).