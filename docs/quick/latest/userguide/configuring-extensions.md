

# Configuring extensions in AWS Quick

With *extension access*, your users can use AWS Quick inside the apps they already use, such as their web browser, Microsoft Teams, Microsoft Outlook, Microsoft Excel, Microsoft Word, Microsoft PowerPoint, and Slack. Extension access is a secure connection between your AWS Quick account and your organization's tenant or workspace in the other app. Examples are your Microsoft 365 tenant and your Slack workspace.

Configuring extension access is a privileged operation that you must do before your team can use an extension. To configure extension access, you must sign in with AWS Identity and Access Management (IAM) credentials, and use the **Extension access** tab of **Manage account**. Then you or an author install the extension in the AWS Quick console to make it available. After setup, everyone can use the extension, regardless of their role or subscription. Installed extensions are under **Connections** > **Extensions** in the AWS Quick menu, where you can configure and manage them. When you configure an extension there, you might be prompted to sign in again. As an administrator, you can also let authors edit and deploy extensions after you configure access.

User roles and extension permissions work as follows:
+ **IAM administrators** can turn extension access on or off, create extensions, assign owners, and control extension availability for the organization.
+ **Authors** can create and install extensions using administrator-enabled access, and edit or delete extensions they own.
+ **Readers** can use all enabled extensions but can't create or modify them.

**Topics**
+ [Deploying the browser extension](deploying-browser-extension.md)
+ [Deploying the Microsoft Outlook extension](deploying-microsoft-outlook-extension.md)
+ [Deploying the Microsoft Office extensions](deploying-microsoft-office-extensions.md)
+ [Setting up the Slack extension](setting-up-slack-extension.md)
+ [Setting up the Microsoft Teams extension](setting-up-microsoft-teams-extension.md)