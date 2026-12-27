

# Creating a Virtual Private Cloud (VPC)

In this example, you create an Amazon VPC with a private subnet for each Availability Zone.

## Creating an Amazon VPC (Console)
<a name="VPCs.CreatingVPC.CON"></a>

1. Sign in to the AWS Management Console, and open the Amazon VPC console at [https://console.aws.amazon.com/vpc/](https://console.aws.amazon.com/vpc/).

1. In the VPC dashboard, choose **Create VPC**.

1. For **Resources to create**, choose **VPC and more**.

1. For **Number of Availability Zones (AZs)**, choose the number of Availability Zones in which to launch your subnets.

1. For **Number of public subnets**, choose the number of public subnets you want to add to your VPC.

1. For **Number of private subnets**, choose the number of private subnets you want to add to your VPC.

1. Choose **Create VPC**.
**Tip**  
Make a note of your subnet IDs and which subnets are public and which are private. You need this information later when you launch your clusters and add an Amazon EC2 instance to your Amazon VPC.

1. Create an Amazon VPC security group. You use this security group for your cluster and your Amazon EC2 instance.

   1. In the navigation pane of the Amazon VPC console, choose **Security groups**.

   1. Choose **Create security group**.

   1. Enter a name and a description for your security group.

   1. For **VPC**, choose your Amazon VPC.

   1. Under **Inbound rules**, choose **Add rule**. You use this rule to connect to your Amazon EC2 instance with Secure Shell (SSH).

   1. For **Type**, choose **SSH**.

   1. For **Source**, choose **My IP**.

   1. Choose **Create security group**.

Now you are ready to create a cache subnet group and launch a cluster in your Amazon VPC. 
+ [Creating a subnet group](SubnetGroups.Creating.md)
+ [Creating a Memcached cluster (console)](Clusters.Create-mc.md#Clusters.Create.CON.Memcached). 
+ [Creating a Valkey (cluster mode disabled) cluster (Console)](SubnetGroups.designing-cluster-pre.valkey.md#Clusters.Create.CON.valkey-gs). 

A VPC, its subnets, and its security groups don't incur charges. NAT gateways and clusters in the VPC do. When you no longer need these resources, delete them to stop incurring charges.

**To clean up your resources**

1. Delete the ElastiCache clusters that you launched in the Amazon VPC. For instructions, see [Deleting a cluster in ElastiCache](Clusters.Delete.md).

1. Delete the cache subnet groups that you created for the Amazon VPC. For instructions, see [Deleting a subnet group](SubnetGroups.Deleting.md).

1. Terminate any Amazon EC2 instances that you launched in the Amazon VPC.

1. Open the [Amazon VPC console](https://console.aws.amazon.com/vpc/).

1. In the navigation pane, choose **Your VPCs**.

1. Select your Amazon VPC, and then choose **Actions**, **Delete VPC**.

1. To confirm, enter **delete**, and then choose **Delete**.

For more information, see [Delete your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html) in the *Amazon VPC User Guide*.