

# RabbitMQ 3.13 end of support

 Amazon MQ ends support for RabbitMQ 3.13 on June 15, 2027. RabbitMQ 3.13 is deprecated from December 15, 2026, and no longer receives fixes from the open-source project. To keep receiving security and stability fixes, upgrade your brokers to RabbitMQ 4.2 or later before June 15, 2027. 


**RabbitMQ 3.13 end-of-support timeline**  

| Date | Change | 
| --- | --- | 
| December 15, 2026 | RabbitMQ 3.13 is deprecated. | 
| February 8, 2027 | You can no longer create RabbitMQ 3.13 brokers or brokers on mq.m5 instance types. | 
| March 22, 2027 | The mq.m5 instance type reaches end of life for RabbitMQ. After this date, Amazon MQ upgrades remaining mq.m5 brokers to mq.m7g in a maintenance window with a rolling upgrade. | 
| May 14, 2027 | Recommended date to finish migrating classic mirrored queues to quorum queues. | 
| June 15, 2027 | End of support. Amazon MQ upgrades single-instance brokers still on RabbitMQ 3.13 to RabbitMQ 4.2 in a maintenance window. Cluster brokers still on RabbitMQ 3.13 lose network access. | 

## Upgrading from RabbitMQ 3.13
<a name="rabbitmq-313-end-of-support-steps"></a>

Complete the following steps in order.

1. **Upgrade to the mq.m7g instance type.** RabbitMQ 4 does not run on mq.m5. Upgrade the broker to mq.m7g in place before March 22, 2027. For more information, see [Amazon MQ for RabbitMQ broker instance types](rmq-broker-instance-types.md).

1. **Migrate classic mirrored queues.** RabbitMQ 4 does not support mirroring of classic queues. If a broker uses classic mirrored queues, migrate them to quorum queues before you upgrade. We strongly recommend that you finish by May 14, 2027, so that you have time to resolve any problems. For more information, see [Migrating from classic queues to quorum queues on Amazon MQ for RabbitMQ](quorum-queues-migration.md). Single-instance brokers cannot hold mirrored queues, and cluster brokers without classic mirrored queues can skip this step.

1. **Upgrade the major version.** When the broker runs on mq.m7g and has no classic mirrored queues, upgrade from RabbitMQ 3.13 to 4.2 in place or with a blue-green deployment. Readiness checks run when you start the upgrade and warn you of any issues. A single-instance broker is unavailable while it restarts on the new version. For more information, see [Upgrading Amazon MQ for RabbitMQ 3 broker to 4](upgrading-rabbitmq-v3-to-v4.md).

We recommend that you test your applications on RabbitMQ 4.2 early, and upgrade your brokers yourself at a time you choose, to prevent any impact to your workloads.

## What happens at end of support
<a name="rabbitmq-313-end-of-support-after"></a>
+ **Single-instance brokers:** From June 15, 2027, Amazon MQ upgrades single-instance brokers still on RabbitMQ 3.13 to RabbitMQ 4.2 in a maintenance window.
+ **Cluster brokers:** Amazon MQ does not upgrade cluster brokers, with or without classic mirrored queues. A cluster broker still on RabbitMQ 3.13 loses network access on June 15, 2027.
+ **Failed upgrades:** If the upgrade of a single-instance broker does not complete, Amazon MQ moves the broker into a critical action required state with guidance on next steps. The broker continues to run on RabbitMQ 3.13 for 30 days while you resolve the issue. After that period, the broker loses network access, and Amazon MQ shuts it down 90 days later.