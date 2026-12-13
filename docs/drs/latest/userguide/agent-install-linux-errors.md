

# Linux agent installation errors

This topic covers errors that you might encounter during or after installing the AWS Elastic Disaster Recovery agent on Linux source servers. Each section describes an error message, its cause, and the resolution.

**Topics**
+ [DRS-INST-002: Kernel headers link is broken](#error-kernel-headers-mismatch)
+ [DRS-INST-003: Kernel headers not found](#error-kernel-headers-not-found)
+ [DRS-INST-004: gcc not found](#error-gcc-not-found)
+ [DRS-INST-008: Unsupported Linux kernel version](#error-unsupported-kernel)
+ [DRS-INST-012: Oracle ASM Filter Driver requires a restart](#error-oracle-asmfd)
+ [DRS-INST-013: Agent driver build configuration failed](#error-driver-build-config-failed)
+ [DRS-INST-014: Agent driver compilation failed](#error-driver-compile-failed)
+ [DRS-INST-015: SUSE kernel headers package not found](#error-suse-kernel-headers)
+ [DRS-INST-022: Failed to create system user](#error-user-creation-failed)
+ [DRS-INST-025: Permission denied when loading kernel driver](#error-selinux-secure-boot)
+ [DRS-INST-027: Driver update environment file could not be prepared](#error-driver-update-env-prepare)
+ [DRS-INST-028: Could not remove files left by an earlier installation](#error-legacy-files-cleanup)
+ [DRS-INST-030: Kernel accepts only signed drivers](#error-kernel-signed-drivers-only)
+ [DRS-INST-914: Invalid driver state location](#error-driver-state-location)
+ [DRS-INST-915: Invalid disk path format](#error-disk-path-format)
+ [DRS-INST-916: Multipath disk detection failure](#error-multipath)
+ [DRS-INST-917: PowerPath multipath detected](#error-powerpath)
+ [DRS-INST-919: Prebuilt driver download failed](#error-precompiled-driver-download)
+ [DRS-INST-920: Prebuilt driver verification failed](#error-precompiled-driver-hash)
+ [DRS-INST-921: Prebuilt driver does not match the kernel](#error-precompiled-driver-mismatch)
+ [DRS-INST-922: Prebuilt driver failed to load](#error-precompiled-driver-load)
+ [Environment errors](#linux-environment-errors)

## DRS-INST-002: Kernel headers link is broken
<a name="error-kernel-headers-mismatch"></a>

**Error message:** `Error code: DRS-INST-002 - Kernel headers link is broken`

**Cause:** The kernel headers link for the running kernel points to a directory that does not exist. This can occur after a kernel update removes the old headers.

**Resolution:** Complete the following steps to install the correct kernel headers.

1. Check the running kernel version:

   ```bash
   $ uname -r
   ```

1. Check installed headers:
   + **RHEL/CentOS/SUSE:**

     ```bash
     $ rpm -qa | grep 'kernel.*devel'
     ```
   + **Debian/Ubuntu:**

     ```bash
     $ dpkg -l | grep linux-headers
     ```

1. Check whether the header directory is a symlink. If it is a symlink, remove it:
   + **RHEL/CentOS/SUSE:**

     ```bash
     $ ls -l /usr/src/kernels
     ```
   + **Debian/Ubuntu:**

     ```bash
     $ ls -l /usr/src
     ```

   If a symlink exists, remove it with `rm`.

1. Install the correct headers:
   + **RHEL/CentOS:**

     ```bash
     $ sudo yum install kernel-devel-$(uname -r)
     ```
   + **SUSE:**

     ```bash
     $ sudo zypper install kernel-default-devel=$(uname -r | sed "s/-default//")
     ```
   + **Debian/Ubuntu:**

     ```bash
     $ sudo apt-get install linux-headers-$(uname -r)
     ```

1. If the headers are not available in your configured repositories, download them manually from one of the following sources:
   + **RHEL/CentOS/SUSE:** [rpm.pbone.net](https://rpm.pbone.net)
   + **Debian:** [packages.debian.org](https://packages.debian.org)
   + **Ubuntu:** [packages.ubuntu.com](https://packages.ubuntu.com)

**Note**  
Multiple kernel-headers versions can coexist safely. Installing new headers does not affect the running kernel.

## DRS-INST-003: Kernel headers not found
<a name="error-kernel-headers-not-found"></a>

**Error message:** `Error code: DRS-INST-003 - Kernel headers not found`

**Cause:** The installer could not find kernel headers for the running kernel, and no headers package that matches `uname -r` was available.

**Resolution:** The resolution is the same as for a broken kernel headers link. Follow the resolution steps in [DRS-INST-002: Kernel headers link is broken](#error-kernel-headers-mismatch).

## DRS-INST-004: gcc not found
<a name="error-gcc-not-found"></a>

**Error message:** `Error code: DRS-INST-004 - gcc not found`

**Cause:** The `gcc` compiler is required to compile the replication driver, and the installer could not install it.

**Resolution:** Identify which condition prevented the installation and apply the corresponding fix. The following conditions are the most common.

**Unreachable package repositories**  
Check whether the repositories respond:  

```bash
$ sudo apt-get update
```
On RHEL, CentOS, and Amazon Linux, use the following command instead:  

```bash
$ sudo yum makecache
```
On SUSE, use the following command instead:  

```bash
$ sudo zypper refresh
```
If the command fails, restore repository access and run the installer again. If the server reaches the internet through a web proxy, configure that proxy for the package manager as well.

**gcc missing from the repositories**  
Check whether the configured repositories offer `gcc`:  

```bash
$ apt-cache policy gcc
```
On RHEL, CentOS, and Amazon Linux, use the following command instead:  

```bash
$ yum info gcc
```
On SUSE, use the following command instead:  

```bash
$ zypper info gcc
```
If no candidate version is listed, and this server is not permitted to reach an external repository, install `gcc` and `make` from local media or from an internal repository, and then run the installer again.

**Package manager lock contention**  
Check whether another package operation is running:  

```bash
$ pgrep -af 'apt|dpkg|yum|dnf|zypper|unattended'
```
The pattern covers the package managers and the unattended upgrade service, which is a common holder of the lock. Because the command matches full command lines, it can also list itself; disregard that entry. If it lists a package operation, wait for that operation to finish and then run the installer again.

**Insufficient free space**  
Check the file systems that hold the package cache and the installation target:  

```bash
$ df -h /var /usr
```
If either is full, delete unneeded files and run the installer again.

If none of the preceding conditions applies, install `gcc` and `make` manually and then run the installer again:
+ **RHEL/CentOS/Amazon Linux:**

  ```bash
  $ sudo yum install gcc make
  ```
+ **Debian/Ubuntu:**

  ```bash
  $ sudo apt-get install gcc make
  ```
+ **SUSE:**

  ```bash
  $ sudo zypper install gcc make
  ```

## DRS-INST-008: Unsupported Linux kernel version
<a name="error-unsupported-kernel"></a>

**Error message:** `Error code: DRS-INST-008 - Unsupported Linux kernel version`

**Cause:** The running kernel is not compatible with the AWS Elastic Disaster Recovery replication driver.

**Resolution:** Check the supported kernels list. If your kernel is listed but the error persists, ensure that the matching kernel headers are installed. For more information, see the [DRS-INST-002: Kernel headers link is broken](#error-kernel-headers-mismatch) section.

## DRS-INST-012: Oracle ASM Filter Driver requires a restart
<a name="error-oracle-asmfd"></a>

**Error message:** `Error code: DRS-INST-012 - Oracle ASM Filter Driver requires a restart`

**Cause:** The Oracle ASM Filter Driver (ASMFD) is loaded, but the AWS Elastic Disaster Recovery replication driver has not loaded yet. Installation completes successfully, but replication cannot start until the replication driver loads.

**Resolution:** Restart the source server. The replication driver loads during startup and replication begins automatically. You do not have to deactivate ASMFD.

## DRS-INST-013: Agent driver build configuration failed
<a name="error-driver-build-config-failed"></a>

**Error message:** `Error code: DRS-INST-013 - Agent driver build configuration failed`

**Cause:** The agent builds a kernel driver at install time. The kernel headers are present, but the `configure` step failed before compilation. This usually means the kernel development package (`kernel-devel` or `linux-headers`) for the running kernel is incomplete. It can also mean the kernel build tree at `/lib/modules/$(uname -r)/build` is missing or invalid.

**Resolution:** Complete the following steps.

1. Confirm the kernel build tree exists and resolves to a valid directory:

   ```bash
   $ ls -l /lib/modules/$(uname -r)/build
   ```

1. Reinstall the complete kernel development package that matches the running kernel version:
   + **RHEL/CentOS:**

     ```bash
     $ sudo yum install kernel-devel-$(uname -r)
     ```
   + **Debian/Ubuntu:**

     ```bash
     $ sudo apt-get install --reinstall linux-headers-$(uname -r)
     ```
   + **SUSE/SLES:**

     ```bash
     $ sudo zypper install kernel-default-devel=$(uname -r | sed "s/-default//") kernel-source
     ```

1. Run the AWS Replication Agent installer again.

1. If the error persists, collect the installation log (`aws_replication_agent_installer.log`), which contains the `configure` output, and contact AWS Support.

## DRS-INST-014: Agent driver compilation failed
<a name="error-driver-compile-failed"></a>

**Error message:** `Error code: DRS-INST-014 - Agent driver compilation failed`

**Cause:** The kernel headers are present, but the driver module failed to compile. This error usually occurs when the compiler or toolset is incompatible with the compiler that built the running kernel. For example, a mismatched `gcc` version can cause this error. Insufficient free disk space is another common cause.

**Resolution:** Complete the following steps.

1. Confirm that `gcc` and `make` are installed, and compare the `gcc` version with the compiler that built the running kernel:

   ```bash
   $ gcc --version
   $ cat /proc/version
   ```

1. If the versions differ, install a compatible compiler toolchain, then run the installer again.

1. Confirm that there is sufficient free disk space:

   ```bash
   $ df -h /
   ```

1. If the error persists, collect the installation log (`aws_replication_agent_installer.log`), which contains the `make` output, and contact AWS Support.

## DRS-INST-015: SUSE kernel headers package not found
<a name="error-suse-kernel-headers"></a>

**Error message:** `Error code: DRS-INST-015 - SUSE kernel headers package not found`

**Cause:** On SUSE Linux Enterprise Server, the installer searches for the `kernel-source` package that matches the running kernel. It then installs the matching `kernel-default-devel` headers. The `zypper` search returned no matching package, which usually means the configured repositories do not include the required package.

**Resolution:** Complete the following steps.

1. Check the running kernel version:

   ```bash
   $ uname -r
   ```

1. Refresh the repositories and install the matching kernel development packages:

   ```bash
   $ sudo zypper refresh
   $ sudo zypper install kernel-default-devel=$(uname -r | sed "s/-default//") kernel-source
   ```

1. If your repositories do not include the required packages, register the server with the SUSE Customer Center (SCC) to enable the required module. Then run the installer again. Alternatively, contact your SUSE support representative to obtain the correct packages before running the installer.

1. If the error persists, collect the installation log (`aws_replication_agent_installer.log`) and contact AWS Support.

## DRS-INST-022: Failed to create system user
<a name="error-user-creation-failed"></a>

**Error message:** `Error code: DRS-INST-022 - Failed to create system user`

**Cause:** The installer cannot create or configure the `aws-replication` system user because of a file-level restriction.

**Resolution:** Identify which restriction is blocking user creation and apply the corresponding fix.

**Immutable user database files**  
Check for the immutable attribute:  

```bash
$ lsattr /etc/passwd /etc/group /etc/shadow
```
Remove the immutable attribute:  

```bash
$ sudo chattr -i /etc/passwd /etc/group /etc/shadow
```
Run the agent installer. Re-apply the immutable attribute after installation completes.  
The immutable attribute might be intentional security hardening. Consult your system administrator before removing it. Re-apply the attribute after installation.

**Installation directory not writable or immutable**  
Check whether the file system is mounted read-only:  

```bash
$ findmnt -T /var/lib/aws-replication-agent
```
If the `OPTIONS` column includes `ro`, remount the file system with write permissions and run the installer again.  
Check whether the directory has the immutable attribute:  

```bash
$ lsattr -d /var/lib/aws-replication-agent
```
If the output includes `i`, remove the immutable attribute:  

```bash
$ sudo chattr -i /var/lib/aws-replication-agent
```
Run the installer again after removing the attribute.

**Invalid sudoers file**  
Validate the existing `/etc/sudoers` file:  

```bash
$ sudo visudo -c
```
Correct any reported syntax errors, then run the installer again. Your existing `/etc/sudoers` file remains unchanged.

## DRS-INST-025: Permission denied when loading kernel driver
<a name="error-selinux-secure-boot"></a>

**Error message:** `Error code: DRS-INST-025 - Permission denied when loading kernel driver`

**Cause:** SELinux or endpoint protection software is blocking kernel module insertion. Earlier installer versions also report this error when Secure Boot blocks the driver.

**Resolution:** Identify which mechanism is blocking the module and apply the corresponding fix.

**SELinux**  
Check SELinux status:  

```bash
$ sestatus
```
Fix the security context on the driver module:  

```bash
$ restorecon /lib/modules/*/extra/aws-replication-driver.ko
```

**Secure Boot**  
When the kernel accepts only signed drivers (Secure Boot, `module.sig_enforce`, or kernel lockdown), the installer now reports DRS-INST-030 instead of this error. In that case, follow the steps in [DRS-INST-030: Kernel accepts only signed drivers](#error-kernel-signed-drivers-only).

**Antivirus or endpoint protection**  
Check your endpoint protection software and add AWS Elastic Disaster Recovery components to the allow list.

## DRS-INST-027: Driver update environment file could not be prepared
<a name="error-driver-update-env-prepare"></a>

**Error message:** `Error code: DRS-INST-027 - Driver update environment file could not be prepared`

The installer prints the following text before the error code:

`Could not prepare the AWS Replication Agent driver update environment file at /var/lib/aws-replication-agent/aws-replication-driver-update.env. Remove any file, directory, or link at that path that the installer did not create, then run the installer again.`

**Cause:** The installer creates and owns this file, and it could not write it. The file could not be written because a directory already occupies the path, the path is not writable, or the file system is full.

**Resolution:** Inspect the path named in the error message, then clear whatever is blocking it.

1. Inspect the path named in the error message:

   ```bash
   $ ls -ld /var/lib/aws-replication-agent/aws-replication-driver-update.env
   ```

1. If a directory, or an object that the installer did not create, occupies the path, remove it:

   ```bash
   $ sudo rm -r /var/lib/aws-replication-agent/aws-replication-driver-update.env
   ```

1. If nothing occupies the path, the write failed. Confirm that the file system has free space and is not mounted read-only:

   ```bash
   $ df -h /var/lib/aws-replication-agent
   $ findmnt -T /var/lib/aws-replication-agent
   ```

   If the `OPTIONS` column includes `ro`, remount the file system with write permissions. Check the path for an immutable attribute, and remove it if present:

   ```bash
   $ lsattr -d /var/lib/aws-replication-agent
   $ sudo chattr -i /var/lib/aws-replication-agent
   ```

1. Run the AWS Replication Agent installer again.

## DRS-INST-028: Could not remove files left by an earlier installation
<a name="error-legacy-files-cleanup"></a>

**Error message:** `Error code: DRS-INST-028 - Could not remove files left by an earlier installation`

**Cause:** An earlier installation of the agent left runtime files in `/var/lib/aws-replication-agent`, and another user, usually `root`, owns them. The installer removes these files before it continues so that the agent can create them again. The installer cannot remove one of them, for example because the file system is read-only or the file has the immutable attribute.

**Resolution:** To let the installation continue, remove the files as root and run the installer again. The agent creates the files again when it starts.

1. Remove the runtime files:

   ```bash
   $ sudo rm -f /var/lib/aws-replication-agent/shutdown_pipe \
       /var/lib/aws-replication-agent/aws-replication-prepare.env \
       /var/lib/aws-replication-agent/aws-replication-prepare.env.tmp
   ```

1. If the command fails, check whether the file system is mounted read-only or the files have the immutable attribute:

   ```bash
   $ findmnt -T /var/lib/aws-replication-agent
   $ lsattr /var/lib/aws-replication-agent/shutdown_pipe \
       /var/lib/aws-replication-agent/aws-replication-prepare.env
   ```

   If the `OPTIONS` column includes `ro`, remount the file system with write permissions. If the `lsattr` output includes `i`, remove the attribute with `sudo chattr -i`. Then run the `rm` command again.

1. Run the agent installer again.

## DRS-INST-030: Kernel accepts only signed drivers
<a name="error-kernel-signed-drivers-only"></a>

**Error message:** `Error code: DRS-INST-030 - Kernel accepts only signed drivers`

**Cause:** On a Linux source server, the kernel loads only signed kernel modules. One of the following applies: Secure Boot is turned on in the server's firmware or hypervisor settings; the kernel command line sets `module.sig_enforce` or `lockdown`; or the kernel was built to require signed drivers. The AWS Replication Agent driver is not signed, so this server's kernel cannot load it. The installer does not build the driver on the server in this case, because the kernel would refuse that driver too.

**Resolution:** Find out why the kernel accepts only signed drivers, then change it if you can:

1. Check whether Secure Boot is turned on, and which settings the kernel command line contains:

   ```bash
   $ mokutil --sb-state
   $ cat /proc/cmdline
   ```

   To see whether the kernel logged a reason for refusing the driver, run the following command:

   ```bash
   $ sudo dmesg | tail
   ```

1. If Secure Boot is turned on, read the following note first.
**Important**  
Consult your security team before you turn off Secure Boot.

   Then turn off Secure Boot in the server's firmware or hypervisor settings.

1. If `/proc/cmdline` shows a `module.sig_enforce` or a `lockdown` setting, remove it from the kernel boot parameters in your boot loader configuration, then restart the server.

1. If Secure Boot is off and `/proc/cmdline` shows neither setting, the kernel requires signed drivers. Contact AWS Support.

1. If you changed a setting, run the AWS Replication Agent installer again.

## DRS-INST-914: Invalid driver state location
<a name="error-driver-state-location"></a>

**Error message:** `Error code: DRS-INST-914 - Invalid driver state location`

**Cause:** The path that you provided for the `--driver-state-location` parameter does not exist. Alternatively, the agent cannot write to that file system early in the boot process. For example, the agent cannot write to a Btrfs subvolume at that stage.

**Resolution:** Use one of the following options:
+ Provide an existing directory on a supported file system, such as ext4 or xfs.
+ Do not point the `--driver-state-location` parameter at a Btrfs subvolume.
+ Omit the `--driver-state-location` parameter so that the installer chooses the location automatically.

## DRS-INST-915: Invalid disk path format
<a name="error-disk-path-format"></a>

**Error message:** `Error code: DRS-INST-915 - Invalid disk path format`

**Cause:** The installer could not find a disk in the list that you provided with the `--devices` option, such as when the path contains apostrophes, brackets, or spaces, or when the device does not exist. The installer skips that disk and continues the installation without it.

**Resolution:** Use comma-separated paths only. Do not include quotes, brackets, or spaces. For example:

```bash
/dev/sda,/dev/sdb
```

Run the installer again with the corrected disk list so that the installer replicates the skipped disk.

## DRS-INST-916: Multipath disk detection failure
<a name="error-multipath"></a>

**Error message:** `Error code: DRS-INST-916 - Multipath disk detection failure`

**Cause:** Automatic disk detection cannot resolve multipath device mappings. The installation continues without interruption.

**Resolution:** Specify disks explicitly with the `--devices` and `--no-prompt` options:

```bash
$ sudo ./aws-replication-installer-init \
    --region {{region}} \
    --aws-access-key-id {{key}} \
    --aws-secret-access-key {{secret}} \
    --devices /dev/sda,/dev/mapper/mpatha \
    --no-prompt
```

If the installation still fails, add the `--force-volumes` option.

**Important**  
The `--force-volumes` option disables automatic disk detection. Manually verify that all required disks are included in the `--devices` list.

## DRS-INST-917: PowerPath multipath detected
<a name="error-powerpath"></a>

**Error message:** `Error code: DRS-INST-917 - PowerPath multipath detected`

**Cause:** PowerPath block-level I/O management conflicts with the AWS Elastic Disaster Recovery replication driver. The installation continues without interruption.

**Resolution:** Contact AWS Support for guidance on installing the agent on PowerPath-configured servers. Use the `--force-volumes` option as a potential workaround.

## DRS-INST-919: Prebuilt driver download failed
<a name="error-precompiled-driver-download"></a>

**Error message:** `Error code: DRS-INST-919 - Prebuilt driver download failed`

**Cause:** This message is a warning. The installer could not download the prebuilt replication driver or its tools for the kernel that the message names, so it built the driver on the server instead. The installation continues.

**Resolution:** No action is required if the installation completed. If the driver build that follows also fails, see the error that the installer reports for it. To use the prebuilt driver next time, confirm that the source server can reach the Amazon S3 endpoints in your Region over TCP port 443, as described in [Common requirements](agent-install-prerequisites.md#prereq-common), then run the installer again.

## DRS-INST-920: Prebuilt driver verification failed
<a name="error-precompiled-driver-hash"></a>

**Error message:** `Error code: DRS-INST-920 - Prebuilt driver verification failed`

**Cause:** This message is a warning. The prebuilt replication driver or its tools that the installer downloaded for the kernel that the message names failed verification, so the installer did not use them and built the driver on the server instead. The installation continues.

**Resolution:** No action is required if the installation completed. If the driver build that follows also fails, see the error that the installer reports for it. To use the prebuilt driver, run the installer again. If this warning repeats, contact AWS Support.

## DRS-INST-921: Prebuilt driver does not match the kernel
<a name="error-precompiled-driver-mismatch"></a>

**Error message:** `Error code: DRS-INST-921 - Prebuilt driver does not match the kernel`

**Cause:** This message is a warning. The prebuilt replication driver that the installer downloaded does not match the kernel that the message names, or the agent version that you are installing. The installer did not use it and built the driver on the server instead. The installation continues.

**Resolution:** No action is required if the installation completed. If the driver build that follows also fails, see the error that the installer reports for it. If this warning repeats, contact AWS Support.

## DRS-INST-922: Prebuilt driver failed to load
<a name="error-precompiled-driver-load"></a>

**Error message:** `Error code: DRS-INST-922 - Prebuilt driver failed to load`

**Cause:** This message is a warning. The installer downloaded and verified the prebuilt replication driver, but the driver or its tools could not be installed or loaded on this server. The installer built the driver on the server instead. The installation continues.

**Resolution:** No action is required if the installation completed. If the driver build that follows also fails, see the error that the installer reports for it. To see why the kernel did not load the prebuilt driver, run the following command:

```bash
$ sudo dmesg | tail
```

If this warning repeats, contact AWS Support.

## Environment errors
<a name="linux-environment-errors"></a>

### GLIBC version not found
<a name="error-glibc-version"></a>

**Error message:** `version 'GLIBC_2.7' not found (required by ./aws-replication-installer-64bit)`

**Cause:** The operating system is unsupported or too old for the agent binary.

**Resolution:** Verify that your operating system is supported. For more information, see [Supported Linux operating systems](https://docs.aws.amazon.com/drs/latest/userguide/Supported-Operating-Systems-Linux.html).

### Failed to map segment from shared object
<a name="error-noexec-tmp"></a>

**Error message:** `error while loading shared libraries: libz.so.1: failed to map segment from shared object`

**Cause:** The `/tmp` directory is mounted with the `noexec` option.

**Resolution:** Use one of the following options:
+ **Option 1:** Temporarily remount `/tmp` with execute permissions:

  ```bash
  $ sudo mount /tmp -o remount,exec
  ```
+ **Option 2:** Set the `TMPDIR` environment variable to a directory with execute permissions:

  ```bash
  $ TMPDIR='{{/path/to/exec/dir}}' sudo ./aws-replication-installer-init
  ```

**Note**  
The `noexec` option on `/tmp` is a common security hardening measure. The `TMPDIR` alternative avoids modifying mount options.

### Driver compiled for a different kernel
<a name="error-driver-compiled"></a>

**Error message:** The agent log shows that the driver was compiled for a different kernel version and cannot load.

**Cause:** The kernel was updated (for example, through `yum update` or automated patching) after the agent driver was originally built. This commonly occurs when significant time passes between failover and failback.

**Resolution:** Reboot the server to load the current kernel, then reinstall the agent. On a recovery instance, reboot and reinstall the agent as a recovery instance.