

# Game production in the cloud: CI/CD

Publication date: **November 10, 2021 ([Diagram history](diagram-history.md))**

This architecture provides an engine-agnostic, high-level approach for offloading game builds from remote or on-premises game development environments to the AWS Cloud by using a continuous integration and continuous delivery (CI/CD) pipeline. This architecture helps developers migrate or build new build farms on AWS.

## Game production in the cloud: CI/CD diagram
<a name="cicd-diagram"></a>

![Engine-agnostic CI/CD pipeline that offloads game builds to the AWS Cloud.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/game-tech/images/game-production-in-the-cloud-cicd.png)


The following steps describe the architecture.

1. [AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/) provides a low-latency, private, dedicated connection to AWS if you work in-office. If you work remotely, use [AWS Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/).

1. [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/) simplifies network management for connectivity between VPCs and from on-premises networks.

1. Perforce manages source and version control (CI) backed by [Amazon Elastic Block Store](https://docs.aws.amazon.com/ebs/latest/userguide/) storage for quickly accessed, persistent data. Perforce Helix Core (P4D) is available on [AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/).

1. Commits start a build (CD) in Jenkins when you push changes to Perforce tied to a branch. The Jenkins controller calls engine headless CLI commands to run and parallelize the build process across ephemeral, Docker nodes such as [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/) Spot Instances (one hour or less build time), or Amazon EC2 On-Demand instances.

1. The Xcode portion of iOS builds is offloaded to [Amazon EC2 Mac instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-mac-instances.html) to sign, build, and export the .ipa file. This approach splits the process and reduces build times. [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/) holds provisioning profiles, private keys, and certificates.

1. Build artifacts delivered to [Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) trigger third-party notification flows of success or failures. [AWS Device Farm](https://docs.aws.amazon.com/devicefarm/latest/developerguide/) provides automated testing.

## Further reading
<a name="cicd-further-reading"></a>

For additional information, see the following resources:
+  [AWS Architecture Icons](https://aws.amazon.com/architecture/icons) 
+  [AWS Architecture Center](https://aws.amazon.com/architecture/) 
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 