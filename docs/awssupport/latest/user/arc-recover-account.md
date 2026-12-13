

# Recover your account after unauthorized access

If your account was accessed without authorization, Account Resolution Center guides you through securing the account and removing affected resources. Account recovery uses four main screens:

1. **Secure your sign-in** – Change your root user password and set up multi-factor authentication (MFA) for the root user.

1. **Delete IAM resources** – Review AWS Identity and Access Management (IAM) identities and credentials and decide which to keep or delete.

1. **Review other resources** – Review supported AWS resources associated with the IAM identities or credentials you marked **Delete** and decide which to keep or delete.

1. **Confirm and submit** – Review your decisions and submit.

Work through the screens in order. The following sections describe each screen.

## Secure your sign-in
<a name="arc-recover-secure-sign-in"></a>

Before you review resources, secure access to your account. This screen requires you to:
+ Change your root user password.
+ Set up MFA for the root user.

Complete both steps to continue.

## Delete IAM resources
<a name="arc-recover-delete-iam"></a>

On this screen, Account Resolution Center scans your account for IAM resources and lists them for your review. The scan might ask you to wait, to retry, or to re-enable one or more named Regions before it can finish.

For each IAM resource, choose a decision:
+ **Keep** – Keep the resource.
+ **Delete** – Delete the resource.

Account Resolution Center sets some decisions for you:
+ It sets exposed credentials to **Delete**. You cannot change this decision.
+ It sets some resources that cannot be deleted in this workflow to **Keep**.
+ If you delete an IAM user, role, access key, or policy, Account Resolution Center also deletes the child IAM resources that belong to it.

**Important**  
IAM deletion runs in your browser. Keep the page open until it finishes. If you close or refresh the page while IAM deletion is running, you can interrupt it.

Make a decision for every item. If you chose **Delete** for any IAM resource, enter **delete** in the confirmation field. If you kept every IAM resource, confirm that you want to keep them. After you confirm, you cannot change your IAM decisions.

The following image shows the Delete IAM resources screen:

![AWS IAM account recovery interface showing IAM resources to review, with Keep and Delete actions for each resource.](https://docs.aws.amazon.com/awssupport/latest/user/images/arc-recover-delete-iam.png)


## Review other resources
<a name="arc-recover-review-other"></a>

After you complete the IAM step, Account Resolution Center scans supported AWS services and Regions for other resources associated with the IAM identities or credentials you marked **Delete**. The review includes resources that those identities or credentials created or modified during the suspicious activity. Account Resolution Center groups the findings by the associated identity or credential to help you understand how the resources are connected.

For every listed resource, choose **Keep** or **Delete**. You can use **Keep all** or **Delete all** for a group, and then change individual selections where available. You must make a selection for every resource before continuing.

To pause and return later, choose **Save and exit**. Account Resolution Center saves your current selections so that you can continue where you left off.

The following image shows the Review other resources screen:

![Review other resources page showing resources to keep or delete, grouped by associated IAM identities or credentials.](https://docs.aws.amazon.com/awssupport/latest/user/images/arc-recover-review-other.png)


### Review parent resources and affected child resources
<a name="arc-recover-parent-review"></a>

Some resources are parents of other resources. For example, an AWS CloudFormation stack is a parent of the resources in that stack. Deleting a parent can also delete its child resources.

The initial review shows resources connected to the suspicious activity. A parent might also have child resources that are not shown because the identities or credentials marked **Delete** did not create or modify them.

When you choose **Continue**, Account Resolution Center checks whether deleting a parent affects child resources. It asks you to review a parent resource when either of the following applies:
+ You marked the parent **Delete** and one of its child resources **Keep**.
+ The parent has additional child resources that were not shown in the initial review.

For each parent resource, choose one of the following:
+ **Keep parent** – Keeps the parent resource.
+ **Delete all** – Deletes the parent resource and all child resources affected by its deletion. This includes child resources that you marked **Keep** and additional child resources that were not shown in the initial review.

**Important**  
Deleting a parent resource permanently deletes all child resources affected by its deletion. Review the complete list before you continue. You cannot undo these deletions.

Choose **View all additional child resources** to see each additional child resource and the parent associated with its deletion. To keep an affected child resource, choose **Keep parent**. After you review every parent resource, choose **Continue**.

### Parent resources and affected child resources
<a name="arc-recover-parent-list"></a>

Deleting the following parent resources can also delete the listed child resources:
+ **AWS CloudFormation stack**, including nested stacks. Resources in the stack.
+ **AWS CloudFormation stack set.** Stack instances in your account.
+ **Amazon EC2 Auto Scaling group.** Instances launched by the group and volumes configured for deletion when those instances terminate.
+ **Amazon Virtual Private Cloud.** Security groups, subnets, route tables, network ACLs, internet gateways, NAT gateways, VPC endpoints, peering connections, and unused network interfaces.
+ **Amazon EC2 Spot Instance request.** The associated instance.
+ **Amazon EC2 Spot Fleet.** Running instances in the fleet.
+ **Amazon EKS node group.** Auto Scaling groups created for the node group.
+ **Amazon EKS cluster.** Add-ons and access entries.

## Confirm and submit
<a name="arc-recover-confirm-submit"></a>

On the final screen, review your sign-in security, IAM cleanup results, resource decisions, and parent resource decisions. Make sure every resource has a saved decision.

The deletion total includes:
+ Resources that you selected **Delete**.
+ Child resources that will be deleted because you selected **Delete all** for their parent. This includes child resources that you previously marked **Keep** and additional child resources that were not shown in the initial review.

Choose **View resources** to review each affected child resource, its resource type, and the parent resource causing its deletion.

To change a **Keep** or **Delete** decision, choose **Back** to return to the **Review other resources** page. Update and save your decision, then continue through the remaining screens to return to the final confirmation. Account Resolution Center updates the deletion list and total to reflect your latest saved decisions.

**Important**  
Review the complete deletion list before you submit. All resources included in the deletion total will be permanently deleted. You cannot undo these deletions.

Choose **Submit recovery request**, review the complete number of resources to delete, and enter **delete** in the confirmation field.

The following image shows the Confirm and submit screen:

![Confirm and submit page showing resource decisions and progress before you submit an account recovery request.](https://docs.aws.amazon.com/awssupport/latest/user/images/arc-recover-confirm-submit.png)


## After you submit account recovery
<a name="arc-recover-after-submit"></a>

When you submit, Account Resolution Center starts deleting the resources you chose to delete. This final deletion runs in the background. Unlike IAM deletion, it continues after you close the page. The status page shows overall progress, and AWS sends an email when deletion finishes.

Finishing deletion does not by itself restore account access. AWS reviews the recovery request, keeps the account restricted while a review is in progress, and sends you an email when it reaches a decision.

If Account Resolution Center could not delete some resources, it lists them under **Resources not deleted**. Retry the remaining resources, open the appropriate AWS service console to remove them manually, or choose **Get help**.

Some resources can be deleted only after AWS restores access to your account. If access is restored, Account Resolution Center automatically starts deleting those resources in the background. You do not need to start deletion again. Return to the outcome page to check the full cleanup progress.

The following image shows the outcome page:

![AWS account recovery completion screen showing restored access and a resource review summary with identifiers obscured.](https://docs.aws.amazon.com/awssupport/latest/user/images/arc-recover-outcome.png)
