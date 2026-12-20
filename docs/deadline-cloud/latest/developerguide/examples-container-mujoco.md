

# Run a MuJoCo parameter sweep in a container on Deadline Cloud

The [MuJoCo hand sweep sample](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/containers/mujoco) on the GitHub website sweeps three physics parameters (damping, stiffness, and friction) on the Shadow Dexterous Hand holding a ball, 24 tasks in all. Each task simulates 2 seconds and writes 40 PNG frames, an H.264 MP4, and a `metrics.json` file. A final `Summarize` step reads all 24 metrics files and writes `summary.csv`. The image contains MuJoCo 3.11.0 and the `mj-hand-sweep` command. The job template has no Docker commands. The queue's Docker environment runs every task inside the container.

To run the sample, you need the following resources:
+ A Linux service-managed fleet with the Docker software add-on.
+ A queue with the Docker default queue environment, associated with that fleet.
+ A queue role that can pull from Amazon ECR, such as one with `AmazonEC2ContainerRegistryReadOnly`.
+ Docker and the AWS CLI on a `linux/amd64` host, and the Deadline Cloud CLI.

Build the image and push it to Amazon ECR. Replace {{region}} and {{account-id}} with your own values:

```bash
REGION={{region}}
ACCOUNT_ID={{account-id}}
REPOSITORY=mujoco-rocky9
IMAGE_TAG=3.11.0
REGISTRY="${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com"
IMAGE_URI="${REGISTRY}/${REPOSITORY}:${IMAGE_TAG}"

cd containers/mujoco/mujoco-rocky9
docker build --platform linux/amd64 --tag "${REPOSITORY}:${IMAGE_TAG}" .
aws ecr create-repository --region "${REGION}" --repository-name "${REPOSITORY}"
aws ecr get-login-password --region "${REGION}" | \
  docker login --username AWS --password-stdin "${REGISTRY}"
docker tag "${REPOSITORY}:${IMAGE_TAG}" "${IMAGE_URI}"
docker push "${IMAGE_URI}"
```

Submit the bundle from `containers/mujoco`. Always pass `DockerImage`, because the tasks need your MuJoCo image instead of the queue's default. Replace {{farm-id}}, {{queue-id}}, {{account-id}}, and {{region}} with your own values.

```bash
cd containers/mujoco
deadline bundle submit job_bundle --farm-id {{farm-id}} --queue-id {{queue-id}} \
  -p DockerImage={{account-id}}.dkr.ecr.{{region}}.amazonaws.com/mujoco-rocky9:3.11.0
```

For more information, see the following topics:
+ [Docker queue environment overview](containers-queue-environment.md)
+ [Building, tagging, and pushing a container image](containers-build-push.md)
+ [Run MuJoCo 4.0 feature sweeps in a container on Deadline Cloud](examples-container-mujoco-4.md)
+ [Train a robot manipulation policy with MuJoCo on Deadline Cloud](examples-jb-mujoco.md)
+ [Physical AI and robotics examples for Deadline Cloud](examples-physical-ai.md)