

# Run MuJoCo 4.0 feature sweeps in a container on Deadline Cloud

The [MuJoCo 4.0 feature sweeps sample](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/containers/mujoco-4) on the GitHub website runs two parameter sweeps from one image, each exercising a feature that MuJoCo 4.0 introduced. The `plasticity_sweep` bundle runs 8 yield strains, and the `speculative_sweep` bundle runs 2 release angles x 5 timesteps x speculative on or off, 20 tasks. Each bundle ends with a `Summarize` step that writes `summary.csv`. The job templates have no Docker commands. The queue's Docker environment runs every task inside the container.

The CPU example renders with Mesa on any Docker fleet. The GPU example has its own image, `mujoco4-rocky9-gpu`, and its own bundles, `plasticity_sweep_gpu` and `speculative_sweep_gpu`, and needs a Linux service-managed fleet with both the Docker software add-on and a GPU. Build the GPU image from `containers/mujoco-4`, not from its own directory, because it copies the commands from `mujoco4-rocky9`:

```bash
docker build --platform linux/amd64 -f mujoco4-rocky9-gpu/Dockerfile --tag mujoco4-rocky9-gpu:4.0.0 .
```

To run the CPU example, you need the following resources:
+ A Linux service-managed fleet with the Docker software add-on.
+ A queue with the Docker default queue environment, associated with that fleet.
+ A queue role that can pull from Amazon ECR, such as one with `AmazonEC2ContainerRegistryReadOnly`.

Build the CPU image from `containers/mujoco-4/mujoco4-rocky9` and push it to Amazon ECR with the repository `mujoco4-rocky9` and the tag `4.0.0`:

```bash
docker build --platform linux/amd64 --tag mujoco4-rocky9:4.0.0 .
```

Submit each bundle from `containers/mujoco-4`, passing the image you pushed:

```bash
cd containers/mujoco-4
deadline bundle submit plasticity_sweep --farm-id {{farm-id}} --queue-id {{queue-id}} \
  -p DockerImage={{account-id}}.dkr.ecr.{{region}}.amazonaws.com/mujoco4-rocky9:4.0.0
deadline bundle submit speculative_sweep --farm-id {{farm-id}} --queue-id {{queue-id}} \
  -p DockerImage={{account-id}}.dkr.ecr.{{region}}.amazonaws.com/mujoco4-rocky9:4.0.0
```

Replace the following values:
+ {{farm-id}} and {{queue-id}}: The IDs of your farm and of the queue that uses the Docker queue environment.
+ {{account-id}}: The AWS account ID that owns the Amazon ECR repository.
+ {{region}}: The AWS Region of the repository, such as `us-west-2`.

Give each job its own local download directory. Downloading both jobs into the same directory overwrites the first job's `summary.csv`.

For more information, see the following topics:
+ [Run a MuJoCo parameter sweep in a container on Deadline Cloud](examples-container-mujoco.md)
+ [Docker queue environment overview](containers-queue-environment.md)
+ [Building, tagging, and pushing a container image](containers-build-push.md)
+ [Physical AI and robotics examples for Deadline Cloud](examples-physical-ai.md)