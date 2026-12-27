

# Public AMI releases for Amazon EKS

The following release notes track the latest updates for Amazon SageMaker HyperPod public AMI releases for Amazon EKS orchestration. You can use these public AMIs as a base to build custom AMIs. Each release note includes a summarized list of packages pre-installed or pre-configured in the SageMaker HyperPod DLAMIs for Amazon EKS support. Each DLAMI supports a specific Kubernetes version and is built on the Amazon Linux version shown in its AMI name. For public AMI releases for Slurm orchestration, see [Public AMI releases for Slurm](sagemaker-hyperpod-release-public-ami-slurm.md). For information about Amazon SageMaker HyperPod feature releases, see [Amazon SageMaker HyperPod release notes](sagemaker-hyperpod-release-notes.md).

This page is regularly updated to provide comprehensive AMI lifecycle management information including security vulnerabilities, deprecation announcements, and patching recommendations. As part of a commitment to maintaining secure and up-to-date infrastructure, SageMaker AI continuously monitors all HyperPod public AMIs for critical vulnerabilities using automated scanning workflows. When critical security issues are identified, AMIs are systematically deprecated with appropriate migration guidance. Regular updates include Common Vulnerabilities and Exposures (CVE) remediation status, compliance findings, and recommended actions to ensure that you can maintain secure HyperPod environments while minimizing operational disruption during AMI transitions.

## SageMaker HyperPod public AMI releases: December 16, 2026
<a name="sagemaker-hyperpod-release-public-ami-2026-12-16"></a>

Amazon SageMaker HyperPod has released updated public AMIs for Amazon EKS clusters. The AMIs include the following:

------
#### [ K8s v1.31 ]

AMI Name: HyperPod EKS 1.31 x86\_64 AMI Amazon Linux 2023 202612162117
+ **Amazon EKS Components**
  + Kubernetes Version: 1.31.13-eks-ecaa3a6
  + Containerd Version: 2.3.7
  + Runc Version: 1.4.4
+ **Linux Kernel:** 6.12.120-145.219.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.32.6.0
+ **NVIDIA Driver:** 620.70.10
+ **NVIDIA CUDA toolkit:** 13.5
+ **EFA Installer:** 1.52.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300075.0
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.32 ]

AMI Name: HyperPod EKS 1.32 x86\_64 AMI Amazon Linux 2023 202612162117
+ **Amazon EKS Components**
  + Kubernetes Version: 1.32.9-eks-ecaa3a6
  + Containerd Version: 2.3.7
  + Runc Version: 1.4.4
+ **Linux Kernel:** 6.12.120-145.219.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.32.6.0
+ **NVIDIA Driver:** 620.70.10
+ **NVIDIA CUDA toolkit:** 13.5
+ **EFA Installer:** 1.52.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300075.0
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.33 ]

AMI Name: HyperPod EKS 1.33 x86\_64 AMI Amazon Linux 2023 202612162117
+ **Amazon EKS Components**
  + Kubernetes Version: 1.33.5-eks-ecaa3a6
  + Containerd Version: 2.3.7
  + Runc Version: 1.4.4
+ **Linux Kernel:** 6.12.120-145.219.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.32.6.0
+ **NVIDIA Driver:** 620.70.10
+ **NVIDIA CUDA toolkit:** 13.5
+ **EFA Installer:** 1.52.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300075.0
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.34 ]

AMI Name: HyperPod EKS 1.34 x86\_64 AMI Amazon Linux 2023 202612162117
+ **Amazon EKS Components**
  + Kubernetes Version: 1.34.2-eks-ecaa3a6
  + Containerd Version: 2.3.7
  + Runc Version: 1.4.4
+ **Linux Kernel:** 6.12.120-145.219.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.32.6.0
+ **NVIDIA Driver:** 620.70.10
+ **NVIDIA CUDA toolkit:** 13.5
+ **EFA Installer:** 1.52.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300075.0
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.35 ]

AMI Name: HyperPod EKS 1.35 x86\_64 AMI Amazon Linux 2023 202612162117
+ **Amazon EKS Components**
  + Kubernetes Version: 1.35.2-eks-f69f56f
  + Containerd Version: 2.3.7
  + Runc Version: 1.4.4
+ **Linux Kernel:** 6.12.120-145.219.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.32.6.0
+ **NVIDIA Driver:** 620.70.10
+ **NVIDIA CUDA toolkit:** 13.5
+ **EFA Installer:** 1.52.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300075.0
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.36 ]

AMI Name: HyperPod EKS 1.36 x86\_64 AMI Amazon Linux 2023 202612162117
+ **Amazon EKS Components**
  + Kubernetes Version: 1.36.2-eks-7d6f6ec
  + Containerd Version: 2.3.7
  + Runc Version: 1.4.4
+ **Linux Kernel:** 6.12.120-145.219.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.32.6.0
+ **NVIDIA Driver:** 620.70.10
+ **NVIDIA CUDA toolkit:** 13.5
+ **EFA Installer:** 1.52.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300075.0
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.37 ]

AMI Name: HyperPod EKS Universal x86\_64 AMI Amazon Linux 2023 202612162117
+ **Amazon EKS Components**
  + Containerd Version: 2.3.7
  + Runc Version: 1.4.4
+ **Linux Kernel:** 6.12.120-145.219.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.32.6.0
+ **NVIDIA Driver:** 620.70.10
+ **Maximum supported CUDA:** 13.5
+ **NVIDIA CUDA toolkit:** 13.5
+ **EFA Installer:** 1.52.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300075.0
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------

## SageMaker HyperPod public AMI releases: November 17, 2026
<a name="sagemaker-hyperpod-release-public-ami-2026-11-17"></a>

Amazon SageMaker HyperPod has released updated public AMIs for Amazon EKS clusters. The AMIs include the following:

------
#### [ K8s v1.31 ]

AMI Name: HyperPod EKS 1.31 x86\_64 AMI Amazon Linux 2023 202611172104
+ **Amazon EKS Components**
  + Kubernetes Version: 1.31.13-eks-ecaa3a6
  + Containerd Version: 2.3.7\+unknown
  + Runc Version: 1.4.3
+ **Linux Kernel:** 6.12.115-140.210.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.31.8.0
+ **NVIDIA Driver:** 595.112.07
+ **NVIDIA CUDA toolkit:** 13.2
+ **EFA Installer:** 1.51.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13 1.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0.
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **nvidia-imex:** 595.112.07
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300073.2
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.32 ]

AMI Name: HyperPod EKS 1.32 x86\_64 AMI Amazon Linux 2023 202611172104
+ **Amazon EKS Components**
  + Kubernetes Version: 1.32.9-eks-ecaa3a6
  + Containerd Version: 2.3.7\+unknown
  + Runc Version: 1.4.3
+ **Linux Kernel:** 6.12.115-140.210.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.31.8.0
+ **NVIDIA Driver:** 595.112.07
+ **NVIDIA CUDA toolkit:** 13.2
+ **EFA Installer:** 1.51.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13 1.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0.
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **nvidia-imex:** 595.112.07
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300073.2
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.33 ]

AMI Name: HyperPod EKS 1.33 x86\_64 AMI Amazon Linux 2023 202611172104
+ **Amazon EKS Components**
  + Kubernetes Version: 1.33.5-eks-ecaa3a6
  + Containerd Version: 2.3.7\+unknown
  + Runc Version: 1.4.3
+ **Linux Kernel:** 6.12.115-140.210.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.31.8.0
+ **NVIDIA Driver:** 595.112.07
+ **NVIDIA CUDA toolkit:** 13.2
+ **EFA Installer:** 1.51.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13 1.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0.
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **nvidia-imex:** 595.112.07
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300073.2
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.34 ]

AMI Name: HyperPod EKS 1.34 x86\_64 AMI Amazon Linux 2023 202611172104
+ **Amazon EKS Components**
  + Kubernetes Version: 1.34.2-eks-ecaa3a6
  + Containerd Version: 2.3.7\+unknown
  + Runc Version: 1.4.3
+ **Linux Kernel:** 6.12.115-140.210.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.31.8.0
+ **NVIDIA Driver:** 595.112.07
+ **NVIDIA CUDA toolkit:** 13.2
+ **EFA Installer:** 1.51.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13 1.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0.
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **nvidia-imex:** 595.112.07
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300073.2
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.35 ]

AMI Name: HyperPod EKS 1.35 x86\_64 AMI Amazon Linux 2023 202611172104
+ **Amazon EKS Components**
  + Kubernetes Version: 1.35.2-eks-f69f56f
  + Containerd Version: 2.3.7\+unknown
  + Runc Version: 1.4.3
+ **Linux Kernel:** 6.12.115-140.210.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.31.8.0
+ **NVIDIA Driver:** 595.112.07
+ **NVIDIA CUDA toolkit:** 13.2
+ **EFA Installer:** 1.51.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13 1.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0.
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **nvidia-imex:** 595.112.07
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300073.2
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.36 ]

AMI Name: HyperPod EKS 1.36 x86\_64 AMI Amazon Linux 2023 202611172104
+ **Amazon EKS Components**
  + Kubernetes Version: 1.36.2-eks-7d6f6ec
  + Containerd Version: 2.3.7\+unknown
  + Runc Version: 1.4.3
+ **Linux Kernel:** 6.12.115-140.210.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.31.8.0
+ **NVIDIA Driver:** 595.112.07
+ **NVIDIA CUDA toolkit:** 13.2
+ **EFA Installer:** 1.51.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13 1.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0.
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **nvidia-imex:** 595.112.07
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300073.2
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------
#### [ K8s v1.37 ]

AMI Name: HyperPod EKS Universal x86\_64 AMI Amazon Linux 2023 202611172104
+ **Amazon EKS Components**
  + Containerd Version: 2.3.7\+unknown
  + Runc Version: 1.4.3
+ **Linux Kernel:** 6.12.115-140.210.amzn2023.x86\_64
+ **Glibc:** 2.34
+ **OpenSSL:** 3.5.8
+ **FSx Lustre Client:** 2.15.6
+ **Amazon SSM Agent:** 3.3.5828.0
+ **aws-neuronx-dkms:** 2.31.8.0
+ **NVIDIA Driver:** 595.112.07
+ **Maximum supported CUDA:** 13.2
+ **NVIDIA CUDA toolkit:** 13.2
+ **EFA Installer:** 1.51.0
+ **ENA Driver:** 2.17.5g
+ **Python:** 3.9.25
+ **nvme-cli:** 2.13 1.13
+ **stress:** 1.0.7
+ **collectd:** 5.12.0.
+ **acl:** 2.4.0
+ **lustre-client:** 2.15.6
+ **nvidia-imex:** 595.112.07
+ **systemd:** 252
+ **openssh:** 9.9
+ **sudo:** 1.9.15
+ **gcc:** 11.5.0
+ **cmake:** 3.22.2
+ **git:** 2.50.1
+ **make:** 4.3
+ **cloudwatch-agent:** 1.300073.2
+ **nfs-utils:** 2.5.4
+ **lvm2:** 2.03.16
+ **ec2-instance-connect:** 1.1
+ **aws-cfn-bootstrap:** 2.0
+ **rdma-core:** 65.0

------

## SageMaker HyperPod public AMI releases: August 04, 2025
<a name="sagemaker-hyperpod-release-public-ami-2025-08-04"></a>

Amazon SageMaker HyperPod now supports new public AMIs for Amazon EKS clusters. The AMIs include the following:

------
#### [ K8s v1.32 ]

AMI Name: HyperPod EKS 1.32 x86\_64 AMI Amazon Linux 2 2025080407
+ **Amazon EKS Components**
  + Kubernetes Version: 1.32.3
  + Containerd Version: 1.7.23
  + Runc Version: 1.2.6
  + AWS IAM Authenticator: 0.6.29
+ **Amazon SSM Agent:** 3.3.2299.0
+ **Linux Kernel:** 5.10.238-234.956.amzn2.x86\_64
+ **OSS NVIDIA driver:** 550.163.01
+ **NVIDIA CUDA:** 12.2
+ **EFA Installer:** 1.38.0
+ **GDRCopy:** 2.4.1
+ **NVIDIA container toolkit:** 1.17.8
+ **AWS OFI NCCL:** 1.13.0-aws
+ **Neuron packages:**
  + **aws-neuronx-dkms.noarch:** 2.22.2.0-dkms
  + **aws-neuronx-oci-hook.x86\_64:** 2.4.4.0-1
  + **aws-neuronx-tools.x86\_64:** 2.18.3.0-1
  + **aws-neuron-dkms.noarch:** 2.3.26.0-dkms
  + **aws-neuron-k8-plugin.x86\_64:** 1.9.3.0-1
  + **aws-neuron-k8-scheduler.x86\_64:** 1.9.3.0-1
  + **aws-neuron-runtime.x86\_64:** 1.6.24.0-1
  + **aws-neuron-runtime-base.x86\_64:** 1.6.21.0-1
  + **aws-neuron-tools.x86\_64:** 2.1.4.0-1
  + **aws-neuronx-collectives.x86\_64:** 2.27.34.0\_ec8cd5e8b-1
  + **aws-neuronx-gpsimd-customop.x86\_64:** 0.2.3.0-1
  + **aws-neuronx-gpsimd-customop-lib.x86\_64:** 0.17.1.0-1
  + **aws-neuronx-gpsimd-tools.x86\_64:** 0.17.0.0\_aacc27699-1
  + **aws-neuronx-k8-plugin.x86\_64:** 2.27.7.0-1
  + **aws-neuronx-k8-scheduler.x86\_64:** 2.27.7.0-1
  + **aws-neuronx-runtime-lib.x86\_64:** 2.27.23.0\_8deec4dbf-1
  + **aws-neuronx-tools.x86\_64:** 2.25.145.0-1
  + **tensorflow-model-server-neuron.x86\_64:** 2.8.0.2.3.0.0-0
  + **tensorflow-model-server-neuronx.x86\_64:** 2.10.1.2.12.2.0-0

------
#### [ K8s v1.30 ]

AMI Name: HyperPod EKS 1.30 x86\_64 AMI Amazon Linux 2 2025080407
+ **Amazon EKS Components**
  + Kubernetes Version: 1.30.11
  + Containerd Version: 1.7.\*
  + Runc Version: 1.2.6
  + AWS IAM Authenticator: 0.6.28
+ **Amazon SSM Agent:** 3.3.2299.0
+ **Linux Kernel:** 5.10.238-234.956.amzn2.x86\_64
+ **OSS NVIDIA driver:** 550.163.01
+ **NVIDIA CUDA:** 12.2
+ **EFA Installer:** 1.38.0
+ **GDRCopy:** 2.4.1
+ **NVIDIA container toolkit:** 1.17.8
+ **AWS OFI NCCL:** 1.13.0-aws
+ **Neuron packages:**
  + **aws-neuronx-dkms.noarch:** 2.22.2.0-dkms
  + **aws-neuronx-oci-hook.x86\_64:** 2.4.4.0-1
  + **aws-neuronx-tools.x86\_64:** 2.18.3.0-1
  + **aws-neuron-dkms.noarch:** 2.3.26.0-dkms
  + **aws-neuron-k8-plugin.x86\_64:** 1.9.3.0-1
  + **aws-neuron-k8-scheduler.x86\_64:** 1.9.3.0-1
  + **aws-neuron-runtime.x86\_64:** 1.6.24.0-1
  + **aws-neuron-runtime-base.x86\_64:** 1.6.21.0-1
  + **aws-neuron-tools.x86\_64:** 2.1.4.0-1
  + **aws-neuronx-collectives.x86\_64:** 2.27.34.0\_ec8cd5e8b-1
  + **aws-neuronx-gpsimd-customop.x86\_64:** 0.2.3.0-1
  + **aws-neuronx-gpsimd-customop-lib.x86\_64:** 0.17.1.0-1
  + **aws-neuronx-gpsimd-tools.x86\_64:** 0.17.0.0\_aacc27699-1
  + **aws-neuronx-k8-plugin.x86\_64:** 2.27.7.0-1
  + **aws-neuronx-k8-scheduler.x86\_64:** 2.27.7.0-1
  + **aws-neuronx-runtime-lib.x86\_64:** 2.27.23.0\_8deec4dbf-1
  + **aws-neuronx-tools.x86\_64:** 2.25.145.0-1
  + **tensorflow-model-server-neuron.x86\_64:** 2.8.0.2.3.0.0-0
  + **tensorflow-model-server-neuronx.x86\_64:** 2.10.1.2.12.2.0-0

------
#### [ K8s v1.31 ]

AMI Name: HyperPod EKS 1.31 x86\_64 AMI Amazon Linux 2 2025080407
+ **Amazon EKS Components**
  + Kubernetes Version: 1.31.7
  + Containerd Version: 1.7.\*
  + Runc Version: 1.2.6
  + AWS IAM Authenticator: 0.6.28
+ **Amazon SSM Agent:** 3.3.2299.0
+ **Linux Kernel:** 5.10.238-234.956.amzn2.x86\_64
+ **OSS NVIDIA driver:** 550.163.01
+ **NVIDIA CUDA:** 12.2
+ **EFA Installer:** 1.38.0
+ **GDRCopy:** 2.4.1
+ **NVIDIA container toolkit:** 1.17.8
+ **AWS OFI NCCL:** 1.13.0-aws
+ **Neuron packages:**
  + **aws-neuronx-dkms.noarch:** 2.22.2.0-dkms
  + **aws-neuronx-oci-hook.x86\_64:** 2.4.4.0-1
  + **aws-neuronx-tools.x86\_64:** 2.18.3.0-1
  + **aws-neuron-dkms.noarch:** 2.3.26.0-dkms
  + **aws-neuron-k8-plugin.x86\_64:** 1.9.3.0-1
  + **aws-neuron-k8-scheduler.x86\_64:** 1.9.3.0-1
  + **aws-neuron-runtime.x86\_64:** 1.6.24.0-1
  + **aws-neuron-runtime-base.x86\_64:** 1.6.21.0-1
  + **aws-neuron-tools.x86\_64:** 2.1.4.0-1
  + **aws-neuronx-collectives.x86\_64:** 2.27.34.0\_ec8cd5e8b-1
  + **aws-neuronx-gpsimd-customop.x86\_64:** 0.2.3.0-1
  + **aws-neuronx-gpsimd-customop-lib.x86\_64:** 0.17.1.0-1
  + **aws-neuronx-gpsimd-tools.x86\_64:** 0.17.0.0\_aacc27699-1
  + **aws-neuronx-k8-plugin.x86\_64:** 2.27.7.0-1
  + **aws-neuronx-k8-scheduler.x86\_64:** 2.27.7.0-1
  + **aws-neuronx-runtime-lib.x86\_64:** 2.27.23.0\_8deec4dbf-1
  + **aws-neuronx-tools.x86\_64:** 2.25.145.0-1
  + **tensorflow-model-server-neuron.x86\_64:** 2.8.0.2.3.0.0-0
  + **tensorflow-model-server-neuronx.x86\_64:** 2.10.1.2.12.2.0-0

------
#### [ K8s v1.29 ]

AMI Name: HyperPod EKS 1.29 x86\_64 AMI Amazon Linux 2 2025080407
+ **Amazon EKS Components**
  + Kubernetes Version: 1.29.15
  + Containerd Version: 1.7.\*
  + Runc Version: 1.2.6
  + AWS IAM Authenticator: 0.6.28
+ **Amazon SSM Agent:** 3.3.2299.0
+ **Linux Kernel:** 5.10.238-234.956.amzn2.x86\_64
+ **OSS NVIDIA driver:** 550.163.01
+ **NVIDIA CUDA:** 12.2
+ **EFA Installer:** 1.38.0
+ **GDRCopy:** 2.4.1
+ **NVIDIA container toolkit:** 1.17.8
+ **AWS OFI NCCL:** 1.13.0-aws
+ **Neuron packages:**
  + **aws-neuronx-dkms.noarch:** 2.22.2.0-dkms
  + **aws-neuronx-oci-hook.x86\_64:** 2.4.4.0-1
  + **aws-neuronx-tools.x86\_64:** 2.18.3.0-1
  + **aws-neuron-dkms.noarch:** 2.3.26.0-dkms
  + **aws-neuron-k8-plugin.x86\_64:** 1.9.3.0-1
  + **aws-neuron-k8-scheduler.x86\_64:** 1.9.3.0-1
  + **aws-neuron-runtime.x86\_64:** 1.6.24.0-1
  + **aws-neuron-runtime-base.x86\_64:** 1.6.21.0-1
  + **aws-neuron-tools.x86\_64:** 2.1.4.0-1
  + **aws-neuronx-collectives.x86\_64:** 2.27.34.0\_ec8cd5e8b-1
  + **aws-neuronx-gpsimd-customop.x86\_64:** 0.2.3.0-1
  + **aws-neuronx-gpsimd-customop-lib.x86\_64:** 0.17.1.0-1
  + **aws-neuronx-gpsimd-tools.x86\_64:** 0.17.0.0\_aacc27699-1
  + **aws-neuronx-k8-plugin.x86\_64:** 2.27.7.0-1
  + **aws-neuronx-k8-scheduler.x86\_64:** 2.27.7.0-1
  + **aws-neuronx-runtime-lib.x86\_64:** 2.27.23.0\_8deec4dbf-1
  + **aws-neuronx-tools.x86\_64:** 2.25.145.0-1
  + **tensorflow-model-server-neuron.x86\_64:** 2.8.0.2.3.0.0-0
  + **tensorflow-model-server-neuronx.x86\_64:** 2.10.1.2.12.2.0-0

------
#### [ K8s v1.28 ]

AMI Name: HyperPod EKS 1.28 x86\_64 AMI Amazon Linux 2 2025080407
+ **Amazon EKS Components**
  + Kubernetes Version: 1.28.15
  + Containerd Version: 1.7.\*
  + Runc Version: 1.2.6
  + AWS IAM Authenticator: 0.6.28
+ **Amazon SSM Agent:** 3.3.2299.0
+ **Linux Kernel:** 5.10.238-234.956.amzn2.x86\_64
+ **OSS NVIDIA driver:** 550.163.01
+ **NVIDIA CUDA:** 12.2
+ **EFA Installer:** 1.38.0
+ **GDRCopy:** 2.4.1
+ **NVIDIA container toolkit:** 1.17.8
+ **AWS OFI NCCL:** 1.13.0-aws
+ **Neuron packages:**
  + **aws-neuronx-dkms.noarch:** 2.22.2.0-dkms
  + **aws-neuronx-oci-hook.x86\_64:** 2.4.4.0-1
  + **aws-neuronx-tools.x86\_64:** 2.18.3.0-1
  + **aws-neuron-dkms.noarch:** 2.3.26.0-dkms
  + **aws-neuron-k8-plugin.x86\_64:** 1.9.3.0-1
  + **aws-neuron-k8-scheduler.x86\_64:** 1.9.3.0-1
  + **aws-neuron-runtime.x86\_64:** 1.6.24.0-1
  + **aws-neuron-runtime-base.x86\_64:** 1.6.21.0-1
  + **aws-neuron-tools.x86\_64:** 2.1.4.0-1
  + **aws-neuronx-collectives.x86\_64:** 2.27.34.0\_ec8cd5e8b-1
  + **aws-neuronx-gpsimd-customop.x86\_64:** 0.2.3.0-1
  + **aws-neuronx-gpsimd-customop-lib.x86\_64:** 0.17.1.0-1
  + **aws-neuronx-gpsimd-tools.x86\_64:** 0.17.0.0\_aacc27699-1
  + **aws-neuronx-k8-plugin.x86\_64:** 2.27.7.0-1
  + **aws-neuronx-k8-scheduler.x86\_64:** 2.27.7.0-1
  + **aws-neuronx-runtime-lib.x86\_64:** 2.27.23.0\_8deec4dbf-1
  + **aws-neuronx-tools.x86\_64:** 2.25.145.0-1
  + **tensorflow-model-server-neuron.x86\_64:** 2.8.0.2.3.0.0-0
  + **tensorflow-model-server-neuronx.x86\_64:** 2.10.1.2.12.2.0-0

------