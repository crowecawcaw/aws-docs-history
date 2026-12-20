

# Deleting auto deployment tenants and deployments

Before you can delete a tenant, delete all of its deployments. Wait until the details page shows **No capabilities configured**.

When you delete a deployment, Security Hub deletes the deployment CloudFormation stack in the management account or the delegated administrator account, depending on the capability. CloudFormation then deletes the stack instances in the member accounts and the stack set. It also deletes the roles that the deployment created in the member accounts and in the account that holds the stack. With the templates that providers use for auto deployment, accounts that left a target organizational unit (OU) before the deletion keep their stack instance and roles. The deployment status changes to **Removing deployment**, and then the deployment no longer appears on the details page. If the deletion fails, the status changes to **Couldn't remove deployment**, and you can delete the deployment again. For more information, see [Couldn't remove deployment](securityhub-v2-extended-plan-deployment-tshoot.md#securityhub-v2-extended-plan-deployment-setup-tshoot-delete-failed).

When you delete a tenant, Security Hub tells the provider to remove your tenant. To register again later, configure the product again.

Security Hub doesn't delete the IAM roles that you created, or your AWS Key Management Service (AWS KMS) key. For more information, see [Deleting the resources that you created](#securityhub-v2-extended-plan-deployment-delete-cleanup).

**Important**  
Don't delete the deployment CloudFormation stack or stack set directly in CloudFormation. Delete the deployment in Security Hub. If you delete the stack directly, delete the deployment and create a new one. With the API or the AWS CLI, create a deployment for the existing tenant (`CreateProviderDeployment` or `create-provider-deployment`). In the console, delete the deployment and the tenant, and then configure the product again. For more information, see [Creating a tenant and a deployment](securityhub-v2-extended-plan-deployment-setup.md#securityhub-v2-extended-plan-deployment-setup-proc).

## Deleting a deployment
<a name="securityhub-v2-extended-plan-deployment-delete-deployment"></a>

------
#### [ Console ]

**To delete a deployment**

1. Open the configuration details page. For instructions, see [Viewing the status of a tenant and its deployments](securityhub-v2-extended-plan-deployment-monitor.md#securityhub-v2-extended-plan-deployment-setup-status).

1. In the **Capabilities** section, choose **Delete capability**.

1. In the confirmation dialog box, choose **Delete**.

1. Refresh the details page until the **Capabilities** section shows **No capabilities configured**.

------
#### [ AWS CLI ]

**To delete a deployment (AWS CLI)**

1. To delete the deployment and the resources that it deployed to your accounts, run `delete-provider-deployment`. The output shows `DeploymentStatus` as `DELETING` or `DELETED`.

   ```bash
   aws securityhub delete-provider-deployment --deployment-id {{deployment-id}} --region {{us-east-1}}
   ```

1. To check that the deletion finished, run `list-provider-deployments`. A deleted deployment no longer appears in the output.

   ```bash
   aws securityhub list-provider-deployments --tenant-id {{tenant-id}} --query 'ProviderDeployments[].[DeploymentId,DeploymentStatus]' --region {{us-east-1}}
   ```

1. If the deployment still appears, run `get-provider-deployment` to check its status. If the status is `DELETE_FAILED`, read `DeploymentStatusReason`, and then delete the deployment again.

   ```bash
   aws securityhub get-provider-deployment --deployment-id {{deployment-id}} --query '[DeploymentStatus,DeploymentStatusReason]' --region {{us-east-1}}
   ```

You can't delete a deployment if its status is `DEPLOYING` or `DELETING`. If you started the deployment before, you also can't delete it while its status is `CAPABILITY_PROVISIONING_IN_PROGRESS`.

------

## Deleting a tenant
<a name="securityhub-v2-extended-plan-deployment-delete-tenant"></a>

------
#### [ Console ]

**To delete a tenant**

1. Delete all deployments of the tenant. For instructions, see [Deleting a deployment](#securityhub-v2-extended-plan-deployment-delete-deployment).

1. Wait until the **Deployment status** column on the **Configurations** tab shows **Not deployed**.

1. Open the configuration details page. For instructions, see [Viewing the status of a tenant and its deployments](securityhub-v2-extended-plan-deployment-monitor.md#securityhub-v2-extended-plan-deployment-setup-status).

1. In the **Provider tenant information** section, choose **Delete**.

1. In the confirmation dialog box, choose **Delete**.

------
#### [ AWS CLI ]

**To delete a tenant (AWS CLI)**

1. Delete all deployments of the tenant. For instructions, see [Deleting a deployment](#securityhub-v2-extended-plan-deployment-delete-deployment).

1. To check that the tenant has no deployments, run `list-provider-deployments`. Continue when the output is empty.

   ```bash
   aws securityhub list-provider-deployments --tenant-id {{tenant-id}} --query 'ProviderDeployments[].DeploymentId' --region {{us-east-1}}
   ```

1. To delete the tenant, run `delete-provider-tenant`. This command tells the provider to remove your sign-up, and the output shows `TenantStatus` as `DELETED`.

   ```bash
   aws securityhub delete-provider-tenant --tenant-id {{tenant-id}} --region {{us-east-1}}
   ```

You can't delete a tenant if its status is `PROVIDER_PROVISIONING_IN_PROGRESS`.

------

## Deleting the resources that you created
<a name="securityhub-v2-extended-plan-deployment-delete-cleanup"></a>

After you delete the deployment and the tenant, you can delete the resources that you created for auto deployment. Security Hub doesn't delete them.

**Important**  
Don't delete a role or key that another deployment or tenant uses. Deployments for the same provider can share roles and keys.
+ Delete the deployment invoker role in your delegated administrator account.
+ Delete the tenant access role `AWSSecurityHubProviderTenantAccess-{{provider-id}}` in your delegated administrator account.
+ Delete the management account role, for example `SecurityHub-Deployment-{{provider-id}}-MA`, in the management account.
+ In each account that left a target OU before the deletion, delete the stack that the deployment created. The names of these stacks start with `StackSet-SecurityHub-Deployment-{{provider-id}}-{{deployment-id}}-`.
+ If you used a customer managed key, and no other tenant uses it, schedule the key deletion in AWS KMS. If you delete the key, you can't recover data that it encrypted.
+ Remove the changes that you made to your organization controls, for example the service control policy (SCP) exemptions and the hook exclusions. For more information, see [Organization controls that block auto deployment](securityhub-v2-extended-plan-deployment-org-controls.md).
+ If you no longer want the product, cancel your subscription. For more information, see [Unsubscribing from an Extended plan partner](securityhub-extended-plan.md#securityhub-extended-plan-unsubscribe).