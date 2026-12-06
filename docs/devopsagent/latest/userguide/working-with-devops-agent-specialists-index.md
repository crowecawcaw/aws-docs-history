

# Specialists

A *specialist* is an AWS managed agent with deep knowledge of one domain. You can add one or more specialists to an Agent Space. When you add a specialist, AWS Ops Agent hands questions in that domain to the specialist during investigations, chat, and custom agent runs. The specialist returns its findings to AWS Ops Agent, which uses them in its answer.

Use specialists to extend AWS Ops Agent coverage into areas that need deep, domain-specific knowledge. For example, when an investigation finds that an application can't reach its database, AWS Ops Agent can ask the Networking specialist to check the path between them.

AWS manages and updates specialists. You choose which specialists to add to each Agent Space. Each specialist has its own supported AWS Regions, settings, and permissions.

## Available specialists
<a name="available-specialists"></a>

The following table lists the available specialists and what each one covers.


| Specialist | What it covers | 
| --- | --- | 
| [Networking](specialists-networking.html) (preview) | It helps you troubleshoot connectivity, strengthen network security, and improve network resiliency across all your accounts and Regions. | 
| [FinOps](specialists-finops.html) (preview) | AWS cost and billing questions, such as spend breakdowns, cost spikes, cost optimization, Savings Plans and Reserved Instances, budgets, and forecasts. | 
| [Well-Architected optimization](specialists-well-architected-optimization.html) | AWS Well-Architected Framework recommendations for your accounts and infrastructure as code, across the cost optimization, security, resilience, and performance pillars. | 

## Prerequisites
<a name="prerequisites"></a>

To add or remove a specialist, your AWS Identity and Access Management (IAM) identity must have the following AWS Ops Agent permissions:
+ `aidevops:ListAssociations`
+ `aidevops:AssociateService`
+ `aidevops:DisassociateService`

The `AIDevOpsAgentFullAccess` AWS managed policy includes these actions. For more information about AWS Ops Agent permissions, see [Ops Agent IAM permissions](aws-devops-agent-security-devops-agent-iam-permissions.md).

Some specialists need more permissions. For more information about the settings for each specialist, see [Networking specialist](specialists-networking.md).

## Adding a specialist to an Agent Space
<a name="adding-a-specialist-to-an-agent-space"></a>

Use this procedure to add a specialist to an existing Agent Space. Before you begin, make sure that your IAM identity has the permissions described in [Prerequisites](#prerequisites) on this page.

1. Open the [AWS Ops Agent console](https://console.aws.amazon.com/devops-agent/).

1. Open an Agent Space, and choose the **Capabilities** tab.

1. In the **Specialists** section, choose **Add specialist**.

The **Specialists** section lists the specialists that you can add. If you already added every available specialist, **Add specialist** doesn't appear.

1. In the **Add specialist** dialog, enter the settings for the specialist. For more information about the settings for each specialist, see [Networking specialist](specialists-networking.md).

1. Choose **Add specialist**.

The specialist shows the status **Pending** while AWS Ops Agent sets it up. When the status changes to **Active**, AWS Ops Agent can use the specialist.

You can also add a specialist when you create an Agent Space. For more information, see [Creating an Agent Space](getting-started-with-aws-devops-agent-creating-an-agent-space.md).

## Removing a specialist from an Agent Space
<a name="removing-a-specialist-from-an-agent-space"></a>

When you remove a specialist, AWS Ops Agent stops using it. You can add it again later. Before you begin, make sure that your IAM identity has the permissions described in [Prerequisites](#prerequisites) on this page.

1. Open the [AWS Ops Agent console](https://console.aws.amazon.com/devops-agent/).

1. Open an Agent Space, and choose the **Capabilities** tab.

1. In the **Specialists** section, select the specialist, and choose **Remove**.

1. In the **Remove specialist?** dialog, choose **Remove**.

If removal fails, the console shows the reason. Fix the cause, and remove the specialist again. For the Networking specialist, removal can fail if the network scope can't be deleted. For example, this happens if your IAM identity is missing the `networkmanager:DeleteNetworkScope` permission.

## Specialist status
<a name="specialist-status"></a>

The following table describes each specialist status.


| Status | Meaning | 
| --- | --- | 
| Pending | AWS Ops Agent is setting up the specialist. | 
| Active | The specialist is ready to use. | 
| Broken | AWS Ops Agent couldn't set up the specialist. | 

To see why a specialist is **Broken**, choose **Broken**. The **Status details** pop-up shows the reason.

To try again after a **Broken** status:

1. In the **Actions** column, choose **Retry**.

1. In the **Add specialist** dialog, review the previous settings.

1. Choose **Add specialist**.