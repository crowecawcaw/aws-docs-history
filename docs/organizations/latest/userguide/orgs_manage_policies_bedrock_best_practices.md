

# Best practices for using Amazon Bedrock policies

## Use a valid guardrail identifier
<a name="use-valid-guardrail-identifier"></a>

A guardrail identifier that is malformed, or that names a different Region or account, is rejected when you create or update the policy. An identifier for a guardrail or guardrail version that doesn't exist makes the effective policy invalid. AWS Organizations doesn't apply an invalid effective policy, and affected accounts keep their last applied valid effective policy. After you attach or update the policy, [check for invalid effective policy alerts](https://docs.aws.amazon.com/organizations/latest/userguide/invalid-policy-alerts.html) to confirm that the effective policy is valid and the guardrail identifier resolved correctly.

## Exclude automated reasoning policies
<a name="exclude-automated-reasoning-policies"></a>

Guardrails that include an automated reasoning policy are not supported for organization-level enforcement. If an Amazon Bedrock policy names such a guardrail, AWS Organizations reports the effective policy as invalid with the error code `AUTOMATED_REASONING_NOT_SUPPORTED`. Verify that your selected Amazon Bedrock guardrail does not contain one.

## Grant the necessary IAM permissions
<a name="grant-necessary-iam-permissions"></a>

Use [Amazon Bedrock Guardrails resource-based policies](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-resource-based-policies.html) to grant the organization and its member accounts permissions to evaluate the enforced guardrail at runtime. The guardrail's resource-based policy must grant `bedrock:ApplyGuardrail` to your organization. Also make sure no statement in the resource-based policy denies `bedrock:ApplyGuardrail` to the organization, because a deny overrides the grant. For a guardrail with cross-Region inference enabled, the resource-based policy of each guardrail profile must also include this grant. Without it, AWS Organizations reports the effective policy as invalid with the error code `RESOURCE_NOT_SHARED`. Share the guardrail before you attach the Amazon Bedrock policy. If you share the guardrail after you attach the policy, update or reattach the policy so that AWS Organizations validates and applies it.

## Review Amazon Bedrock Service Limits for Guardrails
<a name="review-service-limits"></a>

Member account calls using the Amazon Bedrock Policy will count towards the Service Quotas for the member. Review the Service Quotas Console and be sure that your Guardrails runtime limits are sufficient for your call volume.

## Start small, then scale
<a name="start-small-scale"></a>

Attach your policy to a few accounts to start, making sure the policy is being applied in the way you expect. Make sure to test that the Guardrail permissions are configured to allow cross-account access.

## Validate changes to your Amazon Bedrock policies using DescribeEffectivePolicy
<a name="validate-policy-changes-bedrock"></a>

After you make a change to an Amazon Bedrock policy, check the effective policies for representative accounts below the level where you made the change. You can view the effective policy by using the AWS Management Console, or by using the `DescribeEffectivePolicy` API operation or one of its AWS CLI or AWS SDK variants. Ensure that the change you made had the intended impact on the effective policy.

## Communicate and train
<a name="communicate-and-train-bedrock"></a>

Ensure your organizations understand the purpose and impact of your Amazon Bedrock policies. Provide clear guidance on Amazon Bedrock Guardrails behavior and what to expect.