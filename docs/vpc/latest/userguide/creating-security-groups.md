

# Create a security group for your VPC

Your virtual private cloud (VPC) comes with a default security group. You can create additional security groups. Security groups can be used only with resources in the VPC for which it is created.

By default, new security groups start with only an outbound rule that allows all traffic to leave the resource. You must add rules to enable any inbound traffic or to restrict the outbound traffic. You can add rules when you create a security group or later on. For more information, see [Security group rules](security-group-rules.md).

**Required permissions**

Before you begin, ensure that you have the required permissions. For more information, see the following:
+ [Manage security groups](vpc-policy-examples.md#vpc-security-groups-iam)
+ [Manage security group rules](vpc-policy-examples.md#vpc-security-group-rules-iam)

**To create a security group using the console**

1. Open the Amazon VPC console at [https://console.aws.amazon.com/vpc/](https://console.aws.amazon.com/vpc/).

1. In the navigation pane, choose **Security groups**.

1. Choose **Create security group**.

1. Enter a name and description for the security group. You can't change the name and description of a security group after it is created.

1. For **VPC**, choose the VPC in which you'll create the resources to which you'll associate the security group.

1. (Optional) To set the maximum number of rules for the security group, do the following:

   1. Under **Max rules**, select **Enable max rules**.

   1. For **Number of rules**, enter a value from 1 up to the Security group rules per network interface quota for your account. The value applies separately to IPv4 inbound, IPv4 outbound, IPv6 inbound, and IPv6 outbound rules.

   If you leave **Enable max rules** cleared, the security group uses the Inbound or outbound rules per security group quota. For more information, see [Maximum rules (MaxRules)](security-group-rules.md#security-group-max-rules).

1. (Optional) To add inbound rules, choose **Inbound rules**. For each rule, choose **Add rule** and specify the protocol, port, and source. For more information, see [Configure security group rules](working-with-security-group-rules.md).

1. (Optional) To add outbound rules, choose **Outbound rules**. For each rule, choose **Add rule** and specify the protocol, port, and destination.

1. (Optional) To add a tag, choose **Add new tag** and enter the tag key and value.

1. Choose **Create security group**.

**Note**  
If you associate the security group with a network interface that has a security group without MaxRules, a limit applies to the MaxRules value. The value can't be higher than the Inbound or outbound rules per security group quota until every security group on that network interface has MaxRules. The sum of the MaxRules values of all security groups on a network interface can't exceed the Security group rules per network interface quota. For more information, see [Maximum rules (MaxRules)](security-group-rules.md#security-group-max-rules).

**To create a security group using the AWS CLI**  
Use the [create-security-group](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-security-group.html) command. To set the maximum number of rules, specify the `--max-rules` option. The following example creates a security group that can have up to 220 rules in each of the IPv4 inbound, IPv4 outbound, IPv6 inbound, and IPv6 outbound categories.

```
aws ec2 create-security-group \
    --group-name {{MySecurityGroup}} \
    --description "{{My security group}}" \
    --vpc-id {{vpc-0abc123456789def0}} \
    --max-rules {{220}}
```

The following is example output.

```json
{
    "GroupId": "sg-0a1b2c3d4e5f67890",
    "SecurityGroupArn": "arn:aws:ec2:us-east-1:123456789012:security-group/sg-0a1b2c3d4e5f67890",
    "MaxRules": 220
}
```

If you don't specify `--max-rules`, the security group uses the Inbound or outbound rules per security group quota.

Alternately, you can create a new security group by copying an existing one. When you copy a security group, we automatically add the same inbound and outbound rules as the original security group and use the same VPC as the original security group. You can enter a name and description for the new security group. You can optionally choose a different VPC, and you can modify the inbound and outbound rules as needed. However, you can't copy a security group from one Region to another Region.

If the source security group has MaxRules, the new security group gets the same MaxRules value. You can change it or clear **Enable max rules** before you create the security group.

**To create a security group based on an existing one**

1. Open the Amazon VPC console at [https://console.aws.amazon.com/vpc/](https://console.aws.amazon.com/vpc/).

1. In the navigation pane, choose **Security groups**.

1. Select a security group.

1. Choose **Actions**, **Copy to new security group**.

1. Enter a name and description for the security group.

1. (Optional) Choose a different VPC if needed.

1. (Optional) Add, remove, or edit the security group rules as needed.

1. Choose **Create security group**.