

# Resilience in IAM CODA

The AWS global infrastructure is built around AWS Regions and Availability Zones. AWS Regions provide multiple physically separated and isolated Availability Zones, which are connected with low-latency, high-throughput, and highly redundant networking. With Availability Zones, you can design and operate applications and databases that automatically fail over between Availability Zones without interruption. Availability Zones are more highly available, fault tolerant, and scalable than traditional single or multiple data center infrastructures.

For more information about AWS Regions and Availability Zones, see [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/).

AWS IAM Cross Organization Delegation and Access (IAM CODA) has two APIs. The IAM CODA API is global and operates in the US East (N. Virginia) Region. The IAM CODA Access API is Regional. For the endpoints, see [Supported AWS Regions for IAM CODA](supported-regions.md).