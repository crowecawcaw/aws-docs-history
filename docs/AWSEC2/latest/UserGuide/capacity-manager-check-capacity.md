

# How to check capacity

Call get-capacity-manager-supportability-scores through the console or the API. Provide your market type (on-demand or spot), how much capacity you need, where you want to launch, and either the instance types to consider or the attributes they must meet. The API returns a score for each instance type and Availability Zone combination in your request, plus an aggregate score for the entire set. This API checks current supportability only — it doesn't accept dates.

Call get-capacity-manager-supportability-scores in the Region where you turned on Capacity Manager. A single call can check Availability Zones in any Region. Real-time supportability checks don't support Local Zones. Run checks when you plan or review a workload rather than on every launch, so launches in other Regions don't depend on a cross-Region call.

A request with one instance type and one Availability Zone returns one combination score plus an aggregate equal to it. A request with 10 types across 3 Availability Zones returns 30 combination scores plus an aggregate.

## Check capacity for a list of instance types
<a name="check-capacity-instance-types"></a>

------
#### [ AWS CLI ]

The following AWS CLI [get-capacity-manager-supportability-scores](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-capacity-manager-supportability-scores.html) command checks On-Demand capacity for a list of instance types:

```bash
aws ec2 get-capacity-manager-supportability-scores \
    --market-type "on-demand" \
    --capacity-amount 50 \
    --capacity-unit "instances" \
    --capacity-availability-zone-ids '["use1-az1", "use1-az2"]' \
    --instance-types '["c8g.xlarge", "c9g.xlarge", "m9g.xlarge"]' \
    --output table
```

This command uses the following parameters:
+ `--market-type` — The capacity market to check (`on-demand` \| `spot`).
+ `--capacity-amount` — The amount of capacity you need.
+ `--capacity-unit` — The unit for `--capacity-amount` (`instances` \| `vcpus`).
+ `--capacity-availability-zone-ids` — The Availability Zones to check.
+ `--instance-types` — The instance types to consider.
+ `--output table` — Displays the results as a table.

The output shows the aggregate score and the score for each instance type and Availability Zone combination:

```
---------------------------------------------------
|     GetCapacityManagerSupportabilityScores      |
+---------------------------------+---------------+
|  AggregateScore                 |  high         |
+---------------------------------+---------------+
||      CapacityManagerSupportabilityScores      ||
|+---------------------+----------------+--------+|
|| AvailabilityZoneId  | InstanceType   | Score  ||
|+---------------------+----------------+--------+|
||  use1-az1           |  c8g.xlarge    |  high  ||
||  use1-az1           |  c9g.xlarge    |  high  ||
||  use1-az1           |  m9g.xlarge    |  high  ||
||  use1-az2           |  c8g.xlarge    |  high  ||
||  use1-az2           |  c9g.xlarge    |  high  ||
||  use1-az2           |  m9g.xlarge    |  low   ||
|+---------------------+----------------+--------+|
```

------
#### [ PowerShell ]

Use the [Get-EC2CapacityManagerSupportabilityScore](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-EC2CapacityManagerSupportabilityScore.html) cmdlet to check On-Demand capacity for a list of instance types:

```powershell
Get-EC2CapacityManagerSupportabilityScore `
    -MarketType on-demand `
    -CapacityAmount 50 `
    -CapacityUnit instances `
    -CapacityAvailabilityZoneId use1-az1, use1-az2 `
    -InstanceType c8g.xlarge, c9g.xlarge, m9g.xlarge |
    ForEach-Object {
        $_.CapacityManagerSupportabilityScores
        "AggregateScore: $($_.AggregateScore)"
    }
```

This command uses the following parameters:
+ `-MarketType` — The capacity market to check (`on-demand` \| `spot`).
+ `-CapacityAmount` — The amount of capacity you need.
+ `-CapacityUnit` — The unit for `-CapacityAmount` (`instances` \| `vcpus`).
+ `-CapacityAvailabilityZoneId` — The Availability Zones to check.
+ `-InstanceType` — The instance types to consider.

The output shows the score for each instance type and Availability Zone combination, followed by the aggregate score:

```
AvailabilityZoneId InstanceType Score
------------------ ------------ -----
use1-az1           c8g.xlarge   high
use1-az1           c9g.xlarge   high
use1-az1           m9g.xlarge   high
use1-az2           c8g.xlarge   high
use1-az2           c9g.xlarge   high
use1-az2           m9g.xlarge   low
AggregateScore: high
```

------

## Check capacity by instance attributes
<a name="check-capacity-attributes"></a>

Instead of a list of instance types, you can describe the instances you need by attribute. Provide the vCPU and memory ranges your workload needs, and Amazon EC2 resolves them into matching instance types and scores each one.

### Check for arm64 instances with 8 vCPUs and 16 GiB of memory
<a name="check-capacity-attributes-arm64"></a>

------
#### [ AWS CLI ]

Use the [get-capacity-manager-supportability-scores](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-capacity-manager-supportability-scores.html) command with the `--instance-requirements-with-metadata` parameter to describe the instances you need by attribute. You can't combine this parameter with `--instance-types`.

```bash
aws ec2 get-capacity-manager-supportability-scores \
    --market-type "on-demand" \
    --capacity-amount 1000 \
    --capacity-unit "vcpus" \
    --capacity-availability-zone-ids '["use1-az1"]' \
    --instance-requirements-with-metadata '{"ArchitectureTypes":["arm64"],"VirtualizationTypes":["hvm"],"InstanceRequirements":{"VCpuCount":{"Min":8,"Max":8},"MemoryMiB":{"Min":16384,"Max":16384},"CpuManufacturers":["amazon-web-services"]}}' \
    --output table
```

In the `--instance-requirements-with-metadata` object, specify the attributes your workload needs:
+ `ArchitectureTypes` — The processor architectures to allow, such as `arm64` or `x86_64`.
+ `VirtualizationTypes` — The virtualization types to allow, such as `hvm`. This value is required.
+ `InstanceRequirements` — The instance attributes to match, including the following:
  + `VCpuCount` — The minimum and maximum vCPU count your workload needs.
  + `MemoryMiB` — The minimum and maximum memory, in MiB.
  + `CpuManufacturers` — The CPU manufacturers to allow.

The output shows the aggregate score and the score for each matching instance type:

```
----------------------------------------------------
|      GetCapacityManagerSupportabilityScores      |
+----------------------------------+---------------+
|  AggregateScore                  |  high         |
+----------------------------------+---------------+
||       CapacityManagerSupportabilityScores      ||
|+---------------------+----------------+---------+|
|| AvailabilityZoneId  | InstanceType   |  Score  ||
|+---------------------+----------------+---------+|
||  use1-az1           |  c6g.2xlarge   |  high   ||
||  use1-az1           |  c6gd.2xlarge  |  high   ||
||  use1-az1           |  c6gn.2xlarge  |  medium ||
||  use1-az1           |  c7g.2xlarge   |  high   ||
||  use1-az1           |  c7gd.2xlarge  |  high   ||
||  use1-az1           |  c7gn.2xlarge  |  high   ||
||  use1-az1           |  c8g.2xlarge   |  high   ||
||  use1-az1           |  c8gd.2xlarge  |  high   ||
||  use1-az1           |  c8gn.2xlarge  |  high   ||
||  use1-az1           |  c9g.2xlarge   |  high   ||
||  use1-az1           |  c9gd.2xlarge  |  high   ||
||  use1-az1           |  g5g.2xlarge   |  high   ||
|+---------------------+----------------+---------+|
```

------
#### [ PowerShell ]

Use the [Get-EC2CapacityManagerSupportabilityScore](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-EC2CapacityManagerSupportabilityScore.html) cmdlet with the `InstanceRequirementsWithMetadata_*` parameters to describe the instances you need by attribute. You can't combine these parameters with `-InstanceType`.

```powershell
Get-EC2CapacityManagerSupportabilityScore `
    -MarketType on-demand `
    -CapacityAmount 1000 `
    -CapacityUnit vcpus `
    -CapacityAvailabilityZoneId use1-az1 `
    -InstanceRequirementsWithMetadata_ArchitectureType arm64 `
    -InstanceRequirementsWithMetadata_VirtualizationType hvm `
    -InstanceRequirementsWithMetadata_InstanceRequirements_VCpuCount_Min 8 `
    -InstanceRequirementsWithMetadata_InstanceRequirements_VCpuCount_Max 8 `
    -InstanceRequirementsWithMetadata_InstanceRequirements_MemoryMiB_Min 16384 `
    -InstanceRequirementsWithMetadata_InstanceRequirements_MemoryMiB_Max 16384 `
    -InstanceRequirementsWithMetadata_InstanceRequirements_CpuManufacturer amazon-web-services |
    ForEach-Object {
        $_.CapacityManagerSupportabilityScores
        "AggregateScore: $($_.AggregateScore)"
    }
```

The output shows the score for each matching instance type, followed by the aggregate score:

```
AvailabilityZoneId InstanceType Score
------------------ ------------ -----
use1-az1           c6g.2xlarge  high
use1-az1           c6gd.2xlarge high
use1-az1           c6gn.2xlarge medium
use1-az1           c7g.2xlarge  high
use1-az1           c7gd.2xlarge high
use1-az1           c7gn.2xlarge high
use1-az1           c8g.2xlarge  high
use1-az1           c8gd.2xlarge high
use1-az1           c8gn.2xlarge high
use1-az1           c9g.2xlarge  high
use1-az1           c9gd.2xlarge high
use1-az1           g5g.2xlarge  high
AggregateScore: high
```

------

### Check for instances with GPU accelerators manufactured by NVIDIA
<a name="check-capacity-gpu"></a>

------
#### [ AWS CLI ]

Use the [get-capacity-manager-supportability-scores](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-capacity-manager-supportability-scores.html) command with `AllowedInstanceTypes` in the `--instance-requirements-with-metadata` object. `VCpuCount` and `MemoryMiB` are required, so set their minimums to `0` to leave them unrestricted.

```bash
aws ec2 get-capacity-manager-supportability-scores \
    --market-type "on-demand" \
    --capacity-amount 5 \
    --capacity-unit "instances" \
    --capacity-availability-zone-ids '["use2-az1", "use2-az2", "use2-az3"]' \
    --instance-requirements-with-metadata '{"ArchitectureTypes":["x86_64"],"VirtualizationTypes":["hvm"],"InstanceRequirements":{"VCpuCount":{"Min":0},"MemoryMiB":{"Min":0},"AcceleratorTypes":["gpu"],"AcceleratorManufacturers":["nvidia"],"AllowedInstanceTypes":["*.large"]}}' \
    --output table
```

The output shows the aggregate score and the score for each matching instance type:

```
----------------------------------------------------
|      GetCapacityManagerSupportabilityScores      |
+----------------------------------+---------------+
|  AggregateScore                  |  high         |
+----------------------------------+---------------+
||       CapacityManagerSupportabilityScores      ||
|+---------------------+----------------+---------+|
|| AvailabilityZoneId  | InstanceType   |  Score  ||
|+---------------------+----------------+---------+|
||  use2-az1           |  g6f.large     |  medium ||
||  use2-az2           |  g6f.large     |  medium ||
||  use2-az3           |  g6f.large     |  high   ||
|+---------------------+----------------+---------+|
```

------
#### [ PowerShell ]

Use the [Get-EC2CapacityManagerSupportabilityScore](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-EC2CapacityManagerSupportabilityScore.html) cmdlet with the `-InstanceRequirementsWithMetadata_InstanceRequirements_AllowedInstanceType` parameter. The vCPU and memory minimums are required, so set them to `0` to leave them unrestricted.

```powershell
Get-EC2CapacityManagerSupportabilityScore `
    -MarketType on-demand `
    -CapacityAmount 5 `
    -CapacityUnit instances `
    -CapacityAvailabilityZoneId use2-az1, use2-az2, use2-az3 `
    -InstanceRequirementsWithMetadata_ArchitectureType x86_64 `
    -InstanceRequirementsWithMetadata_VirtualizationType hvm `
    -InstanceRequirementsWithMetadata_InstanceRequirements_VCpuCount_Min 0 `
    -InstanceRequirementsWithMetadata_InstanceRequirements_MemoryMiB_Min 0 `
    -InstanceRequirementsWithMetadata_InstanceRequirements_AcceleratorType gpu `
    -InstanceRequirementsWithMetadata_InstanceRequirements_AcceleratorManufacturer nvidia `
    -InstanceRequirementsWithMetadata_InstanceRequirements_AllowedInstanceType "*.large" |
    ForEach-Object {
        $_.CapacityManagerSupportabilityScores
        "AggregateScore: $($_.AggregateScore)"
    }
```

The output shows the score for each matching instance type, followed by the aggregate score:

```
AvailabilityZoneId InstanceType Score
------------------ ------------ -----
use2-az1           g6f.large    medium
use2-az2           g6f.large    medium
use2-az3           g6f.large    high
AggregateScore: high
```

------