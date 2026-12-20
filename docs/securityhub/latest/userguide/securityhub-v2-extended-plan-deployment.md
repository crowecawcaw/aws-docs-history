

# Deploying Extended plan products with auto deployment

Auto deployment lets you subscribe to an Extended plan product and deploy its capabilities to your organization from Security Hub. Security Hub coordinates the provisioning with the provider, the company that sells the product.

Only some Extended plan products support auto deployment. For the list, see [Supported products](#securityhub-v2-extended-plan-deployment-supported-products). For these products, you configure the product in the Security Hub console or with the API, not on the provider sign-up page.

Before you configure auto deployment, complete the prerequisites. For more information, see [Prerequisites for auto deployment of Extended plan products](securityhub-v2-extended-plan-deployment-prereqs.md).

## What auto deployment does
<a name="securityhub-v2-extended-plan-deployment-benefits"></a>

Auto deployment handles the setup between you and the provider. Security Hub does the following for you:
+ **Sends your sign-up information to the provider** – You enter your sign-up information one time in Security Hub, and the provider uses it to provision your tenant.
+ **Passes values between the provider and your deployment** – The provider sends provider parameters to Security Hub, which passes them to the deployment as CloudFormation parameters. After the deployment, Security Hub sends the deployment outputs to the provider, such as the ARN of a role that the deployment created.
+ **Deploys the capability to your organization** – Security Hub creates the resources that the provider needs in the accounts in the target OUs, from the management account or the delegated administrator account.
+ **Tracks the status in one place** – You can see the status of tenant provisioning and capability deployment. If one fails, the **Reason** field shows why.
+ **Removes the deployment when you delete it** – Security Hub deletes the resources that the deployment created and tells the provider to remove your tenant.

## Supported products
<a name="securityhub-v2-extended-plan-deployment-supported-products"></a>

The following table shows the products that support auto deployment. On the **Providers** tab of the **Extended plan** page, the product card shows **Configure** after you subscribe to a product that supports auto deployment. When you use the API, enter the capability ID in `CapabilityId`. If the capability deploys from the management account, specify the management account role in `CrossAccountRoleArns`.


| Product | Provider | Capability | Capability ID | Deploys from | 
| --- | --- | --- | --- | --- | 
| Native | Native Cloud Security Architecture Platform | Resource scanning | BASE\_SOLUTION | Management account | 

For the product ID, provider ID, and provider account ID of each product, see the product's prerequisites page in [Product-specific prerequisites](securityhub-v2-extended-plan-deployment-prereqs.md#securityhub-v2-extended-plan-deployment-prereqs-products).

**Topics**
+ [What auto deployment does](#securityhub-v2-extended-plan-deployment-benefits)
+ [Supported products](#securityhub-v2-extended-plan-deployment-supported-products)
+ [How auto deployment works](securityhub-v2-extended-plan-deployment-how-it-works.md)
+ [Prerequisites](securityhub-v2-extended-plan-deployment-prereqs.md)
+ [Configuring auto deployment](securityhub-v2-extended-plan-deployment-setup.md)
+ [Monitoring tenants and deployments](securityhub-v2-extended-plan-deployment-monitor.md)
+ [Troubleshooting](securityhub-v2-extended-plan-deployment-tshoot.md)
+ [Updating tenants and deployments](securityhub-v2-extended-plan-deployment-update.md)
+ [Deleting tenants and deployments](securityhub-v2-extended-plan-deployment-delete.md)
+ [Encryption at rest](securityhub-v2-extended-plan-deployment-key-policy.md)