

This documentation references AWS ParallelCluster. For running HPC and AI workloads, we recommend [AWS Parallel Computing Service (AWS PCS)](https://aws.amazon.com/pcs/), our managed Slurm service that lets you focus on running your workloads rather than managing infrastructure.

# Install AWS ParallelCluster as a standalone application

Install AWS ParallelCluster as a standalone application on your environment. Follow the instructions for installing AWS ParallelCluster on an available OS in the following section.

**Prerequisites**
+ Linux x86 only.

**Note**  
 AWS ParallelCluster requires Node.js. The installer bundles a version of Node.js. It installs that version if Node.js isn't already installed. For the bundled version, see [Node.js compatibility](install-v3-parallelcluster.md#install-v3-nodejs-compatibility). If your system isn't compatible with the bundled version, install a compatible Node.js version before you install AWS ParallelCluster. 

## Linux
<a name="collapsible-linux"></a>

------
#### [ Linux x86 (64-bit) ]

**Install AWS ParallelCluster on your environment.**

1. Download the latest [ pcluster installer](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.16.3/installer/pcluster-installer-bundle-3.16.3.1775-node-v22.23.5-Linux_x86_64-signed.zip) ([ checksum](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.16.3/installer/pcluster-installer-bundle-3.16.3.1775-node-v22.23.5-Linux_x86_64-signed.zip-sha256sum)).

1. Unzip the installer bundle and install AWS ParallelCluster by using the following commands:

   ```
   $ unzip pcluster-installer-bundle-{{<VERSION>}}-Linux_x86_64-signed.zip -d pcluster-installer-bundle
   $ cd pcluster-installer-bundle
   $ chmod +x install_pcluster.sh
   ```

1. Run the following install script.

   ```
   $ bash install_pcluster.sh
   ```

1. Verify that AWS ParallelCluster is installed correctly.

   ```
   $ pcluster version
   {
       "version": "3.16.3"
   }
   ```

**Troubleshooting `pcluster` installation errors**
+ If the AWS ParallelCluster version isn't returned in step 4, restart the terminal or `source` the `bash_profile` to update the `PATH` variable to include the new binary directory as shown in the following example:

  ```bash
  $ source ~/.bash_profile
  ```
+ If you use your `pcluster` installation to create clusters with `CustomActions` specified as HTTPS resources, rather than S3 URIs, you might see a `WARNING` message indicating that these resources might not be verified ([`SSL: CERTIFICATE_VERIFY_FAILED`]). This is caused by a known issue and you can ignore this warning if you trust the authenticity of the specified resources.

------

To download a previous version of the installer, choose the installer and its checksum from the following list.

**Previous installer bundle versions**
+ Version 3.16.2: [pcluster installer](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.16.2/installer/pcluster-installer-bundle-3.16.2.1743-node-v22.22.0-Linux_x86_64-signed.zip) ([checksum](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.16.2/installer/pcluster-installer-bundle-3.16.2.1743-node-v22.22.0-Linux_x86_64-signed.zip-sha256sum))
+ Version 3.16.1: [pcluster installer](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.16.1/installer/pcluster-installer-bundle-3.16.1.1671-node-v22.22.0-Linux_x86_64-signed.zip) ([checksum](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.16.1/installer/pcluster-installer-bundle-3.16.1.1671-node-v22.22.0-Linux_x86_64-signed.zip-sha256sum))
+ Version 3.16.0: [pcluster installer](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.16.0/installer/pcluster-installer-bundle-3.16.0.1644-node-v22.22.0-Linux_x86_64-signed.zip) ([checksum](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.16.0/installer/pcluster-installer-bundle-3.16.0.1644-node-v22.22.0-Linux_x86_64-signed.zip-sha256sum))
+ Version 3.15.1: [pcluster installer](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.15.1/installer/pcluster-installer-bundle-3.15.1.1535-node-v22.22.0-Linux_x86_64-signed.zip) ([checksum](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.15.1/installer/pcluster-installer-bundle-3.15.1.1535-node-v22.22.0-Linux_x86_64-signed.zip-sha256sum))
+ Version 3.15.0: [pcluster installer](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.15.0/installer/pcluster-installer-bundle-3.15.0.1444-node-v22.22.0-Linux_x86_64-signed.zip) ([checksum](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.15.0/installer/pcluster-installer-bundle-3.15.0.1444-node-v22.22.0-Linux_x86_64-signed.zip-sha256sum))
+ Version 3.14.2: [pcluster installer](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.14.2/installer/pcluster-installer-bundle-3.14.2.1399-node-v22.22.0-Linux_x86_64-signed.zip) ([checksum](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.14.2/installer/pcluster-installer-bundle-3.14.2.1399-node-v22.22.0-Linux_x86_64-signed.zip-sha256sum))
+ Version 3.14.1: [pcluster installer](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.14.1/installer/pcluster-installer-bundle-3.14.1.1357-node-v20.18.3-Linux_x86_64-signed.zip) ([checksum](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.14.1/installer/pcluster-installer-bundle-3.14.1.1357-node-v20.18.3-Linux_x86_64-signed.zip-sha256sum))
+ Version 3.14.0: [pcluster installer](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.14.0/installer/pcluster-installer-bundle-3.14.0.1209-node-v20.18.3-Linux_x86_64-signed.zip) ([checksum](https://us-east-1-aws-parallelcluster.s3.amazonaws.com/parallelcluster/3.14.0/installer/pcluster-installer-bundle-3.14.0.1209-node-v20.18.3-Linux_x86_64-signed.zip-sha256sum))