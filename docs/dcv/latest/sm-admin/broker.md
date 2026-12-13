

# Step 2: Set up the Amazon DCV Session Manager broker

The broker must be installed on a Linux host. For more information about the supported Linux distributions, see [Amazon DCV Session Manager requirements](requirements.md). Install the broker on a host that is separate from the agent and the Amazon DCV server host. The host can be installed on a different private network, but it must be able to connect to and communicate with the agent.

**To install and start the broker**

1. Connect to the host on which you intend to install the broker.

1. The packages are digitally signed with a secure GPG signature. To allow the package manager to verify the package signature, you must import the Amazon DCV GPG key. Run the following command to import the Amazon DCV GPG key. 
   + Amazon Linux 2, RHEL, CentOS, and Rocky Linux

     ```
     $ sudo rpm --import https://d1uj6qtbmh3dt5.cloudfront.net/NICE-GPG-KEY
     ```
   + Ubuntu

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/NICE-GPG-KEY
     ```

     ```
     $ gpg --import NICE-GPG-KEY
     ```

1. Download the installation package.
   + Amazon Linux 2

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/2026.0/SessionManagerBrokers/nice-dcv-session-manager-broker-2026.0.577-1.el7.noarch.rpm
     ```
   + Amazon Linux 2023

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/2026.0/SessionManagerBrokers/nice-dcv-session-manager-broker-2026.0.577-1.amzn2023.noarch.rpm
     ```
   + Amazon Linux 2027

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/2026.0/SessionManagerBrokers/nice-dcv-session-manager-broker-2026.0.577-1.amzn2027.noarch.rpm
     ```
   + RHEL 8.x, and Rocky Linux 8.x

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/2026.0/SessionManagerBrokers/nice-dcv-session-manager-broker-2026.0.577-1.el8.noarch.rpm
     ```
   + CentOS 9.x, RHEL 9.x, and Rocky Linux 9.x

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/2026.0/SessionManagerBrokers/nice-dcv-session-manager-broker-2026.0.577-1.el9.noarch.rpm
     ```
   + RHEL 10 and Rocky Linux 10

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/2026.0/SessionManagerBrokers/nice-dcv-session-manager-broker-2026.0.577-1.el10.noarch.rpm
     ```
   + Ubuntu 20.04

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/2026.0/SessionManagerBrokers/nice-dcv-session-manager-broker_2026.0.577-1_all.ubuntu2004.deb
     ```
   + Ubuntu 22.04

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/2026.0/SessionManagerBrokers/nice-dcv-session-manager-broker_2026.0.577-1_all.ubuntu2204.deb
     ```
   + Ubuntu 24.04

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/2026.0/SessionManagerBrokers/nice-dcv-session-manager-broker_2026.0.577-1_all.ubuntu2404.deb
     ```
   + Ubuntu 26.04

     ```
     $ wget https://d1uj6qtbmh3dt5.cloudfront.net/2026.0/SessionManagerBrokers/nice-dcv-session-manager-broker_2026.0.577-1_all.ubuntu2604.deb
     ```

1. Install the package.
   + Amazon Linux 2

     ```
     $ sudo yum install -y ./nice-dcv-session-manager-broker-2026.0.577-1.el7.noarch.rpm
     ```
   + Amazon Linux 2023

     ```
     $ sudo yum install -y ./nice-dcv-session-manager-broker-2026.0.577-1.amzn2023.noarch.rpm
     ```
   + Amazon Linux 2027

     ```
     $ sudo yum install -y ./nice-dcv-session-manager-broker-2026.0.577-1.amzn2027.noarch.rpm
     ```
   + RHEL 8.x and Rocky Linux 8.x

     ```
     $ sudo yum install -y ./nice-dcv-session-manager-broker-2026.0.577-1.el8.noarch.rpm
     ```
   + CentOS 9.x, RHEL 9.x, and Rocky Linux 9.x

     ```
     $ sudo yum install -y ./nice-dcv-session-manager-broker-2026.0.577-1.el9.noarch.rpm
     ```
   + RHEL 10 and Rocky Linux 10

     RHEL 10 and Rocky Linux 10 don't provide Java 11, which the broker requires. Before you install the broker, install Amazon Corretto 11. Add the Amazon Corretto repository and install Corretto 11:

     ```
     $ sudo rpm --import https://yum.corretto.aws/corretto.key
     $ sudo curl -L -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo
     $ sudo yum install -y java-11-amazon-corretto-devel
     ```

     For more information, see [Amazon Corretto 11 Installation Instructions for Debian-Based, RPM-Based and Alpine Linux Distributions](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/generic-linux-install.html). Then install the broker package:

     ```
     $ sudo yum install -y ./nice-dcv-session-manager-broker-2026.0.577-1.el10.noarch.rpm
     ```
   + Ubuntu 20.04

     ```
     $ sudo apt install -y ./nice-dcv-session-manager-broker_2026.0.577-1_all.ubuntu2004.deb
     ```
   + Ubuntu 22.04

     ```
     $ sudo apt install -y ./nice-dcv-session-manager-broker_2026.0.577-1_all.ubuntu2204.deb
     ```
   + Ubuntu 24.04

     ```
     $ sudo apt install -y ./nice-dcv-session-manager-broker_2026.0.577-1_all.ubuntu2404.deb
     ```
   + Ubuntu 26.04

     ```
     $ sudo apt install -y ./nice-dcv-session-manager-broker_2026.0.577-1_all.ubuntu2604.deb
     ```

1. Check that the default Java environment version is *11*

   ```
   $ java -version
   ```

    If not, you can explicitly set the Java home directory that the broker will use to target the right Java version. This is done setting the parameter `broker-java-home` in the broker configuration file. For more information, see [broker Configuration File](https://docs.aws.amazon.com/dcv/latest/sm-admin/broker-file.html). 
**Note**  
Install Java 11 from a package repository, not from an archive. When the broker starts for the first time, it uses the Java `keytool` command to create its default configuration and keystores, and it looks for `keytool` in the system path. Java installed from an archive is usually not in the system path, so the broker can't create these files and fails to start.

1. Start the broker service and ensure that it starts automatically every time the instance starts.

   ```
   $  sudo systemctl start dcv-session-manager-broker && sudo systemctl enable dcv-session-manager-broker
   ```

1. Place a copy of the broker's self-signed certificate in your user directory. You'll need it when you install the agents in the next step.

   ```
   sudo cp /var/lib/dcvsmbroker/security/dcvsmbroker_ca.pem $HOME
   ```