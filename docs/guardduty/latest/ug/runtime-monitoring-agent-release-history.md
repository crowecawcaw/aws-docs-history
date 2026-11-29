

# GuardDuty security agent release versions

GuardDuty releases an updated agent version from time to time. When GuardDuty manages the agent automatically, GuardDuty is designed to update the agent on your behalf. When you manage the agent manually, you are responsible to update the agent version for your resource types – Amazon EC2 instances, Amazon ECS clusters, and Amazon EKS clusters. 

The following sections provide GuardDuty security agent release versions and associated release notes for all the supported resource types.

**Topics**
+ [GuardDuty security agent versions for Amazon EC2 instances](#ec2-gdu-agent-release-history)
+ [GuardDuty security agent versions for Amazon ECS-EC2 Bottlerocket](#ecs-ec2-bottlerocket-gdu-agent-release-history)
+ [GuardDuty security agent versions for AWS Fargate (Amazon ECS only)](#ecs-gdu-agent-release-history)
+ [GuardDuty security agent versions for Amazon EKS resources](#eks-runtime-monitoring-agent-release-history)
+ [Additional resources - next steps](#runtime-monitoring-related-agent-versions-next-steps)

## GuardDuty security agent versions for Amazon EC2 instances
<a name="ec2-gdu-agent-release-history"></a>

The following table shows the release version history for the GuardDuty security agent for Amazon EC2.


| SSM distributor version | Agent version | Release notes | Availability date | 
| --- | --- | --- | --- | 
| v1.17.4 | v1.17.4 | General security feature updates. | Nov 12, 2026 | 
| v1.17.3 | v1.17.3 | General security feature updates. | Oct 23, 2026 | 
| v1.17.1 | v1.17.1 | Added support for Kernel 7.2.<br />At startup, the agent detects the GuardDuty connectivity type and attempts to connect to the guardduty-data-v2 endpoint via link-local.<br />General security feature updates. | Sep 9, 2026 | 
| v1.16.0 | v1.16.0 | Added support for Kernel 6.19, 7.0, 7.1.<br />Added support for Ubuntu 26.04, Debian 13, RedHat 10.2, CentOS Stream 10, Rocky Linux 10.1, Fedora 43, and Fedora 44. For a list of all verified OS distributions for Amazon EC2 resources, see [Validate architectural requirements](prereq-runtime-monitoring-ec2-support.md#validating-architecture-req-ec2).<br />General security feature updates. | July 17, 2026 | 
| v1.15.0 | v1.15.0 | New agent capabilities to support optimized event collection, enabling faster filter deployment and improved detection velocity.<br />General security feature updates. | May 14, 2026 | 
| v1.9.2 | v1.9.2 | Added support for Kernel 6.15, 6.16, 6.17, 6.18.<br />Added support for Alma Linux 9, Alma Linux 10 and SUSE Linux Enterprise Server 16. For a list of all verified OS distributions for Amazon EC2 resources, see [Validate architectural requirements](prereq-runtime-monitoring-ec2-support.md#validating-architecture-req-ec2). | Feb 24, 2026 | 
| v1.9.1 | v1.9.1 | General performance tuning and security feature updates. | Nov 10, 2025 | 
| v1.9.0 | v1.9.0 | General performance tuning and enhancements. | October 23, 2025 | 
| v1.8.0 | v1.8.0 | General performance tuning and enhancements. | August 12, 2025 | 
| v1.7.2 | v1.7.1 | Improved support for local agent install for RPM based Linux distributions. | July 23, 2025 | 
| v1.7.1 | 1.7.1 | Added support for Fedora 40 and Fedora 41. For a list of all verified OS distributions for Amazon EC2 resources, see [Validate architectural requirements](prereq-runtime-monitoring-ec2-support.md#validating-architecture-req-ec2).<br />General performance tuning and enhancements. | June 03, 2025 | 
| v1.7.0 | v1.7.0 | Added support for Oracle Linux versions 8.9 and 9.3, and Rocky Linux version 9.5. For a list of all verified OS distributions for Amazon EC2 resources, see [Validate architectural requirements](prereq-runtime-monitoring-ec2-support.md#validating-architecture-req-ec2).<br />Improved container ID resolution.<br />General performance tuning and enhancements. | April 03, 2025 | 
| v1.6.0 | v1.6.0 | General performance tuning and enhancements. | February 6, 2025 | 
| v1.5.0 | v1.5.0 | Added support for CentOS Stream 9.0, RedHat 9.4, Fedora 34.0, and Ubuntu 24.04.<br />Support for ARM instances for `.../MetadataDNSRebind` findings.<br />General performance tuning and enhancements. | November 20, 2024 | 
| v1.3.1 | v1.3.1 | Support for custom DNS resolvers. | September 12, 2024 | 
| v1.3.0 | v1.3.0 | General performance tuning and enhancements.<br />Includes support to capture additional security signals for future [GuardDuty Runtime Monitoring finding types](findings-runtime-monitoring.md). | August 19, 2024 | 
| v1.2.0 | v1.2.0 | Supports OS distributions Ubuntu 20.04, Ubuntu 22.04, Debian 11, and Debian 12.<br />Supports kernel 6.5 and 6.8.<br />General performance tuning and enhancements. | June 13, 2024 | 
| v1.1.0 | v1.1.0 | Supports GuardDuty automated agent configuration in Runtime Monitoring for Amazon EC2 instances.<br />Supports new security signals and findings released with the announcement of general availability of Runtime Monitoring for EC2 instances.<br />General performance tuning and enhancements. | March 26, 2024 | 
| v1.0.2 | v1.0.2 | Supports the latest Amazon ECS AMIs. | February 2, 2024 | 
| v1.0.1 | v1.0.1 | Agent versions released prior to v1.0.2 are incompatible with Amazon ECS AMIs launched after January 31, 2024.<br />General performance tuning and enhancements. | January 23, 2024 | 
| v1.0.0 | v1.0.0 | Initial release of the RPM installation.<br />Agent versions released prior to v1.0.2 are incompatible with Amazon ECS AMIs launched after January 31, 2024. | November 26, 2023 | 

## GuardDuty security agent versions for Amazon ECS-EC2 Bottlerocket
<a name="ecs-ec2-bottlerocket-gdu-agent-release-history"></a>

The following table shows the release version history for the GuardDuty security agent for Amazon ECS-EC2 Bottlerocket instances. The agent runs as a host container on Bottlerocket ECS-2 and ECS-3 optimized AMI version `v1.62.1` and above.


| SSM Distributor version | Agent version | Release notes | Availability date | 
| --- | --- | --- | --- | 
| v1.17.4 | v1.17.4 | General security feature updates. | Nov 12, 2026 | 
| v1.17.3 | v1.17.3 | General security feature updates. | Oct 23, 2026 | 
| v1.17.1 | v1.17.1 | Added support for Kernel 7.2.<br />At startup, the agent detects the GuardDuty connectivity type and attempts to connect to the guardduty-data-v2 endpoint via link-local.<br />General security feature updates. | Sep 9, 2026 | 
| v1.16.0 | v1.16.0 | Initial release of GuardDuty security agent for Amazon ECS-EC2 Bottlerocket instances.<br />Supports Bottlerocket ECS-2 and ECS-3 variants (x86\_64 and aarch64). | July 17, 2026 | 

## GuardDuty security agent versions for AWS Fargate (Amazon ECS only)
<a name="ecs-gdu-agent-release-history"></a>

The following table shows the release version history for the GuardDuty security agent for Fargate (Amazon ECS only).


| Agent version | Container image | Release notes | Availability date | 
| --- | --- | --- | --- | 
| v1.17.4 | **x86\_64 (AMD64)**: `sha256:ae4fb5eeadbbf7acb5c8334afceae94af172c1780a1ff34483adc8894098c7b5`<br />**Graviton (ARM64)**: `sha256:48c05c4a5670c7eaa678fc55e813369ebbd2fb5ee27e9c16ed698aefbc41c05a` | General security feature updates. | November 12, 2026 | 
| v1.17.3 | **x86\_64 (AMD64)**: `sha256:694927b5f7ee005b25d725fb8a0a2e86c72ccfe967cec6386574e608ceb1777b`<br />**Graviton (ARM64)**: `sha256:87b09b367ab967cfcc3df0fa0f262f1de79de2c18062ad2abb8b2fc0626ac03a` | General security feature updates. | October 23, 2026 | 
| v1.17.1 | **x86\_64 (AMD64)**: `sha256:27b27c489113ae83a272b5c98112e043f66faf8379838bb38e2d815dd6dfbf3a`<br />**Graviton (ARM64)**: `sha256:195078e48505cb05b06e61df255fc85a6d7917b28678956c75b11e69855bdff3` | Added support for Kernel 7.2.<br />At startup, the agent detects the GuardDuty connectivity type and attempts to connect to the guardduty-data-v2 endpoint via link-local.<br />General security feature updates. | September 09, 2026 | 
| v1.16.0 | **x86\_64 (AMD64)**: `sha256:711fa37e2cce0417ba3310d81439d6b11170e446f685146b36916e4e38c1560d`<br />**Graviton (ARM64)**: `sha256:6851e00893eee958085adaccddf91bdc009ebddcd46b4da6fb1962b132d47454` | General security feature updates. | July 17, 2026 | 
| v1.15.0 | **x86\_64 (AMD64)**: `sha256:66446df341bee1a1e218aa46b7807d0d0470266c8f374c5dbd97efcdb8356348`<br />**Graviton (ARM64)**: `sha256:b0def2aa8cab6b2060c703f386fdb29dc4166054e0509a9362b21a6ed7f9def7` | New agent capabilities to support optimized event collection, enabling faster filter deployment and improved detection velocity.<br />General security feature updates. | May 28, 2026 | 
| v1.9.0 | **x86\_64 (AMD64)**: `sha256:fd9acaa2326f180f0ed0c5a25d8ff0a2d0498a6e900c34c68d4e973ea7fb26a8`<br />**Graviton (ARM64)**: `sha256:0b04f8c28956684e752677bfd83dbc45afc8a43f7791fa44667b8078ba48a295` | General performance tuning and security enhancements. | October 28, 2025 | 
| v1.8.0 | **x86\_64 (AMD64)**: `sha256:4425417f39e38b24c1be428bacad1dad53e0645530dcf4422436353bfe358e3a`<br />**Graviton (ARM64)**: `sha256:aff069418fd6825846f8f575c49906a67c8a446d12d9ed0d21ab95bd0d05497b` | General performance tuning and enhancements. | August 12, 2025 | 
| v1.7.0 | **x86\_64 (AMD64)**: `sha256:bf9197abdf853607e5fa392b4f97ccdd6ca56dd179be3ce8849e552d96582ac8`<br />**Graviton (ARM64)**: `sha256:56c8683c948bcd82c0dbcebf755204365ac7285994693c11717bd45f86e279c2` | Improved container ID resolution.<br />General performance tuning and enhancements. | April 04, 2025 | 
| v1.6.0 | **x86\_64 (AMD64)**: `sha256:c8dea71d372bc47b2f236f7a091b9a9b06bc8193c1cfe4c9346eb50f89258897`<br />**Graviton (ARM64)**: `sha256:f4032a566b90537646c2a987bef42eca1b498078ccc58a848603f877971a8dbe` | General performance tuning and enhancements. | February 6, 2025 | 
| v1.5.0 | **x86\_64 (AMD64)**: `sha256:5e6fdc41f9eb748219d0498cd6c1dba6a19d875daec50167a0ac80e5028eac54`<br />**Graviton (ARM64)**: `sha256:d56801ff6864d6014740103b70b1c38431851358d182613bede20fe21090e734` | Support for ARM tasks for `.../MetadataDNSRebind` findings.<br />General performance tuning and enhancements. | November 14, 2024 | 
| v1.4.1 | **x86\_64 (AMD64)**: `sha256:ef36a11151ec2d3d7db22273bfb954750dee76f0ac7bec37a7ba7e74c3de1c78`<br />**Graviton (ARM64)**: `sha256:a8844544a59d6b4cba98f8e528b513ac2d97432f208e3ad497cc16b331aa9faa` | Container image hardening.<br />General performance tuning and enhancements. | October 24, 2024 | 
| v1.3.1 | **x86\_64 (AMD64)**: `sha256:a6e2307d796e2875907bc4c1c69622c906f3192ddc42ef27b99e0a8f0979f3e0`<br />**Graviton (ARM64)**: `sha256:ad1b6539d806edb504f17e6bcfb8b4026c5e822300afc31c0d23c6a08f9b99e9` | Support for custom DNS resolvers. | September 11, 2024 | 
| v1.3.0 | **x86\_64 (AMD64)**: `sha256:f1ad3fb2dc55a1110c60eecf4453b9f9c02f29acb261df39814e7d29296bf831`<br />**Graviton (ARM64)**: `sha256:ff81a755d46681e409f55a95beedae9ebbcf5336e1c0b1e6348af7c6518bdbb1` | General performance tuning and enhancements.<br />Includes support to capture additional security signals for future GuardDuty [GuardDuty Runtime Monitoring finding types](findings-runtime-monitoring.md). | August 9, 2024 | 
| v1.2.0 | **x86\_64 (AMD64)**: `sha256:1dbad20ac2dc66d52d00bb28dde4281fe0d3c5f261b1649b247c2369d9e26b93`<br />**Graviton (ARM64)**: `sha256:91930f8446f5f95b93b8ccb18773992affa401eb3f42da89d68077a56bafa6cd` | General performance tuning and enhancements. | May 31, 2024 | 
| v1.1.0 | **x86\_64 (AMD64)**: `sha256:83ce3cf2ef85a349ed1797a8cf30a008ac5d8c9f673f2835823957e9dcf71657`<br />**Graviton (ARM64)**: `sha256:0d4b61648d7bdeab8ab8d94684f805498927c7d437d318204dcccfe8c9383dc7` | Supports new security signals and findings.<br />General performance tuning and enhancements. | May 01, 2024 | 
| v1.0.1 | **x86\_64 (AMD64)**: `sha256:9f8cd438fb66f62d09bfc641286439f7ed5177988a314a6021ef4ff880642e68`<br />**Graviton (ARM64)**: `sha256:82c66bb615bd0d1e96db77b1f1fb51dc03220caa593b1962249571bf7147d1b7` | General performance tuning and enhancements. | January 26, 2024 | 
| v1.0.0 | **x86\_64 (AMD64)**: `sha256:359b8b014e5076c625daa1056090e522631587a7afa3b2e055edda6bd1141017`<br />**Graviton (ARM64)**: `sha256:b9438690fa8a86067180a11658bec0f4f838ae3fbd225d04b9306250648b3984` | Initial release of GuardDuty security agent for AWS Fargate (Amazon ECS only). | November 26, 2023 | 

## GuardDuty security agent versions for Amazon EKS resources
<a name="eks-runtime-monitoring-agent-release-history"></a>

GuardDuty releases an updated agent version from time to time. When GuardDuty manages the agent automatically, it is designed to manage the agent updates on your behalf. When you manage the agent manually, you are responsible to update the agent version for your Amazon EKS clusters. 

Before updating the agent to a specific version, add the image registry for GuardDuty to the `allowed-container-registries` in your admission controller. For more information, see [Amazon ECR repository hosting GuardDuty agent](runtime-monitoring-ecr-repository-gdu-agent.md).

The following table shows the release version history of [Amazon EKS add-on GuardDuty agent](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html#add-ons-guard-duty).


| Agent version | Container image | Release notes | Availability date | End of standard support<sup>[1](#eks-security-agent-life-support-end)</sup> | 
| --- | --- | --- | --- | --- | 
| v1.17.4 | **x86\_64 (AMD64)**: `sha256:d670886a92fa2893a4ccbac83a281ef469b7fa10f90589c48b79d84381948e60`<br />**Graviton (ARM64)**: `sha256:f2b02e7ecdd89c5e6ccba620fd2c0cc8849b55e1a388dbf04362eb98197d3810` | General security feature updates. | November 12, 2026 | – | 
| v1.17.3 | **x86\_64 (AMD64)**: `sha256:5b4fa544f410a36f6835df6749943707529d3b7a18ebff0cb463df38109641d1`<br />**Graviton (ARM64)**: `sha256:e8e9b075fceefe837f92eb7f840a990ccb8158c8b321c3f169db5188ff8e3290` | General security feature updates. | October 23, 2026 | – | 
| v1.17.1 | **x86\_64 (AMD64)**: `sha256:8d772f754e9af50a63ab6af74ea24c12a5a3fb8a803c7cbc35ffaca3746c0540`<br />**Graviton (ARM64)**: `sha256:e5531367e9ffa539e409e99bbf49e804f01fdd894ee9322858b9bca703cd4016` | Added support for Kernel 6.19, 7.0, 7.1.<br />At startup, the agent detects the GuardDuty connectivity type and attempts to connect to the guardduty-data-v2 endpoint via link-local.<br />General security feature updates. | September 09, 2026 | – | 
| v1.16.0 | **x86\_64 (AMD64)**: `sha256:8a4ef4b5b5e6fce0a4b5a13922e65179293ee15a8812a2c7678b1c4b31e1f305`<br />**Graviton (ARM64)**: `sha256:0a73c1d905a39db94f6ea37d98784dac84961e9199935fae20345de7aa3a57b7` | Added support for Kernel 6.19, 7.0, 7.1.<br />General security feature updates. | July 17, 2026 | – | 
| v1.15.0 | **x86\_64 (AMD64)**: `sha256:512642a5f9d9a316aa9100368acfdbae2481be7a5cfe9929571c1bb6e19c66fe`<br />**Graviton (ARM64)**: `sha256:f017e755615ae999fe5f163886f681508e8f53feea7e64e7ada733cdedb368d8` | New agent capabilities to support optimized event collection, enabling faster filter deployment and improved detection velocity.<br />General security feature updates. | May 14, 2026 | – | 
| v1.12.2 | **x86\_64 (AMD64)**: `sha256:06c25ab9fff7ee93048e5f34148c96273663235937199b4bd2e28b5ee2e5c080`<br />**Graviton (ARM64)**: `sha256:f89962d971350ff6ab408cf6ec7bca9dd06152f0172b7f9c68ae770cc0fc4598` | General security feature updates. | March 26, 2026 | – | 
| v1.12.1 | **x86\_64 (AMD64)**: `sha256:f29a597745e5acff48809bebac7d8091bbc38229453dd26710c549b817362491`<br />**Graviton (ARM64)**: `sha256:089cebdc7e891177e107a099c9a4e362d9d74b5362cd374b448a16078040f6c6` | General performance tuning and security feature updates. | Nov 17, 2025 | – | 
| v1.11.0 | **x86\_64 (AMD64)**: `sha256:7c398fd50dee5fe493c361aa7fe191e094ddfa000c65b449a9ed6a5cd53610e7`<br />**Graviton (ARM64)**: `sha256:98a547b47d4770f45e75eb9730c807d9265722ca2f391e0aa5cb19e487ab455f` | Added support for Fedora 40 and Fedora 41 OS distributions. For more information, see [Validating architectural requirements](prereq-runtime-monitoring-eks-support.md#eksrunmon-supported-platform-concepts) (for EKS).<br />General performance tuning and security enhancements. | August 29, 2025 | – | 
| v1.10.0 | **x86\_64 (AMD64)**: `sha256:6dcbe5b055e1ef0af903071ede0b08f755ad5b7e9774a67df5399efdaa1f3d7d`<br />**Graviton (ARM64)**: `sha256:f05368822689610a4bab543abf93d3e070b1b559e62a2e67d82dfa9837600f72` | Improved container ID resolution.<br />General performance tuning and enhancements. | April 04, 2025 | – | 
| v1.9.0 | **x86\_64 (AMD64)**: `sha256:51c5789ef6570f9bec879ac48a8f4769718cbc31e45430032569917e219af63f`<br />**Graviton (ARM64)**: `sha256:9c2f74e7ea0827b7e422ae4c91fffc6c2bc41a1cdb96c7191d05259d337154e1` | General performance tuning and enhancements. | March 02, 2025 | – | 
| v1.8.1 | **x86\_64 (AMD64)**: `sha256:f2ce8cf89dbe17e3388cecb35053544dadf21af7770545f8d4b50384076aff47`<br />**Graviton (ARM64)**: `sha256:30f586e4b694e704bcafadfa9081ab0aeff3cfbcde39743a0f1e24f77d79627f` | Added support for CentOS Stream 9.0, RedHat 9.4, Fedora 34.0, and Ubuntu 24.04.<br />Support for ARM instances for `.../MetadataDNSRebind` finding.<br />General performance tuning and enhancements. | November 23, 2024 | – | 
| v1.7.1 | **x86\_64 (AMD64)**: `sha256:b8b86b5d0872c8b67fecf64ec3d172666360545435a1752447d510951a7fd749`<br />**Graviton (ARM64)**: `sha256:40ac4cfc354fd430ba7897ca1632e9a500ed13eeb0c315c5bcad38680e76b6e9` | General performance tuning and enhancements.<br />Includes support to capture additional security signals for future [GuardDuty Runtime Monitoring finding types](findings-runtime-monitoring.md).<br />Support for custom DNS resolvers. | September 13, 2024 | – | 
| v1.7.0 | **x86\_64 (AMD64)**: `sha256:f3a2a8806e6c2a7fd63a91cccf6f7dffcd7e68554a423d610cea8c7e8f2185ec`<br />**Graviton (ARM64)**: `sha256:b1a6db35a072c0de3c695e5e909a03e6c4e1fdbe47ecfaeb2784435cf67ebe0a` | General performance tuning and enhancements.<br />Includes support to capture additional security signals for future [GuardDuty Runtime Monitoring finding types](findings-runtime-monitoring.md). | August 17, 2024 | – | 
| v1.6.1 | **x86\_64 (AMD64)**: `sha256:30650708a6601f6d6b9046f54b30f5fd65af296b1e40b8c24426b9bdb07c3ab1`<br />**Graviton (ARM64)**: `sha256:5f637c42ffb306b20f776d9d83e1e0b4be40ce245be44afcf43a8902b4d71019` | General performance tuning and enhancements. | May 14, 2024 | – | 
| v1.6.0 | **x86\_64 (AMD64)**: `sha256:7dabcbee30d8b053676752fbc19e89f77272d9a6a53cc93731f5872180ef9010`<br />**Graviton (ARM64)**: `sha256:9710f53afccdf4f22b265a1a6fc27f1469403af1f7d5d08c4869a7269cdd2650` |  +  Supports GuardDuty automated agent configuration for EKS/EC2 resources. <br />+  Supports the new security signals and findings. For more information, see [Collected runtime event types that GuardDuty uses](runtime-monitoring-collected-events.md) and [GuardDuty Runtime Monitoring finding types](findings-runtime-monitoring.md). <br />+  General performance tuning and enhancements.   | April 29, 2024 | – | 
| v1.5.0 | **x86\_64 (AMD64)**: `sha256:e09a4e70af4058a212f172cc8eb3fc23ad9bed547ed609faa2bb82cf7cc5532d`<br />**Graviton (ARM64)**: `sha256:afc9a3f8f17ae12499d76069efcf1b46271a5a4b2b3f6ba5de54637b8f55d5c6` |  +  General performance tuning and enhancements. <br />+  Security enhancements including new event types under [Collected runtime event types](runtime-monitoring-collected-events.md). <br />+  Performance enhancements around CPU usage.   | March 07, 2024 | – | 
| v1.4.1 | **x86\_64 (AMD64)**: `sha256:66d491927763742660faa87cc2c39bb97b7873039157ae8b90bc999cb73d0b9c`<br />**Graviton (ARM64)**: `sha256:537a330b2dd82357024fb6daeb8761034b7defd43b10dffe0792c9e6d0778b40` | General performance tuning and enhancements. | January 16, 2024 | – | 
| v1.4.0 | **x86\_64 (AMD64)**: `sha256:848ce13d9430bad554ac23d4699551505326ada2a88e1a721fe9f86b56b52c0f`<br />**Graviton (ARM64)**: `sha256:0c650aeafeeb5f2bcb8b989ac849bedc1fae1a4de1cf6306ffdd9c6aebe67f8e` | Manifest mount point support better data collection<br />AppArmor configuration in manifest<br />Collect command line argument<br />General performance tuning and enhancements | December 21, 2023 | – | 
| v1.3.1 | **x86\_64 (AMD64)**: `sha256:55578fcb7b73097ade5c8404390ef16cf76a7b568490abaae01ac75992b3ea29`<br />**Graviton (ARM64)**: `sha256:e3ce8d66ac2121f8d476eb58f8bc50ab51336647615eb7cf514c21421cb818fd` | Important security patches and updates. | October 23, 2023 | – | 
| v1.3.0 | **x86\_64 (AMD64)**: `sha256:6dace2337dfbb7609811be89fb4b23ae0b865f1027ad78fbe69530bfbd46c694`<br />**Graviton (ARM64)**: `sha256:4928a7c6ef40e77c8ec95841323bb9a110db31f12c0ee7ab965e08b43efd01bb` | Supports Ubuntu platform<br />Supports Kubernetes version 1.28<br />General performance enhancements and stability improvement. | October 05, 2023 | – | 
| v1.2.0 | **x86\_64 (AMD64)**: `sha256:d610413d662ec042057f05d6942496d7f2c08e9f5a077ea307ffdb5d3f11bcc3`<br />**Graviton (ARM64)**: `sha256:174d7ab28b2f95e5309da80d95b88ad26f602dfe72c2b351a0ef9297a1412bfa` | In addition to AMD64-based instances, v1.2.0 now also supports ARM64-based instances. Added and verified support for Bottlerocket<br />Supports Kubernetes version 1.27<br />General performance enhancements and stability improvements. | June 16, 2023 | – | 
| v1.1.0 | `sha256:b19ba3a3c1a508d153263ae2fda891a7928b5ca9b3a5692db6c101829303281c` | In addition to [Kubernetes versions supported by GuardDuty security agent](prereq-runtime-monitoring-eks-support.md#gdu-agent-supported-k8-version), this agent release also supports Kubernetes version 1.26.<br />General performance enhancements and stability improvements. | May 2, 2023 | May 14, 2024 | 
| v1.0.0 | `sha256:e38bdd2b1323e89113f1a31bd4bc8e5a8098525dd98e6981a28b9906b1e4411e` | Initial release of Amazon EKS add-on agent. | March 30, 2023 | May 14, 2024 | 

<sup>**1**</sup> For information about updating your current agent version that is approaching the end of standard support, see [Updating security agent manually for Amazon EKS resources](eksrunmon-update-security-agent.md).

## Additional resources - next steps
<a name="runtime-monitoring-related-agent-versions-next-steps"></a>

For more information on the next steps, see the following topics:
+ [Prerequisites to enabling Runtime Monitoring](runtime-monitoring-prerequisites.md) - With new agent versions, there might be an update to the prerequisites section. Verify and validate that your resources meet the latest prerequisites.
+ [Managing GuardDuty security agents](runtime-monitoring-managing-agents.md) - When you manage the agent manually, then you're responsible for managing the updates to the agent version running on your resources. Based on your resource type (Amazon EKS or Amazon EC2-Amazon ECS), perform the steps to update the security agent. Also make sure to validate your [VPC endpoint configuration](https://docs.aws.amazon.com/guardduty/latest/ug/validate-vpc-endpoint-config-runtime-monitoring.html). 
+ [Reviewing runtime coverage statistics and troubleshooting issues](runtime-monitoring-assessing-coverage.md) - After you have updated the security agent, you can assess the runtime coverage of your resource. If there is any coverage issue, then use the associated troubleshooting steps.