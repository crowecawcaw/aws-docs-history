

# Creating a custom test template

Create a custom test template when the recommended tests don't cover a failure mode specific to your service. You define the fault actions, parameters, and evaluation criteria yourself. When you create a custom test template, you provide the following settings.

**Name**  
A name that is unique in your account and Region. The name is part of the template's ARN, so it must be 2-60 characters long, start with a letter or a number, and contain only letters, numbers, hyphens (-), and underscores (\_). It can't start with `aws`, in any combination of uppercase and lowercase letters. You can't change the name after you create the template.

**Description**  
Up to 500 characters that describe what the template tests. The description is required. You can change it later, and changing it doesn't create a new version.

**Test boundary**  
The fault isolation boundary the test impairs. The test boundary decides which fault actions you can choose and which location you provide when you create a test. You can't change it after you create the template.  
+ **Single AZ** (`AVAILABILITY_ZONE`) – Impairs one Availability Zone. Validates that your service survives the loss or impairment of a single Availability Zone. Next generation Resilience Hub scopes every action to the resources in the Availability Zone you choose when you create a test.
+ **Single Region** (`REGION`) – Impairs resources across one Region. Validates that your service withstands Region-wide stress and degrades gracefully.
+ **Multi-Region** (`MULTI_REGION`) – Impairs one Region while your service recovers in another. Validates that your service can fail over from an impaired Region to a healthy recovery Region. Services that use this template must have resources in more than one Region.

**Evaluation criteria**  
How the next generation of Resilience Hub decides whether a test run passes.  
+ **Recovery Time Objective (RTO)** (`RTO`) – All success alarms must return to the `OK` state within the RTO in the service's resilience policy, and stay there until the test ends. Single AZ and Single Region tests use the policy's Multi-AZ RTO, and Multi-Region tests use its Multi-Region RTO. In the console, RTO isn't available for the Single Region test boundary.
+ **Sustained health** (`SUSTAINED_HEALTH`) – All success alarms must stay in the `OK` state for the whole test.

**Fault actions**  
Up to 10 AWS FIS actions, each with its parameters and the actions it starts after. For more information, see [Fault actions and parameters](next-gen-custom-test-templates-actions.md).

**Tags** (optional)  
Key-value pairs to help you organize the template and control access to it with tag-based IAM conditions.

**AWS Organization access** (optional)  
Shares the template with the member accounts in your organization. Only the management account and delegated administrator accounts can turn this on. For more information, see [Sharing custom test templates across your organization](next-gen-org-test-templates.md).

You don't set a test duration. Next generation Resilience Hub calculates it in minutes from the fault actions, as the length of the longest chain of actions. It must be more than 0 and at most 720 minutes (12 hours). For more information, see [Ordering fault actions](next-gen-custom-test-templates-sequencing.md).

Next generation Resilience Hub checks the template when you create it. Each action must be a supported action for the test boundary, and each parameter must be one that the action accepts. If a check fails, the template isn't created and the error names the action to fix.

An account can have up to 100 custom test templates in each Region.

**To create a custom test template (console)**

1. Open the Next generation Resilience Hub console and choose **Test templates**.

1. Choose **Create custom template**.

1. In **Step 1: Define template**, enter a name and description, and choose the test boundary and evaluation criteria. Then select the fault actions to include. The list shows only the fault actions for the test boundary you chose.

1. In **Step 2: Configure fault actions**, set each action's parameters and choose the actions it runs after. The timeline shows when each action runs and how long the test lasts.

1. (Optional) In **Step 3: Add tags**, add tags.

1. In **Review and create**, review the template, and then choose **Create template**.

The template appears on the **Test templates** page as version 1, and you can create tests from it.

**To create a custom test template (CLI)**

The following example creates a Single AZ template that stops Amazon EC2 instances for 20 minutes, and then waits 10 minutes while the service recovers. The test lasts 30 minutes.

```
aws resiliencehubv2 create-test-template \
  --name checkout-az-instance-loss \
  --description "Stops instances in one Availability Zone" \
  --test-boundary AVAILABILITY_ZONE \
  --evaluation-criteria RTO \
  --actions '[
    {
      "actionName": "stop-instances",
      "actionId": "aws:ec2:stop-instances",
      "parameters": {"startInstancesAfterDuration": "20"}
    },
    {
      "actionName": "observe-recovery",
      "actionId": "aws:fis:wait",
      "parameters": {"duration": "10"},
      "startAfter": ["stop-instances"]
    }
  ]' \
  --tags '{"Team": "checkout"}' \
  --region {{region}}
```

The response returns the template, including its ARN, version 1, and the calculated duration in `maxDurationInMinutes`. A custom template ARN has the following format:

```
arn:aws:resiliencehub:{{region}}:{{account-id}}:test-template/{{template-name}}:{{template-id}}
```

The template ID is generated by the next generation of Resilience Hub.

**To list and view custom test templates (CLI)**

Use `--source` to list only your own templates (`SELF`), templates that other accounts in your organization share with you (`CROSS_ACCOUNT`), or the recommended templates (`AWS`). Without it, the list includes every template you can use.

```
aws resiliencehubv2 list-test-templates --source SELF --region {{region}}

aws resiliencehubv2 get-test-template \
  --test-template-arn "{{template-arn}}" \
  --region {{region}}
```