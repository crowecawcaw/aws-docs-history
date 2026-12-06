

# NVIDIA Isaac Sim

NVIDIA Isaac Sim is a robotics simulation application built on NVIDIA Omniverse Kit. Deadline Cloud provides Isaac Sim as the `isaacsim` conda package for Linux service-managed fleets with NVIDIA GPUs. Jobs run Isaac Sim headless from a Python script that you provide. To train robot policies with NVIDIA Isaac Lab, use the `isaaclab` package instead. For more information, see [NVIDIA Isaac Lab](nvidia-isaac-lab.md).

## Support overview
<a name="nvidia-isaac-sim-support-overview"></a>
+ **Conda package**: `isaacsim` in the `deadline-cloud-v2` conda channel, in every AWS Region where Deadline Cloud is available.
+ **Fleets**: Linux service-managed fleets with NVIDIA GPUs only. Tested on the `T4`, `A10G`, `L4`, and `L40S` accelerators.
+ **GPU runtime driver**: `latest` or `grid:r595`. Isaac Sim 6.2 doesn't run with `grid:r580`.
+ **Interface**: headless only. Workers have no display, so the Isaac Sim GUI isn't available.
+ **Submitter**: none. You submit jobs with your own job bundle.

## Isaac Sim version compatibility
<a name="nvidia-isaac-sim-version-compatibility"></a>

The following table shows the supported Isaac Sim versions:


| Major Version | OS | Conda Package | GPU Requirement | 
| --- | --- | --- | --- | 
| 6.2 | Linux | isaacsim=6.2 | NVIDIA GPU, latest runtime (R595) | 

## Deadline Cloud conda channel
<a name="nvidia-isaac-sim-conda-channel"></a>

The following table lists the conda packages for Isaac Sim in the `deadline-cloud-v2` conda channel:


| OS | Package | Version | Notes | 
| --- | --- | --- | --- | 
| Linux | isaacsim | 6.2 | NVIDIA GPU, latest runtime (R595) | 

The `isaacsim` package bundles Python 3.12 and the Python libraries that Isaac Sim needs. Don't add a separate `python` or `numpy` package to `CondaPackages`, because a second version conflicts with the bundled one. You can't install `isaacsim` and `isaaclab` in the same conda environment.

The package is about 9.7 GB, so the first job on a worker spends several minutes downloading and installing it before the task starts.

## NVIDIA license terms
<a name="nvidia-isaac-sim-license"></a>

Isaac Sim is NVIDIA software, and your use of it is governed by NVIDIA's license terms, which you accept with NVIDIA directly. For the terms, see [NVIDIA Omniverse licensing](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/common/NVIDIA_Omniverse_License_Agreement.html) on the NVIDIA website.

Omniverse Kit doesn't start non-interactively until you accept its end user license agreement (EULA). Setting the `OMNI_KIT_ACCEPT_EULA` environment variable to `YES` accepts NVIDIA's terms, so set it only after you have read and accepted them.

AWS doesn't provide support for NVIDIA software. For more information, see section 103.2 of the [AWS Service Terms](https://aws.amazon.com/service-terms/).

You don't need Deadline Cloud usage-based licensing to run Isaac Sim.

## Usage telemetry
<a name="nvidia-isaac-sim-telemetry"></a>

Omniverse Kit can send anonymous usage data to NVIDIA. The `isaacsim` package turns that telemetry off by setting `OMNI_TELEMETRY_DISABLE_ANONYMOUS_DATA=1` when the conda environment activates. To send usage data to NVIDIA, set `OMNI_TELEMETRY_DISABLE_ANONYMOUS_DATA=0` in your job's step script.

## Run an Isaac Sim job
<a name="nvidia-isaac-sim-getting-started"></a>

**To run an Isaac Sim job**

1. Create a Linux service-managed fleet that uses an NVIDIA GPU accelerator, and set the runtime driver to `latest` or `grid:r595`. For more information, see [Use a GPU accelerator](smf-gpu.md).

1. Associate the fleet with a queue that has the default conda queue environment. For more information, see [Default conda queue environment](create-queue-environment.md#conda-queue-environment).

1. Write a Python script that starts Isaac Sim headless, for example by creating `SimulationApp({"headless": True})`.

1. Submit a job that sets `CondaChannels` to `deadline-cloud-v2` and `CondaPackages` to `isaacsim=6.2`, and requests a GPU. Name `deadline-cloud-v2` explicitly. On fleets created before that channel name was introduced, `deadline-cloud` can resolve to an older channel that doesn't have `isaacsim`.

The following YAML job template runs a script that you attach to the job. Submit it with the `deadline bundle submit` command of the Deadline Cloud CLI.

```yaml
specificationVersion: 'jobtemplate-2023-09'
name: Isaac Sim headless job
parameterDefinitions:
- name: SimScript
  type: PATH
  objectType: FILE
  dataFlow: IN
  description: Python script that starts Isaac Sim headless.
- name: CondaPackages
  type: STRING
  default: isaacsim=6.2
- name: CondaChannels
  type: STRING
  default: deadline-cloud-v2
- name: AcceptNvidiaOmniverseLicense
  type: STRING
  default: 'false'
  allowedValues: ['false', 'true']
  description: Set to true to accept the NVIDIA Omniverse License Agreement.
steps:
- name: Simulate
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
        python '{{Param.SimScript}}'
```

The template uses the following parameters:

`SimScript`  
The Python script to run. The job attaches the script and runs it with the `python` of the conda environment.

`CondaPackages`  
The conda packages to install. The default is `isaacsim=6.2`.

`CondaChannels`  
The conda channel to install from. Set it to `deadline-cloud-v2`.

`AcceptNvidiaOmniverseLicense`  
Set it to `true` to accept the NVIDIA Omniverse License Agreement for the job. The default is `false`, and the task then fails before Omniverse Kit starts, so the job never accepts the terms for you. When it's `true`, the job sets the `OMNI_KIT_ACCEPT_EULA` environment variable to `YES`, which Omniverse Kit requires. Set it only after you have read and accepted the terms. For more information, see [NVIDIA license terms](#nvidia-isaac-sim-license).