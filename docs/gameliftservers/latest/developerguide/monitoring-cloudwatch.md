

# Monitor Amazon GameLift Servers with Amazon CloudWatch

You can monitor Amazon GameLift Servers using Amazon CloudWatch, an AWS service that collects raw data and processes it into readable, near real-time metrics. These statistics are kept for 15 months to provide a historical perspective on how your game server hosting with Amazon GameLift Servers is performing. You can set alarms that watch for certain thresholds and send notifications or take actions when those thresholds are met. For more information, see the [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/).

For enhanced server-side observability with detailed telemetry metrics, Amazon GameLift Servers also supports monitoring through [Amazon Managed Service for Prometheus](https://docs.aws.amazon.com/prometheus/latest/userguide/what-is-Amazon-Managed-Service-Prometheus.html) and [Amazon Managed Grafana](https://docs.aws.amazon.com/grafana/latest/userguide/what-is-Amazon-Managed-Service-Grafana.html). These telemetry metrics provide detailed server performance data including:
+ **Server Timings:** Server Delta Time (consistency of server tick rate), Server Tick Rate (updates per second), Server Tick Time (processing time per tick), and Server World Tick Time (game world update time)
+ **Network Metrics:** Connections (total network connections), Network I/O in Bytes and Packets (data transfer statistics), and Packet Loss (transmission failure percentage)
+ **Memory Metrics:** Memory Usage in Units (total memory consumption) and Physical Memory Usage as percentage (memory utilization)
+ **CPU Usage:** CPU Usage percentage (resource utilization by game server process)

For implementation guides specific to your SDK or plugin, see [Monitor with server telemetry metrics](monitoring-gamelift-servers-metrics.md).

The following tables list the metrics and dimensions for Amazon GameLift Servers. All metrics that are available in CloudWatch are also available in the Amazon GameLift Servers console, which provides the data as a set of customizable graphs. To access CloudWatch metrics for your games, use the AWS Management Console, the AWS CLI, or the CloudWatch API. 

If a metric does not have a location, it uses the home location.

## Dimensions for Amazon GameLift Servers metrics
<a name="billing-metricdimensions-fleet"></a>

Amazon GameLift Servers supports filtering metrics by the following dimensions.


| Dimension | Description | 
| --- | --- | 
| `Location` | Filter metrics for a fleet deployment location. If a metric does not have a location, it uses the home location. | 
| `FleetId` | Filter metrics for a single fleet. This dimension can be used with all fleet metrics for instances, server processes, game sessions, and player sessions.  | 
| `MetricGroups` | Filter metrics for a collection of fleets. Add a fleet to a metric group by adding the metric group name to the fleet's attributes (see [UpdateFleetAttributes()](https://docs.aws.amazon.com/gamelift/latest/apireference/API_UpdateFleetAttributes.html)). This dimension can be used with all fleet metrics for instances, server processes, game sessions, and player sessions. | 
| `QueueName` | Filter metrics for a single queue. This dimension is used with metrics for game session queues only.  | 
| `ConfigurationName` | Filter metrics for a single matchmaking configuration. This dimension is used with metrics for matchmaking configurations.  | 
| `ConfigurationName-RuleName` | Filter metrics for an intersect of a matchmaking configuration and matchmaking rule. This dimension is used with metrics for matchmaking rules only.  | 
| `InstanceType` | Filter metrics for an EC2 instance type designation, such as "c4.large". This dimension is used with metrics for spot instances.  | 
| `OperatingSystem` | Filter metrics for an instance's operating system. This dimension is used with metrics for spot instances.  | 
| `GameServerGroup` | Filter FleetIQ metrics for a game server group. | 
| `ContainerGroupType` | Filter container fleet metrics to distinguish between GameServer ContainerGroup metrics on the fleet location and PerInstance ContainerGroup metrics on the fleet location. This dimension is included for certain container fleet metrics (such as ContainerNetworkIn, ContainerStorageReadBytes) to allow you to distinguish between metrics for different container group types. | 

## Amazon GameLift Servers metrics for fleets
<a name="gamelift-metrics-fleet"></a>

The `Amazon GameLift` namespace includes the following metrics related to activity across a fleet or a group of fleets. Fleets are used with a managed Amazon GameLift Servers solution. The Amazon GameLift Servers service sends metrics to CloudWatch every minute. 

### Instances
<a name="gamelift-metrics-fleet-instances"></a>


| Metric | Description | 
| --- | --- | 
| `ActiveInstances` | Instances with ACTIVE status, which means they are running active server processes. The count includes idle instances and those that are hosting one or more game sessions. This metric measures current total instance capacity. This metric can be used with automatic scaling.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum<br />Dimensions: Location | 
| `DesiredInstances` | Target number of active instances that Amazon GameLift Servers is working to maintain in the fleet. With automatic scaling, this value is determined based on the scaling policies currently in force. Without automatic scaling, this value is set manually. This metric is not available when viewing data for fleet metric groups.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum<br />Dimensions: Location | 
| `IdleInstances` | Active instances that are currently hosting zero (0) game sessions. This metric measures capacity that is available but unused. This metric can be used with automatic scaling.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `InstanceTypeCapacityDeficit` | Number of instances that Amazon GameLift Servers can't launch in the fleet location because of insufficient available capacity for the fleet's instance type. The value is `DesiredInstances` minus the number of instances that Amazon GameLift Servers has launched or is launching. When enough capacity is available, the value is 0. This metric is not available when viewing data for fleet metric groups.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum<br />Dimensions: Location | 
| `MaxInstances` | Maximum number of instances that are allowed for the fleet. A fleet's instance maximum determines the capacity ceiling during manual or automatic scaling up. This metric is not available when viewing data for fleet metric groups.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `MinInstances` | Minimum number of instances allowed for the fleet. A fleet's instance minimum determines the capacity floor during manual or automatic scaling down. This metric is not available when viewing data for fleet metric groups.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `PercentIdleInstances` | Percentage of all active instances that are idle (calculated as `IdleInstances / ActiveInstances`). This metric can be used for automatic scaling.<br />Units: Percent<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `RecycledInstances` | Number of spot instances that have been recycled and replaced. Amazon GameLift Servers recycles spot instances that are not currently hosting game sessions and have a high probability of interruption. This metric is available for managed EC2 fleets only. <br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 
| `RecycledSpotInstances` | Number of spot instances that have been recycled and replaced. Amazon GameLift Servers recycles spot instances that are not currently hosting game sessions and have a high probability of interruption. This metric is available for container fleets only.<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 
| `InstanceSpotInterruptions` | Number of spot instances that have been interrupted.<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 
| `CPUUtilization` | *EC2 metric. For Amazon GameLift Servers this metric represents hardware performance across all active instances in a fleet location.* The percentage of physical CPU time that Amazon EC2 uses to run the instance, which includes time spent to run both the user code and Amazon EC2 code. Tools in your operating system can show a different percentage than CloudWatch due to factors such as legacy device simulation, configuration of non-legacy devices, interrupt-heavy workloads, live migration, and live update.<br />Units: Percent | 
| `NetworkIn` | *EC2 metric. For Amazon GameLift Servers this metric represents hardware performance across all active instances in a fleet location.* The number of bytes received on all network interfaces by the instance. This metric identifies the volume of incoming network traffic to an application on a single instance.<br />Units: Bytes | 
| `NetworkOut` | *EC2 metric. For Amazon GameLift Servers this metric represents hardware performance across all active instances in a fleet location.* The number of bytes sent out on all network interfaces by the instance. This metric identifies the volume of outgoing network traffic to an application on a single instance.<br />Units: Bytes | 
| `DiskReadBytes` | *EC2 metric. For Amazon GameLift Servers this metric represents hardware performance across all active instances in a fleet location.* Bytes read from all instance store volumes available to the instance. This metric is used to determine the volume of the data the application reads from the hard disk of the instance. You can use it to determine the speed of the application.<br />Units: Bytes | 
| `DiskWriteBytes` | *EC2 metric. For Amazon GameLift Servers this metric represents hardware performance across all active instances in a fleet location.* Bytes written to all instance store volumes available to the instance. This metric is used to determine the volume of the data the application writes onto the hard disk of the instance. You can use it to determine the speed of the application.<br />Units: Bytes | 
| `DiskReadOps` | *EC2 metric. For Amazon GameLift Servers this metric represents hardware performance across all active instances in a fleet location.* Completed read operations from all instance store volumes available to the instance in a specified period of time. To calculate the average I/O operations per second (IOPS) for the period, divide the total operations in the period by the number of seconds in that period.<br />Units: Count | 
| `DiskWriteOps` | *EC2 metric. For Amazon GameLift Servers this metric represents hardware performance across all active instances in a fleet location.* Completed write operations to all instance store volumes available to the instance in a specified period of time. To calculate the average I/O operations per second (IOPS) for the period, divide the total operations in the period by the number of seconds in that period. <br />Units: Count | 

### Server processes
<a name="gamelift-metrics-fleet-processes"></a>


| Metric | Description | 
| --- | --- | 
| `ActiveServerProcesses` | Server processes with ACTIVE status, which means they are running and able to host game sessions. The count includes idle server processes and those that are hosting game sessions. This metric measures current total server process capacity.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `HealthyServerProcesses` | Active server processes that are reporting healthy. This metric is useful for tracking the overall health of the fleet's game servers.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `PercentHealthyServerProcesses` | Percentage of all active server processes that are reporting healthy (calculated as `HealthyServerProcesses / ActiveServerProcesses`).<br />Units: Percent<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `ServerProcessAbnormalTerminations` | Server processes that were shut down due to abnormal circumstances since the last report. This metric includes terminations that were initiated by the Amazon GameLift Servers service. This occurs when a server process stops responding, consistently reports failed health checks, or does not terminate cleanly (by calling [ ProcessEnding()](https://docs.aws.amazon.com/gamelift/latest/developerguide/integration-server-sdk-cpp-ref-actions.html#integration-server-sdk-cpp-ref-processending)).<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 
| `ServerProcessActivations` | Server processes that successfully transitioned from ACTIVATING to ACTIVE status since the last report. Server processes cannot host game sessions until they are active.<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 
| `ServerProcessTerminations` | Server processes that were shut down since the last report. This includes all server processes that transitioned to TERMINATED status for any reason, including normal and abnormal process terminations.<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 

### Game sessions
<a name="gamelift-metrics-fleet-games"></a>


| Metric | Description | 
| --- | --- | 
| `ActivatingGameSessions` | Game sessions with ACTIVATING status, which means they are in the process of starting up. Game sessions cannot host players until they are active. High numbers for a sustained period of time may indicate that game sessions are not transitioning from ACTIVATING to ACTIVE status. This metric can be used with automatic scaling.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `ActiveGameSessions` | Game sessions with ACTIVE status, which means they are able to host players, and are hosting zero or more players. This metric measures the total number of game sessions currently being hosted. This metric can be used with automatic scaling.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum<br />Dimensions: Location | 
| `AvailableGameSessions` | Active, healthy server processes that are not currently being used to host a game session and can start a new game session without a delay to spin up new server processes or instances. This metric can be used with automatic scaling. For fleets that limit concurrent game session activations, use the metric `ConcurrentActivatableGameSessions`. That metric more accurately represents the number of new game sessions that can start without any type of delay.  <br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `ConcurrentActivatableGameSessions` | Active, healthy server processes that are not currently being used to host a game session and can immediately start a new game session.<br />This metric differs from `AvailableGameSessions` in the following way: it does not count server processes that currently cannot activate a new game session because of limits on game session activations. (See the fleet [RuntimeConfiguration](https://docs.aws.amazon.com/gamelift/latest/apireference/API_RuntimeConfiguration.html) optional setting `MaxConcurrentGameSessionActivations`). For fleets that don't limit game session activations, this metric is identical to `AvailableGameSessions`. <br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `PercentAvailableGameSessions` | Percentage of game session slots on all active server processes (healthy or unhealthy) that are not currently being used (calculated as `AvailableGameSessions / [ActiveGameSessions + AvailableGameSessions + unhealthy server processes]`). This metric can be used with automatic scaling.<br />Units: Percent<br />Relevant CloudWatch statistics: Average<br />Dimensions: Location | 
| `GameSessionInterruptions` | Number of game sessions on spot instances that have been interrupted.<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 

### Player sessions
<a name="gamelift-metrics-fleet-players"></a>


| Metric | Description | 
| --- | --- | 
| `CurrentPlayerSessions` | Player sessions with either ACTIVE status (player is connected to an active game session) or RESERVED status (player has been given a slot in a game session but hasn't yet connected). This metric can be used with automatic scaling.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum | 
| `PlayerSessionActivations` | Player sessions that transitioned from RESERVED status to ACTIVE since the last report. This occurs when a player successfully connects to an active game session.<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum | 

### Container fleet metrics
<a name="gamelift-metrics-container-fleet"></a>

Container fleet metrics provide monitoring data for container-based game hosting, including container group status, resource utilization, and performance metrics.

**Note**  
Enhanced dashboards for container fleet monitoring are available through [Amazon Managed Grafana](https://docs.aws.amazon.com/grafana/latest/userguide/what-is-Amazon-Managed-Service-Grafana.html) when using the telemetry metrics solution. See [Monitor with server telemetry metrics](monitoring-gamelift-servers-metrics.md) for setup instructions.


| Metric | Description | 
| --- | --- | 
| `ActiveGameServerContainerGroups` | Container groups that are currently active and ready to host game sessions.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `IdleGameServerContainerGroups` | Container groups that are active but not currently hosting game sessions.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `PendingGameServerContainerGroups` | Container groups that are in the process of starting up.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `TerminatingGameServerContainerGroups` | Container groups that are in the process of shutting down.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `UnhealthyGameServerContainerGroupsReplaced` | Container groups that were replaced due to health check failures.<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 
| `ContainerCPUUtilizationPerInstance` | Average CPU utilization across all containers on an instance.<br />Units: Percent<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `ContainerCPUReservation` | Percentage of CPU resources reserved by containers.<br />Units: Percent<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `ContainerMemoryReservation` | Percentage of memory resources reserved by containers.<br />Units: Percent<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `ContainerMemoryUtilization` | Percentage of reserved memory being used by containers.<br />Units: Percent<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: Location | 
| `ContainerNetworkIn` | Network bytes received by containers.<br />Units: Bytes<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 
| `ContainerNetworkOut` | Network bytes sent by containers.<br />Units: Bytes<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 
| `ContainerStorageReadBytes` | Bytes read from storage by containers.<br />Units: Bytes<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 
| `ContainerStorageWriteBytes` | Bytes written to storage by containers.<br />Units: Bytes<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: Location | 

## DDoS protection (player gateway) metrics
<a name="gamelift-metrics-fleet-playergateway"></a>

Amazon GameLift Servers player gateway metrics track UDP traffic flowing through the DDoS protection layer when `PlayerGatewayMode` is set to `ENABLED` or `REQUIRED`. These metrics help you monitor traffic patterns, identify potential DDoS attacks, and track relay performance.


| Metric | Description | 
| --- | --- | 
| `PlayerGatewayPacketsIn` | Number of UDP packets received from players and forwarded to game servers through the DDoS protection layer.<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: FleetId, Location | 
| `PlayerGatewayBytesIn` | Number of bytes received from players and forwarded to game servers through the DDoS protection layer.<br />Units: Bytes<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: FleetId, Location | 
| `PlayerGatewayPacketsOut` | Number of UDP packets received from game servers and forwarded to players through the DDoS protection layer.<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: FleetId, Location | 
| `PlayerGatewayBytesOut` | Number of bytes received from game servers and forwarded to players through the DDoS protection layer.<br />Units: Bytes<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: FleetId, Location | 
| `PlayerGatewayPacketsThrottled` | Number of inbound packets dropped due to rate limiting by the DDoS protection layer.<br />Units: Count<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: FleetId, Location | 
| `PlayerGatewayBytesThrottled` | Number of inbound bytes dropped due to rate limiting by the DDoS protection layer.<br />Units: Bytes<br />Relevant CloudWatch statistics: Sum, Average, Minimum, Maximum<br />Dimensions: FleetId, Location | 
| `PlayerGatewayPlayerSessions` | Player sessions that are currently protected by the DDoS protection layer.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: FleetId, Location | 

## Amazon GameLift Servers metrics for queues
<a name="gamelift-metrics-queue"></a>

The `Amazon GameLift` namespace includes the following metrics related to activity across a game session placement queue. Queues are used with a managed Amazon GameLift Servers solution. The Amazon GameLift Servers service sends metrics to CloudWatch every minute.


| Metric | Description | 
| --- | --- | 
| `AverageWaitTime` | Average amount of time that game session placement requests in the queue with status PENDING have been waiting to be fulfilled.<br />Units: Seconds<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum<br />Dimensions: Location | 
| `FirstChoiceNotViable` | Game sessions that were successfully placed but NOT in the first-choice fleet, because that fleet was considered not viable (such as a spot fleet with a high interruption rate). This metric is based on cost, not latency. The first-choice fleet is either the first fleet listed in the queue or—when a placement request includes player latency data—it is the first fleet chosen by [FleetIQ prioritization](https://docs.aws.amazon.com/gamelift/latest/developerguide/queues-design.html#queues-design-fleetiq). If there are no viable spot fleets, any fleet in that region may be selected. <br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum | 
| `FirstChoiceOutOfCapacity` | Game sessions that were successfully placed but NOT in the first-choice fleet, because that fleet had no available resources. The first-choice fleet is either the first fleet listed in the queue or—when a placement request includes player latency data —it is the first fleet chosen by your defined FleetIQ prioritization.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum | 
| `LowestLatencyPlacement` | Game sessions that were successfully placed in a region that offers the queue's lowest possible latency for the players. This metric is emitted only when player latency data is included in the placement request.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum | 
| `LowestPricePlacement` | Game sessions that were successfully placed in a fleet with the queue's lowest possible price for the chosen region. This fleet can be either a spot fleet or an on-demand instance if the queue has no spot instances. This metric is emitted only when player latency data is included in the placement request.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum | 
| `Placement <region name>` | Game sessions that are successfully placed in fleets located in the specified region. This metric breaks down the `PlacementsSucceeded` metric by region.<br />Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `PlacementsCanceled` | Game session placement requests that were canceled before timing out since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum | 
| `PlacementsFailed` | Game session placement requests that failed for any reason since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum | 
| `PlacementsStarted` |  New game session placement requests that were added to the queue since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum | 
| `PlacementsSucceeded` | Game session placement requests that resulted in a new game session since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum | 
| `PlacementsTimedOut` | Game session placement requests that reached the queue's timeout limit without being fulfilled since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum | 
| `QueueDepth` | Number of game session placement requests in the queue with status PENDING.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum<br />Dimensions: Location | 

## Amazon GameLift Servers metrics for matchmaking
<a name="gamelift-metrics-match"></a>

The `Amazon GameLift` namespace includes metrics on FlexMatch activity for matchmaking configurations and matchmaking rules. FlexMatch matchmaking is used with a managed Amazon GameLift Servers solution. The Amazon GameLift Servers service sends metrics to CloudWatch every minute.

For more information on the sequence of matchmaking activity, see [How Amazon GameLift Servers FlexMatch works](https://docs.aws.amazon.com/gamelift/latest/flexmatchguide/gamelift-match.html).

### Matchmaking configurations
<a name="gamelift-metrics-match-configs"></a>


| Metric | Description | 
| --- | --- | 
| `CurrentTickets` | Matchmaking requests currently being processed or waiting to be processed.<br />Units: Count<br />Relevant CloudWatch statistics: Average, Minimum, Maximum, Sum | 
| `MatchAcceptancesTimedOut` | For matchmaking configurations that require acceptance, the potential matches that timed out during acceptance since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `MatchesAccepted` | For matchmaking configurations that require acceptance, the potential matches that were accepted since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `MatchesCreated` | Potential matches that were created since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `MatchesPlaced` | Matches that were successfully placed into a game session since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `MatchesRejected` | For matchmaking configurations that require acceptance, the potential matches that were rejected by at least one player since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `PlayersStarted` | Players in matchmaking tickets that were added since the last report. This count includes players in tickets that FlexMatch resubmitted to matchmaking after a proposed match failed, for example when a player rejected the match or didn't respond in time, or when game session placement timed out.<br />Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `TicketsFailed` | Matchmaking requests that resulted in failure since the last report. <br />Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `TicketsStarted` | New matchmaking requests that were created since the last report. This count includes tickets that FlexMatch resubmitted to matchmaking after a proposed match failed, for example when a player rejected the match or didn't respond in time, or when game session placement timed out.<br />Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `TicketsTimedOut` | Matchmaking requests that reached the timeout limit since the last report.<br />Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `TimeToMatch` | For matchmaking requests that were put into a potential match before the last report, the amount of time between ticket creation and potential match creation.<br />Units: Seconds<br />Relevant CloudWatch statistics: Data Samples, Average, Minimum, Maximum | 
| `TimeToTicketCancel` | For matchmaking requests that were canceled before the last report, the amount of time between ticket creation and cancellation.<br />Units: Seconds<br />Relevant CloudWatch statistics: Data Samples, Average, Minimum, Maximum | 
| `TimeToTicketSuccess` | For matchmaking requests that succeeded before the last report, the amount of time between ticket creation and successful match placement.<br />Units: Seconds<br />Relevant CloudWatch statistics: Data Samples, Average, Minimum, Maximum | 

### Matchmaking rules
<a name="gamelift-metrics-match-rules"></a>


| Metric | Description | 
| --- | --- | 
| `RuleEvaluationsPassed` | Rule evaluations during the matchmaking process that passed since the last report. This metric is limited to the top 50 rules.Units: Count<br />Relevant CloudWatch statistics: Sum | 
| `RuleEvaluationsFailed` | Rule evaluations during matchmaking that failed since the last report. This metric is limited to the top 50 rules.<br />Units: Count<br />Relevant CloudWatch statistics: Sum | 

## Amazon GameLift Servers metrics for FleetIQ
<a name="gamelift-metrics-fiq"></a>

The `Amazon GameLift` namespace includes metrics for FleetIQ game server group and game server activity as part of a FleetIQ standalone solution for game hosting. The Amazon GameLift Servers service sends metrics to CloudWatch every minute. Also see [Monitoring your Auto Scaling groups and instances using Amazon CloudWatch](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-instance-monitoring.html) in the *Amazon EC2 Auto Scaling User Guide*.


| Metric | Description | 
| --- | --- | 
| `AvailableGameServers` | Game servers that are available to run a game execution and are not currently occupied with gameplay. This number includes game servers that have been claimed but are still in AVAILABLE status.<br />Units: Count<br />Relevant Amazon CloudWatch statistics: Sum<br />Dimensions: GameServerGroup | 
| `UtilizedGameServers` | Game servers that are currently occupied with gameplay. This number includes game servers that are in UTILIZED status.<br />Units: Count<br />Relevant Amazon CloudWatch statistics: Sum<br />Dimensions: GameServerGroup | 
| `DrainingAvailableGameServers` | Game servers on instances scheduled for termination that are currently not supporting gameplay. These game servers are the lowest priority to be claimed in response to a new claim request.<br />Units: Count<br />Relevant Amazon CloudWatch statistics: Sum<br />Dimensions: GameServerGroup | 
| `DrainingUtilizedGameServers` | Game servers on instances scheduled for termination that are currently supporting gameplay.<br />Units: Count<br />Relevant Amazon CloudWatch statistics: Sum<br />Dimensions: GameServerGroup | 
| `PercentUtilizedGameServers` | Portion of game servers that are currently supporting game executions. This metric indicates the amount of game server capacity that is currently in use. It is useful for driving an Auto Scaling policy that can dynamically add and remove instances to match with player demand.<br />Units: Percent<br />Relevant Amazon CloudWatch statistics: Average, Minimum, Maximum<br />Dimensions: GameServerGroup | 
| `GameServerInterruptions` | Game servers on Spot Instances that were interrupted due to limited Spot availability.<br />Units: Count<br />Relevant Amazon CloudWatch statistics: Sum<br />Dimensions: GameServerGroup, InstanceType | 
| `InstanceInterruptions` | Spot Instances that were interrupted due to limited availability.<br />Units: Count<br />Relevant Amazon CloudWatch statistics: Sum<br />Dimensions: GameServerGroup, InstanceType | 