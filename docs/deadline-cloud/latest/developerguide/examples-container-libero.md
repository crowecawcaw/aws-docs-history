

# Evaluate LeRobot policies on the LIBERO benchmark on Deadline Cloud

The [LIBERO policy evaluation sample](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/containers/libero) on the GitHub website runs the standard LIBERO protocol of 4 suites x 10 tasks x 10 episodes, which is 400 episodes per policy. Each suite-and-task pair is its own Deadline Cloud task, so the 40 tasks run in parallel across the fleet. A final `Aggregate` step writes `scorecard.json`, `scorecard.csv`, and TensorBoard scalars, and it can fail the job when success drops below `MinSuccessRate`. The image pins LeRobot, MuJoCo, and PyTorch, and it includes the benchmark assets and policy weights, so tasks don't use the network. The image includes LIBERO assets with third-party license terms, so keep it in a private repository and don't publish it.

To run the sample, you need the following resources:
+ A queue with job attachments and the Docker default queue environment, set to the image you push.
+ A Linux service-managed fleet with NVIDIA GPU instances such as A10G, L4 or T4, at least 48 GiB of memory, and a 150 GiB root volume. Select **Enable Docker** under container support, and add the host configuration script in `host_config/linux.sh`.
+ A fleet role with CloudWatch Logs permissions for the farm's log groups.
+ Spot G-instance GPU quota for Deadline Cloud in your Region, at least as many GPUs as the fleet's maximum worker count.

Build the image from `containers/libero/libero-eval-gpu` and push it to Amazon ECR with the repository `libero-eval-gpu` and the tag `0.6.1-mj3.3.7`:

```bash
docker build --platform linux/amd64 --tag libero-eval-gpu:0.6.1-mj3.3.7 .
```

Submit from `containers/libero`. The defaults evaluate `lerobot/xvla-libero`:

```bash
deadline bundle submit job_bundle --farm-id {{farm-id}} --queue-id {{queue-id}} \
  -p DockerImage={{account-id}}.dkr.ecr.{{region}}.amazonaws.com/libero-eval-gpu:0.6.1-mj3.3.7
```

Replace the following values:
+ {{farm-id}} and {{queue-id}}: The IDs of your farm and of the queue that uses the Docker queue environment.
+ {{account-id}}: The AWS account ID that owns the Amazon ECR repository.
+ {{region}}: The AWS Region of the repository, such as `us-west-2`.

For more information, see the following topics:
+ [Run a MuJoCo parameter sweep in a container on Deadline Cloud](examples-container-mujoco.md)
+ [Build a Blender Docker image for GPU rendering on Deadline Cloud](examples-container-blender.md)
+ [Docker queue environment overview](containers-queue-environment.md)
+ [Security and best practices for container jobs](containers-security.md)
+ [Physical AI and robotics examples for Deadline Cloud](examples-physical-ai.md)