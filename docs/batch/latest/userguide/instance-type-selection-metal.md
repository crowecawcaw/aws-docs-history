

# Use bare metal instance types

With bare metal instance types, your workloads get full access to the host hardware. For more information about bare metal instances, see [Bare metal instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html) in the *Amazon EC2 Instance Types* guide.

**Important**  
To use a bare metal instance type, you must list its exact name in `instanceTypes`. If you list only the instance family, for example `c5`, AWS Batch launches only virtualized instance types of that family and never `c5.metal`.

For the names of bare metal instance types, see [Bare metal instance types you can list](instance-type-selection-metal-table.md).

To launch both virtualized and bare metal instance types of a family, list the family with its bare metal types, for example `["c5", "c5.metal"]`. For more information about how AWS Batch uses explicitly listed instance types, see [Instance type allocation strategies for AWS Batch](allocation-strategies.md).

Instance type availability varies by AWS Region. For more information about instance type availability, see [Find an Amazon EC2 instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-discovery.html) in the *Amazon EC2 User Guide*. To list the bare metal instance types that an AWS Region offers, run the following AWS CLI command.

```sh
$ aws ec2 describe-instance-types --region {{us-east-1}} --filters Name=bare-metal,Values=true --query "InstanceTypes[*].[InstanceType]" --output text | sort
```

`--region`  
Your AWS Region, for example `{{us-east-1}}`.

`--filters`  
The `bare-metal` filter with the value `true` returns only bare metal instance types.

`--query`  
Returns only the names of the instance types.

For more information about these options, see [describe-instance-types](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-types.html) in the *AWS CLI Command Reference*.

**Note**  
GPU instance types follow the same rule. For example, `g5g` does not include `g5g.metal`. For more information about GPU jobs, see [Run GPU jobs](gpu-jobs.md).