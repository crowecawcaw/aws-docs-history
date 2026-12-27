

# Windows 11 Administrator protection

Administrator protection is a Windows 11 security feature that reduces the risk of users running with standing administrator rights. When you turn it on, users sign in with a standard user token. Each time an app needs administrator rights, Windows asks the user to authorize the elevation. Windows then runs the app by using an isolated administrator token from a hidden, system-managed administrator account. For more information, see [Administrator protection](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/administrator-protection/) on the Microsoft Learn website.

To use Administrator protection, your WorkSpaces must meet the following requirements:
+ The WorkSpaces are WorkSpaces Personal WorkSpaces that run Windows 11 (BYOL) version 25H2 or 26H2.
+ The WorkSpaces stream over Amazon DCV.
+ The Microsoft update [KB5120998](https://support.microsoft.com/servicing/os/windows-11/2026/08/kb5120998-windows-11-24h2-25h2-update) or a later update is installed. On Windows 11 builds without this update, the setting has no effect. We recommend that you install the latest Windows cumulative update, because later updates fix known issues with Administrator protection.

To turn Administrator protection on or off, configure the **User Account Control: Configure type of Admin Approval Mode** policy through Group Policy, Microsoft Intune, or the LocalPoliciesSecurityOptions configuration service provider (CSP), and then restart the WorkSpace. To turn it on, choose **Admin Approval Mode with Administrator protection**. To turn it off, choose **Legacy Admin Approval Mode**. For instructions, see [Configuration](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/administrator-protection/#configuration) on the Microsoft Learn website.

Administrator protection works as follows on WorkSpaces Personal:
+ The elevation prompt works in Amazon DCV sessions.
+ Administrator protection works with nested virtualization turned on.
+ The setting stays in effect when users reconnect and after you reboot the WorkSpace. After you restore a WorkSpace, the setting is in effect if you had turned it on before WorkSpaces took the restore point.
+ You can create an image from a WorkSpace that has Administrator protection turned on. WorkSpaces that you launch from the image have the setting turned on.

Consider the following when you use Administrator protection:
+ **Rebuild**: Rebuilding a WorkSpace removes a locally applied setting. To keep Administrator protection turned on, deploy the setting through Group Policy or Microsoft Intune so that it's applied again after a rebuild.
+ **Custom images**: After an administrator elevates an app with Administrator protection turned on, Windows keeps a hidden system-managed administrator account on the WorkSpace. Images that you create from that WorkSpace include the account. To avoid this, prepare the image on a WorkSpace where Administrator protection is turned off, and turn it on later through Group Policy or Microsoft Intune.
+ **Security baselines**: Starting with the October 2026 Windows security update, the Windows 11 security baselines from Microsoft turn on Administrator protection by default. Test your baseline on a WorkSpace before you deploy it.
+ **Exclusions and known issues**: Microsoft doesn't recommend Administrator protection for devices that require Hyper-V, devices managed with Local Administrator Password Solution (LAPS), roaming profiles, or apps that access shared files across user profiles. For more information about exclusions and known issues, see [Troubleshooting](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/administrator-protection/#troubleshooting) on the Microsoft Learn website.