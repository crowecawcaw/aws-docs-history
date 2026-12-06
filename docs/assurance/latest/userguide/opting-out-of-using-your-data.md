

# Opting out of using your data for service improvement

Unless you opt out, AWS Assurance uses content from your assessments to develop and improve the service. If your organization’s data policies don’t allow this use, opt out with an AI services opt-out policy in AWS Organizations. Opting out doesn’t change your assessments or their results.

For the categories of data that AWS Assurance uses, see [Data that AWS Assurance uses for service improvement](#opting-out-data-used). For more information about opt-out policies, see [AI services opt-out policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_ai-opt-out.html) in the *AWS Organizations User Guide*.

In an AI services opt-out policy, the service name key for AWS Assurance is `assurance`.

## Accounts that aren’t in an organization
<a name="opting-out-no-organization"></a>

An opt-out policy requires AWS Organizations. If your account isn’t in an organization, AWS Assurance uses your content for service improvement. For details, see [AWS Service Terms](https://aws.amazon.com/service-terms/) on the AWS website.

To opt out, create an organization that contains only your account, and then attach the opt-out policy. For more information, see [Creating and managing an organization](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_org.html) in the *AWS Organizations User Guide*.

## Opt out with the AWS CLI
<a name="opting-out-cli"></a>

The policy in this procedure applies only to AWS Assurance and doesn’t affect your other AWS services.

**To opt out with the AWS CLI**

1. If AI services opt-out policies aren’t enabled in your organization, run the following AWS CLI command to enable the policy type. Replace {{root-id}} with the ID of the organization root. To find the ID, run `aws organizations list-roots`.

   ```bash
   aws organizations enable-policy-type \
       --root-id {{root-id}} \
       --policy-type AISERVICES_OPT_OUT_POLICY
   ```

1. Save the following JSON policy to a file, such as `assurance-opt-out.json`.

   ```json
   {
       "services": {
           "assurance": {
               "opt_out_policy": {
                   "@@assign": "optOut"
               }
           }
       }
   }
   ```

1. Run the following AWS CLI command to create the policy. Note the `PolicyId` in the response.

   ```bash
   aws organizations create-policy \
       --name "AssuranceOptOut" \
       --description "Opt out of AWS Assurance data use for service improvement" \
       --type AISERVICES_OPT_OUT_POLICY \
       --content file://assurance-opt-out.json
   ```

1. Run the following AWS CLI command to attach the policy to the organization root, an organizational unit (OU), or an account. Replace {{policy-id}} with the `PolicyId` from the previous step. Replace {{target-id}} with the ID of the root, OU, or account.

   ```bash
   aws organizations attach-policy \
       --policy-id {{policy-id}} \
       --target-id {{target-id}}
   ```

The opt-out applies to new data within 10 minutes.

## Verify your opt-out status
<a name="opting-out-verify"></a>

To confirm that the opt-out applies to an account, run the following AWS CLI command. Replace {{account-id}} with the ID of the account.

```bash
aws organizations describe-effective-policy \
    --policy-type AISERVICES_OPT_OUT_POLICY \
    --target-id {{account-id}}
```

If the opt-out applies, the effective policy sets `assurance` to `optOut`, as in the following example response:

```json
{
    "EffectivePolicy": {
        "PolicyContent": "{\"services\":{\"assurance\":{\"opt_out_policy\":\"optOut\"}}}",
        "TargetId": "123456789012",
        "PolicyType": "AISERVICES_OPT_OUT_POLICY"
    }
}
```

If `assurance` doesn’t appear in the response, confirm that you enabled the policy type. Also confirm that you attached the policy to the account, or to an OU or root that contains the account.

## What happens when you opt out
<a name="opting-out-effects"></a>

After you opt out, AWS Assurance stops collecting data from your assessments to develop and improve the service. If AWS Assurance can’t determine your opt-out status, such as during a temporary AWS Organizations error, your data stays out of service improvement.

AWS Assurance applies the opt-out status of the account that owns an environment to all assessments in that environment, including multi-account assessments of member accounts. For an organization environment, that account is the management account, even if a delegated administrator created the environment. Opt-out policies that apply only to member accounts have no effect. To check the status, follow [Verify your opt-out status](#opting-out-verify) with the ID of the management account.

## Data that AWS Assurance uses for service improvement
<a name="opting-out-data-used"></a>

Unless you opt out, AWS Assurance collects and uses the following categories of data from each assessment to develop and improve the service:
+  **Result** – The result that `GetAssessment` returns. It includes a summary, and the status (`met`, `partial`, `not_met`, `unable_to_assess`, or `not_applicable`), confidence, and rationale of each requirement. The result can name your resources, evidence documents, and comment authors, and it can quote your evidence.
+  **Status and score** – The assessment status and the outcome percentage.
+  **Timing** – When the assessment was created and last updated, and how many times it was retried.
+  **Identifiers** – The account ID, environment ID, project name, framework name, framework version, and control ID of the assessment, and the IDs that AWS Assurance assigns to the assessment run. For a custom framework, the framework name and control ID are the ones that you chose.

## Data that AWS Assurance never uses for service improvement
<a name="opting-out-excluded-data"></a>

Whether or not you opt out, AWS Assurance never uses the following data to develop and improve the service:
+ The contents of your evidence files, your chat messages, and the definitions of your custom frameworks, such as control groups, control descriptions, and requirements. An assessment result can still name or quote your evidence. For a custom framework, the identifiers include the framework name and control ID that you chose, and the rationale in a result can restate your requirement text. For more information, see the previous section.
+ Assessment results that are encrypted with a customer managed key. For these assessments, AWS Assurance collects only the status and score, the timing, and the identifiers.
+ Account metadata and billing information. The only account data that AWS Assurance collects is the account ID.
+ AWS Identity and Access Management (IAM) credentials and access keys.