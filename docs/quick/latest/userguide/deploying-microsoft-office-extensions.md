

# Deploying the Microsoft Office extensions

With the Microsoft Office extensions, people can use AWS Quick inside Microsoft Excel, Microsoft Word, and Microsoft PowerPoint. Anyone who can reach the app store in an Office app can install its extension without administrative setup. To install an extension for your whole organization or for specific users and groups, deploy it from the Microsoft 365 admin center, as described in the following sections. The prerequisites, deployment steps, and permissions are the same for the Excel, Word, and PowerPoint extensions.

**Important**  
Each AWS Quick Office extension uses generative AI to create and run code in the app's sandbox to help with tasks in the app. AI can make mistakes and perform inaccurate actions in a workbook, document, or slide deck.
AWS Quick does not use your user data for service improvement or for training its underlying large language models (LLMs).

**Note**  
Each AWS Quick Office extension supports two runtimes. On Windows, it uses the Microsoft Edge WebView2 runtime. On macOS, it uses the WebKit2 runtime.  
To understand Office add-in runtimes and install Microsoft Edge WebView2, see [Understanding the Office Add-ins runtime](https://devblogs.microsoft.com/microsoft365dev/understanding-office-add-ins-runtime/) on the Microsoft Developer Blogs website.

**Note**  
When people use an extension, the time AWS Quick spends working on their requests is metered per second and counts toward agent hours. For more information, see the [AWS Quick pricing page](https://aws.amazon.com/quick/pricing/).

## Microsoft Excel extension
<a name="excel-extension-capabilities"></a>

The Excel extension adds AI assistance to spreadsheet work. With it, people can do the following:
+ Perform in-depth analysis of their workbooks and generate insights.
+ Import, clean up, and format data from enterprise knowledge and apps in Quick.
+ Generate tables and charts.
+ Automate spreadsheet operations such as formatting and applying filters and transformations.
+ Apply Excel functions and build and decode complex workbooks.

To install it yourself, search for AWS Quick in the Excel app store, or go to the [Quick for Excel Microsoft store page](https://marketplace.microsoft.com/en-us/product/WA200010611).

## Microsoft Word extension
<a name="word-extension"></a>

The Word extension adds AI assistance to a Word document. With it, people can do the following:
+ Generate formatted documents from style guides, templates, and the enterprise data and apps in Quick.
+ Make small- or large-scale edits to a document while keeping its writing style and structure.
+ Format or restructure documents.
+ Redline documents with track changes, comments, or both.

To install it yourself, search for AWS Quick in the Word app store, or go to the [Quick for Word Microsoft store page](https://marketplace.microsoft.com/en-us/product/WA200010615).

## Microsoft PowerPoint extension
<a name="powerpoint-extension"></a>

The PowerPoint extension adds AI assistance to a slide deck. With it, people can do the following:
+ Create formatted templates from their own templates and brand guidelines.
+ Create and edit slides and visuals in PowerPoint with natural language and their Quick enterprise data and apps.
+ Make decks presentation ready, for example by restructuring presentations and applying transitions.

To install it yourself, search for AWS Quick in the PowerPoint app store, or go to the [Quick for PowerPoint Microsoft store page](https://marketplace.microsoft.com/en-us/product/WA200010606).

## Prerequisites for deploying the Office extensions
<a name="excel-prerequisites"></a>

Before you deploy an Office extension, you must have the following:
+ A Microsoft 365 Business subscription, and either the Global Admin role or the `AppCatalog.ReadWrite.All` permission.
+ A AWS Quick account.

## Deploying an Office extension to your organization
<a name="excel-deployment"></a>

To deploy an extension to your users, use the following steps. Repeat them for each Office app.

1. Sign in to the Microsoft 365 admin center.

1. In the navigation pane, choose **Settings**, and then choose **Integrated apps**.

1. Choose **Get apps**.

1. Search for "AWS Quick".

1. Locate the tile for AWS Quick in Excel, Word, or PowerPoint, and choose **Get it now**.

1. Confirm that you want to add the app.

1. Under **Assign users**, you can choose **Entire organization** or **Specific users/groups** depending on your needs.

1. After selecting the users, review the app's requested permissions and capabilities, and then choose **Next**.

1. Choose **Finish Deployment**.

## Office extension permissions
<a name="excel-permissions"></a>

Each AWS Quick Office extension uses the `ReadWriteDocument` Office JavaScript API permission level. This is an Office add-in manifest permission, not a Microsoft Graph API scope. No Graph API permissions are needed during deployment.

The default app capabilities for each add-in are:
+ Can read and make changes to your document
+ Access your profile information such as your name, email address, company name, and preferred language
+ Can send data over the Internet

Review the permissions listed during the consent step of deployment, on the **Integrated apps** page of the Microsoft 365 admin center.