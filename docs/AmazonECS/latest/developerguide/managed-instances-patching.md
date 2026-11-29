

# Patching in Amazon ECS Managed Instances

In Amazon ECS Managed Instances, patching is a critical maintenance process where AWS automatically manages and updates software on managed container instances to ensure security and compliance while maintaining workload availability through a controlled, configurable process.

## Instance lifecycle
<a name="managed-instances-lifecycle"></a>

By default, Amazon ECS managed container instances operate on a standardized 14–21 day lifecycle. Amazon ECS initiates graceful workload draining at day 14 from instance launch, with final termination occurring no later than day 21. Amazon ECS accommodates early draining under specific circumstances:
+ Detection of security vulnerabilities on the software
+ Hardware health degradation, such as a failed Amazon EC2 system or instance status check, or an Amazon EC2 scheduled event or AWS Health event for the instance or its Amazon EBS volumes. For more information, see [Status checks for Amazon EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) and [Scheduled events for Amazon EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-instances-status-check_sched.html) in the *Amazon EC2 User Guide*.
+ To honor customer-configured event windows

This approach maintains system compliance while respecting customer-defined maintenance requirements.

Service tasks stopped by this draining have the stopped reason `Task in service {{service-name}} stopped due to instance draining: {{reason}}`, where {{reason}} is `PATCHING` for the lifecycle and software updates, `INFRASTRUCTURE_HEALTH` for hardware health degradation, or `EVENT_WINDOW_PATCHING` for an event window.

## Event windows and maintenance scheduling
<a name="managed-instances-event-windows"></a>

AWS manages a managed container instance lifecycle through automated background processes that monitor a node's creation timestamp and maintenance schedules. Upon instance launch, AWS sets a default 14-day draining schedule and evaluates any customer-configured event windows.

You can schedule maintenance activities for Amazon ECS Managed Instances by configuring event windows. You can associate one or more Amazon ECS Managed Instances with an event window by using either instance IDs or instance tags. When an event window is tagged with a specific value, Amazon ECS maps these tags to the corresponding Amazon ECS Managed Instances of the corresponding clusters and schedules instance maintenance during the defined time periods on a best effort basis.

For more information about event windows see [Create custom event windows for scheduled events that affect your Amazon EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/event-windows.html) in the *Amazon EC2 User Guide*.

If event windows exist, AWS adjusts the draining schedule to align with these windows, which may result in earlier draining than the default 14-day period to honor the specified event window. Event window modifications only affect newly launched managed container instances, ensuring predictable maintenance scheduling.

Until the scheduled draining time, Amazon ECS continues normal task placement operations on the managed container instances as per the customer's configuration.

## Maintenance sequence
<a name="managed-instances-maintenance-sequence"></a>

At the designated maintenance time, Amazon ECS begins its maintenance sequence by invoking the `UpdateContainerInstancesState` API to initiate graceful workload draining. During the graceful termination period, Amazon ECS attempts to stop the workload on the instance marked for draining.

Amazon ECS stops tasks and launches replacement tasks according to the service's deployment configuration (`maximumPercent` and `minimumHealthyPercent`). With the default `maximumPercent` of 200%, Amazon ECS first schedules new tasks and waits for them to be running before stopping existing ones, minimizing service disruption. When `maximumPercent` is set to 100%, Amazon ECS stops tasks first, then replaces them. Throughout this process, Amazon ECS services honor all service deployment configurations while continuing draining attempts until day 21 from the instance launch.

If draining has not completed by day 21, Amazon ECS executes the `DeregisterContainerInstance` API to stop the managed container instance and its remaining workloads to maintain compliance and patch the managed instance with the latest software.