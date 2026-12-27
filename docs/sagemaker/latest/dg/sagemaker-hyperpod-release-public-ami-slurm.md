

# Public AMI releases for Slurm

The following release notes track the latest updates for Amazon SageMaker HyperPod public AMI releases for Slurm orchestration. Each release note includes a summarized list of packages pre-installed or pre-configured in the SageMaker HyperPod DLAMIs for Slurm support. These DLAMIs are built on Ubuntu 22.04. For public AMI releases for Amazon EKS orchestration, see [Public AMI releases for Amazon EKS](sagemaker-hyperpod-release-public-ami.md).

This page is regularly updated to provide comprehensive AMI lifecycle management information including security vulnerabilities, deprecation announcements, and patching recommendations. As part of a commitment to maintaining secure and up-to-date infrastructure, SageMaker AI continuously monitors all HyperPod public AMIs for critical vulnerabilities using automated scanning workflows. When critical security issues are identified, AMIs are systematically deprecated with appropriate migration guidance. Regular updates include Common Vulnerabilities and Exposures (CVE) remediation status, compliance findings, and recommended actions to ensure that you can maintain secure HyperPod environments while minimizing operational disruption during AMI transitions.

## SageMaker HyperPod public AMI releases for Slurm: December 16, 2026
<a name="sagemaker-hyperpod-release-public-ami-slurm-2026-12-16"></a>

Amazon SageMaker HyperPod has released updated public AMIs for Slurm clusters. The AMIs include the following:

------
#### [ x86\_64 ]

AMI Name: HyperPod Slurm Default-x86\_64 AMI Ubuntu 22.04 202612162117

This Slurm 25.11 public AMI for x86\_64 includes the following components:
+ Linux Kernel version: 6.8.0-1073-aws
+ Glibc version: 2.35-0ubuntu3.19
+ OpenSSL version: 3.0.2-0ubuntu1.31
+ FSx Lustre Client version: 2.15.6-1fsx38
+ Containerd version: 2.4.3
+ aws Neuronx DKMS version: 2.32.6.0
+ NVIDIA Driver version: 595.112.13
+ NVIDIA CUDA Default version: 13.2
+ CUDA version: 12.8, 12.9, 13.0, 13.2
+ EFA Installer version: 1.52.0
+ Python version: 3.10.12
+ Slurm version: 25.11.8
+ nvme-cli version: 1.16-3ubuntu0.3
+ stress version: 1.0.5-1
+ collectd version: 5.12.0-10ubuntu0.1
+ lustre-client version: 2.15.6-1fsx38
+ nvidia-imex version: 595.112.13-1ubuntu1
+ systemd version: 249.11-0ubuntu3.23
+ openssh version: 8.9p1-3ubuntu0.18
+ sudo version: 1.9.9-1ubuntu2.8
+ ufw version: 0.36.1-4ubuntu0.1
+ gcc version: 11.4.0
+ cmake version: 3.22.1-1ubuntu1.22.04.2
+ make version: 4.3
+ cloudwatch-agent version: 1.300075.0b2061-1
+ nfs-utils version: 2.6.1-1ubuntu1.2
+ iscsi-initiator-utils version: 2.1.5-1ubuntu1.4
+ lvm2 version: 2.03.11-2.1ubuntu5
+ ec2-instance-connect version: 1.1.14-0ubuntu1.1
+ rdma-core version: 65.0-1

------

## SageMaker HyperPod public AMI releases for Slurm: November 17, 2026
<a name="sagemaker-hyperpod-release-public-ami-slurm-2026-11-17"></a>

Amazon SageMaker HyperPod has released updated public AMIs for Slurm clusters. The AMIs include the following:

------
#### [ x86\_64 ]

AMI Name: HyperPod Slurm Default-x86\_64 AMI Ubuntu 22.04 202611172104

This Slurm 25.11 public AMI for x86\_64 includes the following components:
+ Linux Kernel version: 6.8.0-1069-aws
+ Glibc version: 2.35
+ OpenSSL version: 3.0.2
+ FSx Lustre Client version: 2.15.6-1fsx36
+ Containerd version: v2.4.2
+ aws Neuronx DKMS version: 2.31.8.0
+ NVIDIA Driver version: 595.112.07
+ NVIDIA CUDA Default version: 13.2
+ CUDA version: 12.8, 12.9, 13.0, 13.2
+ EFA Installer version: 1.51.0
+ Python version: 3.10.12
+ Slurm version: 25.11.8
+ nvme-cli version: 1.16
+ stress version: 1.0.5
+ collectd version: 5.12.0
+ lustre-client version: 2.15.6-1fsx36
+ nvidia-imex version: 595.112.07-1ubuntu1
+ systemd version: 249
+ openssh version: 8.9
+ sudo version: 1.9.9
+ ufw version: 0.36.1
+ gcc version: 11.4.0
+ cmake version: 3.22.1
+ make version: 4.3
+ cloudwatch-agent version: 1.300074.1b2005-1
+ nfs-utils version: 1:2.6.1-1ubuntu1.2
+ iscsi-initiator-utils version: 2.1.5-1ubuntu1.3
+ lvm2 version: 2.03.11
+ ec2-instance-connect version: 1.1.14-0ubuntu1.1
+ rdma-core version: 65.0-1

------