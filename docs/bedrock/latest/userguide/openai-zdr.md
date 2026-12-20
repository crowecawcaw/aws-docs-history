

# Zero data retention (ZDR) for OpenAI models (preview)

**Note**  
OpenAI ZDR on Amazon Bedrock is in preview. Program details might change before general availability. OpenAI ZDR is available only in the commercial AWS Regions where Amazon Bedrock is available. It isn't available in AWS GovCloud (US) Regions.

OpenAI Zero Data Retention (ZDR) on Amazon Bedrock lets organizations with strict confidentiality or data handling requirements use OpenAI models without data retention. To detect activity that violates AWS's or OpenAI's terms of service or use policies, some OpenAI models in Amazon Bedrock require data retention. For these models, Amazon Bedrock retains inputs and outputs for up to 30 days when automated classifiers flag them, and automated systems then review the retained content.

To keep access to these models while meeting strict data handling requirements, ZDR is designed to provide the following controls:
+ **No retention of your inputs and outputs.** After you opt in to ZDR, Amazon Bedrock doesn't retain your inputs and outputs from the supported models for abuse detection, except as the AWS Service Terms describe for content that automated systems flag as potential child sexual abuse material (CSAM). If you also set your data retention mode to `none`, the Responses API doesn't store responses either.
+ **You choose where ZDR applies.** You opt in for a project, your account, or your organization. You set your data retention mode for your account or for individual projects in each AWS Region, and you can enforce `none` across your organization with service control policies (SCPs).
+ **No change to how you call the models.** You call the supported models through the same Amazon Bedrock endpoints and APIs. One opt-in covers every supported model, on both the `bedrock-runtime` and `bedrock-mantle` endpoints, in every AWS Region where trusted access programs are available. A project opt-in applies only in the project's Region.


| Attribute | OpenAI ZDR | 
| --- | --- | 
| Intended for | Organizations whose policies don't allow inputs and outputs to be retained for abuse detection | 
| What it changes | Stops Amazon Bedrock from retaining inputs and outputs of the supported models for abuse detection, and makes the none data retention mode available for them | 
| How to get access | Opt in with the trusted access program API if you meet the requirements. To discuss your situation if you don't, contact your AWS account team. | 
| Program ID | openai-zdr | 
| Approval covers | A project, your account, or your organization | 
| Who approves | AWS, under criteria agreed with OpenAI | 

## Supported models
<a name="zdr-models"></a>

The following table lists the OpenAI models that support ZDR.


| Model | Model ID | Also requires | 
| --- | --- | --- | 
| [Daybreak Blue: GPT-5.6 Sol](model-card-openai-gpt-daybreak-blue-56-sol.md) | openai.gpt-daybreak-blue-5.6-sol | [Daybreak Blue](openai-daybreak.md#daybreak-blue) or [Daybreak Red](openai-daybreak.md#daybreak-red) | 
| [Daybreak Blue: GPT-6 Luna](model-card-openai-gpt-daybreak-blue-6-luna.md) | openai.gpt-daybreak-blue-6-luna | [Daybreak Blue](openai-daybreak.md#daybreak-blue) or [Daybreak Red](openai-daybreak.md#daybreak-red) | 
| [Daybreak Blue: GPT-6 Sol](model-card-openai-gpt-daybreak-blue-6-sol.md) | openai.gpt-daybreak-blue-6-sol | [Daybreak Blue](openai-daybreak.md#daybreak-blue) or [Daybreak Red](openai-daybreak.md#daybreak-red) | 
| [Daybreak Red: GPT-5.6 Cyber](model-card-openai-gpt-56-cyber.md) | openai.gpt-5.6-cyber | [Daybreak Red](openai-daybreak.md#daybreak-red) | 
| [GPT-5.4](model-card-openai-gpt-54.md) | openai.gpt-5.4 | None | 
| [GPT-5.5](model-card-openai-gpt-55.md) | openai.gpt-5.5 | None | 
| [GPT-5.6 Luna](model-card-openai-gpt-56-luna.md) | openai.gpt-5.6-luna | None | 
| [GPT-5.6 Sol](model-card-openai-gpt-56-sol.md) | openai.gpt-5.6-sol | None | 
| [GPT-5.6 Terra](model-card-openai-gpt-56-terra.md) | openai.gpt-5.6-terra | None | 
| [GPT-6 Astra](model-card-openai-gpt-6-astra.md) | openai.gpt-6-astra | None | 
| [GPT-6 Luna](model-card-openai-gpt-6-luna.md) | openai.gpt-6-luna | None | 
| [GPT-6 Sol](model-card-openai-gpt-6-sol.md) | openai.gpt-6-sol | None | 
| [GPT-6.1 Sol](model-card-openai-gpt-6-1-sol.md) | openai.gpt-6.1-sol | None | 
| [GPT-6.1 Terra](model-card-openai-gpt-6-1-terra.md) | openai.gpt-6.1-terra | None | 
| [GPT-6.2 Astra](model-card-openai-gpt-6-2-astra.md) | openai.gpt-6.2-astra | None | 
| [GPT-6.2 Sol](model-card-openai-gpt-6-2-sol.md) | openai.gpt-6.2-sol | None | 
| [GPT-6.3 Astra](model-card-openai-gpt-6-3-astra.md) | openai.gpt-6.3-astra | None | 

ZDR doesn't give you access to a model. To use a Daybreak model, you also need the approval in the *Also requires* column. For more information, see [Daybreak for OpenAI models (preview)](openai-daybreak.md).

## How data retention works with ZDR
<a name="zdr-data-retention"></a>

When you're enrolled in ZDR, Amazon Bedrock doesn't retain inputs and outputs from the supported models for abuse detection, whatever your data retention mode. Your mode still controls whether the Responses API stores responses and which other models you can use. For the modes and how Amazon Bedrock applies them, see [Data retention](data-retention.md).

The following table shows what happens to your requests to a supported model.


| Your setup | Can you use a model? | What Amazon Bedrock retains | 
| --- | --- | --- | 
| Not enrolled in ZDR, mode default or higher | Yes | Inputs and outputs that automated classifiers flag, for up to 30 days, for automated abuse detection. For more information, see [Amazon Bedrock abuse detection](abuse-detection.md). | 
| Not enrolled in ZDR, mode none | No. Amazon Bedrock blocks the request and returns an error. | Nothing | 
| Enrolled in ZDR, mode none | Yes | No inputs or outputs, except content that automated systems flag as potential child sexual abuse material (CSAM) | 
| Enrolled in ZDR, mode default or higher | Yes | No inputs or outputs for abuse detection, except content that automated systems flag as potential CSAM. The Responses API stores responses when store is true, which is the default when you omit store, so that you can retrieve them. To prevent this, set store to false, or set your mode to none. | 

Keep the following in mind when you set your mode:
+ **Enroll once for every Region and endpoint.** Your enrollment applies in every AWS Region where trusted access programs are available, and to requests on both the `bedrock-runtime` and `bedrock-mantle` endpoints. You don't enroll again for each Region or endpoint. If you enroll a project, the enrollment applies only in the project's Region.
+ **Set `none` to make sure that nothing is stored.** Use `none` for workloads that require zero data retention. Under `none`, the Responses API doesn't store responses, `store=true` is rejected, background mode isn't available, and Amazon Bedrock blocks any model that requires data retention and that ZDR doesn't support, instead of retaining your content.
+ **Set the mode in each Region and for each endpoint.** Unlike enrollment, your mode applies only in the Region where you set it. The `bedrock-runtime` and `bedrock-mantle` endpoints also keep separate settings, so if you use both, set `none` on both. Step 4 of the following procedure shows how.
+ **Other models keep their own requirements.** Under `none`, if you invoke a model that requires data retention, Amazon Bedrock blocks the request and returns an error.
+ **CSAM detection still applies.** For models that accept image inputs or generate images, AWS might store and review content that automated systems flag as potential CSAM. For more information, see [Amazon Bedrock abuse detection](abuse-detection.md).

## Before you start
<a name="zdr-before-you-start"></a>
+ Meet the [Prerequisites](trusted-access-programs.md#tap-prerequisites) for trusted access programs.
+ If your AWS account team already turned on OpenAI ZDR for your account, your account is already enrolled. Check your status in step 1 of [Turn on ZDR](#zdr-turn-on).
+ Use a commercial AWS Region where Amazon Bedrock is available. OpenAI ZDR isn't available in AWS GovCloud (US) Regions during the preview.
+ To be eligible for ZDR, the AWS account that is billed for your usage (if your account is in an organization, the management account) must have AWS Business Support, AWS Business Support\+, or a higher support plan.
+ A ZDR approval for the OpenAI API might not automatically apply to Amazon Bedrock.
+ If you have questions about ZDR, contact your AWS account team.

## Turn on ZDR
<a name="zdr-turn-on"></a>

To turn on ZDR, opt in to the program. After you opt in, ZDR applies to the supported models in every AWS Region where trusted access programs are available, on both the `bedrock-runtime` and `bedrock-mantle` endpoints. To keep the Responses API from storing responses, also set your data retention mode to `none`.

The following procedure turns on ZDR for an AWS account. For an organization or a project, use the commands in [Opting in to a program](trusted-access-programs.md#tap-opt-in) with `openai-zdr` as the program ID. For an organization, AWS checks the management account against the requirements. For a project, ZDR applies only in the project's Region.

The AWS CLI examples are formatted for Unix, Linux, and macOS. They require AWS CLI version 2.42.0 or later.

**To turn on ZDR for your account (AWS CLI)**

1. Check your status. Run the following command, which calls [GetTrustedAccessProgram](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_GetTrustedAccessProgram.html).

   ```bash
   aws bedrock get-trusted-access-program --program-identifier openai-zdr
   ```

   The following example shows part of the response for an account that is approved and hasn't opted in.

   ```json
   {
     "programId": "openai-zdr",
     "status": "eligible",
     "source": "program_default",
     "eligibilityScope": "account",
     "resolvedFor": { "accountId": "111122223333" },
     "optIn": "inherit"
   }
   ```

   The `status` value tells you where your account stands and what to do next.  
`eligible`  
Your account meets the eligibility criteria for ZDR and is approved, so you can now opt in. ZDR isn't on until you do. Next, opt in (step 3).  
`requestable`  
Your account doesn't meet one or more of the requirements for ZDR, so you can't opt in. AWS approves accounts that don't meet the requirements only in limited cases. To discuss your situation, contact your AWS account team (step 2).  
`disabled`  
Your account is approved, but someone in your account opted out, so ZDR isn't on. You don't need a new request. Next, opt in again (step 3).  
`enabled`  
You opted in, or AWS turned on ZDR for you, so ZDR is on. Amazon Bedrock doesn't retain inputs and outputs from the supported models for abuse detection, whatever your data retention mode. Next, set your mode to `none` (step 4).

1. Contact your AWS account team if your status is `requestable` and you want to discuss your situation with AWS. Tell them the scope that you want and its identifier, which is your 12-digit account ID, the management account ID for an organization, or the project ARN. When status is `requestable`, you can't request ZDR through the API, so `start-trusted-access-program-account-application` fails with a `ValidationException` error. If AWS approves your account, run the command in step 1 again. Your status changes to `eligible`, or to `enabled` if AWS also opted you in.

1. Opt in if your status is `eligible` or `disabled`. Run the following command, which calls [PutTrustedAccessProgramAccountEnrollment](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutTrustedAccessProgramAccountEnrollment.html).

   ```bash
   aws bedrock put-trusted-access-program-account-enrollment \
       --program-identifier openai-zdr \
       --opt-in enabled
   ```

   When the command succeeds, your status changes to `enabled`, and ZDR applies to the supported models in every AWS Region where trusted access programs are available, on both the `bedrock-runtime` and `bedrock-mantle` endpoints. The change can take several minutes to reach every Region.

   If the command fails with an `AccessDeniedException` error, your IAM identity doesn't have permission to opt in, or a policy denies it. For more information, see [Controlling enrollment with IAM](trusted-access-programs.md#tap-iam).

   If the command fails with a `ConflictException` error, run the command in step 1 again. If your status is `requestable`, see step 2.

1. (Optional) Set your data retention mode to `none`. ZDR already applies after you opt in, but under other modes the Responses API stores responses when `store` is `true`, which is the default. Do this step for workloads that require zero data retention. Opting in doesn't change your mode. Set the mode in each AWS Region where you want ZDR, for each endpoint that you use. The examples use `us-east-1`.
   + For the `bedrock-runtime` endpoint, run the following command to set the mode on a project. This keeps your other workloads on their current mode. Replace {{proj\_abcdefghijklmnopqrst}} with your project ID.

     ```bash
     aws bedrock update-project \
         --project-identifier {{proj_abcdefghijklmnopqrst}} \
         --data-retention mode=none
     ```

     To set the mode for your whole account in the Region instead, run the following command.

     ```bash
     aws bedrock put-account-data-retention --mode none --region us-east-1
     ```
   + For the `bedrock-mantle` endpoint, run the following command to set the mode on a project. Replace {{proj\_abc123}} with your project ID.

     ```bash
     curl https://bedrock-mantle.us-east-1.api.aws/v1/organization/projects/{{proj_abc123}} \
       -H "x-api-key: $BEDROCK_API_KEY" \
       -H "Content-Type: application/json" \
       -d '{ "data_retention": { "mode": "none" } }'
     ```

     To set the mode for your whole account in the Region instead, run the following command.

     ```bash
     curl -X PUT https://bedrock-mantle.us-east-1.api.aws/v1/data_retention \
       -H "x-api-key: $BEDROCK_API_KEY" \
       -H "Content-Type: application/json" \
       -d '{ "mode": "none" }'
     ```

   For more information, see [Configuring data retention](data-retention.md#data-retention-configuration).

1. Confirm your setup.

   1. Run the command in step 1 again, and check that `status` is `enabled`.

   1. For the `bedrock-runtime` endpoint, run `aws bedrock get-account-data-retention`, or `aws bedrock get-project` for a project, and check that the mode is `none`.

   1. Check a supported model on the `bedrock-mantle` endpoint. The Amazon Bedrock control plane doesn't show allowed modes for each model, so this check uses `bedrock-mantle` for both endpoints. Run the following command, and replace {{model-id}} with the ID of a supported model.

      ```bash
      curl https://bedrock-mantle.us-east-1.api.aws/v1/models/{{model-id}} \
        -H "x-api-key: $BEDROCK_API_KEY"
      ```

      When your enrollment has taken effect, `allowed_modes` includes `none`. If you set the mode on the `bedrock-mantle` endpoint, `mode` is also `none`. If `none` is missing from `allowed_modes`, wait a few minutes for the change to reach the Region, and then check again.

      ```json
      {
        "id": "{{model-id}}",
        "owned_by": "system",
        "status": "available",
        "data_retention": {
          "mode": "none",
          "source": "account",
          "allowed_modes": ["none", "default", "aws_review", "provider_data_share"]
        }
      }
      ```

## Turn off ZDR
<a name="zdr-turn-off"></a>

Run the following command to opt your account out of ZDR.

```bash
aws bedrock put-trusted-access-program-account-enrollment \
    --program-identifier openai-zdr \
    --opt-in disabled
```

After you opt out, ZDR no longer applies to your requests, and `none` isn't available for the supported models. Amazon Bedrock retains their inputs and outputs as [Amazon Bedrock abuse detection](abuse-detection.md) describes. If your mode is still `none`, Amazon Bedrock blocks requests to them. They show `status` as `unavailable` on the `bedrock-mantle` endpoint, and requests to them on the `bedrock-runtime` endpoint fail with a `ValidationException` error. To keep using them, change your mode from `none` to another mode, such as `default`, in each AWS Region, project, and endpoint where you set it.

After you opt out, you can opt in again without a new request. For more information, see [Opting out of a program](trusted-access-programs.md#tap-opt-out).

## Control access to ZDR
<a name="zdr-access"></a>

To require zero data retention across your organization, opt in to ZDR at organization scope from the management account. Then set `none` in each AWS Region that your organization uses, and attach the following service control policy (SCP). The SCP denies any call that sets a data retention mode other than `none` on either endpoint. Its `Null` conditions limit it to calls that set a mode, so project renames still work. A request to create a project always sets a mode, and uses `inherit` when you don't specify one, so when you create a project, set its mode to `none`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RequireNoneOnBedrockRuntime",
      "Effect": "Deny",
      "Action": [
        "bedrock:PutAccountDataRetention",
        "bedrock:CreateProject",
        "bedrock:UpdateProject"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "bedrock:DataRetentionMode": "none" },
        "Null": { "bedrock:DataRetentionMode": "false" }
      }
    },
    {
      "Sid": "RequireNoneOnBedrockMantle",
      "Effect": "Deny",
      "Action": [
        "bedrock-mantle:PutAccountDataRetention",
        "bedrock-mantle:CreateProject",
        "bedrock-mantle:UpdateProject"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "bedrock-mantle:DataRetentionMode": "none" },
        "Null": { "bedrock-mantle:DataRetentionMode": "false" }
      }
    }
  ]
}
```

The SCP doesn't change modes that are already set, so check existing settings with step 5 of [Turn on ZDR](#zdr-turn-on). Under this SCP, models that require data retention stay unavailable, including models from other providers. SCPs don't affect users and roles in the management account, so use IAM policies there. To control who can opt in to or out of ZDR, use the `bedrock:TrustedAccessProgramOptIn` condition key with the program Amazon Resource Name (ARN) `arn:aws:bedrock::aws:trusted-access-program/openai-zdr`. For an example, see [Example: Deny opting in to trusted access programs](trusted-access-programs.md#tap-scp-example).

## ZDR with other OpenAI programs
<a name="zdr-other-programs"></a>
+ **Daybreak.** Some Daybreak models support ZDR. After you're enrolled in ZDR, you can use the Daybreak models in [Supported models](#zdr-models) under `none`. For more information, see [Daybreak for OpenAI models (preview)](openai-daybreak.md).
+ **Private Safety Processing (PSP).** For OpenAI models that require data retention and that ZDR doesn't support, such as GPT-6 Cyber, PSP lets you store retained inputs and outputs in your own Amazon S3 bucket. PSP has the same eligibility criteria as ZDR. If you're enrolled in both, ZDR applies to the supported models, and PSP applies to the other OpenAI models. Those models need `default` or `aws_review`, so if you set `none` for your ZDR workloads, call PSP models from a separate project. For more information, see [Private Safety Processing (PSP) for OpenAI models (preview)](openai-private-safety-processing.md).