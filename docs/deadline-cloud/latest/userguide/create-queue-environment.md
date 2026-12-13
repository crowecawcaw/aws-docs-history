

# Create a queue environment



A queue environment is a set of environment variables and commands that set up fleet workers. You can use queue environments to provide software applications, environment variables, and other resources to jobs in the queue.

When you create a queue, you have the option of creating a default conda queue environment. This environment provides service-managed fleets access to packages for partner DCC applications and renderers. For more information, see [Default conda queue environment](#conda-queue-environment).

You can add queue environments using the console, or by editing the json or YAML template directly. This procedure describes how to create an environment with the console.

1. To add a queue environment to a queue, navigate to the queue and select the **Queue environments tab**.

1. Choose **Actions**, then **Create new with form**.

1. Enter a name and description for the queue environment.

1. Choose **Add new environment variable**, and then enter a name and value for each variable you add.

1. (Optional) Enter a priority for the queue environment. The priority indicates the order that this queue environment will run on the worker. Higher priority queue environments will run first.

1. Choose **Create queue environment**. 

## Default conda queue environment
<a name="conda-queue-environment"></a>

When you create a queue associated with a service-managed fleet, you have the option of adding a default queue environment that supports conda to download and install packages in a virtual environment for your jobs. For more information, see [conda documentation](https://docs.conda.io/en/latest/) on the conda website.

If you add a default queue environment with the Deadline Cloud [console](https://console.aws.amazon.com/deadlinecloud/home), the environment is created for you. If you add a queue another way, such as the AWS CLI or with CloudFormation, you'll need to create the queue environment yourself. To ensure you have the correct contents for the environment, you can refer to the queue environment template YAML files. For the contents of the default queue environment, see the [default queue environment YAML file](https://github.com/aws-deadline/deadline-cloud-samples/blob/mainline/queue_environments/conda_queue_env_from_console.yaml) on the GitHub website.

There are other [queue environment templates](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/queue_environments#the-sample-queue-environments) available on the GitHub website that you can use as a starting point for your own needs.

Conda provides packages from *channels*. A channel is a location where packages are stored. Deadline Cloud provides a channel, `deadline-cloud`, that hosts conda packages that support partner DCC applications and renderers. Select each tab below to view the available packages for Linux or Windows.

------
#### [ Linux ]
+ Autodesk Arnold
  + `arnold=2025`
  + `arnold=2026`
+ Autodesk Arnold for Cinema 4D
  + `cinema4d-c4dtoa=2025`
  + `cinema4d-c4dtoa=2026`
  + `cinema4d-c4dtoa=2027`
+ Autodesk Arnold for Maya
  + `maya-mtoa=2024.5.5`
  + `maya-mtoa=2025.5.6`
  + `maya-mtoa=2026.5.6`
  + `maya-mtoa=2027.5.6`
+ Autodesk Maya
  + `maya=2024`
  + `maya=2025`
  + `maya=2026`
  + `maya=2027`
  + `maya-openjd`
+ Autodesk VRED
  + `vredcore=2025`
  + `vredcore=2026`
+ Blender
  + `blender=3.6`
  + `blender=4.2`
  + `blender=4.5`
  + `blender=5.0`
  + `blender=5.1`
  + `blender=5.2`
  + `blender-openjd`
+ Chaos V-Ray for Maya
  + `maya-vray=2025.7`
  + `maya-vray=2026.7`
  + `maya-vray=2027.7`
+ ComfyUI
  + `comfy=0.45`
  + `comfy=0.46`
  + `comfy=0.47`
+ Foundry Nuke
  + `nuke=15`
  + `nuke=16`
  + `nuke=17`
  + `nuke-openjd`
+ Maxon Cinema 4D
  + `cinema4d=2025`
  + `cinema4d=2026`
  + `cinema4d=2027`
  + `cinema4d-openjd`
+ Maxon Redshift for Maya
  + `maya-redshift=2025.4`
  + `maya-redshift=2026.8`
+ NVIDIA Isaac Lab
  + `isaaclab=3.0`
+ NVIDIA Isaac Sim
  + `isaacsim=6.2`
+ SideFX Houdini
  + `houdini=19.5`
  + `houdini=20.0`
  + `houdini=20.5`
  + `houdini=21.0`
  + `houdini=22.0`
  + `houdini-openjd`

------
#### [ Windows ]
+ Adobe After Effects
  + `aftereffects=24.6`
  + `aftereffects=25.1`
  + `aftereffects=25.2`
  + `aftereffects=25.6`
  + `aftereffects=26.0`
  + `aftereffects=26.5`
  + `aftereffects=27.0`
+ Autodesk Arnold for Cinema 4D
  + `cinema4d-c4dtoa=2025`
  + `cinema4d-c4dtoa=2026`
  + `cinema4d-c4dtoa=2027`
+ Maxon Cinema 4D
  + `cinema4d=2024`
  + `cinema4d=2025`
  + `cinema4d=2026`
  + `cinema4d=2027`
  + `cinema4d-openjd`
+ Unreal Engine
  + `unrealengine=5.4`
  + `unrealengine=5.5`
  + `unrealengine=5.6`
  + `unrealengine=5.7`
  + `unrealengine=5.8`
  + `unrealengine-symbols=5.6`
  + `unrealengine-symbols=5.7`
  + `unrealengine-symbols=5.8`
  + `unrealengine-openjd`

------

**Note**  
For **Cinema 4D**, the Linux conda package does not support substance 3D materials. Jobs with this material fail with one of the following errors:  

```
Commandline: ./modules/io_substance/source/substance_framework/src/details/detailsengine.cpp:794: SubstanceAir::Details::Engine::Context::Context(SubstanceAir::Details::Engine&, SubstanceAir::RenderCallbacks*): Assertion `res==0' failed.
```

```
/home/job-user/.conda/envs/<hash>/Lib/deadline/cinema4d_adaptor/Cinema4DAdaptor/adaptor.sh: line 44: 10832 Segmentation fault      (core dumped) $C4DEXE ${ARGS[*]}
```
We recommend that you submit jobs with substance materials to Windows instead.  
In Cinema 4D 2025.3.3 on Linux, globalized asset paths can cause segmentation faults. Therefore, the Linux conda package contains Cinema 4D 2025.3.1 with Redshift 2025.6.0 instead. If you need features or bug fixes from Cinema 4D 2025.3.3, we recommend two options: upgrade to Cinema 4D 2026 or submit those jobs to Windows instead.  
For **Cinema 4D OpenJD,** to prevent any timeout issues, we recommend you set task run timeouts to double their expected render time, instead of using the default 2 day timeout.

When you submit a job to a queue with the default conda environment, the environment adds two parameters to the job. These parameters specify the conda packages and channels to use to configure the job's environment before tasks are processed. The parameters are:
+ `CondaPackages` – a space-separated list of package match specifications, such as `blender=3.6` or `numpy>1.22`. The default is empty to skip creating a virtual environment. For more information, see [Package match specifications](https://docs.conda.io/projects/conda-build/en/stable/resources/package-spec.html#package-match-specifications) on the conda website.
+ `CondaChannels` – a space separated list of conda channels such as `deadline-cloud`, `conda-forge`, or `s3://{{amzn-s3-demo-bucket}}/conda/channel`. The default is `deadline-cloud`, a channel available to service-managed fleets that provides partner DCC applications and renderers. For more information, see [Channels](https://docs.conda.io/projects/conda/en/latest/user-guide/concepts/channels.html) on the conda website. 

When you use an integrated submitter to send a job to Deadline Cloud from your DCC, the submitter populates the value of the `CondaPackages` parameter based on the DCC application and submitter. For example, if you are using Blender the `CondaPackage` parameter is set to `blender=3.6.* blender-openjd=0.4.*`.

We recommend you pin any submissions to only the versions listed in the table above, for example blender=3.6. Pinning to the major.minor version is recommended because patch releases affect the available packages. For example, when we release Blender 3.6.17, we will no longer distribute Blender 3.6.16. Any submissions pinned to blender=3.6.16 will fail. If you pin to blender=3.6, then you will get the latest distributed patch version and jobs will not be impacted. By default, the DCC submitters pin to the current versions listed in the table above, excluding the patch number, such as blender=3.6.

Packages without a submitter, such as NVIDIA Isaac Lab, use the same parameters in your own job template. For example, the following values install Isaac Lab 3.0, the equivalent of `conda create -c deadline-cloud-v2 isaaclab=3.0`, for a job that runs on a fleet with NVIDIA GPUs:
+ `CondaChannels`: `deadline-cloud-v2`
+ `CondaPackages`: `isaaclab=3.0`

For more information, see [NVIDIA Isaac Lab](nvidia-isaac-lab.md).