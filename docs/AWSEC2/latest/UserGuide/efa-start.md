

# Get started with EFA and MPI for HPC workloads on Amazon EC2

This tutorial helps you to launch an EFA and MPI-enabled instance cluster for HPC workloads.

**Note**  
The `u7i-12tb.224xlarge`, `u7in-16tb.224xlarge`, `u7in-24tb.224xlarge`, and `u7in-32tb.224xlarge` instances can run up to 128 parallel MPI processes with Open MPI or up to 256 parallel MPI processes with Intel MPI.

**Topics**
+ [Step 1: Prepare an EFA-enabled security group](#efa-start-security)
+ [Step 2: Launch a temporary instance](#efa-start-tempinstance)
+ [Step 3: Install the EFA software](#efa-start-enable)
+ [Step 4: (*Optional*) Enable Open MPI 5](#efa-start-ompi5)
+ [Step 5: (*Optional*) Install Intel MPI](#efa-start-impi)
+ [Step 6: Disable ptrace protection](#efa-start-ptrace)
+ [Step 7. Confirm installation](#efa-start-test)
+ [Step 8: Install your HPC application](#efa-start-hpc-app)
+ [Step 9: Create an EFA-enabled AMI](#efa-start-ami)
+ [Step 10: Launch EFA-enabled instances into a cluster placement group](#efa-start-instances)
+ [Step 11: Terminate the temporary instance](#efa-start-terminate)
+ [Step 12: Enable passwordless SSH](#efa-start-passwordless)

## Step 1: Prepare an EFA-enabled security group
<a name="efa-start-security"></a>

An EFA requires a security group that allows all inbound and outbound traffic to and from the security group itself. The following procedure creates a security group that allows all inbound and outbound traffic to and from itself, and that allows inbound SSH traffic from any IPv4 address for SSH connectivity.

**Important**  
This security group is intended for testing purposes only. For your production environments, we recommend that you create an inbound SSH rule that allows traffic only from the IP address from which you are connecting, such as the IP address of your computer, or a range of IP addresses in your local network.

For other scenarios, see [Security group rules for different use cases](security-group-rules-reference.md).

**To create an EFA-enabled security group**

1. Open the Amazon EC2 console at [https://console.aws.amazon.com/ec2/](https://console.aws.amazon.com/ec2/).

1. In the navigation pane, choose **Security Groups** and then choose **Create security group**.

1. In the **Create security group** window, do the following:

   1. For **Security group name**, enter a descriptive name for the security group, such as `EFA-enabled security group`.

   1. (Optional) For **Description**, enter a brief description of the security group.

   1. For **VPC**, select the VPC into which you intend to launch your EFA-enabled instances.

   1. Choose **Create security group**.

1. Select the security group that you created, and on the **Details** tab, copy the **Security group ID**.

1. With the security group still selected, choose **Actions**, **Edit inbound rules**, and then do the following:

   1. Choose **Add rule**.

   1. For **Type**, choose **All traffic**.

   1. For **Source type**, choose **Custom** and paste the security group ID that you copied into the field.

   1. Choose **Add rule**.

   1. For **Type**, choose **SSH**.

   1. For **Source type**, choose **Anywhere-IPv4**.

   1. Choose **Save rules**.

1. With the security group still selected, choose **Actions**, **Edit outbound rules**, and then do the following:

   1. Choose **Add rule**.

   1. For **Type**, choose **All traffic**.

   1. For **Destination type**, choose **Custom** and paste the security group ID that you copied into the field.

   1. Choose **Save rules**.

**Important**  
The self-referencing inbound and outbound rules (allowing all traffic to and from the security group itself) are mandatory for EFA to function. Without these rules, EFA traffic between instances will be blocked.

## Step 2: Launch a temporary instance
<a name="efa-start-tempinstance"></a>

Launch a temporary instance that you can use to install and configure the EFA software components. You use this instance to create an EFA-enabled AMI from which you can launch your EFA-enabled instances. 

**To launch a temporary instance**

1. Open the Amazon EC2 console at [https://console.aws.amazon.com/ec2/](https://console.aws.amazon.com/ec2/).

1. In the navigation pane, choose **Instances**, and then choose **Launch Instances** to open the new launch instance wizard.

1. (*Optional*) In the **Name and tags** section, provide a name for the instance, such as `EFA-instance`. The name is assigned to the instance as a resource tag (`Name={{EFA-instance}}`).

1. In the **Application and OS Images** section, select an AMI for one of the [supported operating systems](efa.md#efa-os).

1. In the **Instance type** section, select a [supported instance type](efa.md#efa-instance-types).

1. In the **Key pair** section, select the key pair to use for the instance.

1. In the **Network settings** section, choose **Edit**, and then do the following:

   1. For **Subnet**, choose the subnet in which to launch the instance.
**Important**  
You must select a subnet. If you do not select a subnet, you can't enable the instance for EFA.

   1. For **Firewall (security groups)**, choose **Select existing security group**, and then select the security group that you created in the previous step.

   1. Expand the **Advanced network configuration** section.

      For **Network interface 1**, select **Network card index = 0**, **Device index = 0**, and **Interface type = EFA with ENA**.

      (Optional) If you are using a multi-card instance type, such as `p4d.24xlarge` or `p5.48xlarge`, for each additional network interface required, choose **Add network interface**, for **Network card index** select the next unused index, and then select **Device index = 1** and **Interface type = EFA with ENA** or **EFA-only**.

1. In the **Storage** section, configure the volumes as needed.

1. In the **Summary** panel on the right, choose **Launch instance**.

**Note**  
Consider requiring the use of IMDSv2 for the temporary instance as well as the AMI that you will create in [Step 9](#efa-start-ami) unless you have already [set IMDSv2 as the default for the account](configuring-IMDS-new-instances.md#set-imdsv2-account-defaults). For more information about IMDSv2 configuration steps, see [Configure instance metadata options for new instances](configuring-IMDS-new-instances.md). 

## Step 3: Install the EFA software
<a name="efa-start-enable"></a>

Install the EFA-enabled kernel, EFA drivers, Libfabric, and Open MPI stack that is required to support EFA on your temporary instance.

The steps differ depending on whether you intend to use EFA with Open MPI, with Intel MPI, or with Open MPI and Intel MPI.

**Note**  
Some operating systems might not be supported with Intel MPI. If you are using Intel MPI, refer to the [ Intel MPI documentation](https://www.intel.com/content/www/us/en/developer/articles/system-requirements/mpi-library-system-requirements.html) to verify support for your operating system.

**To install the EFA software**

1. Connect to the instance you launched. For more information, see [Connect to your Linux instance using SSH](connect-to-linux-instance.md).

1. To ensure that all of your software packages are up to date, perform a quick software update on your instance. This process may take a few minutes.
   + Amazon Linux 2023, RHEL 8/9, Rocky Linux 8/9

     ```bash
     $ sudo yum update -y
     ```
   + Ubuntu and Debian

     ```bash
     $ sudo apt-get update && sudo apt-get upgrade -y
     ```
   + SUSE Linux Enterprise

     ```bash
     $ sudo zypper update -y
     ```

1. Reboot the instance and reconnect to it.

1. Download the EFA software installation files. The software installation files are packaged into a compressed tarball (`.tar.gz`) file. To download the latest *stable* version, use the following command.

   You can also get the latest version by replacing the version number with `latest` in the preceding command.

   ```
   $ curl -O https://efa-installer.amazonaws.com/aws-efa-installer-1.52.1.tar.gz
   ```

1. (*Optional*) Verify the authenticity and integrity of the EFA tarball (`.tar.gz`) file.

   We recommend that you do this to verify the identity of the software publisher and to check that the file has not been altered or corrupted since it was published. If you do not want to verify the tarball file, skip this step.
**Note**  
Alternatively, if you prefer to verify the tarball file by using an MD5 or SHA256 checksum instead, see [Verify the EFA installer using a checksum](efa-verify.md).

   1. Download the public GPG key and import it into your keyring.

      ```
      $ wget https://efa-installer.amazonaws.com/aws-efa-installer.key && gpg --import aws-efa-installer.key
      ```

      The command should return a key value. Make a note of the key value, because you need it in the next step.

   1. Verify the GPG key's fingerprint. Run the following command and specify the key value from the previous step.

      ```
      $ gpg --fingerprint {{key_value}}
      ```

      The command should return a fingerprint that is identical to `4E90 91BC BB97 A96B 26B1 5E59 A054 80B1 DD2D 3CCC`. If the fingerprint does not match, don't run the EFA installation script, and contact Support.

   1. Download the signature file and verify the signature of the EFA tarball file.

      ```
      $ wget https://efa-installer.amazonaws.com/aws-efa-installer-1.52.1.tar.gz.sig && gpg --verify ./aws-efa-installer-1.52.1.tar.gz.sig
      ```

      The following shows example output.

      ```
      gpg: Signature made Wed 29 Jul 2020 12:50:13 AM UTC using RSA key ID DD2D3CCC
      gpg: Good signature from "Amazon EC2 EFA <ec2-efa-maintainers@amazon.com>"
      gpg: WARNING: This key is not certified with a trusted signature!
      gpg:          There is no indication that the signature belongs to the owner.
      Primary key fingerprint: 4E90 91BC BB97 A96B 26B1  5E59 A054 80B1 DD2D 3CCC
      ```

      If the result includes `Good signature`, and the fingerprint matches the fingerprint returned in the previous step, proceed to the next step. If not, don't run the EFA installation script, and contact Support.

1. Extract the files from the compressed `.tar.gz` file and navigate into the extracted directory.

   ```
   $ tar -xf aws-efa-installer-1.52.1.tar.gz && cd aws-efa-installer
   ```

1. (*Optional*) Verify individual package signatures during installation.

   Starting with EFA installer 1.48.0, the installer includes GPG-signed individual RPM and DEB packages. To verify the authenticity and integrity of each individual package during installation, use the `--check-signatures` flag. When you enable this flag, the installer verifies all package signatures first, and only proceeds with installation if every package passes verification. If any package fails verification, the installer exits immediately without installing anything.

   1. Download the GPG public key.

      ```
      $ wget https://efa-installer.amazonaws.com/aws-efa-installer.key
      ```

   1. Export the key path. Then, in the next step, append `--check-signatures` to the installation command and use `sudo -E` instead of `sudo` to preserve the environment variable.

      ```
      $ export EFA_INSTALLER_KEY=$(pwd)/aws-efa-installer.key
      ```

   On RPM-based systems (Amazon Linux, RHEL, Rocky Linux, and SUSE), the installer verifies each RPM using `rpm --checksig`. On DEB-based systems (Ubuntu, Debian), the installer verifies each DEB using GPG signature verification.

   If verification of any package fails, the installation immediately aborts, protecting your system against broken or malicious packages.
**Note**  
The `--check-signatures` flag is optional. Without it, the installer does not perform individual signature verification.

1. Install the EFA software. Do one of the following depending on your use case.
**Note**  
If you completed the previous optional step to set up package signature verification, append `--check-signatures` to the installation command and use `sudo -E` instead of `sudo`. For example: `sudo -E ./efa_installer.sh -y --check-signatures`.
**Note**  
**EFA does not support NVIDIA GPUDirect with SUSE Linux**. If you are using SUSE Linux, you must additionally specify the `--skip-kmod` option to prevent kmod installation. By default, SUSE Linux does not allow out-of-tree kernel modules.

------
#### [ Open MPI and Intel MPI ]

   If you intend to use EFA with Open MPI and Intel MPI, you must install the EFA software with Libfabric and Open MPI, and you ** must complete Step 5: Install Intel MPI**.

   To install the EFA software with Libfabric and Open MPI, run the following command.

**Note**  
From EFA 1.30.0, both Open MPI 4.1 and Open MPI 5 are installed by default. You can optionally specify the version of Open MPI that you want to install. To install only Open MPI 4.1, include `--mpi=openmpi4`. To install only Open MPI 5, include `--mpi=openmpi5`. To install both, omit the `--mpi` option.

   ```bash
   $ sudo ./efa_installer.sh -y
   ```

   Libfabric is installed to `/opt/amazon/efa`. Open MPI 4.1 is installed to `/opt/amazon/openmpi`. Open MPI 5 is installed to `/opt/amazon/openmpi5`.

------
#### [ Open MPI only ]

   If you intend to use EFA with Open MPI only, you must install the EFA software with Libfabric and Open MPI, and you can **skip Step 5: Install Intel MPI**. To install the EFA software with Libfabric and Open MPI, run the following command.

**Note**  
From EFA 1.30.0, both Open MPI 4.1 and Open MPI 5 are installed by default. You can optionally specify the version of Open MPI that you want to install. To install only Open MPI 4.1, include `--mpi=openmpi4`. To install only Open MPI 5, include `--mpi=openmpi5`. To install both, omit the `--mpi` option.

   ```bash
   $ sudo ./efa_installer.sh -y
   ```

   Libfabric is installed to `/opt/amazon/efa`. Open MPI 4.1 is installed to `/opt/amazon/openmpi`. Open MPI 5 is installed to `/opt/amazon/openmpi5`.

------
#### [ Intel MPI only ]

   If you intend to use EFA with Intel MPI only, you can install the EFA software without Libfabric and Open MPI. In this case, the EFA installer doesn't install Libfabric, and you choose which Libfabric Intel MPI uses. With Intel MPI 2021.18 and earlier, you use the Libfabric that's embedded in Intel MPI by default. With Intel MPI 2021.19 and later, Intel MPI no longer embeds Libfabric, and the Intel MPI offline installer installs the Intel Libfabric as a separate component in `/opt/intel/oneapi/libfabric/{{version}}`. If you choose to do this, you **must complete Step 5: Install Intel MPI** and configure Intel MPI to use the Libfabric that you choose.

   To install the EFA software without Libfabric and Open MPI, run the following command.

   ```bash
   $ sudo ./efa_installer.sh -y --minimal
   ```

------

1. If the EFA installer prompts you to reboot the instance, do so and then reconnect to the instance. Otherwise, log out of the instance and then log back in to complete the installation.

1. Delete the uncompressed tarball and the tarball itself. Otherwise, these will be included in the EFA-enabled AMI that you create, increasing its size.

## Step 4: (*Optional*) Enable Open MPI 5
<a name="efa-start-ompi5"></a>

**Note**  
Perform this step only if you intend to use Open MPI 5.

From EFA 1.30.0, both Open MPI 4.1 and Open MPI 5 are installed by default. Alternatively, you can choose to install only Open MPI 4.1 or Open MPI 5.

If you chose to install Open MPI 5 in **Step 3: Install the EFA software**, and you intend to use it, you must perform the following steps to enable it.

**To enable Open MPI 5**

1. Add Open MPI 5 to the PATH environment variable.

   ```bash
   $ module load openmpi5
   ```

1. Verify that Open MPI 5 is enabled for use.

   ```bash
   $ which mpicc
   ```

   The command should return the Open MPI 5 installation directory - `/opt/amazon/openmpi5`.

1. (*Optional*) To ensure that Open MPI 5 is added to PATH environment variable each time the instance starts, do the following:

------
#### [ bash shell ]

   Add `module load openmpi5` to `/home/{{username}}/.bashrc` and `/home/{{username}}/.bash_profile`.

------
#### [ csh and tcsh shells ]

   Add `module load openmpi5` to `/home/{{username}}/.cshrc`.

------

If you need to remove Open MPI 5 from the PATH environment variable, run the following command and remove the command from the shell startup scripts.

```bash
$ module unload openmpi5
```

## Step 5: (*Optional*) Install Intel MPI
<a name="efa-start-impi"></a>

**Important**  
Perform this step only if you intend to use Intel MPI. If you intend to only use Open MPI, skip this step. 

Intel MPI requires an additional installation and environment variable configuration.

**Note**  
Starting with Intel MPI 2021.19, the Intel MPI installation tree no longer includes Libfabric. The Intel MPI Library for Linux offline installer installs Libfabric, a separate Intel oneAPI component, alongside Intel MPI in its own directory (`/opt/intel/oneapi/libfabric/{{version}}`). Earlier versions of Intel MPI embed Libfabric in the Intel MPI installation, so you don't need to set it up separately. Intel MPI 2021.19 also deprecates `I_MPI_OFI_LIBRARY_INTERNAL` and the `-i_mpi_ofi_internal` option of `vars.sh`; they have no effect.

**Prerequisite**  
Ensure that the user performing the following steps has sudo permissions.

**To install Intel MPI**

1. To download the Intel MPI installation script, do the following

   1. Visit the [Intel website](https://www.intel.com/content/www/us/en/developer/articles/tool/oneapi-standalone-components.html#mpi).

   1. In the **Intel MPI Library** section of the webpage, choose the link for the **Intel MPI Library for Linux** **Offline** installer.

1. Run the installation script that you downloaded in the previous step.

   ```bash
   $ sudo bash {{installation_script_name}}.sh
   ```

1. In the installer, choose **Accept & install**.

1. Read the Intel Improvement Program, choose the appropriate option, and then choose **Begin Installation**.

1. When the installation completes, choose **Close**.

   The installer installs Intel MPI to `/opt/intel/oneapi/mpi/{{version}}`. For Intel MPI 2021.19 and later, it also installs the Intel Libfabric to `/opt/intel/oneapi/libfabric/{{version}}`. For example, Intel MPI 2021.19 installs Libfabric 2.6 to `/opt/intel/oneapi/libfabric/2.6`.

1. Choose which Libfabric Intel MPI uses, and add the commands that source its environment setup scripts to your shell startup scripts so that they run each time the instance starts. You can use the Libfabric that ships with the EFA installer, which we recommend, or the Intel Libfabric. Typically, the EFA installer ships with a later version of Libfabric than Intel MPI. In some cases, the Libfabric that ships with the EFA installer is more performant than that of Intel MPI.

   To use the Libfabric that ships with the EFA installer, source only the Intel MPI `vars.sh` script, not the Intel Libfabric environment script, and add the EFA installer's Libfabric to the library path. To use the Intel Libfabric, source its environment script before the Intel MPI `vars.sh` script. In the following examples, replace {{username}} with your user name. Do one of the following.

------
#### [ EFA installer Libfabric (bash shells) ]

   The following statements source the Intel MPI environment script and put the EFA installer's Libfabric first on the library path. Add them to `/home/{{username}}/.bashrc` and `/home/{{username}}/.bash_profile`.

   ```bash
   source /opt/intel/oneapi/mpi/latest/env/vars.sh
   export LD_LIBRARY_PATH=/opt/amazon/efa/lib64:$LD_LIBRARY_PATH
   ```

------
#### [ Intel Libfabric (bash shells) ]

   The following statements source the Intel Libfabric environment script before the Intel MPI environment script, so that Intel MPI uses the Intel Libfabric. Add them to `/home/{{username}}/.bashrc` and `/home/{{username}}/.bash_profile`.

   ```bash
   source /opt/intel/oneapi/libfabric/latest/env/vars.sh
   source /opt/intel/oneapi/mpi/latest/env/vars.sh
   ```

------
**Note**  
If you installed the EFA software without Libfabric and Open MPI (`--minimal`), the EFA installer doesn't install its Libfabric, and you choose the Libfabric that Intel MPI uses. The Intel MPI offline installer includes the Intel Libfabric, which you can set up with the **Intel Libfabric** option in this step.
**Note**  
With Intel MPI 2021.18 and earlier, Intel MPI embeds Libfabric, so you don't source a separate Libfabric environment script. Source only the Intel MPI `vars.sh` script. To use the Libfabric that ships with the EFA installer instead of the embedded one, also set `I_MPI_OFI_LIBRARY_INTERNAL` to `0`.

1. By default, if EFA is not available due to a misconfiguration, Intel MPI defaults to the TCP/IP network stack, which might result in slower application performance. You can prevent this by setting `I_MPI_OFI_PROVIDER` to `efa`. This causes Intel MPI to fail with the following error if EFA is not available:

   ```bash
   Abort (XXXXXX) on node 0 (rank 0 in comm 0): Fatal error in PMPI_Init: OtherMPI error,
   MPIR_Init_thread (XXX)........:	
   MPID_Init (XXXX)..............:
   MPIDI_OFI_mpi_init_hook (XXXX):
   open_fabric (XXXX)............:
   find_provider (XXXX)..........:
   OFI fi_getinfo() failed (ofi_init.c:2684:find_provider:
   ```

   Do one of the following depending on your shell.

------
#### [ bash shells ]

   Add the following statement to `/home/{{username}}/.bashrc` and `/home/{{username}}/.bash_profile`.

   ```bash
   export I_MPI_OFI_PROVIDER=efa
   ```

------
#### [ csh and tcsh shells ]

   Add the following statement to `/home/{{username}}/.cshrc`.

   ```bash
   setenv I_MPI_OFI_PROVIDER efa
   ```

------

1. By default, Intel MPI doesn't print debugging information. You can specify different verbosity levels to control the debugging information. Possible values (in order of the amount of detail they provide) are: `0` (default), `1`, `2`, `3`, `4`, `5`. Level `1` and higher prints the `libfabric version` and `libfabric provider`. Use `libfabric version` to check which Libfabric Intel MPI is using. If Intel MPI is using the Libfabric that ships with the EFA installer, the version matches the output of `/opt/amazon/efa/bin/fi_info --version`. If it's using the Intel Libfabric, the version matches the output of `/opt/intel/oneapi/libfabric/latest/bin/fi_info --version`. Use `libfabric provider` to check whether Intel MPI is using EFA or the TCP/IP network. If it's using EFA, the value is `efa`. If it's using TCP/IP, the value is `tcp;ofi_rxm`.

   To enable debugging information, do one of the following depending on your shell.

------
#### [ bash shells ]

   Add the following statement to `/home/{{username}}/.bashrc` and `/home/{{username}}/.bash_profile`.

   ```bash
   export I_MPI_DEBUG={{value}}
   ```

------
#### [ csh and tcsh shells ]

   Add the following statement to `/home/{{username}}/.cshrc`.

   ```bash
   setenv I_MPI_DEBUG {{value}}
   ```

------

1. By default, Intel MPI uses the operating system's shared memory (`shm`) for intra-node communication, and it uses Libfabric (`ofi`) only for inter-node communication. Generally, this configuration provides the best performance. However, in some cases the Intel MPI shm fabric can cause certain applications to hang indefinitely.

   To resolve this issue, you can force Intel MPI to use Libfabric for both intra-node and inter-node communication. To do this, do one of the following depending on your shell.

------
#### [ bash shells ]

   Add the following statement to `/home/{{username}}/.bashrc` and `/home/{{username}}/.bash_profile`.

   ```bash
   export I_MPI_FABRICS=ofi
   ```

------
#### [ csh and tcsh shells ]

   Add the following statement to `/home/{{username}}/.cshrc`.

   ```bash
   setenv I_MPI_FABRICS ofi
   ```

------
**Note**  
The EFA Libfabric provider uses the operating system's shared memory for intra-node communication. This means that setting `I_MPI_FABRICS` to `ofi` yields similar performance to the default `shm:ofi` configuration.

1. Log out of the instance and then log back in.

If you no longer want to use Intel MPI, remove the environment variables and **source** commands from the shell startup scripts.

## Step 6: Disable ptrace protection
<a name="efa-start-ptrace"></a>

To improve your HPC application's performance, Libfabric uses the instance's local memory for interprocess communications when the processes are running on the same instance. 

The shared memory feature uses Cross Memory Attach (CMA), which is not supported with *ptrace protection*. If you are using a Linux distribution that has ptrace protection enabled by default, such as Ubuntu, you must disable it. If your Linux distribution does not have ptrace protection enabled by default, skip this step.

**To disable ptrace protection**  
Do one of the following:
+ To temporarily disable ptrace protection for testing purposes, run the following command.

  ```bash
  $ sudo sysctl -w kernel.yama.ptrace_scope=0
  ```
+ To permanently disable ptrace protection, add `kernel.yama.ptrace_scope = 0` to `/etc/sysctl.d/10-ptrace.conf` and reboot the instance.

## Step 7. Confirm installation
<a name="efa-start-test"></a>

**To confirm successful installation**

1. To confirm that MPI was successfully installed, run the following command:

   ```bash
   $ which mpicc
   ```
   + For Open MPI, the returned path should include `/opt/amazon/`
   + For Intel MPI, the returned path should include `/opt/intel/`. If you do not get the expected output, ensure that you have sourced the Intel MPI `vars.sh` script.

1. To confirm that the EFA software components and Libfabric were successfully installed, run the following command.

   ```bash
   $ fi_info -p efa -t FI_EP_RDM
   ```

   The command should return information about the Libfabric EFA interfaces. The following example shows the command output.

   ```YAML
   provider: efa
       fabric: EFA-fe80::94:3dff:fe89:1b70
       domain: efa_0-rdm
       version: 2.0
       type: FI_EP_RDM
       protocol: FI_PROTO_EFA
   ```

## Step 8: Install your HPC application
<a name="efa-start-hpc-app"></a>

Install the HPC application on the temporary instance. The installation procedure varies depending on the specific HPC application. For more information, see [Manage OS updates](https://docs.aws.amazon.com/linux/al2023/ug/managing-repos-os-updates.html) in the *Amazon Linux 2023 User Guide*.

**Note**  
Refer to your HPC application's documentation for installation instructions.

## Step 9: Create an EFA-enabled AMI
<a name="efa-start-ami"></a>

After you have installed the required software components, you create an AMI that you can reuse to launch your EFA-enabled instances.

**To create an AMI from your temporary instance**

1. Open the Amazon EC2 console at [https://console.aws.amazon.com/ec2/](https://console.aws.amazon.com/ec2/).

1. In the navigation pane, choose **Instances**.

1. Select the temporary instance that you created and choose **Actions**, **Image**, **Create image**.

1. For **Create image**, do the following:

   1. For **Image name**, enter a descriptive name for the AMI.

   1. (Optional) For **Image description**, enter a brief description of the purpose of the AMI.

   1. Choose **Create image**.

1. In the navigation pane, choose **AMIs**.

1. Locate the AMI that you created in the list. Wait for the status to change from `pending` to `available` before continuing to the next step.

## Step 10: Launch EFA-enabled instances into a cluster placement group
<a name="efa-start-instances"></a>

Launch your EFA-enabled instances into a cluster placement group using the EFA-enabled AMI that you created in **Step 7**, and the EFA-enabled security group that you created in **Step 1**.

**Note**  
It is not an absolute requirement to launch your EFA-enabled instances into a cluster placement group. However, we do recommend running your EFA-enabled instances in a cluster placement group as it launches the instances into a low-latency group in a single Availability Zone.
To ensure that capacity is available as you scale your cluster's instances, you can create a Capacity Reservation for your cluster placement group. For more information, see [Use Capacity Reservations with placement groups](cr-cpg.md).

**To launch an instance**

1. Open the Amazon EC2 console at [https://console.aws.amazon.com/ec2/](https://console.aws.amazon.com/ec2/).

1. In the navigation pane, choose **Instances**, and then choose **Launch Instances** to open the new launch instance wizard.

1. (*Optional*) In the **Name and tags** section, provide a name for the instance, such as `EFA-instance`. The name is assigned to the instance as a resource tag (`Name={{EFA-instance}}`).

1. In the **Application and OS Images** section, choose **My AMIs**, and then select the AMI that you created in the previous step.

1. In the **Instance type** section, select a [supported instance type](efa.md#efa-instance-types).

1. In the **Key pair** section, select the key pair to use for the instance.

1. In the **Network settings** section, choose **Edit**, and then do the following:

   1. For **Subnet**, choose the subnet in which to launch the instance.
**Important**  
You must select a subnet. If you do not select a subnet, you can't enable the instance for EFA.

   1. For **Firewall (security groups)**, choose **Select existing security group**, and then select the security group that you created in the previous step.

   1. Expand the **Advanced network configuration** section.

      For **Network interface 1**, select **Network card index = 0**, **Device index = 0**, and **Interface type = EFA with ENA**.

      (*Optional*) If you are using a multi-card instance type, such as `p4d.24xlarge` or `p5.48xlarge`, for each additional network interface required, choose **Add network interface**, for **Network card index** select the next unused index, and then select **Device index = 1** and **Interface type = EFA with ENA** or **EFA-only**.

1. (*Optional*) In the **Storage** section, configure the volumes as needed.

1. In the **Advanced details** section, for **Placement group name**, select the cluster placement group into which to launch the instances. If you need to create a new cluster placement group, choose **Create new placement group**.

1. In the **Summary** panel on the right, for **Number of instances**, enter the number of EFA-enabled instances that you want to launch, and then choose **Launch instance**.

## Step 11: Terminate the temporary instance
<a name="efa-start-terminate"></a>

At this point, you no longer need the instance that you launched in [Step 2](#efa-start-tempinstance). You can terminate the instance to stop incurring charges for it.

**To terminate the temporary instance**

1. Open the Amazon EC2 console at [https://console.aws.amazon.com/ec2/](https://console.aws.amazon.com/ec2/).

1. In the navigation pane, choose **Instances**.

1. Select the temporary instance that you created and then choose **Actions**, **Instance state**, **Terminate (delete) instance**.

1. When prompted for confirmation, choose **Terminate (delete)**.

## Step 12: Enable passwordless SSH
<a name="efa-start-passwordless"></a>

To enable your applications to run across all of the instances in your cluster, you must enable passwordless SSH access from the leader node to the member nodes. The leader node is the instance from which you run your applications. The remaining instances in the cluster are the member nodes.

**To enable passwordless SSH between the instances in the cluster**

1. Select one instance in the cluster as the leader node, and connect to it.

1. Disable `strictHostKeyChecking` and enable `ForwardAgent` on the leader node. Open `~/.ssh/config` using your preferred text editor and add the following.

   ```
   Host *
       ForwardAgent yes
   Host *
       StrictHostKeyChecking no
   ```

1. Generate an RSA key pair.

   ```
   $ ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa
   ```

   The key pair is created in the `$HOME/.ssh/` directory.

1. Change the permissions of the private key on the leader node.

   ```
   $ chmod 600 ~/.ssh/id_rsa
   chmod 600 ~/.ssh/config
   ```

1. Open `~/.ssh/id_rsa.pub` using your preferred text editor and copy the key.

1. For each member node in the cluster, do the following:

   1. Connect to the instance.

   1. Open `~/.ssh/authorized_keys` using your preferred text editor and add the public key that you copied earlier.

1. To test that the passwordless SSH is functioning as expected, connect to your leader node and run the following command.

   ```
   $ ssh {{member_node_private_ip}}
   ```

   You should connect to the member node without being prompted for a key or password.