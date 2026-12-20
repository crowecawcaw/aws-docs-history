

# Prerequisites for auto deployment of Extended plan products

Before you configure auto deployment, complete the following steps in your organization. These steps give you and Security Hub the settings and permissions that the deployment needs.

## Prerequisites for your organization
<a name="securityhub-v2-extended-plan-deployment-prereqs-org"></a>

Review the following prerequisites:

**An organization in AWS Organizations**  
The accounts that you want to deploy to must be members of an organization in Organizations.

**Security Hub delegated administrator account**  
Your organization must have a Security Hub delegated administrator account. You configure auto deployment in this account. The management account can't create, update, start, or delete tenants and deployments.

**Trusted access for Security Hub**  
Enable trusted access for Security Hub in Organizations.

**Extended plan enabled**  
Enable the Extended plan in the delegated administrator account, and subscribe to the product. For more information, see [Reviewing and signing up for Extended plan partners](securityhub-extended-plan.md#securityhub-extended-plan-subscribe).

**Trusted access for AWS CloudFormation StackSets**  <a name="securityhub-v2-extended-plan-deployment-org-controls-stacksets-access"></a>
Security Hub uses a stack set with service-managed permissions to deploy to your member accounts. In the management account, enable trusted access for CloudFormation StackSets. For instructions, see [Activate trusted access for StackSets with Organizations](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-activate-trusted-access.html) in the *AWS CloudFormation User Guide*.  
If a capability deploys from the delegated administrator account, register that account as a delegated administrator for CloudFormation StackSets. For instructions, see [Register a delegated administrator member account](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-delegated-admin.html) in the *AWS CloudFormation User Guide*.

**IAM permissions**  
The IAM principal that configures auto deployment needs the permissions in [Permissions for the Security Hub Extended plan](securityhub-extended-plan.md#securityhub-extended-plan-access). If you use a customer managed key, the principal also needs access to the key. For more information, see [Encryption at rest for Extended plan tenant data](securityhub-v2-extended-plan-deployment-key-policy.md).

**IAM roles for each product**  
Every product needs a deployment invoker role and a tenant access role in the delegated administrator account. If the capability deploys from the management account, the product also needs a management account role. Each product's prerequisites page has the role policies. For more information, see [Product-specific prerequisites](#securityhub-v2-extended-plan-deployment-prereqs-products).

**(Optional) Customer managed key**  
To encrypt your tenant data with a customer managed key, create the key and its key policy before you configure auto deployment. For more information, see [Configuring a customer managed key](securityhub-v2-extended-plan-deployment-key-policy.md#securityhub-v2-extended-plan-deployment-key-policy-setup).

We recommend that you review the organization controls that can block auto deployment before you configure it. For more information, see [Organization controls that block auto deployment](securityhub-v2-extended-plan-deployment-org-controls.md).

## Product-specific prerequisites
<a name="securityhub-v2-extended-plan-deployment-prereqs-products"></a>

Each product has its own IAM roles and onboarding templates. Before you configure auto deployment, complete the prerequisites for your product:
+ [Prerequisites for Native Cloud Security Architecture Platform](securityhub-v2-extended-plan-deployment-prereqs-native.md)