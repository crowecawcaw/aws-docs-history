

# Resilience in AWS Context

The AWS global infrastructure is built around AWS Regions and Availability Zones. Regions provide multiple physically separated and isolated Availability Zones, which are connected through low-latency, high-throughput, and highly redundant networking. With Availability Zones, you can design and operate applications and databases that automatically fail over between zones without interruption. Availability Zones are more highly available, fault tolerant, and scalable than traditional single or multiple data center infrastructures.

For more information about AWS Regions and Availability Zones, see [AWS global infrastructure](http://aws.amazon.com/about-aws/global-infrastructure/).

In addition to the AWS global infrastructure, AWS Context offers features to help support your data resiliency and backup needs.

## Availability and backup
<a name="resilience-availability-backup"></a>

 AWS Context is a managed service that runs on the AWS global infrastructure described earlier. As a managed service, AWS Context maintains the durability of the metadata and graph it stores for your Agent Contexts, so that an Agent Context remains available to the agents that consume it.

Ingestion is resilient to transient source problems. If AWS Context cannot read a source during a sync, that run fails and the Agent Context continues to serve the last successful run until the next sync succeeds. For how to monitor connection and ingestion status, see [Connecting data sources](connecting-data-sources.md).

## Recovery
<a name="resilience-recovery"></a>

Because AWS Context stores metadata and the extracted graph rather than copies of your source data, you can rebuild an Agent Context’s context from your connected sources by re-running ingestion. Your source data remains in the systems of record you connect, under their own durability and recovery guarantees.