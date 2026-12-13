

# User roles and subscription types in AWS Quick

Before you add users to AWS Quick, decide which subscription each one needs. The subscription sets the user's role, and the role determines what the user can do.

Roles fall into three personas: reader, author, and administrator. Each persona has a standard role and a Pro role, and Pro roles include more AWS Quick capabilities.

## Understanding AWS Quick subscriptions and roles
<a name="subscription-role-mapping"></a>

The full set of AWS Quick capabilities is available with the following monthly user subscriptions:
+ **AWS Quick Professional** (or AWS Quick Sight Reader Pro role)
+ **AWS Quick Enterprise** (or AWS Quick Sight Author Pro role)

To manage AWS Quick users, billing, and services, you need the Admin Pro role, which uses the AWS Quick Enterprise user subscription.

For users who work only with business intelligence (BI) content in AWS Quick Sight, you can choose from the following monthly user subscriptions:
+ **AWS Quick Essentials** (or AWS Quick Sight Reader role) – For users who need to view and interact with dashboards and reports. Starting on October 30th, 2026, Essentials users also have access to AWS Quick AI features.
+ **AWS Quick Sight Author** – For users who need to create and manage BI content.

  To manage AWS Quick Sight users, billing, and services, you need the Admin role, which uses the AWS Quick Sight Author user subscription.

**Note**  
For pricing information, see [AWS Quick pricing](https://aws.amazon.com/quicksuite/pricing/)

## Understanding reader capabilities
<a name="reader-user-type"></a>

Both Essentials (Reader) and Professional (Reader Pro) can use Quick to access company data and find answers through chat interactions with AI agents. They can upload files, run automations, create visualizations, and share spaces via direct links. Existing security controls still apply, including row-level and column-level security and administrator Custom Permissions. For pricing, see [AWS Quick pricing](https://aws.amazon.com/quick/pricing/).

## Understanding author capabilities
<a name="author-user-type"></a>

Authors are domain experts who build and manage Quick resources. In addition to reader capabilities, they can create datasets, dashboards, automations, and agents. They have expanded sharing permissions for spaces and can use AI to create visualizations. Author Pro users can additionally create content using natural language, build knowledge bases, configure actions, and access advanced automation capabilities. For detailed information about author capabilities and subscription types, see [AWS Quick pricing](https://aws.amazon.com/quicksuite/pricing/).

## Understanding admin capabilities
<a name="admin-user-type"></a>

Administrators manage user access, monitor costs, and maintain data sources with full reader and author capabilities. There are two types of administrators: system administrators oversee the broader AWS environment including AWS Quick signup, system health, and security; AWS Quick administrators manage users and resources within AWS Quick.

When your AWS Quick account is integrated with IAM Identity Center, admin capabilities are divided between IAM permissions and AWS Quick admin role permissions. Access to some sections of the AWS Quick administration console is restricted by IAM permissions. The following table summarizes the admin actions that you can perform in AWS Quick based on the access type that you choose.


| Admin action | IAM permissions | AWS Quick admin role permissions | 
| --- | --- | --- | 
| **Manage assets** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | 
| **Security & permissions** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | 
| **Manage VPC connections** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | 
| **KMS keys** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | 
| **Account settings** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | 
| **Account customization** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Manage users** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes (IAM Identity Center users) | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes (AWS Quick and IAM users) | 
| **Your subscriptions** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Mobile settings** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Domains and embedding** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **SPICE capacity** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 

Admin and Admin Pro users have full reader and author capabilities but focus primarily on system administration. For detailed information about subscription types, see [AWS Quick pricing](https://aws.amazon.com/quicksuite/pricing/).