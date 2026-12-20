

# IAM for SageMaker training plans

SageMaker training plans requires specific permissions for two distinct roles::

1. **Plan creator role**: Users assigned the *Plan Creator *role need permissions to search training plan offerings, create new training plans, list and describe training plans.

1. **Plan user role**: Users with the *Plan User* role require permissions to use training plans in SageMaker training jobs or when creating and updating SageMaker HyperPod clusters.

Before using SageMaker training plans, update permissions based on your access method:
+ For AWS Management Console or SageMaker SDKs users: Update the permissions of the IAM role configured for the console user or API user.
+ For AWS CLI users: Ensure your AWS CLI profile is correctly configured with the appropriate credentials and permissions.
+ For Studio application users such as JupyterLab, set permissions on the execution role associated with the space used by the application.

You can set these permissions using either a managed policy or individual more granular permissions.

For information about how to update the permissions policy for a role, see [Update permissions for a role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_update-role-permissions.html). For information about how to find and update an execution role, see [Get your execution role](sagemaker-roles.md#sagemaker-roles-get-execution-role).

**Note**  
Administrators should carefully consider which users need the ability to create training plans and assign permissions accordingly.

## Managed policies
<a name="training-plan-managed-policies"></a>
+ For plan creators: [`AmazonSageMakerTrainingPlanCreateAccess`](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonSageMakerTrainingPlanCreateAccess.html) provides access to create and manage training plans.
+ For plan users: [`AmazonSageMakerFullAccess`](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonSageMakerFullAccess.html) includes the permissions to use training plans.

**Note**  
The `AmazonSageMakerFullAccess` managed policy is designed as an ease-of-use policy primarily for experimentation purposes. While it provides broad access to SageMaker AI features, including the use of training plans, it's important to note:  
This policy is not recommended for production environments due to its broad permissions.
It does not include permissions for creating training plans, as `CreateTrainingPlan` is considered an administrative action requiring upfront payment.
For production use cases, we strongly recommend creating custom policies that adhere to the principle of least privilege, granting only the specific permissions required for each role.

## Individual permissions
<a name="training-plan-individual-permissions"></a>

The following list details the granular permissions that should be set in the IAM policy statements of a role, based on the specific actions a user needs to perform with SageMaker training plans:

### Training plans list of permissions
<a name="training-plan-individual-permissions-list"></a>
+ `SearchTrainingPlanOfferings`: This permission allows users to search for available training plan offerings.

  ```JSON
  {
    "Sid": "SearchTrainingPlanOfferingsPermissions",
    "Effect": "Allow",
    "Action": [
      "sagemaker:SearchTrainingPlanOfferings"
    ],
    "Resource": "*"
  }
  ```
+ `CreateTrainingPlan`: This permission allows users to create new training plans.
**Note**  
You must also include permissions for `CreateReservedCapacity` and `AddTags`, and specify both `training-plan` and `reserved-capacity` resource types.

  ```JSON
  {
    "Sid": "CreateTrainingPlanPermissions",
    "Effect": "Allow",
    "Action": [
      "sagemaker:CreateTrainingPlan",
      "sagemaker:CreateReservedCapacity",
      "sagemaker:AddTags"
    ],
    "Resource": [
      "arn:aws:sagemaker:*:*:training-plan/*",
      "arn:aws:sagemaker:*:*:reserved-capacity/*"
    ]
  }
  ```
+ `DescribeTrainingPlan` : This permission allows users to view details of existing training plans.

  ```JSON
  {
    "Sid": "DescribeTrainingPlanPermissions",
    "Effect": "Allow",
    "Action": [
      "sagemaker:DescribeTrainingPlan"
    ],
    "Resource": [
      "arn:aws:sagemaker:::training-plan/*"
    ]
  }
  ```
+ `ListTrainingPlans`: This permission allows users to list all training plans in their AWS account.

  ```JSON
  {
    "Sid": "ListTrainingPlansPermissions",
    "Effect": "Allow",
    "Action": [
      "sagemaker:ListTrainingPlans"
    ],
    "Resource": "*"
  }
  ```
+ `UpdateTrainingPlan`: With this permission, you can associate other eligible resource types with an existing training plan. For more information, see [Using a training plan with more than one resource type](training-plan-associate-resource-types.md).

  ```JSON
  {
    "Sid": "UpdateTrainingPlanPermissions",
    "Effect": "Allow",
    "Action": [
      "sagemaker:UpdateTrainingPlan"
    ],
    "Resource": [
      "arn:aws:sagemaker:*:*:training-plan/*"
    ]
  }
  ```

  In this example, the `Resource` ARN uses wildcards for the AWS Region and the AWS account ID, and for the plan name, so the statement applies to every training plan. To limit the permission to a single plan, replace the wildcards with the Region, account ID, and name of that plan, in the format `arn:aws:sagemaker:{{region}}:{{account-id}}:training-plan/{{plan-name}}`.

### Individual permissions per type of user
<a name="training-plan-permissions-per-user-type"></a>

This section provides a detailed breakdown of the individual permissions required for each role, as mentioned in the [IAM for SageMaker training plans](training-plan-iam-permissions.md) section. 

For plan creators, the following permissions are necessary:
+ `sagemaker:SearchTrainingPlanOfferings`
+ `sagemaker:CreateTrainingPlan`
+ `sagemaker:CreateReservedCapacity`
+ `sagemaker:AddTags`
+ `sagemaker:DescribeTrainingPlan`
+ `sagemaker:ListTrainingPlans`
+ `sagemaker:UpdateTrainingPlan` (to associate additional resource types with a plan)

Plan users require these permissions:
+ `sagemaker:CreateTrainingJob` (for SageMaker Training Job)
+ `sagemaker:CreateCluster` and `sagemaker:UpdateCluster` (for SageMaker HyperPod)
+ `sagemaker:DescribeTrainingPlan` (for SageMaker Studio apps). For more information, see [Using training plans in Studio applications](training-plan-utilization-for-studio-apps.md).
+ `sagemaker:ListTrainingPlans` (for SageMaker Studio apps, when you use the Studio UI)
+ Access to the `training-plan` and `reserved-capacity` resources; When configuring IAM policies for SageMaker training plans, include permissions for both `training-plan` and `reserved-capacity` resources. These resources are required for both SageMaker training jobs and SageMaker HyperPod clusters. This allows your IAM roles to interact with SageMaker training plans resources and manage Reserved Capacity.
  + For SageMaker training jobs, ensure your policy includes the `"arn:aws:sagemaker:::training-plan/"` and `"arn:aws:sagemaker:::reserved-capacity/"` resource ARNs.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sagemaker:CreateTrainingJob"
      ],
      "Resource": [
        "arn:aws:sagemaker:{{us-east-2}}:{{111122223333}}:training-job/",
        "arn:aws:sagemaker:{{us-east-2}}:{{111122223333}}:training-plan/",
        "arn:aws:sagemaker:{{us-east-2}}:{{111122223333}}:reserved-capacity/*"
      ]
    }
  ]
}
```

------

Similarly, for SageMaker HyperPod configurations, include these same ARNs in addition to the cluster-specific resources.

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sagemaker:CreateCluster",
        "sagemaker:UpdateCluster"
      ],
      "Resource": [
        "arn:aws:sagemaker:{{us-east-2}}:{{111122223333}}:cluster/",
        "arn:aws:sagemaker:{{us-east-2}}:{{111122223333}}:training-plan/",
        "arn:aws:sagemaker:{{us-east-2}}:{{111122223333}}:reserved-capacity/*"
      ]
    }
  ]
}
```

------