

# Monitoring auto deployment tenants and deployments

After you configure auto deployment, monitor the status of the tenant and the deployment on the details page, with the API, or with the AWS CLI. If a tenant or deployment fails, see [Troubleshooting auto deployment](securityhub-v2-extended-plan-deployment-tshoot.md).

## Viewing the status of a tenant and its deployments
<a name="securityhub-v2-extended-plan-deployment-setup-status"></a>

View the status of your tenant and deployments in the console, with the API, or with the AWS CLI. For the meaning of each status, see the tables in [Tenant statuses](#securityhub-v2-extended-plan-deployment-tenant-status) and [Deployment statuses](#securityhub-v2-extended-plan-deployment-status).

------
#### [ Console ]

**To view the status of a tenant and its deployments**

1. Open the [Extended plan page](https://console.aws.amazon.com/securityhub/v2/home#/extendedPlan) of the Security Hub console.

1. Choose the **Configurations** tab. The **Signup status** column shows **Provisioned**, **Pending**, or **Failed** for the tenant. The **Deployment status** column shows the status of the deployment, or **Not deployed** if the tenant has no deployment.

1. To see more information, on the **Configurations** tab, select the configuration, and then choose **View details**. **Reason** shows why a tenant or deployment failed. **Service role name** shows the deployment invoker role. **CloudFormation stack** shows the deployment stack.

1. To get the latest status, refresh the details page.

------
#### [ AWS CLI ]

**To view the status of a tenant and its deployments (AWS CLI)**

1. To find the tenant ID, run `list-provider-tenants`. The output shows the ID, product, and status of each tenant.

   ```bash
   aws securityhub list-provider-tenants --query 'ProviderTenants[].[TenantId,ProductId,TenantStatus]' --region {{us-east-1}}
   ```

1. To check the provisioning status, run `get-provider-tenant`. The output shows the tenant status and, if provisioning failed, the reason.

   ```bash
   aws securityhub get-provider-tenant --tenant-id {{tenant-id}} --query '[TenantStatus,TenantStatusReason]' --region {{us-east-1}}
   ```

1. To find the deployment IDs, run `list-provider-deployments`. The output shows the ID, capability, and status of each deployment of the tenant.

   ```bash
   aws securityhub list-provider-deployments --tenant-id {{tenant-id}} --query 'ProviderDeployments[].[DeploymentId,CapabilityId,DeploymentStatus]' --region {{us-east-1}}
   ```

1. To check the deployment status, run `get-provider-deployment`. The output shows the deployment status and, if the deployment failed, the reason.

   ```bash
   aws securityhub get-provider-deployment --deployment-id {{deployment-id}} --query '[DeploymentStatus,DeploymentStatusReason,DeploymentResourceArn,InvokerRoleArn]' --region {{us-east-1}}
   ```

   `DeploymentResourceArn` is the deployment stack, and `InvokerRoleArn` is the deployment invoker role.

------

## Tenant statuses
<a name="securityhub-v2-extended-plan-deployment-tenant-status"></a>

The API and the console details page show the tenant status. The following tables show the tenant statuses.

------
#### [ Console ]


| Status | Description | 
| --- | --- | 
| Setting up your tenant | The provider is provisioning your tenant. | 
| Tenant ready | The provider finished provisioning your tenant. | 
| Tenant setup failed | Tenant provisioning failed. The Reason field shows the cause. | 

------
#### [ API, AWS CLI ]


| Status | Description | 
| --- | --- | 
| PROVIDER\_PROVISIONING\_IN\_PROGRESS | The provider is provisioning your tenant. | 
| PROVIDER\_PROVISIONING\_COMPLETED | The provider finished provisioning your tenant. | 
| PROVIDER\_PROVISIONING\_FAILED | Tenant provisioning failed. The TenantStatusReason field shows the cause. | 
| DELETED | You deleted the tenant. | 

------

## Deployment statuses
<a name="securityhub-v2-extended-plan-deployment-status"></a>

The API and the console details page show the status of each deployment. The following tables show the deployment statuses.

------
#### [ Console ]


| Status | Description | 
| --- | --- | 
| Setting up the capability | The provider is provisioning the capability. | 
| Provisioning complete | The provider finished provisioning the capability. | 
| Capability setup failed | Capability provisioning failed. The Reason field shows the cause. | 
| Ready to deploy | The tenant is ready and the provider sent the provider parameters. You can start the deployment. If Auto-deployment is Enabled, Security Hub starts the deployment for you. | 
| Deploying to your accounts | Security Hub is running the deployment in your accounts. | 
| Deployed and active | CloudFormation completed the stack, and no stack instance failed or was cancelled in the stack operations of the latest deployment attempt. A stack instance that a later operation repaired doesn't count as failed. | 
| Deployment failed | The stack operation failed, or at least one stack instance failed or was cancelled. The Reason field shows the cause. | 
| Removing deployment | CloudFormation deletes the stack and the stack set. | 
| Couldn't remove deployment | The deletion failed. To retry, delete the deployment again. | 

------
#### [ API, AWS CLI ]


| Status | Description | 
| --- | --- | 
| CAPABILITY\_PROVISIONING\_IN\_PROGRESS | The provider is provisioning the capability. | 
| CAPABILITY\_PROVISIONING\_COMPLETED | The provider finished provisioning the capability. | 
| CAPABILITY\_PROVISIONING\_FAILED | Capability provisioning failed. The DeploymentStatusReason field shows the cause. | 
| PENDING\_DEPLOYMENT | The tenant is ready and the provider sent the provider parameters. You can start the deployment. If AutoDeploymentMode is ENABLED, Security Hub starts the deployment for you. | 
| DEPLOYING | Security Hub is running the deployment in your accounts. | 
| DEPLOYED | CloudFormation completed the stack, and no stack instance failed or was cancelled in the stack operations of the latest deployment attempt. A stack instance that a later operation repaired doesn't count as failed. | 
| DEPLOY\_FAILED | The stack operation failed, or at least one stack instance failed or was cancelled. The DeploymentStatusReason field shows the cause. | 
| DELETING | CloudFormation deletes the stack and the stack set. | 
| DELETE\_FAILED | The deletion failed. To retry, delete the deployment again. | 
| DELETED | Security Hub deleted the deployment. | 

------