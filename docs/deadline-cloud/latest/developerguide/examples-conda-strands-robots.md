

# Build a strands-robots conda package for Deadline Cloud

The [strands-robots-0.5.3](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/conda_recipes/strands-robots-0.5.3) rattler-build recipe on the GitHub website builds a package with the MuJoCo simulation and LeRobot training dependencies that the `mujoco_sim_to_policy` job bundle needs. The package includes the following:
+ `strands-robots` 0.5.3, with the dependencies of its `sim-mujoco` and `lerobot` extras.
+ mink 1.3.0, the inverse-kinematics library the MuJoCo simulation uses.
+ MuJoCo, LeRobot, CUDA PyTorch, FFmpeg and the rest of the dependency closure, from conda-forge.
+ The `trs_so_arm100` so100 arm model from MuJoCo Menagerie and the ImageNet `resnet18` weights for the LeRobot ACT policy.

With the arm model and weights bundled, a job doesn't need access to GitHub, PyPI or `download.pytorch.org`.

To build the package, use a Deadline Cloud farm that you configured for package build jobs that update an Amazon S3 conda channel. The build doesn't need a GPU. Submit the build from the `conda_recipes` directory:

```bash
./submit-package-job strands-robots-0.5.3
```

The `mujoco_sim_to_policy` job bundle's `CondaPackages` parameter defaults to `strands-robots=0.5.3`. The queue environment's default `CondaChannels` must list the Amazon S3 channel that the package is published to and conda-forge. The queue role also needs read access to the channel's Amazon S3 prefix. A queue role that the Deadline Cloud console creates covers only the job attachments prefix, so without that access the environment solve can't find `strands-robots`.

For more information, see the following topics:
+ [Train a robot manipulation policy with MuJoCo on Deadline Cloud](examples-jb-mujoco.md)
+ [Create a conda channel using S3](configure-jobs-s3-channel.md)
+ [Conda recipe examples for Deadline Cloud](examples-conda-recipes.md)
+ [Physical AI and robotics examples for Deadline Cloud](examples-physical-ai.md)