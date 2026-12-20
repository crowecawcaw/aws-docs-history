

# Train a GR00T humanoid policy from Quest 3 hand tracking on Deadline Cloud

The [quest3\_to\_policy job bundle](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/job_bundles/custom_submitters/isaac_sim/examples/quest3_to_policy) on the GitHub website is a 16-step pipeline in one Open Job Description template. It retargets Quest 3 takes to Fourier GR1T2 robot episodes verified in Isaac Lab 3.0, generates more episodes from them, fine-tunes GR00T N1.7, evaluates the policy closed loop in Isaac Sim 6.2, and writes an HTML report. By default the job writes synthetic Quest takes, so you don't need a headset for a first run.

The bundle requires the following:
+ A farm and queue with job attachments, and a queue environment that creates conda environments from the `CondaPackages` and `CondaChannels` job parameters.
+ A Linux service-managed fleet for the GPU steps with NVIDIA GPUs with 24 GB or more (L4, A10G or L40S), 8 or more vCPUs, and at least 64 GiB of memory. Set the NVIDIA driver to `latest` or `grid:r595`.
+ Outbound internet access from the workers to PyPI, GitHub, Hugging Face and NVIDIA's Omniverse asset server.

The job never accepts a license for you. Read the [NVIDIA Omniverse License Agreement](https://docs.omniverse.nvidia.com/dev-guide/latest/common/NVIDIA_Omniverse_License_Agreement.html) on the NVIDIA website before you set `AcceptNvidiaOmniverseLicense`. Read the license on the [nvidia/GR00T-N1.7-3B model card](https://huggingface.co/nvidia/GR00T-N1.7-3B) on the Hugging Face website before you set `AcceptNvidiaGr00tModelLicense`.

Create an output folder with one file in it, then submit the quick run from the repository root:

```bash
mkdir -p ~/quest3-to-policy/run1 && touch ~/quest3-to-policy/run1/.keep
deadline bundle submit job_bundles/custom_submitters/isaac_sim/examples/quest3_to_policy \
  -p OutputDir="$HOME/quest3-to-policy/run1" \
  -p AcceptNvidiaOmniverseLicense=true \
  -p AcceptNvidiaGr00tModelLicense=true
```

To submit the bundle and replay its trajectories in Isaac Sim, see [Submit jobs and replay results from Isaac Sim on Deadline Cloud](examples-jb-isaac-sim-submitter.md). For other robotics samples, see [Physical AI and robotics examples for Deadline Cloud](examples-physical-ai.md) and [Train a robot manipulation policy with MuJoCo on Deadline Cloud](examples-jb-mujoco.md).