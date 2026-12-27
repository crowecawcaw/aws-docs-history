

# Creating an Agent Space

An Agent Space defines the tools and infrastructure that AWS Ops Agent has access to. This guide walks you through creating an Agent Space, configuring primary account access, and enabling the Ops Agent Web App. See “What is an Agent Space” to learn more about the Agent Space concept.

## Creating an Agent Space
<a name="creating-an-agent-space"></a>

### Access the AWS Ops Agent console
<a name="access-the-aws-ops-agent-console"></a>

1. Sign in to the AWS Management Console

1. Navigate to the AWS Ops Agent console

### Name the Agent Space
<a name="name-the-agent-space"></a>

1. Choose **Create Agent Space**

In the **Agent Space details** section, provide:

1. In the **Name** field, enter a name for your Agent Space

1. (Optional) In the **Description** field, add details about the Agent Space's purpose

1. (Optional) From the **Agent response language** dropdown, select the language the agent uses when generating responses, findings, and investigation output. Options include: Bahasa Indonesian, Chinese (Simplified/PRC), Chinese (Traditional/Taiwan), English (UK), French (France), German (Germany), Italian (Italy), Japanese (Japan), Korean (Korea), Portuguese (Brazil), Spanish (Latin America), Turkish (Turkey), Arabic (Saudi Arabia), Thai (Thailand), and Vietnamese (Vietnam). If no language is selected, the agent responds in the language of the input. This setting is also used to determine the language for AWS Support cases created through the [Ask for human support](production-operations-autonomous-incident-response.md#ask-for-human-support) feature.

### Configuring primary account access
<a name="configuring-primary-account-access"></a>

In the **Give this Agent Space AWS resource access** section, you will set up an IAM role to grant the Agent Space access to the primary AWS account. The primary account is the AWS account where you create your Agent Space. AWS Ops Agent requires an IAM role to discover and access AWS resources in this account during investigations.

Choose a role configuration method. **** Select one of the following options:

#### Option 1: Auto-create a new AWS Ops Agent role (recommended)
<a name="option-1-auto-create-a-new-aws-ops-agent-role-recommended"></a>

This option automatically creates a role with appropriate permissions for AWS Ops Agent to investigate resources in your account.

**Note**  
** You must have IAM permissions to create new roles to use this option.

1. Select **Auto-create a new AWS Ops Agent role**

1. (Optional) Update the Agent Space role name to be created

#### Option 2: Assign an existing role
<a name="option-2-assign-an-existing-role"></a>

Use this option when another administrator has previously created a role specifically for AWS Ops Agent.

1. Select **Assign an existing role**

1. From the dropdown menu, select an existing role that has appropriate permissions

#### Option 3: Create a new AWS Ops Agent role using a policy template
<a name="option-3-create-a-new-aws-ops-agent-role-using-a-policy-template"></a>

Use this option when you need to limit the services and resources the agent can access in the primary account.

1. Select **Create a new AWS Ops Agent role using a policy template**

1. Follow the instructions to create the new role’s trust policy and inline policy.

### Enabling the Agent Space Web App
<a name="enabling-the-agent-space-web-app"></a>

Use the Web App to work with AWS Ops Agent on incident investigations and to review its recommendations. After you enable the Agent Space Web App, you can open it through an AWS Identity and Access Management (IAM) authentication link from the AWS Ops Agent console. For more information, see [What is an Ops Agent Web App?](about-aws-devops-agent-what-is-a-devops-agent-web-app.md).

Select one of the following options:

#### Option 1: Auto-create a new AWS Ops Agent role (recommended)
<a name="option-1-auto-create-a-new-aws-ops-agent-role-recommended"></a>

This option automatically creates a role with appropriate permissions for accessing the Ops Agent Web App.

**Note**  
** You must have IAM permissions to create new roles to use this option.

1. Select **Auto-create a new AWS Ops Agent role**

1. Review the permissions that will be granted to the role

#### Option 2: Assign an existing role
<a name="option-2-assign-an-existing-role"></a>

Use this option when another administrator has previously created an operator role.

1. Select **Assign an existing role**

1. From the dropdown menu, select an existing role that has appropriate permissions

#### Option 3: Create a new AWS Ops Agent role using a policy template
<a name="option-3-create-a-new-aws-ops-agent-role-using-a-policy-template"></a>

Use this option when you need to customize permissions for web app access.

1. Select **Create a new AWS Ops Agent role using a policy template**

1. Follow the instructions to create the new role’s trust policy and inline policy.

### Configuring the content safety guardrail (optional)
<a name="configuring-the-content-safety-guardrail-optional"></a>

The content safety guardrail screens the prompts sent to this Agent Space and is on by default. To create the Agent Space without it, turn off **Enable content safety guardrail**. You can change this setting later on the Agent Space's **Configuration** tab. For more information about the guardrail, see [Content safety guardrail](aws-devops-agent-security.html#content-safety-guardrail).

### Adding tags (optional)
<a name="adding-tags-optional"></a>

You can add AWS tags to your Agent Space during creation. Tags are key-value pairs that help you organize and identify your resources. You can add up to 50 tags per Agent Space. To add tags, expand the **Tags** section on the Create Agent Space page and choose **Add new tag**.

### Adding specialists (optional)
<a name="adding-specialists-optional"></a>

A specialist is an AWS managed agent with deep knowledge of one domain. AWS Ops Agent hands questions in that domain to the specialist during investigations, chat, and custom agent runs. You can add one or more specialists to the Agent Space when you create it. For more information about specialists, see [Specialists](working-with-devops-agent-specialists-index.md).

Follow these steps to add a specialist to the Agent Space during creation. Before you begin, make sure that you meet the prerequisites for each specialist that you select. For the Networking specialist, see [Networking specialist prerequisites](specialists-networking.md).

1. On the Create Agent Space page, in the **Specialists** section, select each specialist that you want to add.

1. Enter the settings for each specialist that you selected. For the Networking specialist settings, see [Networking specialist settings](specialists-networking.md#networking-specialist-settings).

If AWS Ops Agent can't add a specialist, it still creates the Agent Space and shows a warning message. You can add the specialist later on the **Capabilities** tab. For more information, see [Adding a specialist to an Agent Space](working-with-devops-agent-specialists-index.md#adding-a-specialist-to-an-agent-space).

**Note**  
The **Specialists** section appears only if a specialist is available in the AWS Region of your Agent Space. With one specialist available, the section is titled **Specialist**. Each specialist page lists its supported Regions.

### Complete agent space creation
<a name="complete-agent-space-creation"></a>

Once all sections are filled out, choose **Create**

## Verifying your Agent Space setup
<a name="verifying-your-agent-space-setup"></a>

Once configured, the **Operator access** button will appear on the Agent Space details page. Choosing it will open the Web App in a new tab and authenticate successfully.

## Next steps
<a name="next-steps"></a>

After setting up your Agent Space, consider these next steps:
+ Add secondary accounts if your applications span multiple AWS accounts
+ Configure third-party integrations like observability tools or ticketing systems
+ Set up AWS IAM Identity Center authentication for production environments
+ Explore your application resource mapping to help AWS Ops Agent understand your infrastructure