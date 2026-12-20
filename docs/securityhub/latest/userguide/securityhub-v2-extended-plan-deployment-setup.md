

# Configuring auto deployment for an Extended plan product

After you complete the prerequisites, configure auto deployment in the Security Hub delegated administrator account.

**Topics**
+ [Creating a tenant and a deployment](#securityhub-v2-extended-plan-deployment-setup-proc)
+ [Tenant data and deployment parameters](#securityhub-v2-extended-plan-deployment-prereqs-provider-keys)

## Creating a tenant and a deployment
<a name="securityhub-v2-extended-plan-deployment-setup-proc"></a>

Before you configure auto deployment, subscribe to the product. For more information, see [Reviewing and signing up for Extended plan partners](securityhub-extended-plan.md#securityhub-extended-plan-subscribe).

------
#### [ Console ]

**To configure auto deployment**

1. Open the [Extended plan page](https://console.aws.amazon.com/securityhub/v2/home#/extendedPlan) of the Security Hub console.

1. On the **Providers** tab, on the product card, choose **Configure**. The **Configure** page opens.

1. In the **Security capabilities** section, review the capabilities that the product applies to your environment.

1. In the **Provider signup information** section, enter the tenant data that the provider needs to provision your tenant. For the API keys of these values, see [Tenant data and deployment parameters](#securityhub-v2-extended-plan-deployment-prereqs-provider-keys).
**Important**  
Review the tenant data before you save. You can't change the tenant data after you save the configuration.

1. (Optional) To use a customer managed key to encrypt your tenant data, do the following:

   1. In the **Encryption** section, select **Customize encryption settings (advanced)**.

   1. For **Choose an AWS KMS key**, choose a key or enter its key ARN. The console accepts only a key ARN, not a key ID or an alias.

   If you clear the check box, Security Hub uses an AWS owned key. For the key requirements and the key policy, see [Encryption at rest for Extended plan tenant data](securityhub-v2-extended-plan-deployment-key-policy.md).

1. In the **Deployment settings** section, do the following:

   1. For **Deployment invoker role**, choose an existing role. This is the deployment invoker role in your delegated administrator account.

   1. If the page shows **Management account role ARN**, enter the management account role ARN, for example `arn:aws:iam::{{management-account-id}}:role/SecurityHub-Deployment-{{provider-id}}-MA`.

   1. If the page shows a **Deployment configuration** section, choose a value for each deployment parameter. For the API keys of these values, see [Tenant data and deployment parameters](#securityhub-v2-extended-plan-deployment-prereqs-provider-keys).

   For more information about these roles, see [IAM roles for auto deployment](securityhub-v2-extended-plan-deployment-prereqs-native.md#securityhub-v2-extended-plan-deployment-prereqs-roles).

1. For **Organizational units**, choose the target organizational units (OUs):
   + Choose **All OUs** to deploy to all OUs in your organization.
   + Choose **Select OUs** to deploy only to the OUs that you choose.

1. In the **Resources to deploy** section, review the resources that the deployment creates.

1. Choose **Next**.

1. On the **Review configuration** page, review the configuration. (Optional) To change a section, choose **Edit**.

1. Choose **Save configuration**.

------
#### [ AWS CLI ]

**To configure auto deployment (AWS CLI)**

1. To create the tenant, run `create-provider-tenant` in the delegated administrator account, in the deployment Region. This command sends your tenant data to the provider, which provisions your tenant.

   ```bash
   aws securityhub create-provider-tenant --product-id prod-pj3ysefknw5ro --tenant-data '[{"Key":"CompanyName","Value":"{{AnyCompany}}"},{"Key":"ContactName","Value":"{{Mary Major}}"},{"Key":"AdminEmail","Value":"{{mary_major@example.com}}"}]' --region {{us-east-1}}
   ```

   Replace the example values in `--tenant-data` with your tenant data.

1. (Optional) To encrypt your tenant data with a customer managed key, add the following option:

   ```bash
   --kms-encryption-key-id {{arn:aws:kms:us-east-1:444455556666:key/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}}
   ```

1. In the output, note the value of `TenantId`. You use it to create the deployment.

1. To create the deployment, run `create-provider-deployment`. With `--auto-deployment-mode ENABLED`, Security Hub starts the deployment after the provider provisions your tenant.

   ```bash
   aws securityhub create-provider-deployment --tenant-id {{tenant-id}} --capability-id BASE_SOLUTION --deployment-targets '{"TargetType":"ORGANIZATIONAL_UNITS","OrganizationalUnitIds":["{{ou-examplerootid111-exampleouid111}}","{{ou-examplerootid111-exampleouid222}}"]}' --target-regions {{us-east-1}} --deployment-parameters '[{"Key":"PolicyManagement","Value":"{{true}}"},{"Key":"AutomationResourceTagging","Value":"{{false}}"}]' --invoker-role-arn {{invoker-role-arn}} --cross-account-role-arns {{management-account-role-arn}} --auto-deployment-mode ENABLED --region {{us-east-1}}
   ```

   Replace the example OU IDs and deployment parameters with your own values.

1. (Optional) To deploy to all accounts, use the organization root ID in `--deployment-targets`:

   ```bash
   --deployment-targets '{"TargetType":"ALL_ACCOUNTS","OrganizationalUnitIds":["{{r-f6g7h8i9j0example}}"]}'
   ```

1. If the capability doesn't deploy from the management account, omit `--cross-account-role-arns`.

1. If you set `--auto-deployment-mode` to `DISABLED`, wait until `DeploymentStatus` is `PENDING_DEPLOYMENT`, and then run `start-provider-deployment`. Security Hub assumes the deployment invoker role and creates the CloudFormation stack from the provider's template.

   ```bash
   aws securityhub start-provider-deployment --deployment-id {{deployment-id}} --region {{us-east-1}}
   ```

The example uses `prod-pj3ysefknw5ro`, the product ID for Native. For other product IDs, see the product's prerequisites page in [Product-specific prerequisites](securityhub-v2-extended-plan-deployment-prereqs.md#securityhub-v2-extended-plan-deployment-prereqs-products). The example uses `BASE_SOLUTION`, the capability ID for Resource scanning. For other capability IDs, see [Supported products](securityhub-v2-extended-plan-deployment.md#securityhub-v2-extended-plan-deployment-supported-products). For the keys in `--tenant-data` and `--deployment-parameters`, see [Tenant data and deployment parameters](#securityhub-v2-extended-plan-deployment-prereqs-provider-keys).

------

Security Hub creates the tenant and the deployment. To follow the progress, see [Monitoring auto deployment tenants and deployments](securityhub-v2-extended-plan-deployment-monitor.md). After the deployment status is **Deployed and active**, review the issues that can occur after a deployment. For more information, see [Issues after a deployment](securityhub-v2-extended-plan-deployment-tshoot.md#securityhub-v2-extended-plan-deployment-org-controls-after-deployment).

## Tenant data and deployment parameters
<a name="securityhub-v2-extended-plan-deployment-prereqs-provider-keys"></a>

Tenant data is the information that you send to the provider to provision your tenant. The console shows it in the **Provider signup information** section. Deployment parameters are the settings that you choose for a capability. The console shows them in the **Deployment configuration** section.

If you use the API or the AWS CLI, specify the following keys in `TenantData` (`CreateProviderTenant`) and in `DeploymentParameters` (`CreateProviderDeployment` and `UpdateProviderDeployment`). The console shows these values as fields on the **Configure** page.

The following table shows the tenant data keys for each product.



- **Native**
  - **Key:** CompanyName / **Console field:** Company name / **Required:** Yes / **Allowed values or format:** 1–256 characters / **Description:** The name of your organization. The provider uses it to identify your account.
  - **Key:** ContactName / **Console field:** Administrator name / **Required:** Yes / **Allowed values or format:** 1–256 characters / **Description:** The full name of the person who administers the integration.
  - **Key:** AdminEmail / **Console field:** Administrator email / **Required:** Yes / **Allowed values or format:** An email address, up to 256 characters / **Description:** The address where the provider sends account and administrative messages. Use a monitored inbox or a distribution list.



The following table shows the deployment parameters for each product and capability.



- **Native**
  - **Capability:** BASE\_SOLUTION
  - **Version:** 1.0
  - **Key:** PolicyManagement / **Console field:** Policy management / **Required:** Yes / **Allowed values:** true, false / **Default:** true / **Description:** Specifies whether the provider manages your organization policies.
  - **Key:** AutomationResourceTagging / **Console field:** None (API only) / **Required:** No / **Allowed values:** true, false / **Default:** false / **Description:** Specifies whether the provider adds tags to Amazon EC2 instances, Amazon EBS volumes, and Auto Scaling groups. Requires PolicyManagement set to true.

