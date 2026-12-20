

# Using a training plan with more than one resource type

When you create a training plan, you choose its target SageMaker AI resource type: SageMaker training jobs, SageMaker HyperPod clusters, SageMaker Inference endpoints, or SageMaker Studio apps. After you create the plan, you can associate it with other eligible SageMaker AI resource types. You can then run workloads of every associated resource type on the plan's reserved capacity.

The resource types that you associate with a plan apply to your account and to every AWS account that you share the plan with. For more information about sharing a plan with other accounts, see [Setting up cross-account sharing for SageMaker training plans](training-plan-resource-sharing-ram.md).

This topic explains how to associate a training plan with other resource types, how to check the status of an association, and how to disassociate one.

**Topics**
+ [Prerequisites and limitations](#training-plan-associate-resource-types-prereqs)
+ [Associating a training plan with a resource type](#training-plan-associate-resource-types-add)
+ [Checking the status of an association](#training-plan-associate-resource-types-status)
+ [Disassociating a resource type from a training plan](#training-plan-associate-resource-types-remove)

## Prerequisites and limitations
<a name="training-plan-associate-resource-types-prereqs"></a>

Before you associate a training plan with another resource type, make sure that you meet the following requirements:
+ You own the training plan in your AWS account. You can't change the resource types of a training plan that has been shared with you.
+ The training plan's status is `Active` or `Scheduled`, including while an extension is pending.
+ The resource type is eligible for the plan. When you search for training plan offerings, each offering lists its eligible resources. For more information, see [Search training plan offerings](search-training-plan-offerings-api-cli-sdk.md).

The following limitations apply:
+ You can't disassociate the resource type that you created the plan for.
+ You can associate or disassociate one resource type at a time.
+ You can't associate a plan that includes UltraServer capacity with other resource types.

## Associating a training plan with a resource type
<a name="training-plan-associate-resource-types-add"></a>

You can associate a training plan that you own with another resource type using the SageMaker AI console or the AWS CLI. A new association can take a few minutes to become active.

------
#### [ SageMaker AI console ]

**To associate a training plan with a resource type**

1. Choose **Training Plans** in the left pane of the SageMaker AI console, and then choose the training plan.

1. In the **Resource associations** section, choose **Edit**.

1. Under **SageMaker resources**, select the resource type that you want to add. The resource type that you created the plan for is always selected and can't be cleared.

1. Choose **Save changes**.

1. In the confirmation dialog, review the resources to add and enter **confirm**.

------
#### [ AWS CLI ]

Use the `update-training-plan` command. Pass the complete list of resource types that you want the plan to have, including the resource type that you created the plan for. SageMaker AI compares the list with the plan's current resource types and adds or removes associations to match it.

The following AWS CLI command associates a training plan that you created for training jobs with SageMaker Inference endpoints. Replace `{{aa-example-1}}` with your AWS Region, `{{111122223333}}` with your AWS account ID, `{{my-training-plan}}` with the name of your training plan, and `{{training-job}}` and `{{endpoint}}` with the resource types that you want the plan to have:

```sh
aws sagemaker update-training-plan \
  --training-plan-arn {{arn:aws:sagemaker:aa-example-1:111122223333:training-plan/my-training-plan}} \
  --target-resources {{training-job}} {{endpoint}}
```
+ `{{arn:aws:sagemaker:aa-example-1:111122223333:training-plan/my-training-plan}}`: The ARN of your training plan.
+ `{{training-job}}` and `{{endpoint}}`: The resource types that you want the plan to have. Include the resource type that you created the plan for.

The response lists each resource type and the status of its association:

```json
{
    "TrainingPlanArn": "arn:aws:sagemaker:aa-example-1:111122223333:training-plan/my-training-plan",
    "Status": "Active",
    "TargetResources": [
        "training-job",
        "endpoint"
    ],
    "ResourceAssociations": [
        {
            "TargetResource": "training-job",
            "Status": "Active"
        },
        {
            "TargetResource": "endpoint",
            "Status": "Pending"
        }
    ]
}
```

------

## Checking the status of an association
<a name="training-plan-associate-resource-types-status"></a>

Each resource type that is associated with a training plan has one of the following statuses:
+ `Pending`: SageMaker AI is setting up the association.
+ `Active`: Workloads of this resource type can run on the plan.
+ `Failed`: SageMaker AI couldn't set up the association because of an internal error. Try again, or contact Support.
+ `Deleting`: SageMaker AI is removing the association.

------
#### [ SageMaker AI console ]

Choose **Training Plans** in the left pane of the SageMaker AI console, and then choose the training plan. The **Resource associations** section lists each resource type and its status.

------
#### [ AWS CLI ]

Use the [describe-training-plan](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/describe-training-plan.html) command. The `ResourceAssociations` field in the response lists each resource type and its status.

```sh
aws sagemaker describe-training-plan \
  --training-plan-name {{my-training-plan}}
```

------

## Disassociating a resource type from a training plan
<a name="training-plan-associate-resource-types-remove"></a>

Before you disassociate a resource type, stop every workload of that type that uses the plan, in your account and in every account that you share the plan with. For example, before you disassociate SageMaker Inference endpoints, stop every endpoint that uses the plan.

------
#### [ SageMaker AI console ]

**To disassociate a resource type from a training plan**

1. Choose **Training Plans** in the left pane of the SageMaker AI console, and then choose the training plan.

1. In the **Resource associations** section, choose **Edit**.

1. Under **SageMaker resources**, clear the resource type that you want to disassociate.

1. Choose **Save changes**.

1. In the confirmation dialog, review the resources to remove and enter **confirm**.

------
#### [ AWS CLI ]

Use the `update-training-plan` command, and leave the resource type out of the list. The following AWS CLI command disassociates SageMaker Inference endpoints from a plan that you created for training jobs. Replace `{{aa-example-1}}` with your AWS Region, `{{111122223333}}` with your AWS account ID, `{{my-training-plan}}` with the name of your training plan, and `{{training-job}}` with the resource types that you want the plan to keep:

```sh
aws sagemaker update-training-plan \
  --training-plan-arn {{arn:aws:sagemaker:aa-example-1:111122223333:training-plan/my-training-plan}} \
  --target-resources {{training-job}}
```
+ `{{arn:aws:sagemaker:aa-example-1:111122223333:training-plan/my-training-plan}}`: The ARN of your training plan.
+ `{{training-job}}`: The resource types that you want the plan to keep. Leave out the resource type that you want to disassociate.

SageMaker AI starts removing the association. While it does, the resource type has the status `Deleting` in the output of the `describe-training-plan` command.

------