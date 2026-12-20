

# Train a robot manipulation policy with MuJoCo on Deadline Cloud

The [mujoco\_sim\_to\_policy job bundle](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/job_bundles/mujoco_sim_to_policy) on the GitHub website trains and renders a learned robot-manipulation policy on Deadline Cloud using a simulation of the Strands Robots so100 arm in [MuJoCo](https://mujoco.org/) on the MuJoCo website. The job runs three dependent steps on managed GPU workers:

1. **Datagen** — Scripted joint-space pick of a cube in MuJoCo, recorded as a LeRobot dataset. Each episode is verified by a cube-height check and discarded if it fails.

1. **Train** — Finetunes a LeRobot ACT policy on the generated dataset (CUDA).

1. **Render** — Drives a MuJoCo rollout with the finetuned policy and records the result as an MP4 video and PNG frames.

The bundle requires a Linux x86\_64 GPU fleet (steps render headless through EGL and train on CUDA) and a conda queue environment. The `CondaPackages` parameter defaults to `strands-robots=0.5.3`, which you build with the [Build a strands-robots conda package for Deadline Cloud](examples-conda-strands-robots.md) recipe. The template defines no `CondaChannels` parameter, because a job value replaces the queue's channel list. The queue environment's default channels must list the Amazon S3 channel that hosts the package and conda-forge.

From the `job_bundles` directory, submit the job:

```bash
OUT="$(pwd)/output"; mkdir -p "$OUT"
deadline bundle submit mujoco_sim_to_policy -p "OutputDir=$OUT" --yes
```