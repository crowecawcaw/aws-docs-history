

# Well-Architected optimization

AWS Ops Agent integrates with Well-Architected optimization, a service provided by AWS Support, which analyzes your AWS accounts and infrastructure as code against the AWS Well-Architected Framework. AWS Ops Agent reads the recommendations for the agent profiles that you choose. For example, you can ask which recommendations apply to a resource under investigation, or how to fix a recommendation.

The Well-Architected optimization specialist covers the cost optimization, security, resilience, and performance pillars. It only reads your data. It doesn't change your resources, agent profiles, or recommendations. When a change is needed, AWS Ops Agent explains the change and gives you the command or console steps to make it.

For information about Well-Architected optimization, see [Well-Architected optimization](https://docs.aws.amazon.com/wellarchitected/latest/userguide/agent.html) in the *AWS Well-Architected User Guide*.

For more information about adding and removing specialists, see [Specialists](working-with-devops-agent-specialists-index.md).

## Supported Regions
<a name="supported-regions"></a>

The Well-Architected optimization specialist is available in Agent Spaces in the following AWS Regions:
+ US East (N. Virginia) `us-east-1`
+ US East (Ohio) `us-east-2`
+ US West (Oregon) `us-west-2`
+ Asia Pacific (Mumbai) `ap-south-1`
+ Asia Pacific (Seoul) `ap-northeast-2`
+ Asia Pacific (Singapore) `ap-southeast-1`
+ Asia Pacific (Sydney) `ap-southeast-2`
+ Asia Pacific (Tokyo) `ap-northeast-1`
+ Canada (Central) `ca-central-1`
+ Europe (Frankfurt) `eu-central-1`
+ Europe (Ireland) `eu-west-1`
+ Europe (London) `eu-west-2`
+ Europe (Paris) `eu-west-3`
+ Europe (Stockholm) `eu-north-1`
+ South America (São Paulo) `sa-east-1`

The agent profiles must be in the same AWS Region as the Agent Space.

## Data handling
<a name="data-handling"></a>

Well-Architected optimization handles your data separately as an AWS Support service and isn't subject to the AI services opt-out policy.
+ Well-Architected optimization stores your agent profiles and recommendations. For information about how it handles this data, see [Data protection in AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/userguide/data-protection.html) in the *AWS Well-Architected User Guide*. AWS Ops Agent data handling doesn't apply to this data.
+ AWS Ops Agent reads recommendations with the Agent Space role. It doesn't keep its own copy of your agent profiles or recommendations. Recommendations that appear in chats and investigations become part of your AWS Ops Agent data. AWS Ops Agent handles that data as described in [AWS Ops Agent Security](aws-devops-agent-security.md). If your Agent Space uses a customer managed key, AWS Ops Agent encrypts that data with it.
+ When you remove the Well-Architected optimization specialist, AWS Ops Agent doesn't delete any data in Well-Architected optimization.

## Prerequisites
<a name="prerequisites"></a>

Before you add the Well-Architected optimization specialist, set up the following:
+ An AWS Support plan.
+ At least one agent profile.
+ Permissions for your IAM identity.

### AWS Support plan
<a name="aws-support-plan"></a>

Well-Architected optimization requires a Business\+, Enterprise On-Ramp, Enterprise, or Unified Operations Support plan. For more information, see [AWS Support plans](https://aws.amazon.com/premiumsupport/plans/).

### Agent profiles
<a name="agent-profiles"></a>

Create at least one agent profile in Well-Architected optimization. AWS Ops Agent doesn't create agent profiles for you. To use organizational agent profiles, turn on organization integration in Well-Architected optimization first. For more information, see [Getting started with Well-Architected optimization](https://docs.aws.amazon.com/wellarchitected/latest/userguide/agent-getting-started.html) in the *AWS Well-Architected User Guide*.

### Permissions for your IAM identity
<a name="permissions-for-your-iam-identity"></a>

The console lists your agent profiles with your AWS Identity and Access Management (IAM) identity. AWS Ops Agent also uses your IAM identity to check that you can read each agent profile that you choose. In addition to the [permissions for specialists](working-with-devops-agent-specialists-index.md), your IAM identity needs the permissions in the following IAM policy:

```
{
  "Version": "2012-10-17",		 	 	 		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "wellarchitected:ListAgentProfiles",
        "wellarchitected:GetAgentProfile"
      ],
      "Resource": "*"
    }
  ]
}
```

## Well-Architected optimization specialist settings
<a name="well-architected-optimization-specialist-settings"></a>

The following table describes the settings for the Well-Architected optimization specialist.


| Setting | Description | 
| --- | --- | 
| Agent profiles | The Well-Architected optimization agent profiles that the specialist reads. Choose from 1 to 5 agent profiles. | 

## Adding the Well-Architected optimization specialist
<a name="adding-the-well-architected-optimization-specialist"></a>

The following procedures show how to add the Well-Architected optimization specialist to an existing Agent Space and how to add it while creating a new Agent Space.

### Adding the Well-Architected optimization specialist to an existing Agent Space
<a name="adding-the-well-architected-optimization-specialist-to-an-existing-agent-space"></a>

Use this procedure when your Agent Space already exists. Before you begin, see [Prerequisites](#prerequisites) on this page.

1. Open the [AWS Ops Agent console](https://console.aws.amazon.com/devops-agent/).

1. Open the Agent Space, and choose the **Capabilities** tab.

1. In the **Specialists** section, choose **Add** in the **Well-Architected optimization** row.

1. (Optional) If you don't have an agent profile, choose **Create new**. The AWS Well-Architected console opens in a new tab. Create the agent profile, return to the dialog box, and choose **Refresh**.

1. For **Agent profiles**, choose from 1 to 5 agent profiles.

1. Choose **Add**.

### Adding the Well-Architected optimization specialist while creating an Agent Space
<a name="adding-the-well-architected-optimization-specialist-while-creating-an-agent-space"></a>

Use this procedure to add the Well-Architected optimization specialist as part of the Agent Space creation wizard. Before you begin, see [Prerequisites](#prerequisites) on this page.

1. In the AWS Ops Agent console, start creating an Agent Space. For instructions on creating an Agent Space, see [Creating an Agent Space](getting-started-with-aws-devops-agent-creating-an-agent-space.md).

1. In the **Specialists** section, select **Well-Architected optimization**.

1. (Optional) If you don't have an agent profile, choose **Create new**. The AWS Well-Architected console opens in a new tab. Create the agent profile, return to the wizard, and choose **Refresh**.

1. For **Agent profiles**, choose from 1 to 5 agent profiles.

1. Finish creating the Agent Space.

## Removing the Well-Architected optimization specialist
<a name="removing-the-well-architected-optimization-specialist"></a>

When you remove the Well-Architected optimization specialist, AWS Ops Agent stops reading your agent profiles. AWS Ops Agent doesn't delete your agent profiles. You can add the specialist again later.

1. On the **Capabilities** tab, in the **Specialists** section, select the **Well-Architected optimization** row.

1. Choose **Remove**.

1. In the **Remove specialist?** dialog box, choose **Remove**.