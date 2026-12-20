

# Updating auto deployment tenants and deployments

After you configure auto deployment, you can update the tenant and the deployment.

**Topics**
+ [Changing the encryption key or tags](#securityhub-v2-extended-plan-deployment-setup-edit-tenant)
+ [Updating a deployment](#securityhub-v2-extended-plan-deployment-setup-update)

## Changing the encryption key or tags of a tenant
<a name="securityhub-v2-extended-plan-deployment-setup-edit-tenant"></a>

You can change the key that encrypts your tenant data, and the tenant tags. You can change the key only if the tenant status is **Tenant ready** or **Tenant setup failed**. When you change the key, the provider provisions your tenant again. The tenant status changes to **Setting up your tenant**. A change to only the tags doesn't provision the tenant again. For more information about keys, see [Encryption at rest for Extended plan tenant data](securityhub-v2-extended-plan-deployment-key-policy.md).

------
#### [ Console ]

**To change the encryption key or the tags of a tenant**

1. Open the configuration details page. For instructions, see [Viewing the status of a tenant and its deployments](securityhub-v2-extended-plan-deployment-monitor.md#securityhub-v2-extended-plan-deployment-setup-status).

1. In the **Provider tenant information** section, choose **Edit**. The **Edit encryption and tags** page opens.

1. In the **Encryption** section, change the key.

1. In the **Provider tags - optional** section, add, change, or remove tags.

1. Choose **Save changes**.

------
#### [ AWS CLI ]

**To change the encryption key or the tags of a tenant (AWS CLI)**

1. To change to a customer managed key, run `update-provider-tenant` with `CUSTOMER_MANAGED_KEY`. Security Hub then encrypts your tenant data with this key.

   ```bash
   aws securityhub update-provider-tenant --tenant-id {{tenant-id}} --kms-encryption-key-id {{arn:aws:kms:us-east-1:444455556666:key/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}} --encryption-key-type CUSTOMER_MANAGED_KEY --region {{us-east-1}}
   ```

1. To change to an AWS owned key, run `update-provider-tenant` with `AWS_OWNED_KEY` and no key ARN.

   ```bash
   aws securityhub update-provider-tenant --tenant-id {{tenant-id}} --encryption-key-type AWS_OWNED_KEY --region {{us-east-1}}
   ```

1. To add or change tags, run `tag-resource` with the `TenantArn`. This command adds the tags to the tenant.

   ```bash
   aws securityhub tag-resource --resource-arn {{tenant-arn}} --tags '{"{{Environment}}":"{{Prod}}"}' --region {{us-east-1}}
   ```

1. To remove tags, run `untag-resource`. This command removes the tags with the keys that you specify.

   ```bash
   aws securityhub untag-resource --resource-arn {{tenant-arn}} --tag-keys {{Environment}} --region {{us-east-1}}
   ```

You can't change the tenant data. To try again after the tenant status is `PROVIDER_PROVISIONING_FAILED`, run `update-provider-tenant`.

------

To follow the provisioning after a key change, see [Monitoring auto deployment tenants and deployments](securityhub-v2-extended-plan-deployment-monitor.md).

## Updating a deployment
<a name="securityhub-v2-extended-plan-deployment-setup-update"></a>

You can change the roles, the target organizational units (OUs), and the deployment parameters of a deployment. If you change the target OUs or the deployment parameters, the provider provisions the capability again. If `AutoDeploymentMode` is `ENABLED`, Security Hub runs the deployment again when provisioning completes. The status changes to **Deployed and active** when the change reaches your accounts. If you change only the roles, the change takes effect the next time the deployment runs. If the deployment status is **Setting up the capability**, **Deploying to your accounts**, **Removing deployment**, or **Couldn't remove deployment**, you can't update the deployment.

------
#### [ Console ]

**To update a deployment**

1. Open the configuration details page. For instructions, see [Viewing the status of a tenant and its deployments](securityhub-v2-extended-plan-deployment-monitor.md#securityhub-v2-extended-plan-deployment-setup-status).

1. In the **Capabilities** section, choose **Update capability**. The **Update deployment** page opens.

1. In the **Deployment settings** and **Deployment configuration** sections, change the values.

1. (Optional) In the **Tags - optional** section, add, change, or remove deployment tags.

1. Choose **Update deployment**.

------
#### [ AWS CLI ]

**To update a deployment (AWS CLI)**

1. To change the deployment, run `update-provider-deployment` with only the options that you want to change. This command saves the changes but doesn't change your accounts yet.

   ```bash
   aws securityhub update-provider-deployment --deployment-id {{deployment-id}} --deployment-parameters '[{"Key":"PolicyManagement","Value":"{{true}}"},{"Key":"AutomationResourceTagging","Value":"{{false}}"}]' --region {{us-east-1}}
   ```

1. You can change `--deployment-targets`, `--target-regions`, `--deployment-parameters`, `--auto-deployment-mode`, `--invoker-role-arn`, and `--cross-account-role-arns`.

1. In `--deployment-parameters`, include each parameter that you want to keep. The list replaces all current parameters.

1. If `AutoDeploymentMode` is `DISABLED`, run `start-provider-deployment` to apply the changes. Security Hub updates the CloudFormation stack from the provider's template.

   ```bash
   aws securityhub start-provider-deployment --deployment-id {{deployment-id}} --region {{us-east-1}}
   ```

1. To change deployment tags, run `tag-resource` or `untag-resource` with the `DeploymentArn`. These commands add or remove tags on the deployment.

`update-provider-deployment` doesn't change the resources in your accounts. The change applies the next time the deployment starts. You can start a deployment if its status is `PENDING_DEPLOYMENT`, `DEPLOYED`, or `DEPLOY_FAILED`.

------

To follow the progress, see [Monitoring auto deployment tenants and deployments](securityhub-v2-extended-plan-deployment-monitor.md).