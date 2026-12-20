

# Finding hot keys

ElastiCache supports hot key detection through the `HOTKEYS` command, which reports the keys that clients access most often on a node. A single hot key can overwhelm the node that serves it while the other nodes in the cluster have spare capacity.

Hot key detection is off by default. You turn it on with the `hotkeys-top-k` parameter, and you read the results from each node with the `HOTKEYS GET` command.

**Note**  
Hot key detection requires Valkey 9.2 or later.
Hot key detection is available for node-based clusters only.

## Hot key data and CloudWatch
<a name="hot-keys-cloudwatch"></a>

ElastiCache doesn't publish hot key data to CloudWatch. Each node tracks the keys that it serves and keeps the result of its last completed window in memory. `HOTKEYS GET` returns that result for the node that you run it on. Run the command on each node to check a cluster. Start with the node that has the highest `EngineCPUUtilization`. You get a history by running the command on a schedule and storing the replies.

## Hot key parameters
<a name="hot-keys-parameters"></a>


**Hot key parameters**  

| Parameter | Default | Valid values | Description | 
| --- | --- | --- | --- | 
| hotkeys-top-k | 0 | 0 to 1,000 | The number of keys that each node tracks and reports. 0 turns hot key detection off. | 
| hotkeys-sampling-percentage | 1 | 1 to 100 | The percentage of key accesses that each node samples. | 
| hotkeys-window-seconds | 1 | 1 to 300 | The length of the measurement window, in seconds. | 

Keys with a larger share of the node's key accesses are more likely to appear in the reply. A `hotkeys-top-k` value of 16 suits most workloads. Increase `hotkeys-top-k` to find keys with a smaller share. You can leave the other two parameters at their defaults.

## Turning on hot key detection
<a name="hot-keys-turning-on"></a>

Set `hotkeys-top-k` to a value from 1 to 1,000 in a custom `valkey9` parameter group. Apply the parameter group to your cluster. The following AWS CLI command sets `hotkeys-top-k` to 16 in a parameter group named `my-valkey9-params`.

```
aws elasticache modify-cache-parameter-group \
    --cache-parameter-group-name my-valkey9-params \
    --parameter-name-values "ParameterName=hotkeys-top-k,ParameterValue=16"
```

The change takes effect immediately, without a reboot. `HOTKEYS GET` returns data after the first window completes.

For more information about custom parameter groups, see [Configuring engine parameters using ElastiCache parameter groups](ParameterGroups.md).

## Viewing hot keys
<a name="hot-keys-viewing"></a>

Connect to a node with `valkey-cli`. Run `HOTKEYS GET`. Each entry of the reply has a key, its database, and the estimated number of accesses per second (`qps`) during the last completed window. The following reply is from a node that serves about 57,500 requests per second, with `hotkeys-top-k` set to 16. It shows the first 3 of 16 entries.

```
HOTKEYS GET
 1) 1) "key"
    2) "inventory:sku-48213"
    3) "db"
    4) (integer) 0
    5) "qps"
    6) (integer) 12779
 2) 1) "key"
    2) "leaderboard:daily"
    3) "db"
    4) (integer) 0
    5) "qps"
    6) (integer) 3993
 3) 1) "key"
    2) "user:000000171955"
    3) "db"
    4) (integer) 0
    5) "qps"
    6) (integer) 1597
...
```

The first two entries are hot keys. The remaining entries, such as `user:000000171955`, fill the list with keys that the node sampled. They report similar `qps` values that are not their real access rates. `user:000000171955` receives 0.2 requests per second in this example. Run `HOTKEYS GET` more than once before you act on an entry. A hot key stays in the reply, and the other entries change from one reply to the next.

`HOTKEYS GET` returns an empty array when hot key detection is off, before the first window completes, and after a window with no key accesses.

## Hot key commands
<a name="hot-keys-commands"></a>

`HOTKEYS GET` and `HOTKEYS RESET` are in the `@admin`, `@dangerous`, and `@slow` ACL categories. If a user's access string excludes any of these categories, for example `-@dangerous`, the user gets a `NOPERM` error. To let that user run the commands, add `+hotkeys|get` and, if needed, `+hotkeys|reset` to the access string. For more information, see [Role-Based Access Control (RBAC)](Clusters.RBAC.md) and [Hot key tracking](https://valkey.io/topics/hotkeys/) on the Valkey.io website.


**Hot key commands**  

| Name | Description | 
| --- | --- | 
| [HOTKEYS GET](https://valkey.io/commands/hotkeys-get/) | Returns the hot keys of the last completed window, ordered by qps. | 
| [HOTKEYS RESET](https://valkey.io/commands/hotkeys-reset/) | Clears the hot key statistics on the node. | 