

# Manage deployments

## View deployments
<a name="lw-sap-manage-view"></a>

### Using the console
<a name="_using_the_console"></a>

Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard). The **Deployments** page lists all deployments with their name, status, pattern, and creation date. Choose a deployment name to view its details, including the deployed resources (EC2 instances, EBS volumes, security groups), the specifications used, and deployment events.

From the deployment detail page, you can also:
+  **Manage resources on the Amazon EC2 console** - View and manage the EC2 instances, EBS volumes, VPCs, subnets, NAT gateways, and Elastic IP addresses created by the deployment.
+  **View resource group with AWS Systems Manager** - Filter the resource group to view all resources, and use AWS Systems Manager to patch or maintain the instances.
+  **View AWS CloudFormation template** - View the AWS CloudFormation template used to create the deployment infrastructure.
+  **Manage Application** - If you registered the system with SSM for SAP during deployment, choose **Manage Application** to open Application Manager where you can start, stop, and back up the SAP system. If the system is not registered, choose **Register Application** to register it.

### Using the API
<a name="_using_the_api"></a>

List all deployments:

```console
aws launch-wizard list-deployments --region us-east-1
```

View a specific deployment:

```console
aws launch-wizard get-deployment \
    --deployment-id <deployment-id> \
    --region us-east-1
```

View deployment events (provisioning steps):

```console
aws launch-wizard list-deployment-events \
    --deployment-id <deployment-id> \
    --region us-east-1
```

The `list-deployments` response includes each deployment’s name, ID, status, pattern name, and creation timestamp. The `get-deployment` response includes the full specifications used for the deployment.

The `list-deployment-events` response shows each provisioning step with its name, status, description, and timestamp. Use this to identify which step failed when troubleshooting a deployment.

## Post-deployment tasks
<a name="lw-sap-manage-post-deployment"></a>

After a successful deployment, review the following before handing the system over to your SAP team.

**Record your passwords**  
Record the `DatabasePassword` and `SapPassword` values in a secure location before deploying.

### SAP HANA database users
<a name="_sap_hana_database_users"></a>

Launch Wizard for SAP creates a `SAPDBCTRL` database user for its own management operations. This user has limited privileges: `BACKUP OPERATOR`, `DATABASE START`, `DATABASE STOP`, and `CATALOG READ`. It cannot manage users, modify system configuration, or set encryption root key passwords.

For administrative tasks such as configuring backup encryption, managing database users, or changing system parameters, connect as `SYSTEM` using the password you provided in the `DatabasePassword` deployment parameter.

## Delete a deployment
<a name="lw-sap-manage-delete"></a>

Deleting a deployment removes the AWS CloudFormation stack and the Amazon EC2 instances, Amazon EBS volumes, and other resources that Launch Wizard for SAP created for the deployment.

### Shared resources that require manual cleanup
<a name="_shared_resources_that_require_manual_cleanup"></a>

Launch Wizard for SAP does **not** delete the following shared resources when you delete a deployment. Verify that these resources are no longer in use by other systems in your SAP landscape, then delete them manually from the respective service consoles or APIs.
+  **Amazon EFS file systems** created for the SAP transport directory (`/usr/sap/trans`). Other SAP systems in the same transport domain may still use this file system.
+  **Amazon EFS file systems** created for SAP software media storage.
+  **Security groups** that you created or that were in use before the deployment.
+  **Infrastructure configuration templates** saved during deployment.

Launch Wizard for SAP also removes the AWSTOE (Task Orchestrator and Executor) application from the instances during cleanup.

### Using the console
<a name="_using_the_console_2"></a>

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and choose **Deployments**.

1. Select the deployment and choose **Delete**.

1. Confirm the deletion.

### Using the API
<a name="_using_the_api_2"></a>

```console
aws launch-wizard delete-deployment \
    --deployment-id <deployment-id> \
    --region <region>
```

The response includes a `status` field (for example, `DELETE_INITIATING`) and a `statusReason` field. Monitor the deletion by calling `get-deployment` until the status changes to `DELETED`.

## Tag deployments
<a name="lw-sap-manage-tags"></a>

You can add tags to deployments for cost allocation, access control, or organizational purposes.

```console
# List tags on a deployment
aws launch-wizard list-tags-for-resource \
    --resource-arn <deployment-arn> \
    --region <region>

# Add tags
aws launch-wizard tag-resource \
    --resource-arn <deployment-arn> \
    --tags Key1=Value1,Key2=Value2 \
    --region <region>

# Remove tags
aws launch-wizard untag-resource \
    --resource-arn <deployment-arn> \
    --tag-keys Key1 Key2 \
    --region <region>
```

The deployment ARN is returned by `get-deployment` in the `deploymentArn` field, and follows the format `arn:aws:launchwizard:<region>:<account-id>:deployment/<deployment-id>`.