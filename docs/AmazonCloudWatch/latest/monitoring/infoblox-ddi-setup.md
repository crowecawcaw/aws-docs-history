

# Infoblox DDI integration configuration

Infoblox NIOS DDI is an enterprise-grade DNS, DHCP, and IP Address Management (IPAM) platform deployed primarily in on-premises and hybrid environments. It provides centralized management of core network services through the Infoblox Grid architecture and serves as the authoritative source for DNS records, DHCP leases, and IP address assignments across enterprise networks. From a security operations perspective, Infoblox DDI provides DNS activity, DHCP lease attribution, administrative audit trails, and infrastructure configuration changes. These logs support threat hunting, incident investigation, and asset attribution use cases.

CloudWatch pipelines read Infoblox DDI logs from Amazon S3 using Amazon SQS notifications for new object events.

**Topics**
+ [Source configuration for Infoblox DDI](infoblox-ddi-source-config.md)
+ [CloudWatch pipelines configuration for Infoblox DDI](infoblox-ddi-pipeline-setup.md)