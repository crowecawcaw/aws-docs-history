

# Limitations for Amazon EBS Multi-AZ volumes

Support for Amazon EBS Multi-AZ volumes has the following limitations:
+ Replication continues only on an instance that has the source server's Amazon EBS Multi-AZ volumes attached. An instance that you launch from an Amazon Machine Image (AMI) of the source instance is a new machine, not the source server.
+ AWS Elastic Disaster Recovery records Multi-AZ support when you install the agent. Agent updates do not add Multi-AZ support. If the agent is already installed, install it again with Multi-AZ support. The source server keeps its ID.
+ If you change which volumes are Amazon EBS Multi-AZ volumes, install the agent again before the next failover. Do the same if you move the agent to another volume.