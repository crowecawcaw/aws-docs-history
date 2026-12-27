

# Specify instance types and families

The following table lists the values that the `instanceTypes` list accepts. For a list of Amazon EC2 instance types, see [Amazon EC2 instance types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html) in the *Amazon EC2 Instance Types* guide.


| Value | Example | Instance types that AWS Batch can launch | 
| --- | --- | --- | 
| Instance family | c5 | The virtualized instance types of the family. The family does not include its bare metal instance types. | 
| Instance size | c5.8xlarge | That instance type. | 
| Bare metal instance type | c5.metal | That bare metal instance type. List each bare metal instance type by its exact name. See [Use bare metal instance types](instance-type-selection-metal.md). | 
| Keyword | default\_x86\_64, default\_arm64 | The instance types that AWS Batch selects for you. See [Instance type compute table](instance-type-compute-table.md). | 