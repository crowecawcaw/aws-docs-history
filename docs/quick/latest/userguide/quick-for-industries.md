

# Quick for industries (Preview)

Quick for industries is a feature of AWS Quick. It groups ready-made use cases, called templates, for an industry or business function such as Financial Services, Life Sciences, and Telecom. Each template bundles skills, agents, and connectors that you can install and make your own. When you install a template, you set up industry-specific capabilities without building the skills and agents from scratch.

You find Quick for industries in **Discover**. You install a template with **Customize**. Quick installs the template's skills and agents, then opens a setup chat. The setup chat sets up connectors, publishes the parts, and builds a plugin that you own.

For more information about finding and installing capabilities, see [Discover](working-with-discover.md). For more information about plugins, see [Plugins](working-with-plugins.md).

**Note**  
Quick for industries is in Preview for AWS Quick and is subject to change. Preview features are not typically recommended for critical or production workloads. The **Browse by industry** section shows a **Preview** badge.

**Important**  
**This content is starter content.** These packages, agents, and skills are provided as a starting point within Amazon Quick. You are responsible for testing, validating, securing, and adapting them before you use them. Output is probabilistic: review it for accuracy and appropriateness, and apply human oversight before you rely on it for consequential decisions, including lending, hiring, legal, financial, hazardous environment, critical infrastructure, or medical advice. Quick is not a medical device and should not be deployed in clinical settings, used for diagnosing or treating health conditions, or used to inform or support clinical decision-making. You are responsible for making your own assessment of whether your use of Quick for industries meets applicable legal and regulatory requirements. Use is subject to the [AWS Service Terms](https://aws.amazon.com/service-terms/) and the [AWS Responsible AI Policy](https://aws.amazon.com/ai/responsible-ai/policy/).  
The life sciences package, agents, and skills are intended for research and development use cases only. They should not be deployed in clinical settings, used for diagnosing or treating health conditions, or used to inform or support clinical decision-making. Users are responsible for verifying outputs and ensuring compliance with applicable legal and regulatory requirements, including obtaining applicable regulatory authorizations before deployment in clinical settings. Use is subject to the [AWS Service Terms](https://aws.amazon.com/service-terms/) and the [AWS Responsible AI Policy](https://aws.amazon.com/ai/responsible-ai/policy/).

## The plugin that setup builds
<a name="quick-for-industries-plugins"></a>

Each install builds one new plugin that you own. The plugin holds the skills, agents, and connectors that the setup made ready, and its name is the template's name. To find the plugin, open the **Plugins** page. Your saved setup answers are stored with the plugin and are shared with everyone you share the plugin with. For general information about plugins, see [Plugins](working-with-plugins.md).

## Prerequisites and availability
<a name="quick-for-industries-prerequisites"></a>

Review where you can use Quick for industries and where it is available.

### Where you can use Quick for industries
<a name="quick-for-industries-surfaces"></a>

Quick for industries is available on the AWS Quick desktop application and on the web. It is not available on mobile or embedded. A setup that you start on desktop can continue in the same chat on the web.

### Availability
<a name="quick-for-industries-availability"></a>

During preview, Quick for industries is available in the commercial AWS Regions where AWS Quick agentic features are available. For the list of Regions, see [Regions and IP ranges for AWS Quick](regions-and-ip-ranges.md).

## Quick for industries glossary
<a name="quick-for-industries-glossary"></a>

The following terms describe the parts of Quick for industries and its setup.

Industry  
A group of templates for one industry or business function.

Template  
One ready-made use case in an industry.

**Customize**  
The button that installs a template and opens its setup chat.

Setup chat  
The chat that asks your questions, sets up connectors, and builds the plugin.

Setup skill  
A temporary skill that runs the interview. Removed when setup finishes.

Configuration skill  
The skill that holds your setup answers.

Plugin  
The bundle each setup builds and you own.