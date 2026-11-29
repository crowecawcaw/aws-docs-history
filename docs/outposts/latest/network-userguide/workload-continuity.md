

# Workload continuity

**Important**  
This topic provides operational guidance and best practices. It does not create any commitment, warranty, or service level, and it does not modify your agreement with AWS. Results depend on your configuration, preparation, and environment.

**Topics**
+ [Overview](#workload-continuity-overview)
+ [Prepare for a disconnection](#workload-continuity-prepare)
+ [Operate through and recover from a disconnection](#workload-continuity-operate)

## Overview
<a name="workload-continuity-overview"></a>

Static stability is the design principle that your Outpost keeps operating without depending on the Region control plane. Existing resources stay available even when you cannot create, modify, or delete resources. Workload continuity through static stability is a reference architecture that is designed to keep Amazon Elastic Compute Cloud (Amazon EC2) instances that are already running on your Outpost operating for up to 30 days if the [service link](service-links.md) to the parent AWS Region becomes unavailable. It applies to Amazon EC2 instances on single- and multi-rack second-generation Outposts that use LocalBoot. LocalBoot launches and runs instances from local instance store volumes. LocalBoot is available only on disk-backed instances. Any other configuration or service is not qualified for workload continuity.

A service provider outage, a natural disaster, or another unplanned event that disrupts network connectivity to the AWS Region can disconnect the service link. A service link disconnection begins when the `ConnectedStatus` metric in Amazon CloudWatch stops reporting `1`, either because the metric drops to a lower value or because it stops reporting data. The disconnection ends when the metric reports `1` again, which means the service link is restored. For more information about the metric, see [Outposts metrics](outposts-cloudwatch-metrics.md#metrics-outposts). Prepare for a disconnection before it happens and follow the guidance in the following sections to operate through it and recover.

## Prepare for a disconnection
<a name="workload-continuity-prepare"></a>

**Topics**
+ [Understand how AWS operates your Outpost](#workload-continuity-how-aws-operates)
+ [Make your workloads independent of the service link](#workload-continuity-independent)
+ [Use LocalBoot with local instance store](#workload-continuity-localboot)
+ [Plan monitoring and response](#workload-continuity-monitoring)
+ [Plan capacity and standby instances](#workload-continuity-capacity)
+ [Protect your instances from queued or unintended changes](#workload-continuity-protect)

### Understand how AWS operates your Outpost
<a name="workload-continuity-how-aws-operates"></a>

When the service link is connected, AWS manages your Outpost from the Region. AWS operates the Outpost hardware, host software, and virtualization layer, monitors the Outpost, replaces failed hardware, and applies software and firmware updates. AWS also notifies you when instances are scheduled for retirement. For more information, see [Outposts rack maintenance](outpost-maintenance.md). You use the Region control plane to launch, attach, and reconfigure resources, and you can use all supported AWS services on your Outpost.

When the service link is disconnected, the Amazon EC2 data plane is designed to keep running the instances that run from local instance store volumes on Outposts configured with LocalBoot. It also keeps running the Amazon Virtual Private Cloud (Amazon VPC) and [local gateway](outposts-local-gateways.md) networking that those instances use. Your workloads on those instances can continue to serve traffic.

Until the service link is restored, the Region control plane cannot reach your Outpost, so your requests to launch, attach, and reconfigure resources take effect only after the service link is restored. AWS also does not detect failed hardware on your Outpost. You can request a hardware replacement from AWS Support only after the service link is restored. Your Outpost keeps the security posture it had when the disconnection began, and AWS applies pending updates and addresses Common Vulnerabilities and Exposures (CVEs) after the service link reconnects.

### Make your workloads independent of the service link
<a name="workload-continuity-independent"></a>

You remain responsible for your workloads, including the guest operating system, applications, and data, whether the service link is connected or disconnected. To keep your workloads running without the service link, identify the services in the Region that they depend on, and remove each dependency as follows.

#### Credentials
<a name="workload-continuity-credentials"></a>

Your instances keep their [instance profile](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) credentials for between about 30 minutes and 6 hours after a disconnection begins. The exact time depends on where the disconnection falls in the credential refresh cycle. If your workloads call AWS APIs, configure AWS Identity and Access Management (IAM) [Roles Anywhere](https://docs.aws.amazon.com/rolesanywhere/latest/userguide/introduction.html) with X.509 certificates over a local gateway network path from your wide area network (WAN). Keep those certificates valid through a 30-day disconnection. If you do not have that path, design those workloads to run without AWS API calls during a disconnection.

#### Network paths
<a name="workload-continuity-network-paths"></a>

Map the paths your workloads rely on, and identify any that depend on the service link, such as paths to the internet or the Region for software updates, package repositories, or container images. Meet each of those needs locally, for example with an image registry and a way to apply critical patches on your own network. Otherwise, provide a network path from your WAN that reaches them, through the local gateway or, for bare metal instances, your bare metal network. Use a different provider and circuit for this path than for the service link.

#### Time synchronization and DNS
<a name="workload-continuity-time-dns"></a>

Point virtualized instances at a local time source that they reach through the local gateway. Bare metal instances can use Network Time Protocol (NTP), Precision Time Protocol (PTP), or the Solarflare cards synchronizing from a PTP primary clock in the upstream switch. For name resolution, host the zones for your on-premises names and your VPC names on your own DNS servers, and point your instances at them. On multi-rack second-generation Outposts, you can also use [Amazon Route 53 VPC Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/outpost-resolver.html) to resolve the names in your VPC during a disconnection, from the records it has cached. VPC Resolver resolves only the names in your VPC and does not forward queries for on-premises domains.

### Use LocalBoot with local instance store
<a name="workload-continuity-localboot"></a>

LocalBoot requires compute hosts with local NVMe SSD storage, so that your instances launch and run from local instance store volumes. We recommend bmn-sf2e instances for LocalBoot. For the full set of instances that second-generation Outposts racks support, including disk-backed instances, see [Amazon EC2 instances supported](what-is-outposts.md#instances). LocalBoot and Amazon EBS boot are mutually exclusive for an Outpost.

Local instance store volumes share the lifecycle of your instance, so you lose the data on them if the instance stops or terminates, or if the underlying disk drive fails. Store data that must persist on block volumes backed by a supported third-party storage array from Dell, HPE, NetApp, or Pure Storage. For more information, see [Third-party block storage on Outposts racks](outpost-third-party-block-storage.md). LocalBoot still requires local instance store, even if you boot from third-party volumes, because it starts the instance through a helper Amazon Machine Image (AMI) that copies the boot volume to local instance store and then reboots the instance. For more information, see [External block boot volumes](outpost-third-party-block-storage.md#external-block-boot-volumes).

### Plan monitoring and response
<a name="workload-continuity-monitoring"></a>

During a disconnection, AWS stops publishing metrics for your Outpost in CloudWatch and does not backfill them, so CloudWatch shows no capacity, hardware health, instance health, or component failures for that time. You learn that a disconnection has begun from [AWS Health Dashboard](https://docs.aws.amazon.com/health/latest/ug/getting-started-health-dashboard.html) events and from a `ConnectedStatus` alarm that you create. Your local monitoring shows the health of your workloads and guest operating systems, but not your instances, hosts, or capacity. Watch your workloads for signs of a fault and confirm Amazon EC2 instance health through [status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) after the service link is restored.

#### Local monitoring
<a name="workload-continuity-local-monitoring"></a>

Run open-source tools such as Prometheus and Grafana on at least two servers in your on-premises network that reach your instances through the local gateway. This way, a host or rack failure does not remove your visibility. Size them by the number of targets you monitor, which are the endpoints that Prometheus scrapes, such as an exporter on an instance or an endpoint that your workload exposes. Validate the size against your workload. Instance store is ephemeral, so you lose the history that Prometheus holds if a monitoring instance stops. If you have no on-premises servers, run two Prometheus and Grafana instances on different compute hosts of your Outpost, and plan extra capacity for them. For more information, see [Capacity management for AWS Outposts](outposts-capacity.md).

#### Alerting and response
<a name="workload-continuity-alerting"></a>

Create a CloudWatch [alarm](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) on the `ConnectedStatus` metric with a 1-minute period. Set the alarm to go into the alarm state when the metric is below `1`, and to treat missing data as breaching. Configure local monitoring alerts for the health of your workloads. Name a response owner and a backup person who acts when the owner is unavailable. Set up notifications so that the alarm, the AWS Health Dashboard events, and your local monitoring alerts reach both people. The Region sends the alarm and the events, and your own network sends the local alerts.

### Plan capacity and standby instances
<a name="workload-continuity-capacity"></a>

We recommend that you order at least one additional compute host for every four that run workloads, so that you have spare capacity during a disconnection. For more information about managing capacity, see [Capacity management for AWS Outposts](outposts-capacity.md). A standby instance is an instance that is already running on one of those additional hosts, and that you have assigned to take over a named workload when its instance or host fails. Any standby can take over a stateless workload. A workload that holds its own state and identity, such as a Windows domain controller, needs a standby that is already built and replicating.

Launch every standby instance before a disconnection begins, and confirm that it has finished launching and passes its status checks. A launch copies the image from the Region to the local storage of your instance before the instance boots, so a launch cannot finish during a disconnection. Design the takeover of a workload by its standby so that it does not depend on AWS API calls, because launches, starts, and IP address reassociations take effect only after the service link is restored.

### Protect your instances from queued or unintended changes
<a name="workload-continuity-protect"></a>

Before a disconnection begins, turn on [termination protection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html#Using_ChangingDisableAPITermination) and instance lock for your critical instances. The control plane rejects changes to a protected instance, so nothing queues against it. Turn off [health-based replacement](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-health-checks.html) for any Amazon EC2 Auto Scaling group that includes instances on your Outpost, because the group can queue a replacement that takes effect when the service link reconnects.

During a disconnection, you or an AWS service on your behalf can still send changes to the Amazon EC2 control plane in the Region. A change is a request to launch, modify, or terminate an instance. The control plane accepts changes to instances that are not protected but cannot reach your Outpost, so each change takes effect only after the service link is restored. You cannot cancel a request after the control plane accepts it. If you request to terminate an instance, the Outpost terminates it when the service link reconnects.

Hold changes to your instances, including changes to your Auto Scaling groups, until the service link is restored. Activity inside a running instance, such as connecting over SSH, is not a change and continues as usual.

## Operate through and recover from a disconnection
<a name="workload-continuity-operate"></a>

This section assumes that you have followed the preparation guidance in [Prepare for a disconnection](#workload-continuity-prepare). During a disconnection, keep your workloads running and restore the service link as quickly as you can, before day 30.

**Topics**
+ [During a disconnection](#workload-continuity-during)
+ [After the service link is restored](#workload-continuity-after)

### During a disconnection
<a name="workload-continuity-during"></a>

#### Manage the event
<a name="workload-continuity-manage-event"></a>

Record the time that `ConnectedStatus` first dropped below `1` or stopped reporting data, open an internal incident record, and count the days from it. Confirm that your workloads are serving traffic, notify your stakeholders, and engage your network provider to restore the service link. Treat day 30 as a firm deadline. For more information about restoring connectivity, see [Connectivity through service link](service-links.md).

#### Keep workloads healthy
<a name="workload-continuity-keep-healthy"></a>

Act on alerts from your local monitoring and move a workload to its standby instance if an instance or host fails. Check that workloads that call AWS APIs still get credentials through IAM Roles Anywhere over the local gateway network path. If that path fails together with the service link, those workloads continue without API calls.

### After the service link is restored
<a name="workload-continuity-after"></a>

After the service link is restored, your Outpost continues to apply pending software updates, and the updates can continue after your instance checks pass, for a time that varies.

#### Run the checks and close out
<a name="workload-continuity-close-out"></a>

Watch `ConnectedStatus` until it keeps reporting `1` without dropping. Confirm that [status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) pass for your instances in the Amazon EC2 console, the Amazon EC2 API, or the AWS CLI. Confirm that your workloads pass your own health checks and that a single test instance launches, which shows that the Region control plane is accessible. If a status check fails or an instance or host is impaired, create an AWS Support case for a suspected hardware fault and move the workload to its standby instance. Then close the internal incident record.

#### Time limit
<a name="workload-continuity-time-limit"></a>

Plan to restore the service link before day 30, counted from the start of the first disconnection. If the service link drops again, restore it as quickly as you can, because AWS might still be applying software updates from the earlier disconnection. Beyond 30 days, queued updates take longer to apply. AWS Support evaluates whether your instances need to be terminated to fully update your Outpost.