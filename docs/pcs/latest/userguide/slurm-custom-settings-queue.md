

# Custom Slurm settings for AWS PCS queues

The following custom Slurm settings are supported at the queue level:

**Important**  
QOS values referenced in `AllowQos`, `DenyQos`, or `QOS` settings must already exist in the Slurm accounting database. Otherwise, Slurm might fail to apply the configuration. For more information about Slurm accounting, see [Slurm accounting in AWS PCS](slurm-accounting.md).
+ [AllowAccounts](https://slurm.schedmd.com/slurm.conf.html#OPT_AllowAccounts)
+ [AllowQos](https://slurm.schedmd.com/slurm.conf.html#OPT_AllowQoS)
+ [Default](https://slurm.schedmd.com/slurm.conf.html#OPT_Default)
+ [DefaultTime](https://slurm.schedmd.com/slurm.conf.html#OPT_DefaultTime)
+ [DefCpuPerGPU](https://slurm.schedmd.com/slurm.conf.html#OPT_DefCpuPerGPU_1)
+ [DefMemPerGPU](https://slurm.schedmd.com/slurm.conf.html#OPT_DefMemPerGPU_1)
**Note**  
You can set `DefMemPerGPU` on a queue together with `DefMemPerCPU` on the cluster. Jobs that use GPUs then get `DefMemPerGPU`, and other jobs get `DefMemPerCPU`.
+ [DenyAccounts](https://slurm.schedmd.com/slurm.conf.html#OPT_DenyAccounts)
+ [DenyQos](https://slurm.schedmd.com/slurm.conf.html#OPT_DenyQoS)
+ [Exclusive](https://slurm.schedmd.com/slurm.conf.html#OPT_Exclusive)
**Note**  
`Exclusive` replaces `ExclusiveUser` and `OverSubscribe=EXCLUSIVE`. `Exclusive=NODE` and `Exclusive=TOPO` imply `OverSubscribe=NO`.
+ [ExclusiveUser](https://slurm.schedmd.com/slurm.conf.html#OPT_ExclusiveUser)
**Note**  
Slurm deprecates `ExclusiveUser` from version 26.05 in favor of `Exclusive`. AWS PCS continues to support it, but we recommend that you migrate to `Exclusive`.
+ [GraceTime](https://slurm.schedmd.com/slurm.conf.html#OPT_GraceTime)
+ [MaxCPUsPerNode](https://slurm.schedmd.com/slurm.conf.html#OPT_MaxCPUsPerNode)
**Note**  
This setting limits the CPUs on each node that jobs in this queue can use. It is most useful when a compute node group is in more than one queue. For example, a CPU queue and a GPU queue can use the same nodes.
+ [MaxMemPerNode](https://slurm.schedmd.com/slurm.conf.html#OPT_MaxMemPerNode_1)
**Note**  
If you don't set `MaxMemPerNode` or you set it to 0, the queue uses the cluster value. A job without `--mem` requests all the memory of the node, unless it gets a default value. Jobs get the default from the cluster `DefMemPerCPU`, or from `DefMemPerGPU` when they use GPUs. Slurm doesn't run a job that requests all the node memory when `MaxMemPerNode` is less than the node memory.
+ [MaxTime](https://slurm.schedmd.com/slurm.conf.html#OPT_MaxTime)
+ [OverSubscribe](https://slurm.schedmd.com/slurm.conf.html#OPT_OverSubscribe)
+ [OverTimeLimit](https://slurm.schedmd.com/slurm.conf.html#OPT_OverTimeLimit)
+ [PowerDownOnIdle](https://slurm.schedmd.com/slurm.conf.html#OPT_PowerDownOnIdle)
+ [PreemptMode](https://slurm.schedmd.com/slurm.conf.html#OPT_PreemptMode)
+ [PriorityJobFactor](https://slurm.schedmd.com/slurm.conf.html#OPT_PriorityJobFactor)
+ [PriorityTier](https://slurm.schedmd.com/slurm.conf.html#OPT_PriorityTier)
+ [QOS](https://slurm.schedmd.com/slurm.conf.html#OPT_QOS)
+ [SelectTypeParameters](https://slurm.schedmd.com/slurm.conf.html#OPT_SelectTypeParameters_1)
**Note**  
AWS PCS supports the `CR_Core`, `CR_Core_Memory`, `CR_Socket`, and `CR_Socket_Memory` values. AWS PCS supports the `CR_Socket` and `CR_Socket_Memory` values on Slurm version 25.11 and later.  
Slurm uses the queue value only when the cluster-level `SelectTypeParameters` value is `CR_Core`, `CR_Core_Memory`, `CR_Socket`, or `CR_Socket_Memory`. If the cluster-level value is `CR_CPU` (the default) or `CR_CPU_Memory`, Slurm ignores the queue value.
+ [Topology](https://slurm.schedmd.com/slurm.conf.html#OPT_Topology)
**Note**  
Available from Slurm 26.05. Accepted values are `network-tree`, which enables network topology-aware scheduling for the queue, and `flat`, which is the default. You can't set `Topology` on a queue with UltraServer compute node groups. For more information, see [Network topology-aware scheduling in AWS PCS](network-topology.md).
+ [TRESBillingWeights](https://slurm.schedmd.com/slurm.conf.html#OPT_TRESBillingWeights)