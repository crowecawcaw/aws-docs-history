

# Generate synthetic data with Isaac Sim Replicator on Deadline Cloud

The [isaacsim\_replicator\_sdg job bundle](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/job_bundles/isaacsim_replicator_sdg) on the GitHub website runs Isaac Sim 6.2 headless from the `isaacsim` conda package, with no container image. Each task in the Generate step renders its own deterministically seeded shard of the dataset. The Merge step renumbers every shard's frames into one `sdg/dataset/` directory and fails the job if the dataset came up short or any two frames are identical. The default scene is randomized primitives, and you can render your own USD stage through job attachments with `SceneSource=usd`.

The following images show output from one run with 16 frames in two shards on two GPU workers. The first image is one frame with its 2D bounding boxes and class labels drawn over the RGB image.

![Eight colored primitives on a gray floor, each outlined by a 2D bounding box and labeled with its class.](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/images/isaacsim-replicator-sdg-bounding-boxes.png)


Object pose, color, scale, light direction, and viewpoint change in every frame of the dataset, as the following image of eight frames shows.

![Eight RGB frames in a grid, each with different object positions, colors, sizes, lighting, and camera angle.](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/images/isaacsim-replicator-sdg-randomization-grid.png)


Each frame also has a semantic segmentation mask, which colors every pixel of an object by its class. The following image shows a mask next to its RGB frame.

![An RGB frame beside its semantic segmentation mask, where each class is a flat color.](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/images/isaacsim-replicator-sdg-segmentation.png)


The bundle requires the following:
+ A queue with a conda queue environment that installs the job's `CondaPackages` from its `CondaChannels`. The job sets `CondaPackages=isaacsim=6.2` and `CondaChannels=deadline-cloud-v2`. The `isaacsim` package is in the `deadline-cloud-v2` channel.
+ A Linux x86\_64 GPU fleet with RT Cores and a 595 driver. Use `a10g`, `l4`, or `l40s` accelerators (g5, g6, or g6e instances), and set the accelerator runtime to `latest` or `grid:r595`. Isaac Sim 6.2 does not run on `grid:r580`. Give workers at least 32 GiB of memory, or 64 GiB for heavy scenes.
+ Acceptance of the NVIDIA Omniverse License Agreement. With the default `AcceptNvidiaOmniverseLicense=false`, every Generate task fails before Isaac Sim starts.

Read the [NVIDIA Omniverse License Agreement](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/common/NVIDIA_Omniverse_License_Agreement.html) on the NVIDIA website before you accept it. Then, from the `isaacsim_replicator_sdg` directory, submit a two-frame first run to prove the farm works:

```bash
deadline bundle submit . \
    -p AcceptNvidiaOmniverseLicense=true \
    -p SdgFrames=2 -p SdgShards=1 -p SdgObjects=3
```

To create a suitable farm, queue, and fleet, see [Deploy a Deadline Cloud CUDA farm with CloudFormation](examples-cfn-cuda-farm.md). For more information about conda queue environments, see [Queue environment examples for Deadline Cloud](examples-queue-environments.md). For other robotics and simulation samples, see [Physical AI and robotics examples for Deadline Cloud](examples-physical-ai.md), [Generate procedural 3D scenes with Infinigen on Deadline Cloud](examples-jb-infinigen.md), and [Run autonomous driving simulations with CARLA on Deadline Cloud](examples-jb-carla.md).