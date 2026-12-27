

# Setting Up IAM Identity Center Authentication

AWS IAM Identity Center (IAM Identity Center) authentication is one of the methods you can use to sign in to the Agent Space web app. With it, you manage user access to the web app in one place. In this topic, you connect your Agent Space to IAM Identity Center and give users and groups access to the web app. To do these steps, you need administrator permissions in AWS Ops Agent and the IAM permissions that this topic lists.

## Prerequisites
<a name="prerequisites"></a>

Before setting up IAM Identity Center authentication, ensure you have:
+ IAM Identity Center enabled in your organization or account
+ Administrator permissions in AWS Ops Agent
+ An Agent Space configured or ready to create

## Authentication options
<a name="authentication-options"></a>

Use IAM Identity Center for production. You manage users centrally, you can federate with an external identity provider, and you choose how long sessions last. For more information, see [Session management](#session-management). If you're an administrator, you can also use the IAM authentication link (the **Admin access** button on the **Access** tab) for quick access during initial setup. Its sessions last up to 8 hours. To compare all three methods, including external identity provider (IdP) authentication, see [Authentication methods](aws-devops-agent-security.md#authentication-methods).

## Configuring IAM Identity Center during Agent Space creation
<a name="configuring-iam-identity-center-during-agent-space-creation"></a>

When you create an Agent Space, you can configure IAM Identity Center authentication on the **Access** tab:

### Step 1: Navigate to the web app configuration
<a name="step-1-navigate-to-the-web-app-configuration"></a>

1. After you configure your Agent Space details and AWS account access, choose the **Access** tab.

1. On the **Access** tab, find the **Connect IAM Identity Center** and **Admin access** sections.

### Step 2: Configure IAM Identity Center integration
<a name="step-2-configure-iam-identity-center-integration"></a>

In the **Connect [Agent Space] to IAM Identity Center** section:

1. **Verify the IAM Identity Center instance** – Check the IAM Identity Center instance that will manage web app user access (for example, `ssoins-7223a9580931edbe`). The console fills in your closest IAM Identity Center instance.

1. **Select the IAM Identity Center Application Role Name option** – Choose one of three options.

**Auto-create a new Ops Agent role** (recommended):
+ The system automatically creates a new service role with appropriate permissions
+ This is the simplest option and works for most use cases

**Assign an existing role**:
+ Use an existing IAM role that you've already created
+ The system will verify the role has the required permissions. For the managed policy, the trust policy, and the inline policy that the role needs, see [IAM role requirements for an existing or custom role](#iam-role-requirements-for-an-existing-or-custom-role).
+ Choose this option if your organization has pre-created roles for AWS Ops Agent

**Create a new Ops Agent role using a policy template**:
+ Use the provided policy details to create your own custom role in the IAM Console. The same policies are listed in [IAM role requirements for an existing or custom role](#iam-role-requirements-for-an-existing-or-custom-role).
+ Choose this option if you need to customize the role permissions

After choosing Connect, the system automatically:
+ Creates or configures the specified IAM role
+ Sets up an IAM Identity Center application for your Agent Space
+ Establishes trust relationships between IAM Identity Center and the Agent Space web app
+ Configures OAuth 2.0 authentication flows for secure user access

### IAM role requirements for an existing or custom role
<a name="iam-role-requirements-for-an-existing-or-custom-role"></a>

If you choose **Auto-create a new Ops Agent role**, AWS Ops Agent configures the role for you. For the other two options, configure the role as follows:

1. Open the IAM console at [https://console.aws.amazon.com/iam/home\#/roles](https://console.aws.amazon.com/iam/home#/roles), and attach the `AIDevOpsOperatorAppAccessPolicy` AWS managed policy to the role.

1. Set the trust policy of the role. Replace `<account-id>` with your account ID, `<region>` with your Region, and `<agentspace-id>` with your Agent Space ID. The second statement lets AWS Ops Agent use trusted identity propagation with IAM Identity Center. It requires the `sts:SetContext` action and the `sts:RequestContextProviders` condition key. Use the following trust policy:

```
{
    "Version": "2012-10-17",		 	 	 		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "aidevops.amazonaws.com"
            },
            "Action": ["sts:AssumeRole", "sts:TagSession"],
            "Condition": {
                "StringEquals": {
                    "aws:SourceAccount": "<account-id>"
                },
                "ArnEquals": {
                    "aws:SourceArn": "arn:aws:aidevops:<region>:<account-id>:agentspace/<agentspace-id>"
                }
            }
        },
        {
            "Sid": "TrustedIdentityPropagation",
            "Effect": "Allow",
            "Principal": {
                "Service": "aidevops.amazonaws.com"
            },
            "Action": "sts:SetContext",
            "Condition": {
                "StringEquals": {
                    "aws:SourceAccount": "<account-id>"
                },
                "ArnEquals": {
                    "aws:SourceArn": "arn:aws:aidevops:<region>:<account-id>:agentspace/<agentspace-id>"
                },
                "ForAllValues:ArnEquals": {
                    "sts:RequestContextProviders": [
                        "arn:aws:iam::aws:contextProvider/IdentityCenter"
                    ]
                },
                "Null": {
                    "sts:RequestContextProviders": "false"
                }
            }
        }
    ]
}
```

1. Add an inline policy. Replace `<account-id>` with your account ID. Use the following inline policy:

```
{
    "Version": "2012-10-17",		 	 	 		 	 	 
    "Statement": [
        {
            "Sid": "AllowDevOpsAgentSSOAccess",
            "Effect": "Allow",
            "Action": [
                "sso:ListInstances",
                "sso:DescribeInstance"
            ],
            "Resource": "*"
        },
        {
            "Sid": "AllowDevOpsAgentIDCUserAccess",
            "Effect": "Allow",
            "Action": "identitystore:DescribeUser",
            "Resource": [
                "arn:aws:identitystore::<account-id>:identitystore/*",
                "arn:aws:identitystore:::user/*"
            ]
        }
    ]
}
```

### Alternative: Using admin access
<a name="alternative-using-admin-access"></a>

If you want to access the Agent Space web app immediately without setting up IAM Identity Center:

1. In the **Admin access** section, note the IAM Role ARN that provides administrator access (for example, `arn:aws:iam::440491339484:role/service-role/DevOpsAgentRole-WebappAdmin-15ppoc42`)

1. Choose the **Admin access** button to launch the Agent Space web app with IAM authentication

1. Sessions using this method are limited to 8 hours

**Note**  
** Admin access is intended for initial setup and configuration. For production use and ongoing operations, configure IAM Identity Center authentication.

## Adding users and groups
<a name="adding-users-and-groups"></a>

To connect your IAM Identity Center instance with AWS Ops Agent, you need the following IAM permissions:
+ aidevops:EnableOperatorApp
+ sso:CreateApplicationAssignment
+ sso:DeleteApplicationAssignment
+ sso:ListApplicationAssignments
+ sso:DescribeApplication

After configuring IAM Identity Center authentication, you need to grant specific users and groups access to the Agent Space web app:

### Step 1: Access user management
<a name="step-1-access-user-management"></a>

1. In the AWS Ops Agent console, select your Agent Space

1. Go to the **Access** tab

1. Under **User Access**, choose **Manage Users and Groups**

### Step 2: Add users or groups
<a name="step-2-add-users-or-groups"></a>

1. Choose **Add Users or Groups**

1. Search for users or groups in your IAM Identity Center directory

1. Select the checkboxes next to the users or groups you want to add

1. Choose **Add** to grant them access

The selected users can now access the Agent Space web app using their IAM Identity Center credentials.

### Working with external identity providers
<a name="working-with-external-identity-providers"></a>

If you're using an external identity provider (such as Okta, Microsoft Entra ID, or Ping Identity) with IAM Identity Center:
+ Users and groups are synchronized from your external identity provider to IAM Identity Center
+ When you add users and groups to the Agent Space web app, you're selecting from the synchronized directory
+ User attributes and group memberships are maintained by your external identity provider
+ Changes in your identity provider are automatically reflected in IAM Identity Center after synchronization

## How users access the Agent Space web app
<a name="how-users-access-the-agent-space-web-app"></a>

After you've added users to your Agent Space:

1. Share the Agent Space web app URL with authorized users

1. When users navigate to the URL, they're redirected to the IAM Identity Center login page

1. After entering their credentials (and completing MFA if configured), they're redirected back to the Agent Space web app

1. Their session is valid for 8 hours by default (configurable by the Identity Center administrator)

## Managing user access
<a name="managing-user-access"></a>

You can update user access at any time:

**Adding more users or groups:**
+ Follow the same steps described above to add additional users or groups

**Removing access:**

1. In the **User Access** section, find the user or group to remove

1. Choose the **Remove** button next to their name

1. Confirm the removal

Removed users will lose access immediately, but active sessions may continue until they expire.

## Session management
<a name="session-management"></a>

IAM Identity Center sessions for the Agent Space web app have the following characteristics:
+ **Default session duration** – 8 hours
+ **Session security** – HTTP-only cookies for enhanced protection
+ **Multi-factor authentication** – Supported when configured in IAM Identity Center
+ **API credentials** – Short-duration (15-minute) SigV4 credentials are issued for API calls and renewed automatically

To configure session duration:

1. Open the IAM Identity Center console.

1. Choose **Settings**, then choose the **Authentication** tab.

1. Next to **Session duration**, choose **Configure**.

1. Choose a duration for user interactive sessions. IAM Identity Center accepts a duration from 15 minutes to 90 days, and the default is 8 hours. For more information, see [User interactive sessions](https://docs.aws.amazon.com/singlesignon/latest/userguide/user-interactive-sessions.html) in the *AWS IAM Identity Center User Guide*.

1. Choose **Save**.

## Disconnecting Identity Center
<a name="disconnecting-identity-center"></a>

1. In your Agent Space’s console, choose **Actions** and choose **Disconnect from IAM Identity Center**.

1. Confirm in confirmation dialog