

# Physical AI and robotics examples for Deadline Cloud

The following table lists the Deadline Cloud samples for robotics, simulation, and embodied-AI workloads. Each sample is a job bundle, a container, a custom submitter, or a conda recipe, and each row links to the page for that sample. The same list is maintained as the [physical AI index](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/physical-ai) in the deadline-cloud-samples repository on the GitHub website.


| Sample | Type | What it demonstrates | Start here when | 
| --- | --- | --- | --- | 
| [Isaac Sim Replicator synthetic data](examples-jb-isaacsim-replicator-sdg.md) | Job bundle | Domain-randomized perception data from Isaac Sim Replicator, sharded across workers with deterministic seeding and a verified merge | You need labeled synthetic images to train a perception model | 
| [Infinigen scene generation](examples-jb-infinigen.md) | Job bundle | Procedural indoor and outdoor scene generation on GPU workers | You need synthetic photorealistic datasets | 
| [Gaussian Splatting pipeline](examples-jb-gaussian-splatting.md) | Job bundle | Video-frame extraction, structure from motion, GPU training, and point-cloud output | You need a multi-step 3D reconstruction workflow | 
| [CARLA autonomous-driving simulation](examples-jb-carla.md) | Job bundle | GPU container simulation, parameter sweeps, and multi-sensor capture | You want to distribute autonomous-driving scenarios | 
| [MuJoCo hand sweep](examples-container-mujoco.md) | Container | Running a MuJoCo physics sweep from an Amazon ECR image through the Docker queue environment, with no Docker commands in the job | You want to run simulation workloads in containers on a service-managed fleet | 
| [MuJoCo 4.0 feature sweeps](examples-container-mujoco-4.md) | Container | Two MuJoCo 4.0 sweeps from one image, elasto-plastic yield and speculative contacts, each run as parallel tasks on CPU or GPU fleets | You want to run MuJoCo 4.0 simulations, or run more than one job bundle against one container image | 
| [MuJoCo sim-to-policy](examples-jb-mujoco.md) | Job bundle | Simulation data generation, policy training, and rendered evaluation | You need a multi-step robotics ML workflow | 
| [Isaac Lab Newton RL sweep](examples-jb-isaaclab-newton-rl-sweep.md) | Job bundle | Reinforcement learning hyperparameter sweep in the Isaac Lab 3.0 conda package, run in parallel across GPU workers, then ranked | You want a declared parameter space instead of a hand-rolled grid for GPU robot learning | 
| [LIBERO policy evaluation](examples-container-libero.md) | Container | Evaluating a LeRobot policy on the LIBERO benchmark across GPU workers, with a scorecard and success gate | You want to run robot-policy evaluations or compare checkpoints in parallel on GPUs | 
| [Isaac Sim submitter (preview)](examples-jb-isaac-sim-submitter.md) | Custom submitter | An app and Isaac Sim extension that submit job bundles prefilled from the open stage, download outputs, replay robot trajectories, and compare evaluation results | You run robotics jobs from Isaac Sim | 
| [Quest 3 capture to policy](examples-jb-quest3-to-policy.md) | Job bundle | One job from Meta Quest 3 hand-tracking takes to a fine-tuned NVIDIA Isaac GR00T N1.7 policy: retargeting, synthetic and recovery data, training, and evaluation in Isaac Sim | You want an end-to-end human demonstration to robot policy pipeline | 
| [strands-robots 0.5.3](examples-conda-strands-robots.md) | Conda recipe | Packaging strands-robots with MuJoCo, LeRobot, and the so100 model | You run MuJoCo robotics simulation or policy training jobs | 
| [Infinigen 1.19.0](examples-conda-infinigen.md) | Conda recipe | Packaging the procedural scene generator and its dependencies | You generate synthetic indoor or outdoor scenes | 

For end-to-end walkthroughs of two of these samples, see [Run an autonomous driving simulation sweep with CARLA](tutorial-carla-simulation.md) and [Train 3D Gaussian Splatting from your own video](tutorial-gsplat-pipeline.md).