

# Installing a template with Customize

You install a template with **Customize**, which installs its skills and agents and then runs a setup chat that builds a plugin you own. For more information about templates and their parts, see [Quick for industries (Preview)](quick-for-industries.md).

**Important**  
**This content is starter content.** These packages, agents, and skills are provided as a starting point within Amazon Quick. You are responsible for testing, validating, securing, and adapting them before you use them. Output is probabilistic: review it for accuracy and appropriateness, and apply human oversight before you rely on it for consequential decisions, including lending, hiring, legal, financial, hazardous environment, critical infrastructure, or medical advice. Quick is not a medical device and should not be deployed in clinical settings, used for diagnosing or treating health conditions, or used to inform or support clinical decision-making. You are responsible for making your own assessment of whether your use of Quick for industries meets applicable legal and regulatory requirements. Use is subject to the [AWS Service Terms](https://aws.amazon.com/service-terms/) and the [AWS Responsible AI Policy](https://aws.amazon.com/ai/responsible-ai/policy/).  
The life sciences package, agents, and skills are intended for research and development use cases only. They should not be deployed in clinical settings, used for diagnosing or treating health conditions, or used to inform or support clinical decision-making. Users are responsible for verifying outputs and ensuring compliance with applicable legal and regulatory requirements, including obtaining applicable regulatory authorizations before deployment in clinical settings. Use is subject to the [AWS Service Terms](https://aws.amazon.com/service-terms/) and the [AWS Responsible AI Policy](https://aws.amazon.com/ai/responsible-ai/policy/).

## How installing works
<a name="quick-for-industries-install-overview"></a>

**Customize** does two things. First, it installs the template's skills and agents into your account. Then it opens a setup chat that asks you questions, sets up connectors, publishes the parts, and builds one plugin that you own.

## Starting setup
<a name="quick-for-industries-start-setup"></a>

Start setup from **Discover**, and then follow the steps in the setup chat.

**To start setup**

1. Choose **Customize**, and then choose **Discover**.

1. Under **Browse by industry**, choose an industry.

1. On a template card, choose **Customize**. You can also open the template and choose **Customize** there.

1. Wait while the button shows progress. Quick downloads the template and installs its skills and agents.

1. A new chat opens with the plugin builder beside it. The first message is "Set up" followed by the template name.

Keep the following in mind when you start setup:
+ Choosing **Customize** is your approval for what it installs. No confirmation dialog appears.
+ If you run into an issue while you install or set up a template, see [Troubleshooting Quick for industries](quick-for-industries-troubleshooting.md).
+ If plugins are turned off for your account, setup runs in a plain chat that can save your answers but can't build the plugin.

## What is installed when you choose **Customize**
<a name="quick-for-industries-what-installed"></a>

When you choose **Customize**, Quick installs the following parts of the template.


**Installed components**  

| Component | What happens | 
| --- | --- | 
| Setup skill | Installed first. It runs the setup interview. | 
| Skills | Saved as your own skills. Display names stay the template's. | 
| Agents | Created as your drafts. Each is linked to the skills it lists. | 
| Connectors | Only checked. Quick notes whether your account already has a matching connector. Nothing is created yet. | 
| Configuration skill | Installed as a skill. The chat writes your answers into it later. | 

Installing never changes or reuses anything you already have.

## The setup interview
<a name="quick-for-industries-setup-interview"></a>

The chat works through steps in a fixed order:

1. Ask the required questions.

1. Set up connectors and save your answers.

1. Publish the skills.

1. Publish the agents and add them to the plugin.

1. Publish the plugin.

1. Finish.

### Questions
<a name="quick-for-industries-setup-questions"></a>

The template defines its questions. Required questions are asked first. Optional questions are offered once, and you can skip them.

### How setup captures your company's context
<a name="quick-for-industries-setup-answers"></a>

A template is general, but your thresholds, approvers, and systems aren't. The setup interview asks for them so that the installed skills and agents work with your company's details.

Setup captures your company's context in three steps:

1. You answer the setup chat's questions.

1. Quick saves your answers in the configuration skill.

1. The installed skills and agents read your answers each time they run.

For example, you answer "break threshold 0.5%" during setup of a reconciliation template. The reconciliation skill then flags a 0.8% difference as a break.

Each answer is saved as soon as you give it. Your answers are stored in the setup's own record, so that you can continue later, in the configuration skill, and in a specification file that ships with the plugin.

## Setting up connectors during setup
<a name="quick-for-industries-setup-connectors"></a>

The chat sets up one connector at a time. What you see depends on the kind of connector.


**Connector setup**  

| Situation | What happens | 
| --- | --- | 
| A built-in connector you already have | Quick turns it on. If you aren't signed in to the connector, the chat shows its sign-in card, and you sign in or decline. If you're already signed in, setup moves on. | 
| A built-in connector you don't have | The chat shows a Connect card. You connect, or choose not to add it now. | 
| A custom MCP connector with a URL | The chat can create it if the connector uses no authentication or the default OAuth app. Before it creates the connector, the chat shows an approval card with the server URL that only you can approve. After you approve, the chat shows the connector's sign-in card, and you sign in or decline. For other authentication types, the chat sends you to the Connectors page. | 
| You already have connectors at that MCP server | The chat asks which one to use, or lets you create a new one. | 
| The chat can't create the connector | The chat gives you the server URL and the steps to set it up on the Connectors page. | 
| A customer-hosted or VPC connector | The chat shows the steps to set it up on the Connectors page and asks you to confirm. It doesn't verify the connector. | 

The inline connector card's buttons are **Connect**, **Choose**, **Retry**, **Dismiss**, **Cancel**, **Back**, and **Not now**. The card's status reads **Setting up…**, **Connected**, or **Couldn't connect**.

Deferring a connector: for a connector that isn't required, you can choose **Not now**. The setup records it as skipped and moves on. A skipped connector is never added to the plugin.

Required connectors: a required connector can't be skipped. If you decline it, the setup can't finish. You can return to the same chat after you set the connector up on the **Connectors** page.

A newly created connector can take a few minutes to appear. The chat asks you to reply when it should check again.

## Publishing the parts and building the plugin
<a name="quick-for-industries-publish"></a>

The chat publishes each installed skill with an automatic release note and publishes each agent. As each part is published, it's added to the plugin in the builder panel.

A connector is added to the plugin only if you own it, it's set up, and you're signed in. A connector that's only shared with you isn't added. Before publishing the plugin, the chat tells you what the plugin holds and reminds you that your saved answers ship with it.

Publishing the plugin uses the normal **Publish** confirmation. If you remove a part from the builder panel, the setup doesn't add it back.

## When setup finishes
<a name="quick-for-industries-setup-finish"></a>

The chat tells you that setup is done and the plugin is published, and lists the plugin's skills, agents, and connectors. It names any connector that isn't in the plugin, and why: skipped, not signed in, or not yours.

The setup skill is then removed from your skills. It exists only to run the interview. If it can't be removed right away, Quick removes it the next time you choose **Customize**.

For instructions on using what you installed, see [Using and managing what you installed](using-quick-for-industries.md).

## Continuing a setup later
<a name="quick-for-industries-continue-setup"></a>

The setup lives in its own chat. To continue it, open that chat from **Recents**. A setup can't be continued in a different chat.