

# Amazon EBS detailed performance statistics

Amazon EBS NVMe block devices vend real-time, high-resolution I/O performance statistics for Amazon EBS volumes attached to Nitro-based Amazon EC2 instances. These statistics are presented as aggregated counters that are retained for the duration of the volume's attachment to the instance. The statistics provide details about the cumulative number of operations, bytes sent and received, and time spent on read and write I/O operations. Additionally, the statistics include histograms for read and write I/O operations. They also report the total time your application has exceeded the EBS volume's or attached instance's provisioned IOPS or throughput limits.

You can collect these statistics at a granularity of up to 1 second intervals. If requests are made more frequently than 1 second intervals, the NVMe driver might queue the requests, along with other admin commands, to be processed at a later time.

**Considerations**
+ The statistics are supported for all Amazon EBS volume types.
+ The statistics are supported only for volumes attached to [instances built on the AWS Nitro System](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html).
+ The statistics are available for Multi-Attach enabled volumes. When viewing statistics for a Multi-Attach enabled volume, the statistics are specific to that instance attachment, and reflect only that instance's usage.
+ The statistics are available at no additional cost.

## Statistics
<a name="nvme-stats"></a>

The Amazon EBS NVMe block device vends the following statistics:


| Statistic name | Full name | Type | Description | 
| --- | --- | --- | --- | 
| total\_read\_ops | Total read operations | Counter | The total number of completed read operations. | 
| total\_write\_ops | Total write operations | Counter | The total number of completed write operations. | 
| total\_read\_bytes | Total read bytes | Counter | The total number of read bytes transferred. | 
| total\_write\_bytes | Total write bytes | Counter | The total number of write bytes transferred. | 
| total\_read\_time | Total read time | Counter | The total time spent, in microseconds, by all completed read operations. | 
| total\_write\_time | Total write time | Counter | The total time spent, in microseconds, by all completed write operations. | 
| ebs\_volume\_performance\_exceeded\_iops | Total time demand exceeded volume provisioned IOPS | Counter | The total time, in microseconds, that IOPS demand exceeded the volume's provisioned IOPS performance. | 
| ebs\_volume\_performance\_exceeded\_tp | Total time demand exceeded volume provisioned throughput | Counter | The total time, in microseconds, that throughput demand exceeded the volume's provisioned throughput performance. | 
| ec2\_instance\_ebs\_performance\_exceeded\_iops | Total time demand exceeded EC2 instance's IOPS performance | Counter | The total time, in microseconds, that the EBS volume exceeded the attached Amazon EC2 instance's maximum IOPS performance. | 
| ec2\_instance\_ebs\_performance\_exceeded\_tp | Total time demand exceeded EC2 instance's throughput performance | Counter | The total time, in microseconds, that the EBS volume exceeded the attached Amazon EC2 instance's maximum throughput performance. | 
| volume\_queue\_length | Volume queue length | Point in time | The number of read and write operations waiting to be completed. | 
| trim\_ops | Total TRIM operations | Counter | The total number of completed TRIM operations. This value resets when the volume is attached to an EC2 instance (including when you reattach it to the same or a different instance). Use this statistic to understand how your operating system is issuing TRIM commands. | 
| read\_io\_latency\_histogram | Read I/O histogram | Histogram \* | The number of read operations completed within each latency bin, in microseconds.  | 
| write\_io\_latency\_histogram | Write I/O histogram | Histogram \* | The number of write operations completed within each latency bin, in microseconds.  | 
| volume\_attachment\_health\_check | Volume attachment health check | Point in time | The health of the volume's attachment to the instance, reported for all Amazon EBS volumes, where 0 indicates a healthy attachment. | 

**Note**  
\* Histogram statistics represent only I/O operations that have completed successfully. Stalled or impaired I/O operations are not included, but will be evident in the `volume_queue_length` statistics, which is presented as a point-in-time statistic.

**Note**  
The statistics that include write I/O operations do not include TRIM operations.

## Multi-AZ volume status fields
<a name="nvme-maz-status-fields"></a>

The Amazon EBS NVMe block device also vends status fields for multi-AZ volumes. The device provides these fields on NVMe log page `0xD1` (decimal `209`), which is separate from the performance-statistics log page described in the preceding section. The fields report the data replication state and the failover readiness.

You must read these status fields from the NVMe controller device, for example `/dev/nvme1`, and not from the namespace device, for example `/dev/nvme1n1`. If you try to read the page from the namespace device, the read fails with a `No such device or address` error.

The tools described in [Accessing the statistics](#nvme-stat-access) use the `stats` subcommand on the namespace device to read performance statistics. To read the multi-AZ status fields, run the `ebsnvme` script with the `multi-az-volume-health-stats` subcommand on the controller device. In the following command, replace {{N}} with the number of the controller device for the volume. For example, for `/dev/nvme1`, replace {{N}} with `1`.

The following example shows the bash command and its output:

```bash
[ec2-user ~]$ sudo ebsnvme multi-az-volume-health-stats /dev/nvme{{N}}
VolumeFailoverReadiness: READY
VolumeDataReplicationState: IN_SYNC
```

The command uses the following parameters:

`multi-az-volume-health-stats`  
The subcommand that reads the multi-AZ status fields from NVMe log page `0xD1`.

`/dev/nvme{{N}}`  
The controller device for the volume, for example, `/dev/nvme1`. Don't specify the namespace device, for example `/dev/nvme1n1`.

`-j`, `--json`  
(Optional) Add this option to return the output in JSON format.

In the default text output, the script shows `failover_readiness` as `VolumeFailoverReadiness` and `replication_data_state` as `VolumeDataReplicationState`. In the JSON output, the keys are `volume_failover_readiness` and `volume_data_replication_state`. In both formats, the script shows each value as text, for example, `READY` instead of `0`.

The Amazon EBS NVMe block device vends the following status fields:


| Field | Description | 
| --- | --- | 
| replication\_data\_state | The state of data replication between the active and standby replicas of a multi-AZ volume. The device reports this field as a numeric value, where 0 indicates in-sync, 1 indicates catching-up, and 2 indicates out-of-sync. | 
| failover\_readiness | Whether the volume is ready to fail over to its standby Availability Zone. The device reports this field as a numeric value, where 0 indicates ready and 1 indicates not-ready. | 

**Note**  
The `CatchupProgress` and `CatchupTotalBytes` fields are not vended by the NVMe device. These fields are available only from the [DescribeVolumeStatus](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeVolumeStatus.html) API.

For more information about monitoring multi-AZ volumes, see [Monitor Multi-AZ volumes](ebs-multi-az-volumes.md#ebs-maz-monitor).

## Accessing the statistics
<a name="nvme-stat-access"></a>

The statistics must be accessed directly from the instance to which the Amazon EBS volume is attached. You can access the statistics using one of the following methods.

### Linux instances
<a name="nvme-stat-access-linux"></a>

------
#### [ Amazon CloudWatch ]

You can configure the Amazon CloudWatch agent to collect the statistics from your instance and make them available as custom metrics in CloudWatch. You can then use the metrics in CloudWatch to analyze I/O patterns, track performance trends, create custom dashboards, and set up automated alarms based on performance thresholds.

For more information about configuring the CloudWatch agent, see the following:
+ [ Create the CloudWatch agent configuration file](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html)
+ [ Collect Amazon EBS NVMe driver metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-metrics-EBS-Collect.html)

With the Amazon CloudWatch Observability EKS add-on version `4.1.0` and later, the statistics are automatically collected when the Amazon EBS CSI driver metrics are enabled. For more information, see [ Amazon EBS NVMe driver metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-metrics-enhanced-EKS.html#Container-Insights-metrics-EBS).

------
#### [ ebsnvme script ]

The `ebsnvme` script can be found in the [ amazon-ec2-utils Github repo](https://github.com/amazonlinux/amazon-ec2-utils).

**To access the statistics**

1. Connect to the instance to which the volume is attached.

1. Download the `ebsnvme` script from the `amazon-ec2-utils` Github repo.

   ```
   wget https://raw.githubusercontent.com/amazonlinux/amazon-ec2-utils/refs/heads/main/ebsnvme
   ```

1. Modify the permissions for the script to make it executable.

   ```bash
   sudo chmod +x ./ebsnvme
   ```

1. Run the `ebsnvme` script and specify the device name for the volume.

   ```bash
   sudo ./ebsnvme stats /dev/{{nvme0n1}}
   ```

------
#### [ nvme-cli tool ]

**To access the statistics**

1. Connect to the instance to which the volume is attached.

1. Amazon Linux AMIs released after November 12, 2024 include the latest version of the `nvme-cli` tool. If you are using an older Amazon Linux AMI, update the `nvme-cli` tool.

   ```bash
   sudo yum install nvme-cli
   ```

1. Run the following command and specify the device name for the volume.

   ```
   nvme amzn stats /dev/{{nvme0n1}}
   ```

------
#### [ Prometheus ]

You can monitor the statistics with Prometheus, an open-source monitoring application, and Amazon Managed Service for Prometheus. This makes it easier to monitor Amazon EBS volumes across container and Kubernetes environments at scale. With Amazon EBS CSI driver version v1.37.0 and later, the detailed performance statistics are exposed as a Prometheus-compatible `/metrics` endpoint for exporting into Prometheus.

For more information, see [Ingest metrics to your Amazon Managed Service for Prometheus workspace](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-ingest-methods.html) in the *Amazon Managed Service for Prometheus User Guide*.

------

### Windows instances
<a name="nvme-stat-access-windows"></a>

------
#### [ nvme\_amzn.exe tool ]

**To access the statistics**

1. Connect to the instance to which the volume is attached.

1. Make sure that you're using AWSNVMe driver version `1.7.0` or later. For more information about updating the AWSNVMe driver, see [AWS NVMe drivers](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/aws-nvme-drivers.html).

1. Get the disk number for the EBS volume. For more information, see [Map Amazon EBS volumes to NVMe device names](https://docs.aws.amazon.com/ebs/latest/userguide/identify-nvme-ebs-device.html)

1. Run the following command as Administrator and specify the disk number for the volume.

   ```
   .\nvme_amzn.exe stats {{disk_number}}
   ```

------