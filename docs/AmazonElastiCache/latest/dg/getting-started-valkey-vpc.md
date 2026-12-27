

# Create a Valkey serverless cache in a VPC

Before you create a serverless cache in a VPC, make sure that your IAM identity has the required permissions. ElastiCache uses a [forward access session](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html) with your credentials to create the VPC endpoints in your VPC. The ElastiCache service-linked role doesn't create these endpoints. If you don't have these permissions, ask your administrator to grant them.

The following example policy grants the permissions that you need to create a serverless cache in a VPC:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "elasticache:CreateServerlessCache",
                "ec2:CreateVpcEndpoint"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "ec2:CreateTags",
            "Resource": "arn:aws:ec2:*:*:vpc-endpoint/*",
            "Condition": {
                "StringEquals": {
                    "ec2:CreateAction": "CreateVpcEndpoint"
                }
            }
        }
    ]
}
```

The policy contains the following elements:
+ `elasticache:CreateServerlessCache` lets you create the cache.
+ `ec2:CreateVpcEndpoint` lets ElastiCache create the VPC endpoints with your credentials. Amazon EC2 checks this action against several resources, such as the VPC, subnets, and security groups. The example uses `"Resource": "*"` for this reason.
+ `ec2:CreateTags` lets ElastiCache tag the VPC endpoints when it creates them. The `ec2:CreateAction` condition key limits tagging to the `CreateVpcEndpoint` action.

If you add tags when you create the cache, you also need the `elasticache:AddTagsToResource` permission. If your identity can't create or tag the VPC endpoints, the cache status changes to `create-failed`. To fix this, add the missing permissions, delete the failed cache, and create the cache again.

ElastiCache uses its service-linked role for other operations, such as checking your subnets. For more information, see [Using Service-Linked Roles for Amazon ElastiCache](using-service-linked-roles.md).

**AWS Management Console**

To create a new cache using the ElastiCache console:

1. Sign in to the AWS Management Console and open the [https://console.aws.amazon.com/elasticache/](https://console.aws.amazon.com/elasticache/).

1. In the navigation pane on the left side of the console, choose **Valkey caches**.

1. On the right side of the console, choose **Create Valkey cache**

1. In the **Cache settings** enter a **Name**. You can optionally enter a **description** for the cache. 

1. Leave the default settings selected to create the cache in your default VPC. To use a different VPC, subnets, or security groups, choose **Customize default settings** under **Default settings**. Then, in the **Connectivity** section, choose the VPC, subnets, and security groups. For information about these requirements, see the [VPC network settings](#getting-started-valkey-vpc-network) later in this topic.

1. Click **Create** to create the cache.

1. When the cache status is `available`, the cache is ready, and you can read and write data.

**AWS CLI**

The following AWS CLI example creates a new cache using create-serverless-cache. 

**Linux**

```
aws elasticache create-serverless-cache \
    --serverless-cache-name CacheName \
    --engine valkey
```

**Windows**

```
aws elasticache create-serverless-cache ^
    --serverless-cache-name CacheName ^
    --engine valkey
```

The preceding example creates the cache in your default VPC. To create the cache in a specific VPC, add the `--subnet-ids` and `--security-group-ids` parameters. The following AWS CLI examples use two subnets and one security group. Replace {{CacheName}}, the subnet IDs, and the security group ID with your own values.

For Linux, use the following command:

```
aws elasticache create-serverless-cache \
    --serverless-cache-name {{CacheName}} \
    --engine valkey \
    --subnet-ids {{subnet-1234567890abcdef0}} {{subnet-1234567890abcdef1}} \
    --security-group-ids {{sg-1234567890abcdef0}}
```

For Windows, use the following command:

```
aws elasticache create-serverless-cache ^
    --serverless-cache-name {{CacheName}} ^
    --engine valkey ^
    --subnet-ids {{subnet-1234567890abcdef0}} {{subnet-1234567890abcdef1}} ^
    --security-group-ids {{sg-1234567890abcdef0}}
```

Note that the value of the Status field is set to `CREATING`.

To verify that ElastiCache has finished creating the cache, use the `describe-serverless-caches` command. 

**Linux**

```
aws elasticache describe-serverless-caches --serverless-cache-name CacheName
```

**Windows**

```
aws elasticache describe-serverless-caches --serverless-cache-name CacheName 
```

<a name="getting-started-valkey-vpc-network"></a>ElastiCache creates VPC endpoints for the cache in the subnets that you choose. Your clients connect to the cache through these endpoints. When you choose VPC network settings, consider the following:
+ **Default VPC** – If you don't specify subnets, ElastiCache chooses default subnets in your default VPC. It also uses the default security group of that VPC. If your account has no default VPC, specify subnets.
+ **Subnets** – Specify two or three subnets. All subnets must be in the same VPC, and each subnet must be in a different Availability Zone. You can't change the subnets after you create the cache.
+ **Security groups** – If you specify security groups, you must also specify subnets. You can change the security groups after you create the cache.
+ **Inbound rules** – The security group must allow inbound TCP traffic on ports 6379 and 6380 from your clients. For more information about inbound rules, see [Grant network access from an Amazon VPC security group to your cache](set-up.md#elasticache-install-grant-access-VPN).
+ **Client location** – Run your clients in the same VPC as the cache, or in a network that connects to that VPC, such as a peered VPC. For more information about access patterns, see [Access Patterns for Accessing an ElastiCache Cache in an Amazon VPC](elasticache-vpc-accessing.md).

After creating the new cache, proceed to [Read and write data to the cache](GettingStarted.serverless-valkey.step2.md).