

# NVIDIA Isaac Lab

NVIDIA Isaac Lab is a robot learning framework for training and evaluating robot policies in simulation. Deadline Cloud provides Isaac Lab as the `isaaclab` conda package for Linux service-managed fleets with NVIDIA GPUs. The package includes NVIDIA Isaac Sim 6.2, so you don't install `isaacsim` separately. Jobs run Isaac Lab headless from a Python script that you provide. For simulation without Isaac Lab, see [NVIDIA Isaac Sim](nvidia-isaac-sim.md).

## Support overview
<a name="nvidia-isaac-lab-support-overview"></a>
+ **Conda package**: `isaaclab` in the `deadline-cloud-v2` conda channel, in every AWS Region where Deadline Cloud is available.
+ **Fleets**: Linux service-managed fleets with NVIDIA GPUs only. Tested on the `T4`, `A10G`, `L4`, and `L40S` accelerators.
+ **GPU runtime driver**: `latest` or `grid:r595`. The Isaac Sim 6.2 runtime in the package doesn't run with `grid:r580`.
+ **Interface**: headless only. Workers have no display, so the Isaac Sim GUI isn't available.
+ **Submitter**: none. You submit jobs with your own job bundle.

## Isaac Lab version compatibility
<a name="nvidia-isaac-lab-version-compatibility"></a>

The following table shows the supported Isaac Lab versions:


| Major Version | Included Isaac Sim | OS | Conda Package | GPU Requirement | 
| --- | --- | --- | --- | --- | 
| 3.0 | 6.2 | Linux | isaaclab=3.0 | NVIDIA GPU, latest runtime (R595) | 

## Deadline Cloud conda channel
<a name="nvidia-isaac-lab-conda-channel"></a>

The following table lists the conda packages for Isaac Lab in the `deadline-cloud-v2` conda channel:


| OS | Package | Version | Notes | 
| --- | --- | --- | --- | 
| Linux | isaaclab | 3.0 | NVIDIA GPU, latest runtime (R595). Includes Isaac Sim, so do not add the isaacsim package to the same environment | 

The `isaaclab` package bundles Python 3.12 and pins PyTorch 2.11 built for CUDA 13. Don't add a separate `python`, `numpy`, or `pytorch` package to `CondaPackages`, because a second version conflicts with the bundled one. You can't install `isaaclab` and `isaacsim` in the same conda environment.

The package is about 10.2 GB, so the first job on a worker spends several minutes downloading and installing it before the task starts.

## NVIDIA license terms
<a name="nvidia-isaac-lab-license"></a>

The Isaac Sim runtime in the `isaaclab` package is NVIDIA software, and your use of it is governed by NVIDIA's license terms, which you accept with NVIDIA directly. For the terms, see [NVIDIA Omniverse licensing](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/common/NVIDIA_Omniverse_License_Agreement.html) on the NVIDIA website.

Isaac Lab has its own open source license. For the terms, see the [Isaac Lab 3.0.0 license file](https://github.com/isaac-sim/IsaacLab/blob/v3.0.0/LICENSE) on the GitHub website.

Omniverse Kit doesn't start non-interactively until you accept its end user license agreement (EULA). Setting the `OMNI_KIT_ACCEPT_EULA` environment variable to `YES` accepts NVIDIA's terms, so set it only after you have read and accepted them.

AWS doesn't provide support for NVIDIA software. For more information, see section 103.2 of the [AWS Service Terms](https://aws.amazon.com/service-terms/).

You don't need Deadline Cloud usage-based licensing to run Isaac Lab.

## Usage telemetry
<a name="nvidia-isaac-lab-telemetry"></a>

Omniverse Kit can send anonymous usage data to NVIDIA. The `isaaclab` package turns that telemetry off by setting `OMNI_TELEMETRY_DISABLE_ANONYMOUS_DATA=1` when the conda environment activates. To send usage data to NVIDIA, set `OMNI_TELEMETRY_DISABLE_ANONYMOUS_DATA=0` in your job's step script.

## Run an Isaac Lab job
<a name="nvidia-isaac-lab-getting-started"></a>

**To run an Isaac Lab job**

1. Create a Linux service-managed fleet that uses an NVIDIA GPU accelerator, and set the runtime driver to `latest` or `grid:r595`. For more information, see [Use a GPU accelerator](smf-gpu.md).

1. Associate the fleet with a queue that has the default conda queue environment. For more information, see [Default conda queue environment](create-queue-environment.md#conda-queue-environment).

1. Write a Python script that runs your Isaac Lab training or evaluation headless.

1. Submit a job that sets `CondaChannels` to `deadline-cloud-v2` and `CondaPackages` to `isaaclab=3.0`, and requests a GPU. Name `deadline-cloud-v2` explicitly. On fleets created before that channel name was introduced, `deadline-cloud` can resolve to an older channel that doesn't have `isaaclab`.

The following YAML job template runs a script that you attach to the job and saves the files the script writes to an output directory. Submit it with the `deadline bundle submit` command of the Deadline Cloud CLI.

```yaml
specificationVersion: 'jobtemplate-2023-09'
name: Isaac Lab headless job
parameterDefinitions:
- name: TrainScript
  type: PATH
  objectType: FILE
  dataFlow: IN
  description: Python script that runs Isaac Lab headless.
- name: OutputDir
  type: PATH
  objectType: DIRECTORY
  dataFlow: OUT
  default: ./output
  description: Directory where the script writes logs and checkpoints.
- name: CondaPackages
  type: STRING
  default: isaaclab=3.0
- name: CondaChannels
  type: STRING
  default: deadline-cloud-v2
- name: AcceptNvidiaOmniverseLicense
  type: STRING
  default: 'false'
  allowedValues: ['false', 'true']
  description: Set to true to accept the NVIDIA Omniverse License Agreement.
steps:
- name: Train
  hostRequirements:
    attributes:
    - name: attr.worker.os.family
      anyOf: [linux]
    amounts:
    - name: amount.worker.gpu
      min: 1
  script:
    actions:
      onRun:
        command: bash
        args: ['{{Task.File.Run}}']
    embeddedFiles:
    - name: Run
      type: TEXT
      data: |
        set -euo pipefail
        if [ '{{Param.AcceptNvidiaOmniverseLicense}}' != 'true' ]; then
          echo 'Set AcceptNvidiaOmniverseLicense to true to accept the NVIDIA Omniverse License Agreement.' >&2
          exit 1
        fi
        export OMNI_KIT_ACCEPT_EULA=YES
        mkdir -p '{{Param.OutputDir}}'
        cd '{{Param.OutputDir}}'
        python '{{Param.TrainScript}}'
```

The template uses the following parameters:

`TrainScript`  
The Python script to run. The job attaches the script and runs it with the `python` of the conda environment.

`OutputDir`  
The directory the script writes logs and checkpoints to. The step runs the script from this directory, and Deadline Cloud saves its contents as job output when the task finishes.

`CondaPackages`  
The conda packages to install. The default is `isaaclab=3.0`.

`CondaChannels`  
The conda channel to install from. Set it to `deadline-cloud-v2`.

`AcceptNvidiaOmniverseLicense`  
Set it to `true` to accept the NVIDIA Omniverse License Agreement for the job. The default is `false`, and the task then fails before Omniverse Kit starts, so the job never accepts the terms for you. When it's `true`, the job sets the `OMNI_KIT_ACCEPT_EULA` environment variable to `YES`, which Omniverse Kit requires. Set it only after you have read and accepted the terms. For more information, see [NVIDIA license terms](#nvidia-isaac-lab-license).