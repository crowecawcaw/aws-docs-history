

# Install a newer Slurm maintenance release in AWS PCS

If you want to install a different Slurm maintenance release than the one in the AWS PCS Slurm installer, you can configure the installer for that release. For example, you can install Slurm 26.05.6 with the installer for 26.05.5. You then build a custom AMI and update your compute node groups to use it.

AWS PCS manages and updates the Slurm controller of your cluster. You manage the Slurm software on the AMIs of your compute node groups and login nodes.

**Important**  
Install only a maintenance release of the Slurm major version of your cluster. For example, on a cluster that runs Slurm 26.05, you can install 26.05.6. Do not install a release of a different major version. For more information about the Slurm versions that AWS PCS supports, see [Slurm versions in AWS PCS](slurm-versions.md).

## Prerequisites
<a name="troubleshooting-install-newer-slurm-release-prereq"></a>
+ The AWS CLI, configured for the AWS Region of your cluster.
+ An EC2 instance launched from your current custom AMI. For more information about custom AMIs, see [Custom Amazon Machine Images (AMIs) for AWS PCS](working-with_ami_custom.md).
+ The latest AWS PCS Slurm installer for the major version of your cluster, with a verified checksum. For more information about the installers, see [Software installers to build custom AMIs for AWS PCS](working-with_ami_installers.md).
+ The version of the SchedMD release, for example `26.05.6`. The SchedMD release tag for this version is `slurm-26-05-6-1`.

## Build the AMI
<a name="troubleshooting-install-newer-slurm-release-build"></a>

**To build an AMI with a newer Slurm maintenance release**

1. Find the Slurm version of your cluster. Replace {{my-cluster}} with the name or ID of your cluster.

   ```
   aws pcs get-cluster --cluster-identifier {{my-cluster}} \
       --query 'cluster.scheduler.version' --output text
   ```

1. On the instance, run the following shell commands to extract the AWS PCS Slurm installer for that major version.

   ```
   tar -xf aws-pcs-slurm-{{26.05}}-installer-{{26.05.5-2}}.tar.gz
   cd aws-pcs-slurm-{{26.05}}-installer
   ```

1. Download the SchedMD source archive of the release, and calculate its SHA256 checksum. If the instance cannot connect to the internet, do this step on a computer that can.

   ```
   curl -fLO https://github.com/SchedMD/slurm/archive/slurm-{{26-05-6-1}}.tar.gz
   sha256sum slurm-{{26-05-6-1}}.tar.gz
   ```

1. In `constants.sh`, set the release and the checksum from the previous step. Do not change other values. Run the following shell commands.

   ```
   sed -i \
       -e 's/^export SLURM_VERSION=.*/export SLURM_VERSION={{26-05-6-1}}/' \
       -e 's/^export SLURM_COMPLETE_VERSION=.*/export SLURM_COMPLETE_VERSION={{26.05.6}}/' \
       -e 's/^export SLURM_CHECKSUM=.*/export SLURM_CHECKSUM={{checksum}}/' \
       constants.sh
   grep -E '^export SLURM_(VERSION|COMPLETE_VERSION|CHECKSUM)=' constants.sh
   ```

1. Run the installer with one of the following options:
   + If the instance can connect to the internet, run the installer without archives.

     ```
     sudo ./installer.sh -y
     ```

     The installer downloads the release, PMIx, and libjwt. It compares the checksum of each file with the value in `constants.sh`. If a checksum does not match, the installer stops.
   + If the instance cannot connect to the internet, download the archives on a computer that can connect to the internet, and copy them to the instance. Use the Slurm archive from the previous steps. Get the PMIx and libjwt archives from `PMIX_URL` and `LIBJWT_URL` in `constants.sh`.

     The installer does not verify the checksum of an archive that you provide. Run the following shell commands on the instance. They compare each archive with `SLURM_CHECKSUM`, `PMIX_CHECKSUM`, and `LIBJWT_CHECKSUM` in `constants.sh`, and run the installer only if all checksums match.

     ```
     source constants.sh
     printf '%s  %s\n' \
         "${SLURM_CHECKSUM}" slurm-{{26-05-6-1}}.tar.gz \
         "${PMIX_CHECKSUM}" {{pmix-archive}} \
         "${LIBJWT_CHECKSUM}" {{libjwt-archive}} > archives.sha256
     sha256sum -c archives.sha256 && sudo ./installer.sh -y \
         --slurm-archive slurm-{{26-05-6-1}}.tar.gz \
         --pmix-archive {{pmix-archive}} \
         --libjwt-archive {{libjwt-archive}}
     ```

     The installer still installs operating system packages from the package repositories of the instance. If the instance uses local repository mirrors, add `--skip-repo-setup`.

   With both options, the installer installs Slurm in `/opt/aws/pcs/scheduler/slurm-{{26.05}}`. It also applies the AWS PCS Slurm patches of the major version to the release. If a patch does not apply to the release, the installer stops with `Failed to apply patch`. In this case, do not use the release. Contact [AWS Support](https://console.aws.amazon.com/support/home).

1. Make sure that the release is installed. Run the following shell commands.

   ```
   /opt/aws/pcs/scheduler/slurm-{{26.05}}/sbin/slurmd -V
   cat /opt/aws/pcs/scheduler/slurm-{{26.05}}/version
   ```

   The output shows the release, for example `slurm 26.05.6`.

1. Create an AMI from the instance. AMI creation can take several minutes.

## Use the AMI
<a name="troubleshooting-install-newer-slurm-release-use"></a>

**To use the new AMI on your cluster**

1. Update your compute node groups to use the new AMI. AWS PCS replaces the existing compute nodes after their running jobs finish, so the replacement can take as long as your longest running job. For more information about compute node group updates, see [Updating a compute node group in AWS PCS](working-with_cng_update.md). Do not patch running compute nodes directly. For more information about compute node patching, see [An EC2 instance in AWS PCS is terminated and replaced after reboot](troubleshooting_instance-terminated-after-reboot.md).

1. If you use standalone login nodes, replace them with instances that use the new AMI.

## When AWS PCS publishes an installer for the release
<a name="troubleshooting-install-newer-slurm-release-after"></a>

When AWS PCS publishes a Slurm installer for the same release or a later one, build your AMIs with that installer. You do not need to change `constants.sh` again.