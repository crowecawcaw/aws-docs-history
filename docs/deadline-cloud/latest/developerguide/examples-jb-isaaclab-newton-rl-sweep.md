

# Run an Isaac Lab reinforcement learning sweep on Deadline Cloud

The [isaaclab\_newton\_rl\_sweep job bundle](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/job_bundles/isaaclab_newton_rl_sweep) on the GitHub website trains a policy with Isaac Lab 3.0 on the Newton physics backend in one submitted job. The `TrainSweep` step declares a parameter space of `LearningRate`, `EntropyCoef`, and `Seed`, so each combination is an independently retryable task. The `Aggregate` step depends on `TrainSweep`, ranks every run, and writes `results.csv`, `report.html`, and `best_policy/`. Both steps run in the `isaaclab` 3.0 conda package, so there is no container image to build or host.

The following image shows the best policy from a run at the default parameters, played back in Isaac Sim. Each cartpole holds its pole upright after swinging it up from a random starting angle.

![Cartpoles on a checkered floor, each holding its pole upright.](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/images/isaaclab-newton-rl-sweep-policy-rollout.png)


The following training curves plot mean reward and mean episode length against PPO iteration for all six runs, with the best run highlighted. Both rise quickly in every run, and every run reaches the 300-step episode limit by about iteration 50. The `Aggregate` step ranks the runs in `report.html`.

![Mean reward and mean episode length against PPO iteration for six runs, with the best run highlighted.](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/images/isaaclab-newton-rl-sweep-training-curves.png)


The bundle requires the following:
+ A farm and queue with job attachments configured.
+ A conda queue environment that honors `CondaPackages` and `CondaChannels`. The job sets `CondaPackages=isaaclab=3.0` and `CondaChannels=deadline-cloud-v2`.
+ A Linux service-managed fleet with GPU workers and at least 64 GiB of memory. Both steps require `amount.worker.memory >= 65536`, and the training step requires `amount.worker.gpu >= 1`. A fleet matches only if its whole capability range fits inside the step's, so set the fleet's minimum memory to 64 GiB or more. Set the fleet's GPU driver to `latest` or `grid:r595`.
+ Outbound internet access from workers to NVIDIA's public asset bucket.

Every training task fails until you accept the [NVIDIA Omniverse License Agreement](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/common/NVIDIA_Omniverse_License_Agreement.html) on the NVIDIA website. After you read it, submit the sweep from the `isaaclab_newton_rl_sweep` directory:

```bash
deadline bundle submit . -p AcceptNvidiaOmniverseLicense=true
```

For a linear imitation-learning pipeline, see [Train a robot manipulation policy with MuJoCo on Deadline Cloud](examples-jb-mujoco.md). For other robotics samples, see [Physical AI and robotics examples for Deadline Cloud](examples-physical-ai.md). For more information about conda queue environments, see [Queue environment examples for Deadline Cloud](examples-queue-environments.md).