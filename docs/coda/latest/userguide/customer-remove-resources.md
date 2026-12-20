

# Remove the resources for a delegation that has ended

When a delegation ends, AWS IAM Cross Organization Delegation and Access (IAM CODA) doesn't remove the AWS Identity and Access Management (IAM) roles or the AWS CloudFormation stack that it deployed in your accounts. To remove them, delete the stack that IAM CODA created in the delegation's target account. CloudFormation then deletes the resources in the stack, which removes the roles that were deployed for the delegation. Don't delete the roles in IAM. For more information about deleting a stack, see [Delete a stack from the CloudFormation console](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html) in the *AWS CloudFormation User Guide*.

**Important**  
Don't delete the stack or the roles while the delegation's status is `ACCEPTED` or `SUSPENDED`, and don't change the roles or their policies. If you do, the service provider can lose access, and IAM CODA doesn't deploy them again. To end access, revoke the delegation. For more information, see [Revoke a delegation as a customer](customer-revoke.md).

The stack is in the US East (N. Virginia) Region (us-east-1). To identify it, look for the stack that has the tag `coda:DelegationArn` with the delegation's Amazon Resource Name (ARN) as its value. The ARN contains the ID of the service provider's account and ends with the delegation's ID.

For a delegation that targets an organization in AWS Organizations or its organizational units, the stack contains a StackSet, which deployed the roles to the member accounts. Until you delete the stack, the StackSet continues to deploy the roles to accounts that join the organization or the targeted organizational units. Delete the stack, not the StackSet. When you delete the stack, CloudFormation deletes the StackSet with it. Keep trusted access for StackSets active until the stack is deleted. If the stack can't be deleted, see [The stack can't be deleted after a delegation ends](customer-troubleshooting.md#customer-troubleshooting-stack-delete).

------
#### [ Console ]

1. Sign in to the delegation's target account (for an organization or organizational units, the management account), and open the [CloudFormation console](https://console.aws.amazon.com/cloudformation/).

1. On the navigation bar, choose the US East (N. Virginia) Region.

1. On the **Stacks** page, choose the stack for the delegation. If you don't know which stack it is, find its name with the first command on the AWS CLI tab.

1. On the **Stack info** tab, under **Tags**, confirm that the value of `coda:DelegationArn` is the delegation's ARN.

1. Choose **Delete**.

1. When prompted for confirmation, choose **Delete**.

------
#### [ AWS CLI ]

1. To find the name of the stack, run the following command in the delegation's target account. To find the delegation's ARN, see [List delegations](customer-delegation-request.md#customer-delegation-request-list).

   ```bash
   aws cloudformation describe-stacks \
       --region us-east-1 \
       --query "Stacks[?Tags[?Key=='coda:DelegationArn' && Value=='{{arn:aws:coda::111122223333:delegation/exampledelegation1}}']].StackName"
   ```

1. To delete the stack, run the following command with the stack name from the previous step.

   ```bash
   aws cloudformation delete-stack \
       --region us-east-1 \
       --stack-name {{stack-name}}
   ```

   There is no output for this command.

------

## Delete the service-linked role
<a name="customer-remove-resources-service-linked-role"></a>

When no delegation that targets the account is `ACCEPTED` or `SUSPENDED`, you can also delete the IAM CODA service-linked role. For more information, see [Deleting a service-linked role for IAM CODA](using-service-linked-roles.md#delete-service-linked-role).