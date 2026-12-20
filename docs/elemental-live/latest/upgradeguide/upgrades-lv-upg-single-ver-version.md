

# Step A: Get ready to upgrade

The following steps prepare you for upgrading. Perform these steps to ensure that you don't lose any data during the upgrade process.

## Check essential notes
<a name="ver-ess-notes"></a>

To identify changes in behavior with the upgrade, see the essential notes in the [current Release Notes](https://docs.aws.amazon.com/elemental-live/latest/releasenotes/). 

## Check the free disk space
<a name="ver-free-space"></a>

In version 2.28.3 and later, the installer needs free space in the `/data` directory for the new software and for a temporary copy of the current installation. If there isn't enough free space, the installer stops with the message `Not enough disk space available for installation in /data`. Free up space in `/data`, and then run the installer again.

## Verify the worker type
<a name="ver-version-node"></a>

The software installer that you use for the nodes varies depending on whether you have GPU-accelerated software type or CPU-only. To determine the type of software, look at any web interface screen of the worker node. The top shows one or two icons as follows:
+ CPU and GPU icons: the software is *GPU-accelerated*.
+ CPU icon only: the software is *CPU-only*.