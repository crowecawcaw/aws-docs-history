

# Release notes for AWS PCS sample AMIs

Each AWS PCS sample AMI includes every Slurm version that AWS PCS supports, so there is one sample AMI for each architecture. For the supported Slurm versions, see [Supported Slurm versions in AWS PCS](slurm-versions.md#slurm-versions_releases). The AMI description lists the Slurm versions that the AMI includes.

The sample AMIs receive security updates and critical bug fixes. These incremental updates aren't included in these release notes.

**Important**  
Sample AMIs that include the Slurm version in the AMI name aren't released anymore and don't receive updates.

**Important**  
Sample AMIs are for demonstration purposes and are not recommended for production workloads.

The following table shows the contents of the current AWS PCS sample AMIs. Component versions are current as of December 1, 2026. Later sample AMIs can include newer versions.


| Item | x86\_64 | Arm64 | 
| --- | --- | --- | 
| AMI name | aws-pcs-sample\_ami-al2023-x86\_64 | aws-pcs-sample\_ami-al2023-arm64 | 
| Supported EC2 instances | All instances with a 64-bit x86 processor (Architectures=x86\_64) | All instances with a 64-bit Arm processor (Architectures=arm64) | 
| Slurm | Every supported Slurm version. For the list, see [Supported Slurm versions in AWS PCS](slurm-versions.md#slurm-versions_releases). | Every supported Slurm version. For the list, see [Supported Slurm versions in AWS PCS](slurm-versions.md#slurm-versions_releases). | 
| Operating system | Amazon Linux 2023 | Amazon Linux 2023 | 
| EBS volume type | gp3 | gp3 | 
| EFA installer | 1.49.0 | 1.49.0 | 
| GDRCopy | 2.6 | 2.6 | 
| NVIDIA driver | 595.58.03 | 595.58.03 | 
| NVIDIA CUDA | 13.2.1 | 13.2.1 | 

To find compatible instance types, open the Amazon EC2 console, choose **Instance Types**, and filter by **Architectures**. For more information about finding the current sample AMIs, see [Using sample Amazon Machine Images (AMIs) with AWS PCS](working-with_ami_samples.md).