

# How auto deployment works

This topic describes the terms that auto deployment uses, the steps of the auto deployment process, and the tenants and deployments that Security Hub creates for you.

**Topics**
+ [Key concepts](#securityhub-v2-extended-plan-deployment-concepts)
+ [Auto deployment process](#securityhub-v2-extended-plan-deployment-process)
+ [Provider tenants](#securityhub-v2-extended-plan-deployment-tenants)
+ [Provider deployments](#securityhub-v2-extended-plan-deployment-deployments)

## Key concepts
<a name="securityhub-v2-extended-plan-deployment-concepts"></a>

The following terms apply to auto deployment:

**Provider tenant**  
Your registration with the provider for one product. In this guide, a provider tenant is called a tenant. For more information, see [Provider tenants](#securityhub-v2-extended-plan-deployment-tenants).

**Tenant data**  
The information that the provider needs to provision your tenant. The console shows it in the **Provider signup information** section.

**Tenant access role**  
An IAM role named `AWSSecurityHubProviderTenantAccess-{{provider-id}}` in your delegated administrator account. The provider assumes this role to read your tenant data from Security Hub.

**Capability**  
A security function of the product. The console shows the capabilities of a product in the **Security capabilities** section.

**Provider deployment**  
The deployment of one capability to your organization. In this guide, a provider deployment is called a deployment. For more information, see [Provider deployments](#securityhub-v2-extended-plan-deployment-deployments).

**Deployment parameters**  
The settings that you choose for a capability.

**Provider template**  
The CloudFormation template that the provider supplies for a capability.

**Provider parameters**  
Values that the provider sends to Security Hub after it provisions the capability. The provider template declares their names.

**Provider roles**  
The IAM roles with names that start with `SHx-{{provider-id}}-`. The provider template creates them.

**Deployment invoker role**  
An IAM role in your Security Hub delegated administrator account. Security Hub assumes this role to run the deployment.

**Management account role**  
An IAM role in your organization's management account. You need this role only if the capability deploys from the management account. In that case, the deployment invoker role assumes this role to create the CloudFormation stack and stack set.

## Auto deployment process
<a name="securityhub-v2-extended-plan-deployment-process"></a>

The following high-level architecture describes the auto deployment process.

![Diagram of the auto deployment process. 1. The Security Hub delegated administrator subscribes to a security product in Security Hub. 2. Security Hub relays the subscription request to AWS Marketplace. 3. The delegated administrator configures the deployment of the product: the target organizational units (OUs), the Regions, and the deployment parameters. 4. Security Hub notifies the provider to start tenant provisioning. 5. The provider notifies Security Hub when provisioning is complete. 6. Security Hub runs the deployment in the accounts with AWS CloudFormation.](https://docs.aws.amazon.com/securityhub/latest/userguide/images/securityhub-v2-extended-plan-deployment-architecture.png)


1. You subscribe to the product on the **Extended plan** page. For more information, see [Reviewing and signing up for Extended plan partners](securityhub-extended-plan.md#securityhub-extended-plan-subscribe).

1. Security Hub relays the subscription request to AWS Marketplace.

1. In the delegated administrator account, you configure the tenant and the deployment. You specify the target organizational units (OUs), the Regions, and the deployment parameters. Security Hub creates the tenant and the deployment.

1. Security Hub notifies the provider to start provisioning. The provider provisions your tenant and the capability.

1. The provider notifies Security Hub when provisioning is complete, and sends the provider parameters.

1. Security Hub assumes the deployment invoker role and uses CloudFormation to create a stack from the provider template. Depending on the capability, the stack is in the management account or in the delegated administrator account. The stack creates the resources that the provider requires in each account in the target OUs.

## Provider tenants
<a name="securityhub-v2-extended-plan-deployment-tenants"></a>

A provider tenant is your registration with the provider for one product. It holds the tenant data that you enter in **Provider signup information**. The provider uses this data to provision your tenant, and Security Hub encrypts the data at rest. You can have one tenant for each product in your organization.

You can't edit tenant data after you create the tenant. For the information that each product needs, see [Tenant data and deployment parameters](securityhub-v2-extended-plan-deployment-setup.md#securityhub-v2-extended-plan-deployment-prereqs-provider-keys).

For how Security Hub encrypts tenant data, see [Encryption at rest for Extended plan tenant data](securityhub-v2-extended-plan-deployment-key-policy.md).

## Provider deployments
<a name="securityhub-v2-extended-plan-deployment-deployments"></a>

A deployment sets up one capability in your target accounts and Regions. Security Hub creates the resources and the integration that the provider needs. A deployment also specifies the roles that Security Hub uses. You can have one deployment for each tenant and capability.

### When a deployment starts
<a name="securityhub-v2-extended-plan-deployment-flow"></a>

The deployment starts after the provider finishes provisioning your tenant and the capability. In the console, the deployment starts automatically. With the API, set `AutoDeploymentMode` to `DISABLED` to start it yourself with `StartProviderDeployment`. For the meaning of each status, see [Tenant statuses](securityhub-v2-extended-plan-deployment-monitor.md#securityhub-v2-extended-plan-deployment-tenant-status) and [Deployment statuses](securityhub-v2-extended-plan-deployment-monitor.md#securityhub-v2-extended-plan-deployment-status).

### Accounts and Regions in a deployment
<a name="securityhub-v2-extended-plan-deployment-accounts"></a>

Security Hub runs the deployment from the deployment Region, the AWS Region where you configure it. The console deploys only to the current Region. With the API, you can add Regions if the capability supports them.

The deployment stack creates a stack set, and the stack set creates a stack instance in each account in the target OUs. The management account doesn't get a stack instance. Some provider templates also create roles directly in the management account.

The behavior for accounts that move between OUs depends on the provider template. With the templates that providers use for auto deployment, the following occurs:
+ If an account joins a target OU, the stack set creates a stack instance in the account automatically.
+ If an account leaves a target OU, the account keeps its stack instance and its roles.

### Resources that a deployment creates
<a name="securityhub-v2-extended-plan-deployment-resources"></a>

The resources that a deployment creates depend on the provider. For details, see the provider documentation.

A deployment creates resources with the following names. In each name, {{provider-id}} is the provider ID and {{deployment-id}} is the deployment ID.

**Important**  
Changing or deleting the resources that a deployment creates can cause the deployment to fail. To remove these resources, delete the deployment. For more information, see [Deleting a deployment](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-deployment).  
Some SCPs might require an exception tag on the roles that a deployment creates. For more information, see [An SCP blocks roles that a deployment creates in member accounts](securityhub-v2-extended-plan-deployment-tshoot.md#securityhub-v2-extended-plan-deployment-org-controls-member-tag-network-perimeter).
+ The CloudFormation stack and the stack set in the management account or the delegated administrator account: `SecurityHub-Deployment-{{provider-id}}-{{deployment-id}}`.
+ The stack instances in the member accounts: names that start with `StackSet-SecurityHub-Deployment-{{provider-id}}-{{deployment-id}}-`.
+ The roles that the deployment creates in the management account have the tag `managedBy=SecurityHub-{{provider-id}}`.