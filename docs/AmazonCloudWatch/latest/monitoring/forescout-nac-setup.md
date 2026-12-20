

# Forescout NAC integration configuration

Forescout NAC (Network Access Control) is an agentless network security platform that provides visibility and control over devices that connect to enterprise networks. The Forescout CounterACT appliance discovers, classifies, and assesses all network-connected devices, including IoT, OT, and managed endpoints, without requiring agents. It enforces security policies, detects anomalous behavior, and automates remediation actions to reduce attack surface and support compliance.

CloudWatch pipelines read Forescout NAC syslog logs from Amazon S3 using Amazon SQS notifications for new object events. The pipelines provide scalable collection, processing, normalization to the Open Cybersecurity Schema Framework (OCSF), and integration with downstream AWS security and monitoring services.

**Topics**
+ [Source configuration for Forescout NAC](forescout-nac-source-config.md)
+ [CloudWatch pipelines configuration for Forescout NAC](forescout-nac-pipeline-setup.md)