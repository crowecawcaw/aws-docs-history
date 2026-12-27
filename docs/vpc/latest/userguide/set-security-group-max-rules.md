

# Set the maximum number of rules for a security group

You can set the maximum number of rules (MaxRules) for individual security groups. For an explanation of how MaxRules works, see [Maximum rules (MaxRules)](security-group-rules.md#security-group-max-rules).

**Topics**
+ [Considerations](#set-security-group-max-rules-considerations)
+ [Create a security group with MaxRules](#set-security-group-max-rules-create)
+ [Change MaxRules for a security group](#set-security-group-max-rules-change)
+ [View MaxRules for a security group](#set-security-group-max-rules-view)
+ [Move existing network interfaces to MaxRules](#move-network-interfaces-max-rules)
+ [Remove MaxRules from a security group](#set-security-group-max-rules-remove)
+ [Shared security groups](#set-security-group-max-rules-shared)
+ [Prefix lists](#set-security-group-max-rules-prefix-lists)

## Considerations
<a name="set-security-group-max-rules-considerations"></a>

Consider the following when you set MaxRules:
+ MaxRules applies separately to IPv4 inbound, IPv4 outbound, IPv6 inbound, and IPv6 outbound rules.
+ For an existing security group, MaxRules must be greater than or equal to the highest rule count among those four categories. If you specify a lower value, the update fails.
+ The sum of the MaxRules values of the security groups that are associated with a network interface can't exceed your Security group rules per network interface quota.
+ The Security groups per network interface quota doesn't apply to a network interface that has at least one security group with MaxRules. Such a network interface can have up to 16 security groups, as long as it stays within your Security group rules per network interface quota.
+ You can change MaxRules for one security group at a time. There is no bulk operation. To change several security groups, run the command once for each security group, or use a script.
+ Changing MaxRules doesn't add or remove rules.
+ You need permission to use the `ec2:ModifySecurityGroupAttribute` and `ec2:ResetSecurityGroupAttribute` actions.

## Create a security group with MaxRules
<a name="set-security-group-max-rules-create"></a>

See [Create a security group for your VPC](creating-security-groups.md).

## Change MaxRules for a security group
<a name="set-security-group-max-rules-change"></a>

**To change MaxRules for a security group using the console**

1. Open the Amazon VPC console at [https://console.aws.amazon.com/vpc/](https://console.aws.amazon.com/vpc/).

1. In the navigation pane, choose **Security groups**.

1. Select the security group.

1. Choose **Actions**, **Edit max rules**.

1. Select **Enable max rules**.

1. For **Number of rules**, enter the maximum number of rules.

1. Save your changes.

**To change MaxRules for a security group using the AWS CLI**  
Use the [modify-security-group-attribute](https://docs.aws.amazon.com/cli/latest/reference/ec2/modify-security-group-attribute.html) command. The following example sets MaxRules to 100.

```
aws ec2 modify-security-group-attribute \
    --group-id {{sg-0abc123def456}} \
    --max-rules {{100}}
```

The following is example output.

```json
{
    "GroupId": "sg-0abc123def456",
    "MaxRulesUpdate": {
        "Value": 100,
        "Status": "modify-in-progress"
    }
}
```

The update is asynchronous. When you submit the request, Amazon VPC validates every network interface that is associated with the security group. The validation can take several minutes, depending on how many network interfaces are associated with the security group. The status is `modify-in-progress` while it runs. You can't start another update for the security group until the current update finishes.

Use [describe-security-groups](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-security-groups.html) to check the status. The status is one of the following:
+ `modify-in-progress` – The update is running.
+ `modify-complete` – The update succeeded, and the new value is in effect.
+ `modify-failed` – The update failed. The status message identifies the cause. The most common cause is a new value that causes a network interface to exceed a quota, such as the Security group rules per network interface quota.

Amazon VPC keeps the details of completed and failed updates for 24 hours.

## View MaxRules for a security group
<a name="set-security-group-max-rules-view"></a>

**To view MaxRules for a security group using the console**  
Open the Amazon VPC console, choose **Security groups**, and view the **Max rules** column or the details of the security group.

**To view MaxRules for a security group using the AWS CLI**  
Use the [describe-security-groups](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-security-groups.html) command.

```
aws ec2 describe-security-groups \
    --group-ids {{sg-0a1b2c3d4e5f67890}}
```

The following is example output.

```json
{
    "SecurityGroups": [
        {
            "GroupId": "sg-0a1b2c3d4e5f67890",
            "GroupName": "MySecurityGroup",
            "VpcId": "vpc-0abc123456789def0",
            "MaxRules": 220
        }
    ]
}
```

If the security group has MaxRules, the response includes `MaxRules`. After an update, the response also includes a `MaxRulesUpdate` object that contains the proposed value (`Value`), the status (`Status`), and a message (`Message`). The [describe-network-interfaces](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-network-interfaces.html) command doesn't return MaxRules.

## Move existing network interfaces to MaxRules
<a name="move-network-interfaces-max-rules"></a>

Network interfaces that already have security groups use the account-wide quotas. To move such a network interface to MaxRules, set MaxRules on every security group that is associated with it. Until you do, the network interface uses a mix of security groups with and without MaxRules.

While the network interface has this mix, no security group on it can have a MaxRules value that is higher than the Inbound or outbound rules per security group quota (60 by default). Every security group on it also counts as the full Inbound or outbound rules per security group quota toward your Security group rules per network interface quota. This is true even if the MaxRules value of the security group is lower. With the default quotas, that allows 5 security groups (5 × 60 = 300).

**To move a network interface to MaxRules using the AWS CLI**

1. Identify the security groups that are associated with the network interface. Run [describe-network-interfaces](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-network-interfaces.html) and note the security group IDs in the `Groups` array.

   ```
   aws ec2 describe-network-interfaces \
       --network-interface-ids {{eni-0abc123def456}}
   ```

1. Decide on a MaxRules value for each security group. The simplest choice is your Inbound or outbound rules per security group quota (60 by default). Every existing security group already fits within it, and it's the highest value allowed until every security group on the network interface has MaxRules. To review the security groups, run [describe-security-groups](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-security-groups.html).

   ```
   aws ec2 describe-security-groups \
       --group-ids {{sg-0111aaaa}} {{sg-0222bbbb}} {{sg-0333cccc}}
   ```

1. Set MaxRules on each security group. Until every security group on the network interface has MaxRules, the value can't be higher than the Inbound or outbound rules per security group quota (60 by default).

   ```
   aws ec2 modify-security-group-attribute --group-id {{sg-0111aaaa}} --max-rules {{60}}
   aws ec2 modify-security-group-attribute --group-id {{sg-0222bbbb}} --max-rules {{60}}
   aws ec2 modify-security-group-attribute --group-id {{sg-0333cccc}} --max-rules {{60}}
   ```

1. Verify the change. Run `describe-security-groups` for the same security group IDs, and confirm that each security group has a `MaxRules` value and a `MaxRulesUpdate` status of `modify-complete`.

After every security group on the network interface has MaxRules, you can raise the MaxRules values above the Inbound or outbound rules per security group quota. You can also associate new security groups with higher values. The sum of the MaxRules values on the network interface must stay within your Security group rules per network interface quota. The network interface can have up to 16 security groups. If a security group on the network interface still has no MaxRules, Amazon VPC rejects any value above the Inbound or outbound rules per security group quota.

## Remove MaxRules from a security group
<a name="set-security-group-max-rules-remove"></a>

To return a security group to the Inbound or outbound rules per security group quota, remove MaxRules. In the console, choose **Actions**, **Edit max rules**, and clear **Enable max rules**.

With the AWS CLI, use the [reset-security-group-attribute](https://docs.aws.amazon.com/cli/latest/reference/ec2/reset-security-group-attribute.html) command. The command doesn't remove any rules. Amazon VPC rejects the request if removing MaxRules causes an associated network interface to exceed a quota. Run the command once for each security group.

```
aws ec2 reset-security-group-attribute \
    --group-id {{sg-0abc123def456}} \
    --attribute maxRules
```

## Shared security groups
<a name="set-security-group-max-rules-shared"></a>

Only the owner of a shared security group can change its MaxRules value. The value applies to every network interface that uses the security group, including network interfaces in participant accounts.

## Prefix lists
<a name="set-security-group-max-rules-prefix-lists"></a>

A rule that references a customer-managed prefix list counts toward MaxRules as the maximum number of entries for the prefix list. For more information, see [Security group size](security-group-rules.md#security-group-size).