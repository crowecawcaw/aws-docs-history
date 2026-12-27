

# Detecting incompatible commands before enabling cluster mode

In compatible mode, the cluster accepts commands that it rejects after you enable cluster mode. Each node counts these commands so that you can find and fix them before you enable cluster mode.

To view the counters, connect to a node and run the following Valkey or Redis OSS command:

```
INFO PermissiveClusterApi
```

The following example output shows the counters:

```
# PermissiveClusterApi
permissive_cluster_api_enabled:1
permissive_cluster_api_by_option_of_sort_incompatible_call:0
permissive_cluster_api_get_option_of_sort_incompatible_call:0
permissive_cluster_api_non_readonly_client_incompatible_call:52
permissive_cluster_api_cross_slots_incompatible_call:6
permissive_cluster_api_hash_slot_not_served:0
```

Each node keeps its own counters, so run the command on every node in the cluster, including replicas. The counters reset to 0 when the cluster changes to compatible mode.

The fields have the following meanings:

`permissive_cluster_api_enabled`  
`1` if the cluster is in compatible mode. Otherwise, `0`.

`permissive_cluster_api_cross_slots_incompatible_call`  
The number of multi-key commands, such as `MGET` or `MSET`, whose keys map to different hash slots. After you enable cluster mode, these commands fail with a `CROSSSLOT` error. To fix them, use hash tags so that the keys map to the same slot, or send one command for each slot.

`permissive_cluster_api_by_option_of_sort_incompatible_call`  
The number of `SORT` commands with a `BY` pattern that can map to a different hash slot than the sorted key. After you enable cluster mode, these commands fail.

`permissive_cluster_api_get_option_of_sort_incompatible_call`  
The number of `SORT` commands with a `GET` pattern that can map to a different hash slot than the sorted key. After you enable cluster mode, these commands fail.

`permissive_cluster_api_non_readonly_client_incompatible_call`  
The number of commands from connections that didn't send the `READONLY` command. After you enable cluster mode, a replica redirects read commands from these connections to the primary with a `MOVED` reply. These commands don't fail. To keep reading from replicas, configure your client to send `READONLY`.

`permissive_cluster_api_hash_slot_not_served`  
The number of commands for a hash slot that isn't assigned to a node yet. A small value that doesn't increase doesn't require action.

If you deliver engine logs, each node also writes a `NOTICE` entry to the engine log when it detects one of these commands. The entry includes the command name and the total count since the change to compatible mode started. Each node writes at most one entry each minute for each counter. For more information about engine log delivery, see [Log delivery](Log_Delivery.md).

**Important**  
You can't modify a cluster while it's in compatible mode. To use engine logs, enable engine log delivery before you change the cluster to compatible mode.

Before you enable cluster mode, run your workload in compatible mode for a representative period. Then confirm that the `permissive_cluster_api_cross_slots_incompatible_call`, `permissive_cluster_api_by_option_of_sort_incompatible_call`, and `permissive_cluster_api_get_option_of_sort_incompatible_call` counters don't increase on any node.