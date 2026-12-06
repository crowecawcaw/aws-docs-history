

# Install EC2 Instance Connect on Lightsail Debian AMIs

Lightsail also offers its blueprints as Amazon Machine Images (AMIs) in AWS Marketplace, so you can launch them on Amazon Elastic Compute Cloud (Amazon EC2) instances. To see the available AMIs, visit the [Lightsail seller profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-lvy75kmxardl2) in AWS Marketplace.

Follow the steps in this tutorial to install EC2 Instance Connect on your Amazon EC2 instance and connect to it with SSH from your browser.

This tutorial applies only to the following Debian-based Lightsail AMIs: LAMP, WordPress, WordPress Multisite, Nginx, and Node.js. These AMIs don't include the EC2 Instance Connect package, and Debian doesn't provide one in its package repositories. You build the package from the AWS open-source [aws-ec2-instance-connect-config repository on the GitHub website](https://github.com/aws/aws-ec2-instance-connect-config), and then install it.

This tutorial uses an Amazon EC2 instance that you already have. Installing EC2 Instance Connect doesn't add AWS charges. Your instance continues to incur its normal charges while it runs.

**Note**  
Lightsail instances that you create from the same blueprints already support browser-based SSH from the Lightsail console, with no extra setup. If you don't need to run the blueprint on Amazon EC2, consider using a Lightsail instance instead. For more information, see [Connect to Linux or Unix instances on Lightsail](lightsail-how-to-connect-to-your-instance-virtual-private-server.md).

**Note**  
You're responsible for keeping the EC2 Instance Connect package up to date. To update it, repeat the steps in [Step 1: Build and install EC2 Instance Connect](#eic-debian-build-install) to build and install the newest release.

**Contents**
+ [Prerequisites](#eic-debian-prerequisites)
+ [Step 1: Build and install EC2 Instance Connect](#eic-debian-build-install)
+ [Step 2: Verify the installation](#eic-debian-verify)
+ [Step 3: Allow EC2 Instance Connect traffic in your security group](#eic-debian-security-group)
+ [Step 4: Connect from the Amazon EC2 console](#eic-debian-connect)
+ [Uninstall EC2 Instance Connect and clean up](#eic-debian-uninstall)
+ [Related resources](#eic-debian-related-resources)

## Prerequisites
<a name="eic-debian-prerequisites"></a>
+ You have a running Amazon EC2 instance that you launched from one of the Debian-based Lightsail AMIs in AWS Marketplace.
+ You can connect to the instance with SSH as the `admin` user, using the Amazon EC2 key pair that you chose when you launched the instance.

## Step 1: Build and install EC2 Instance Connect
<a name="eic-debian-build-install"></a>

Run the following commands on your instance.

**To build the EC2 Instance Connect package**

1. Open a terminal, and connect to your instance with SSH as the `admin` user.

1. Run the following shell commands to install the tools that you need to build the package:

   ```
   sudo apt-get update
   sudo apt-get install -y git make devscripts debhelper dpkg-dev gnupg
   ```

1. Run the following shell commands to download the source code and check out the newest release tag:

   ```
   git clone https://github.com/aws/aws-ec2-instance-connect-config.git
   cd aws-ec2-instance-connect-config
   TAG=$(git tag --sort=-v:refname | head -1)
   git checkout "$TAG"
   ```

1. Run the following shell commands to create a local GPG key to sign the package that you build, and configure the build tools to use it:

   ```
   gpg --batch --pinentry-mode loopback --passphrase '' \
       --quick-gen-key "EIC Build <eic-build@localhost>" ed25519 sign never
   KEYID=$(gpg --list-secret-keys --with-colons eic-build@localhost | awk -F: '/^fpr/{print $10; exit}')
   echo "DEBSIGN_KEYID=$KEYID" > ~/.devscripts
   ```
**Note**  
The Debian build tools sign the package files that they create, and the build stops if no signing key is available. Debian doesn't provide a signed EC2 Instance Connect package, so you create a local key that stays on your instance. The key only lets you confirm that the package you install is the one that you built. It isn't used to connect to your instance.

1. Run the following shell command to build the package:

   ```
   make deb
   ```

1. Run the following shell command to verify the signature of the package that you built:

   ```
   gpg --verify ec2-instance-connect_*.changes
   ```

   The output should look like the following example. The date and key fingerprint are different for your build.

   ```
   gpg: Signature made Fri Oct 30 17:11:02 2026 UTC
   gpg:                using EDDSA key {{key-fingerprint}}
   gpg: Good signature from "EIC Build <eic-build@localhost>" [ultimate]
   ```

   If the command prints an error such as `BAD signature` or `No public key` instead of `Good signature`, the key wasn't created or the build didn't sign the package. Repeat steps 4 and 5 of this procedure to create the key and build the package again.

**To install the EC2 Instance Connect package**

1. Run the following shell command to install the package:

   ```
   sudo apt-get install -y ./ec2-instance-connect_*_all.deb
   ```

1. The package configures the SSH server through a `systemd` drop-in file. Run the following shell commands to reload `systemd` and restart the SSH server so that the change takes effect:

   ```
   sudo systemctl daemon-reload
   sudo systemctl restart ssh
   ```

## Step 2: Verify the installation
<a name="eic-debian-verify"></a>

Run the following shell commands to confirm that the SSH server uses EC2 Instance Connect:

```
systemctl cat ssh | grep -i authorizedkeys
ps -o args= -C sshd | grep AuthorizedKeysCommand
```

The output should look like the following example. The first line comes from the `systemd` unit file, and the second line comes from the running SSH server. Both lines include `AuthorizedKeysCommand /usr/share/ec2-instance-connect/eic_run_authorized_keys` and `AuthorizedKeysCommandUser ec2-instance-connect`.

```
ExecStart=/usr/sbin/sshd -D -o "AuthorizedKeysCommand /usr/share/ec2-instance-connect/eic_run_authorized_keys %%u %%f" -o "AuthorizedKeysCommandUser ec2-instance-connect" $SSHD_OPTS
sshd: /usr/sbin/sshd -D -o AuthorizedKeysCommand /usr/share/ec2-instance-connect/eic_run_authorized_keys %u %f -o AuthorizedKeysCommandUser ec2-instance-connect [listener] 0 of 10-100 startups
```

**Note**  
The `sshd -T` command shows `none` for these settings, because the package sets them in the `systemd` drop-in file and not in `sshd_config`. Use the preceding commands instead.

## Step 3: Allow EC2 Instance Connect traffic in your security group
<a name="eic-debian-security-group"></a>

Add an inbound rule to the security group of your instance that allows TCP port 22 from the `com.amazonaws.{{region}}.ec2-instance-connect` managed prefix list. Replace {{region}} with the AWS Region of your instance, for example `us-east-1`. For more information about setting up EC2 Instance Connect, see [Set up EC2 Instance Connect](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html) in the *Amazon EC2 User Guide*.

## Step 4: Connect from the Amazon EC2 console
<a name="eic-debian-connect"></a>

1. Open the [Amazon EC2 console](https://console.aws.amazon.com/ec2/).

1. Select your instance, and then choose **Connect**.

1. On the **EC2 Instance Connect** tab, enter `admin` as the user name, and then choose **Connect**.

## Uninstall EC2 Instance Connect and clean up
<a name="eic-debian-uninstall"></a>

To remove EC2 Instance Connect from your instance, run the following shell commands:

```
sudo apt-get remove ec2-instance-connect
sudo systemctl daemon-reload && sudo systemctl restart ssh
```

If you no longer need the instance, terminate it to stop incurring charges for it. For more information about terminating instances, see [Terminate Amazon EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html) in the *Amazon EC2 User Guide*.

## Related resources
<a name="eic-debian-related-resources"></a>
+ [Connect to your Linux instance using EC2 Instance Connect](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-eic.html) in the *Amazon EC2 User Guide*
+ [aws-ec2-instance-connect-config repository on the GitHub website](https://github.com/aws/aws-ec2-instance-connect-config)