

This documentation references AWS ParallelCluster. For running HPC and AI workloads, we recommend [AWS Parallel Computing Service (AWS PCS)](https://aws.amazon.com/pcs/), our managed Slurm service that lets you focus on running your workloads rather than managing infrastructure.

# Creating a cluster with an external Slurmdbd accounting

Learn how to conﬁgure and create a cluster with external Slurmdbd accounting. For more information, see [Slurm accounting with AWS ParallelCluster](slurm-accounting-v3.md).

When using the AWS ParallelCluster command line interface (CLI) or API, you only pay for the AWS resources that are created when you create or update AWS ParallelCluster images and clusters. For more information, see [AWS services used by AWS ParallelCluster](aws-services-v3.md).

The AWS ParallelCluster UI is built on a serverless architecture and you can use it within the AWS Free Tier category for most cases. For more information, see [AWS ParallelCluster UI costs](install-pcui-costs-v3.md).

In this tutorial, you use a AWS CloudFormation quick-create template to create the necessary components to deploy a Slurmdbd instance on the same VPC as the cluster. The template creates a basic networking and security conﬁguration for the connection between the cluster and the database.

**Note**  
Starting with `version 3.10.0`, AWS ParallelCluster supports external Slurmdbd with the cluster conﬁguration parameter `SlurmSettings / ExternelSlurmdbd`.

**Note**  
The quick-create template serves as an example. This template doesn't cover all possible use cases. It's your responsibility to create an external Slurmdbd with the conﬁguration and capacity appropriate for your production workloads.

**Prerequisites:**
+ AWS ParallelCluster [is installed](install-v3-parallelcluster.md).
+ The AWS CLI [is installed and configured.](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
+ You have an [Amazon Elastic Compute Cloud key pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html).
+ You have an AWS Identity and Access Management role with the [permissions](iam-roles-in-parallelcluster-v3.md#iam-roles-in-parallelcluster-v3-example-user-policies) that are required to run the [`pcluster`](pcluster-v3.md) CLI.
+ You have a Slurm accounting database. To step through a tutorial of creating Slurm accounting database, follow steps 1 and 2 in [Create the Slurm Accounting Database stack](tutorials_07_slurm-accounting-v3.md).

## Create the Slurmdbd stack
<a name="external-slurmdb-accounting-step1"></a>

In this tutorial, use a [CloudFormation quick-create template (`us-east-1`)](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/create/review?stackName=pcluster-slurm-dbd&templateURL=https://us-east-1-aws-parallelcluster.s3.amazonaws.com/templates/1-click/external-slurmdbd.json) to create a Slurmdbd stack. The template requires following inputs:

**Networking**
+ **VPCId**: The ID of the VPC in which the template launches the Slurmdbd instance. Use the VPC of the cluster.
+ **SubnetId**: The ID of the subnet in which the template launches the Slurmdbd instance. The subnet must be in the VPC specified in **VPCId**.
+ **PrivatePrefix**: The prefix length of the CIDR block of the subnet specified in **SubnetId**, without the slash. For example, if the subnet CIDR block is `10.0.0.0/24`, specify `24`. The instance uses this value to configure **PrivateIp** on its network interface.
+ **PrivateIp**: A static private IPv4 address that the Slurmdbd instance assigns to itself as a secondary IP address at launch, for example `10.0.0.100`. Specify the address without a prefix. The address must be within the CIDR block of the subnet specified in **SubnetId**. The address must not be in use by any other resource. Don't use the first four addresses or the last address of the subnet CIDR block, because AWS reserves them. Slurmdbd listens on this address, and the cluster uses it to connect to Slurmdbd. Because the address stays the same when the Auto Scaling group replaces the instance, the cluster configuration doesn't need to change.

**Note**  
The template doesn't reserve **PrivateIp**. Another resource can take the address, for example while the Auto Scaling group replaces the instance. In that case, the assignment fails and the cluster can't reach Slurmdbd. To lower this risk, create an explicit subnet CIDR reservation that contains the address. AWS then doesn't automatically assign the address to other network interfaces. For more information, see [Subnet CIDR reservations](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-cidr-reservation.html) in the *Amazon VPC User Guide*.

**Database connection**
+ **DBMSClientSG**: The security group to attach to the Slurmdbd instance. This security group must allow connections between the database server and the Slurmdbd instance.
+ **DBMSDatabaseName**: The name of the database.
+ **DBMSUsername**: The username to the database.
+ **DBMSPasswordSecretArn**: The ARN of the AWS Secrets Manager secret containing the password to the database.
+ **DBMSUri**: The host name or IP address of the database server, without the port. Slurmdbd connects to the database on port `3306`.

**Instance settings**
+ **InstanceType**: An instance type to use for the slurmdbd instance.
+ **KeyName**: An Amazon EC2 key pair to use for the slurmdbd instance.

**Slurmdbd settings**
+ **AmiId**: The AMI of the Slurmdbd instance. Use a AWS ParallelCluster AMI. The version of the AWS ParallelCluster AMI determines the version of Slurmdbd.
+ **MungeKeySecretArn**: The ARN of the AWS Secrets Manager secret containing the munge key to use for authenticating communications between Slurmdbd and clusters. Clusters that use this Slurmdbd must use the same secret in [SlurmSettings](Scheduling-v3.md#Scheduling-v3-SlurmSettings) / [MungeKeySecretArn](Scheduling-v3.md#yaml-Scheduling-SlurmSettings-MungeKeySecretArn).
+ **SlurmdbdPort**: A port number that the slurmdbd uses. 
+ **EnableSlurmdbdSystemService**: If `true`, the template enables Slurmdbd as a system service that starts when the instance launches. If `false` (default), you must start Slurmdbd manually. For more information, see [Verify that Slurmdbd is functional](#external-slurmdb-accounting-verify).

**Important**  
The security groups that the template creates don't define outbound rules, so they allow all outbound traffic. For production workloads, restrict the outbound rules to the traffic that the Slurmdbd instance and the head node require.  
Outbound traffic from the Slurmdbd instance:  
To the database server, on TCP port `3306`.
To the head node, on TCP ports `6820`–`6829`.
To the AWS service endpoints that it uses at launch and at run time, on TCP port `443`: CloudFormation, Amazon EC2, AWS Secrets Manager, Amazon CloudWatch Logs, and Amazon S3. If you set **CustomCookbookUrl**, also allow access to that URL.
Outbound traffic from the head node:  
To the Slurmdbd instance, on TCP port **SlurmdbdPort**.
To restrict outbound traffic, replace the default outbound rule of each security group with the rules that it requires. For more information, see [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) in the *Amazon VPC User Guide*.

**Warning**  
If the database was created by a different version of SlurmDB, do not use Slurmdbd as a system service.  
If the database contains a large number of entries, the Slurm Database Daemon (SlurmDBD) may require tens of minutes to update the database and be unresponsive during this time interval.   
Before upgrading SlurmDB, make a backup of the database. For more information, see the [Slurm documentation](https://slurm.schedmd.com/quickstart_admin.html#upgrade).

## Verify that Slurmdbd is functional
<a name="external-slurmdb-accounting-verify"></a>

To avoid cluster creation failures that are hard to troubleshoot, verify that Slurmdbd is running on the instance and can reach the database before you create the cluster.

To connect to the Slurmdbd instance with SSH, attach the security group from the **SshClientSecurityGroup** stack output to the source host. Use the key pair specified in **KeyName**.

1. If you set **EnableSlurmdbdSystemService** to `false`, start Slurmdbd with the following command:

   ```
   $  sudo systemctl start slurmdbd
   ```

1. Run the following command to verify that the `slurmdbd` service is `active (running)`:

   ```
   $  systemctl status slurmdbd
   ```

   In the output, the `Active` line shows the state of the service, for example `active (running)`.

1. Run the following command to verify that Slurmdbd listens on **PrivateIp** and **SlurmdbdPort**:

   ```
   $  sudo ss -tlnp | grep slurmdbd
   ```

   The `grep` command filters the output for `slurmdbd`. The `ss` options do the following:
   + `-t` shows TCP sockets.
   + `-l` shows only listening sockets.
   + `-n` shows addresses and ports as numbers instead of resolving names.
   + `-p` shows the process that owns each socket.

   The output contains a line with `{{private-ip}}:{{slurmdbd-port}}`, for example `10.0.0.100:6819`. If the line is missing, run `ip addr show` to verify that the instance has the **PrivateIp** address.

1. Run the following command to check the Slurmdbd log for errors connecting to the database:

   ```
   $  sudo tail -n 50 /var/log/slurmdbd.log
   ```

   Errors such as `mysql_real_connect failed` mean that Slurmdbd can't reach the database. Verify the **DBMSUri**, **DBMSUsername**, **DBMSPasswordSecretArn**, and **DBMSClientSG** parameters.

**Note**  
Slurm client commands such as `sacctmgr` don't work on the Slurmdbd instance. To verify the end-to-end connection, run `sacctmgr show clusters` on the head node after you create the cluster.

## Create a cluster with external Slurmdbd enabled
<a name="external-slurmdb-accounting-step2"></a>

The provided CloudFormation template generates a CloudFormation stack with some deﬁned outputs. 

From the AWS Management Console, view the **Outputs** tab in the CloudFormation stack to review the entities created. To enable the Slurm accounting, some of these outputs must be used in the AWS ParallelCluster conﬁguration ﬁle:
+ **SlurmdbdPrivateIp**: Used for the [SlurmSettings](Scheduling-v3.md#Scheduling-v3-SlurmSettings) / [ExternalSlurmdbd](Scheduling-v3.md#Scheduling-v3-SlurmSettings-ExternalSlurmdbd) / [Host cluster conﬁg](Scheduling-v3.md#yaml-Scheduling-SlurmSettings-ExternalSlurmdbd-Host) parameter.
+ **SlurmdbdPort**: Used for the [ SlurmSettings](Scheduling-v3.md#Scheduling-v3-SlurmSettings) / [ ExternalSlurmdbd](Scheduling-v3.md#Scheduling-v3-SlurmSettings-ExternalSlurmdbd) / [ Port](Scheduling-v3.md#yaml-Scheduling-SlurmSettings-ExternalSlurmdbd-Port) cluster conﬁguration parameter value.
+ **AccountingClientSecurityGroup**: This is the security group that's attached to the head node of the cluster that's deﬁned in the [HeadNode](HeadNode-v3.md) / [Networking](HeadNode-v3.md#HeadNode-v3-Networking) / [AdditionalSecurityGroups](HeadNode-v3.md#yaml-HeadNode-Networking-AdditionalSecurityGroups) conﬁguration parameter.

Additional, from the **Parameters** tab in the CloudFormation stack view:
+ **MungeKeySecretArn**: Used for the [SlurmSettings](Scheduling-v3.md#Scheduling-v3-SlurmSettings) / [MungeKeySecretArn](Scheduling-v3.md#yaml-Scheduling-SlurmSettings-MungeKeySecretArn) cluster conﬁguration parameter value.

Update your cluster conﬁguration ﬁle database parameters with the output values. Use the pcluster AWS CLI to create the cluster.

```
$  pcluster create-cluster -n {{cluster-3.x}}-c {{path/to/cluster-config.yaml}}
```

After the cluster is created, you can start using Slurm accounting commands such as `sacctmgr` or `sacct`.

**Warning**  
Traffic between `ParallelCluster` and the external SlurmDB is not encrypted. It is recommended to run the cluster and the external SlurmDB in a trusted network.



