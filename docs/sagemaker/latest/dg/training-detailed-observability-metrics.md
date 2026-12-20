

# OTel metrics reference for training jobs

## Labels on every metric
<a name="training-detailed-observability-metrics-labels"></a>

Every metric has the following labels.


| Label | Description | Example | 
| --- | --- | --- | 
| @resource.aws.sagemaker.training\_job.name | Training job name | my-training-job | 
| @resource.cloud.resource\_id | Training job ARN | arn:aws:sagemaker:us-west-2:111122223333:training-job/my-training-job | 
| @resource.host.name | The host's name in the job's cluster | algo-1 | 
| @resource.host.type | The host's instance type | ml.p5.48xlarge | 
| @resource.aws.sagemaker.training\_job.instance\_group.name | The host's instance group. Jobs without instance groups use homogeneousCluster. | homogeneousCluster | 
| @resource.aws.sagemaker.training\_job.metric\_groups | The metric groups that the host collects | DcgmMetrics,HostMetrics | 
| @resource.service.name | The exporter that produced the metric | dcgm-exporter, node-exporter, nccl-exporter | 
| @instrumentation.@name | Instrumentation scope. It always has this value. | amazon-sagemaker-training-job-observability | 
| @aws.account, @aws.region | Added by CloudWatch | 111122223333, us-west-2 | 

## GPU metrics (DcgmMetrics)
<a name="training-detailed-observability-metrics-gpu"></a>

Labels: `gpu` (GPU index, such as `0`), `UUID` and `gpu_uuid` (GPU UUID), `device` (such as `nvidia0`), and `modelName` (such as `NVIDIA A100-SXM4-40GB`).

A GPU reports only the fields that it supports. For example, NVIDIA A100 GPUs don't report the retired page fields or three of the NVLink recovery counters. `DCGM_FI_DEV_XID_ERRORS` appears after a GPU reports its first XID error.


**GPU metrics at the `BASIC` level**  

| Category | Metric | Type | Description | 
| --- | --- | --- | --- | 
| Utilization | DCGM\_FI\_DEV\_GPU\_UTIL | Gauge | GPU utilization (%) | 
| Utilization | DCGM\_FI\_DEV\_MEM\_COPY\_UTIL | Gauge | Memory utilization (%) | 
| Utilization | DCGM\_FI\_DEV\_ENC\_UTIL | Gauge | Encoder utilization (%) | 
| Utilization | DCGM\_FI\_DEV\_DEC\_UTIL | Gauge | Decoder utilization (%) | 
| Memory | DCGM\_FI\_DEV\_FB\_USED | Gauge | Framebuffer memory used (MiB) | 
| Memory | DCGM\_FI\_DEV\_FB\_FREE | Gauge | Framebuffer memory free (MiB) | 
| Clocks | DCGM\_FI\_DEV\_SM\_CLOCK | Gauge | SM clock (MHz) | 
| Clocks | DCGM\_FI\_DEV\_MEM\_CLOCK | Gauge | Memory clock (MHz) | 
| Temperature and power | DCGM\_FI\_DEV\_GPU\_TEMP | Gauge | GPU temperature (°C) | 
| Temperature and power | DCGM\_FI\_DEV\_MEMORY\_TEMP | Gauge | Memory temperature (°C) | 
| Temperature and power | DCGM\_FI\_DEV\_POWER\_USAGE | Gauge | Power draw (W) | 
| Temperature and power | DCGM\_FI\_DEV\_ENFORCED\_POWER\_LIMIT | Gauge | Power limit that the driver enforces (W) | 
| Temperature and power | DCGM\_FI\_DEV\_TOTAL\_ENERGY\_CONSUMPTION | Counter | Energy used (mJ) | 
| Throttling | DCGM\_FI\_DEV\_POWER\_VIOLATION | Counter | Time throttled by the power limit (ns) | 
| Throttling | DCGM\_FI\_DEV\_THERMAL\_VIOLATION | Counter | Time throttled by temperature (ns) | 
| Errors | DCGM\_FI\_DEV\_XID\_ERRORS | Gauge | The last XID error that the GPU reported | 
| Errors | DCGM\_FI\_DEV\_PCIE\_REPLAY\_COUNTER | Counter | PCIe retries | 
| Errors | DCGM\_FI\_DEV\_CORRECTABLE\_REMAPPED\_ROWS | Counter | Memory rows remapped for correctable errors | 
| Errors | DCGM\_FI\_DEV\_UNCORRECTABLE\_REMAPPED\_ROWS | Counter | Memory rows remapped for uncorrectable errors | 
| Errors | DCGM\_FI\_DEV\_ROW\_REMAP\_FAILURE | Gauge | Whether row remapping failed | 
| Interconnect | DCGM\_FI\_DEV\_NVLINK\_BANDWIDTH\_TOTAL | Gauge | NVLink throughput, all lanes (MB/s) | 
| Interconnect | DCGM\_FI\_PROF\_NVLINK\_TX\_BYTES, DCGM\_FI\_PROF\_NVLINK\_RX\_BYTES | Gauge | NVLink transmit and receive rate, data only (bytes/s) | 
| Interconnect | DCGM\_FI\_PROF\_PCIE\_TX\_BYTES, DCGM\_FI\_PROF\_PCIE\_RX\_BYTES | Gauge | PCIe transmit and receive rate, including headers (bytes/s) | 
| Activity | DCGM\_FI\_PROF\_GR\_ENGINE\_ACTIVE | Gauge | Fraction of time the graphics engine is active | 
| Activity | DCGM\_FI\_PROF\_PIPE\_TENSOR\_ACTIVE | Gauge | Fraction of cycles the tensor pipe is active | 
| Activity | DCGM\_FI\_PROF\_DRAM\_ACTIVE | Gauge | Fraction of cycles the memory interface is active | 
| Other | DCGM\_FI\_DEV\_VGPU\_LICENSE\_STATUS | Gauge | vGPU license status | 


**GPU metrics that `ADVANCED` adds**  

| Category | Metric | Type | Description | 
| --- | --- | --- | --- | 
| Throttling | DCGM\_FI\_DEV\_SYNC\_BOOST\_VIOLATION, DCGM\_FI\_DEV\_BOARD\_LIMIT\_VIOLATION, DCGM\_FI\_DEV\_LOW\_UTIL\_VIOLATION, DCGM\_FI\_DEV\_RELIABILITY\_VIOLATION | Counter | Time throttled by sync boost, board limits, low utilization, and reliability limits (ns) | 
| ECC | DCGM\_FI\_DEV\_ECC\_SBE\_VOL\_TOTAL, DCGM\_FI\_DEV\_ECC\_DBE\_VOL\_TOTAL | Counter | Single-bit and double-bit ECC errors (volatile counters, which reset when the driver reloads) | 
| ECC | DCGM\_FI\_DEV\_ECC\_SBE\_AGG\_TOTAL, DCGM\_FI\_DEV\_ECC\_DBE\_AGG\_TOTAL | Counter | Single-bit and double-bit ECC errors (aggregate counters, which persist) | 
| Retired pages | DCGM\_FI\_DEV\_RETIRED\_SBE, DCGM\_FI\_DEV\_RETIRED\_DBE | Counter | Memory pages retired because of single-bit and double-bit errors | 
| Retired pages | DCGM\_FI\_DEV\_RETIRED\_PENDING | Gauge | 1 when pages are waiting to be retired | 
| NVLink errors | DCGM\_FI\_DEV\_NVLINK\_CRC\_FLIT\_ERROR\_TOTAL, DCGM\_FI\_DEV\_NVLINK\_CRC\_DATA\_ERROR\_TOTAL, DCGM\_FI\_DEV\_NVLINK\_CRC\_ERROR\_TOTAL, DCGM\_FI\_DEV\_NVLINK\_REPLAY\_ERROR\_TOTAL, DCGM\_FI\_DEV\_NVLINK\_RECOVERY\_ERROR\_TOTAL | Counter | NVLink CRC, replay, and recovery errors, all lanes | 
| NVLink errors | DCGM\_FI\_DEV\_NVLINK\_RECOVERY\_EVENT\_TOTAL, DCGM\_FI\_DEV\_NVLINK\_RECOVERY\_SUCCESSFUL\_TOTAL, DCGM\_FI\_DEV\_NVLINK\_RECOVERY\_FAILED\_TOTAL | Counter | NVLink recovery events, and how many succeeded and failed | 
| NVLink | DCGM\_FI\_DEV\_NVLINK\_BANDWIDTH\_L0 | Gauge | NVLink lane 0 throughput (MB/s) | 
| Activity | DCGM\_FI\_PROF\_SM\_ACTIVE | Gauge | Fraction of cycles an SM has at least one warp | 
| Activity | DCGM\_FI\_PROF\_SM\_OCCUPANCY | Gauge | Warps resident on an SM, as a fraction of the maximum | 
| Activity | DCGM\_FI\_PROF\_PIPE\_FP64\_ACTIVE, DCGM\_FI\_PROF\_PIPE\_FP32\_ACTIVE, DCGM\_FI\_PROF\_PIPE\_FP16\_ACTIVE | Gauge | Fraction of cycles the FP64, FP32, and FP16 pipes are active | 

## Host metrics (HostMetrics)
<a name="training-detailed-observability-metrics-host"></a>

These come from the Prometheus node exporter. Each host sends one CPU time series per vCPU and mode, so instances with many vCPUs send more data points.


**Host metrics at the `BASIC` level**  

| Metrics | Labels | Description | 
| --- | --- | --- | 
| node\_cpu\_seconds\_total, node\_cpu\_guest\_seconds\_total | cpu, mode | Time each vCPU spent in each mode (s) | 
| node\_memory\_<field>\_bytes, such as node\_memory\_MemTotal\_bytes and node\_memory\_MemAvailable\_bytes | None | Memory, from /proc/meminfo | 
| node\_vmstat\_oom\_kill | None | Out-of-memory kills | 
| node\_vmstat\_pgfault, node\_vmstat\_pgmajfault, node\_vmstat\_pgpgin, node\_vmstat\_pgpgout, node\_vmstat\_pswpin, node\_vmstat\_pswpout | None | Page faults, paging, and swapping | 
| node\_disk\_\*, such as node\_disk\_read\_bytes\_total, node\_disk\_written\_bytes\_total and node\_disk\_io\_time\_seconds\_total | device | Disk I/O per device | 

`ADVANCED` adds the node exporter's other default collectors and three more:


**Host metrics that `ADVANCED` adds**  

| Area | Metrics | 
| --- | --- | 
| Load and pressure | node\_load1, node\_load5, node\_load15, node\_pressure\_\* | 
| Processes and scheduling | node\_processes\_\*, node\_procs\_running, node\_procs\_blocked, node\_context\_switches\_total, node\_forks\_total, node\_intr\_total, node\_schedstat\_\* | 
| Memory | node\_memory\_numa\_\*, node\_cgroups\_\* | 
| Devices and filesystems | node\_nvme\_\*, node\_xfs\_\*, node\_filefd\_\*, node\_cooling\_device\_\* | 
| Network stack | node\_softnet\_\* | 
| System | node\_time\_\*, node\_timex\_\*, node\_boot\_time\_seconds, node\_entropy\_\*, node\_uname\_info, node\_dmi\_info, node\_selinux\_enabled | 

## Network metrics (NetworkMetrics)
<a name="training-detailed-observability-metrics-network"></a>

Labels: `device` (EFA device, such as `rdmap32s27`) and `port`.

The following table lists the network metrics.


| Metrics | Description | 
| --- | --- | 
| node\_amazonefa\_tx\_bytes, node\_amazonefa\_rx\_bytes | Bytes transmitted and received | 
| node\_amazonefa\_tx\_pkts, node\_amazonefa\_rx\_pkts | Packets transmitted and received | 
| node\_amazonefa\_rx\_drops | Packets that were received and then dropped | 
| node\_amazonefa\_send\_bytes, node\_amazonefa\_send\_wrs | Bytes and packets sent with send operations | 
| node\_amazonefa\_recv\_bytes, node\_amazonefa\_recv\_wrs | Bytes and packets received by send operations | 
| node\_amazonefa\_rdma\_read\_wrs, node\_amazonefa\_rdma\_read\_bytes | Completed RDMA read operations, and the bytes they received | 
| node\_amazonefa\_rdma\_read\_resp\_bytes | Bytes sent in response to RDMA read operations | 
| node\_amazonefa\_rdma\_write\_wrs | Completed RDMA write operations | 
| node\_amazonefa\_rdma\_write\_bytes | Bytes that other instances wrote to this one with RDMA write operations | 
| node\_amazonefa\_rdma\_write\_recv\_bytes | Bytes received by RDMA write operations | 
| node\_amazonefa\_rdma\_read\_wr\_err, node\_amazonefa\_rdma\_write\_wr\_err | RDMA read and write operations that had local or remote errors | 
| node\_amazonefa\_retrans\_bytes, node\_amazonefa\_retrans\_pkts | Bytes and packets that EFA's Scalable Reliable Datagram (SRD) protocol retransmitted | 
| node\_amazonefa\_retrans\_timeout\_events | Times that SRD traffic timed out, which changed the network path | 
| node\_amazonefa\_impaired\_remote\_conn\_events | Times that an SRD connection became impaired, which lowered its throughput limit | 
| node\_amazonefa\_unresponsive\_remote\_events | Times that a remote SRD connection didn't respond | 
| node\_amazonefa\_info | Device information | 
| node\_amazonefa\_lifespan | Not a network statistic. You can ignore it. | 

According to the *Amazon EC2 User Guide*, instance types on Nitro v4 and later report the retransmission and remote connection counters. For more information about EFA metrics, see [Monitor an Elastic Fabric Adapter](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa-working-monitor.html) in the *Amazon EC2 User Guide*.

## NCCL metrics (NcclMetrics)
<a name="training-detailed-observability-metrics-nccl"></a>

The following table lists the NCCL metrics.


| Metric | Description | 
| --- | --- | 
| nccl\_bus\_bandwidth\_gbs | Bus bandwidth of collective operations (GB/s) | 
| nccl\_collective\_exec\_time\_microseconds | Execution time of collective operations (µs) | 
| nccl\_p2p\_bus\_bandwidth\_gbs | Bus bandwidth of point-to-point (send and receive) operations (GB/s), if the training uses them | 
| nccl\_p2p\_exec\_time\_microseconds | Execution time of point-to-point (send and receive) operations (µs), if the training uses them | 

NCCL metrics also have the following labels.


| Label | Description | Example | 
| --- | --- | --- | 
| gpu | The GPU, as NCCL names it | GPU0 | 
| gpu\_uuid | GPU UUID, the same value as the GPU metrics' gpu\_uuid | GPU-a1b2c3d4-5678-90ab-cdef-EXAMPLE11111 | 
| collective | Collective operation | AllReduce | 
| p2p\_operation | Point-to-point operation, on the nccl\_p2p\_\* metrics | Send, Recv | 
| message\_size | Message size range | 256-257MB | 
| algo\_proto | NCCL algorithm and protocol | TREE\_SIMPLE | 
| nranks, n\_nodes | Ranks and nodes in the communicator | 16, 2 | 
| comm\_name | Communicator name | unknown when not set | 
+ Point-to-point metrics appear only when your code runs sends and receives, such as in pipeline parallelism.
+ To match NCCL metrics with GPU metrics, use `gpu_uuid`. The `gpu` labels differ: NCCL metrics name the first GPU `GPU0`, and GPU metrics name it `0`.

## Errors
<a name="training-detailed-observability-metrics-errors"></a>

The **Errors** tables on the training job's **Observability** tab and in SageMaker AI Insights list the errors in this section. NCCL metrics don't include error metrics.

### XID errors
<a name="training-observability-error-xid"></a>

The NVIDIA driver reported an error on the GPU. `DCGM_FI_DEV_XID_ERRORS` (`DcgmMetrics`) reports it, with the XID code in the `err_code` label and a description in `err_msg`. For information about XID error codes, see [Xid Errors](https://docs.nvidia.com/deploy/xid-errors/latest/index.html) in the NVIDIA documentation.

### Row remap failures
<a name="training-observability-error-row-remap"></a>

The GPU couldn't replace a memory row that has errors. `DCGM_FI_DEV_ROW_REMAP_FAILURE` (`DcgmMetrics`) is 1. For more information about row remapping, see [NVIDIA GPU Memory Error Management](https://docs.nvidia.com/deploy/a100-gpu-mem-error-mgmt/latest/index.html) in the NVIDIA documentation.

### Uncorrectable ECC errors
<a name="training-observability-error-ecc"></a>

GPU memory had a double-bit error that ECC couldn't correct. `DCGM_FI_DEV_ECC_DBE_VOL_TOTAL` (`DcgmMetrics`, `ADVANCED`) counts them. For more information about ECC errors, see [NVIDIA GPU Memory Error Management](https://docs.nvidia.com/deploy/a100-gpu-mem-error-mgmt/latest/index.html) in the NVIDIA documentation.

### NVLink recovery errors
<a name="training-observability-error-nvlink"></a>

The GPU's NVLink links had recovery errors. `DCGM_FI_DEV_NVLINK_RECOVERY_ERROR_TOTAL` (`DcgmMetrics`, `ADVANCED`) counts them. On NVIDIA Blackwell GPUs, `DCGM_FI_DEV_NVLINK_RECOVERY_EVENT_TOTAL` counts them instead. For more information about the NVLink fields, see [Field Identifiers](https://docs.nvidia.com/datacenter/dcgm/latest/dcgm-api/dcgm-api-field-ids.html) in the NVIDIA DCGM documentation.

### EFA RDMA errors
<a name="training-observability-error-efa-rdma"></a>

RDMA read or write operations on an EFA device failed with local or remote errors. `node_amazonefa_rdma_read_wr_err` and `node_amazonefa_rdma_write_wr_err` (`NetworkMetrics`) count them. For more information about EFA metrics, see [Monitor an Elastic Fabric Adapter](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa-working-monitor.html) in the *Amazon EC2 User Guide*.

### EFA impaired connections
<a name="training-observability-error-efa-impaired"></a>

A connection to another host became impaired, and its throughput was limited. `node_amazonefa_impaired_remote_conn_events` (`NetworkMetrics`) counts these events. For more information about EFA metrics, see [Monitor an Elastic Fabric Adapter](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa-working-monitor.html) in the *Amazon EC2 User Guide*.

### EFA unresponsive connections
<a name="training-observability-error-efa-unresponsive"></a>

A connection to another host stopped responding. `node_amazonefa_unresponsive_remote_events` (`NetworkMetrics`) counts these events. For more information about EFA metrics, see [Monitor an Elastic Fabric Adapter](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa-working-monitor.html) in the *Amazon EC2 User Guide*.

### Out-of-memory kills
<a name="training-observability-error-oom"></a>

The host ran out of memory, and the Linux kernel stopped a process. `node_vmstat_oom_kill` (`HostMetrics`) counts these kills.