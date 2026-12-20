

# Mounting volumes on Linux clients

We recommend that the volumes you want to mount with Linux clients have a security style setting of `UNIX`. For more information, see [Managing FSx for ONTAP volumes](managing-volumes.md).

**Note**  
By default, FSx for ONTAP NFS mounts are `hard` mounts. To ensure a smooth failover in the event that one occurs, we recommend that you use the default `hard` mount option.

**To mount an ONTAP volume on a Linux client**

1. Open the Amazon EC2 console at [https://console.aws.amazon.com/ec2/](https://console.aws.amazon.com/ec2/).

1. Create or select an Amazon EC2 instance running Amazon Linux 2 that is in the same VPC as the file system.

   For more information on launching an EC2 Linux instance, see [ Step 1: Launch an instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html#ec2-launch-instance) in the *Amazon EC2 User Guide*.

1. Connect to your Amazon EC2 Linux instance. For more information, see [ Connect to your Linux instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstances.html) in the *Amazon EC2 User Guide*.

1. Open a terminal on your EC2 instance using secure shell (SSH), and log in with the appropriate credentials.

1. Create a directory on the EC2 instance for mounting the SVM volume as follows:

   ```
   sudo mkdir /fsx
   ```

1. Mount the volume to the directory you just created using the following command:

   ```
   sudo mount -t nfs {{svm-dns-name}}:/{{volume-junction-path}} /fsx
   ```

   The following example uses sample values.

   ```
   sudo mount -t nfs svm-01234567890abdef0.fs-01234567890abcdef1.fsx.us-east-1.amazonaws.com:/vol1 /fsx
   ```

   You can also use the SVM's IP address instead of its DNS name. We recommend using the DNS name to mount clients to second-generation and third-generation file systems because it helps ensure that your clients are balanced across your file system's high-availability (HA) pairs. 

   ```
   sudo mount -t nfs 198.51.100.1:/vol1 /fsx
   ```

On second-generation and third-generation Single-AZ file systems with two or more HA pairs, Amazon FSx enables the parallel NFS (pNFS) protocol on your SVMs. Clients that mount volumes with NFS v4.1 or later use pNFS by default, which lets them send I/O directly to the HA pair that owns the data. Amazon FSx doesn't enable pNFS on file systems with one HA pair.

Amazon FSx enables pNFS on each SVM that you create while the file system has two or more HA pairs. It also enables pNFS on all existing SVMs when you add HA pairs to a file system that has one HA pair.

To check whether pNFS is enabled on an SVM, run the following ONTAP CLI command. Replace `{{svm-name}}` with the name of your SVM.

```
::> vserver nfs show -vserver {{svm-name}} -fields v4.1-pnfs
```

For more information about this command, see [**vserver nfs show**](https://docs.netapp.com/us-en/ontap-cli/vserver-nfs-show.html) on the NetApp documentation website.

## Using /etc/fstab to mount automatically on instance reboot
<a name="mount-fs-auto-mount-update-fstab"></a>

To automatically remount your FSx for ONTAP volume when an Amazon EC2 Linux instance reboots, use the `/etc/fstab` file. The `/etc/fstab` file contains information about file systems. The command `mount -a`, which runs during instance start-up, mounts the file systems listed in `/etc/fstab`.

**Note**  
FSx for ONTAP file systems do not support automatic mounting using `/etc/fstab` on Amazon EC2 Mac instances.

**Note**  
Before you can update the `/etc/fstab` file of your EC2 instance, make sure that you already created your FSx for ONTAP file system. For more information, see [Creating file systems](creating-file-systems.md).

**To update the /etc/fstab file on your EC2 instance**

1. Connect to your EC2 instance:
   + To connect to your instance from a computer running macOS or Linux, specify the .pem file for your SSH command. To do this, use the `-i` option and the path to your private key.
   + To connect to your instance from a computer running Windows, you can either use MindTerm or PuTTY. To use PuTTY, install it and convert the .pem file to a .ppk file.

   For more information, see the following topics in the *Amazon EC2 User Guide*:
   +  [Connecting to your Linux instance using SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)
   +  [Connecting to your Linux instance from Windows using PuTTY](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html) 

1. Create a local directory that will be used to mount the SVM volume.

   ```
   sudo mkdir /fsx
   ```

1. Open the `/etc/fstab` file in an editor of your choice.

1. Add the following line to the `/etc/fstab` file. Insert a tab character between each parameter. It should appear as one line with no line breaks.

   ```
   {{svm-dns-name}}:{{volume-junction-path}} /fsx nfs nfsvers={{version}},defaults 0 0
   ```

   You can also use the IP address of volume's SVM. The last three parameters indicate NFS options (which we set to default), dumping of file system and filesystem check (these are typically not used so we set them to 0).

1. Save the changes to the file.

1. Now mount the file share using the following command. The next time the system starts, the folder will be mounted automatically.

   ```
   sudo mount /fsx
   sudo mount {{svm-dns-name}}:{{volume-junction-path}}
   ```

Your EC2 instance is now configured to mount the ONTAP volume whenever it restarts.