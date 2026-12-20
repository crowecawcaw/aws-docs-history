

# Job bundle examples for Deadline Cloud

A job bundle groups an Open Job Description template with the files and metadata that AWS Deadline Cloud needs to run a job. The [job\_bundles](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/job_bundles) directory in the deadline-cloud-samples repository on the GitHub website provides ready-to-submit bundles that you can use as starting points for your own work.

The following sections describe each example. Submit any example with the Deadline Cloud CLI:

```bash
deadline bundle submit {{bundle-directory}}
```

Or open the GUI submitter:

```bash
deadline bundle gui-submit {{bundle-directory}}
```

**Topics**
+ [Render Blender scenes on Deadline Cloud](examples-jb-blender-render.md)
+ [Render Blender wedges from a CSV file on Deadline Cloud](examples-jb-blender-wedge-csv.md)
+ [Render Autodesk Maya scenes on Deadline Cloud](examples-jb-maya-render.md)
+ [Render Arnold .ass files on Deadline Cloud](examples-jb-arnold-render.md)
+ [Render USD scenes with Houdini Husk on Deadline Cloud](examples-jb-houdini-husk-usd.md)
+ [Render Foundry Nuke scripts on Deadline Cloud](examples-jb-nuke-render.md)
+ [Render Autodesk 3ds Max scenes with V-Ray on Deadline Cloud](examples-jb-3dsmax-vray-denoiser.md)
+ [Render KeyShot scenes on Deadline Cloud](examples-jb-keyshot.md)
+ [Render Autodesk VRED scenes on Deadline Cloud](examples-jb-vred-render.md)
+ [Render Adobe After Effects projects on Deadline Cloud](examples-jb-aftereffects.md)
+ [Render V-Ray standalone scenes on Deadline Cloud](examples-jb-vray-render.md)
+ [Render Redshift scenes on Deadline Cloud](examples-jb-redshift.md)
+ [Render POV-Ray 3.7 scenes on Deadline Cloud](examples-jb-povray.md)
+ [Tile rendering on Deadline Cloud](examples-jb-tile-rendering.md)
+ [Group frames into chunks with task chunking on Deadline Cloud](examples-jb-task-chunking.md)
+ [Encode video with FFmpeg on Deadline Cloud](examples-jb-ffmpeg-encode.md)
+ [Render a turntable video with Maya and Arnold on Deadline Cloud](examples-jb-turntable.md)
+ [Run a Monte Carlo simulation on Deadline Cloud](examples-jb-monte-carlo.md)
+ [Train 3D Gaussian Splatting from video on Deadline Cloud](examples-jb-gaussian-splatting.md)
+ [Train and use a FLUX.2 Klein LoRA on Deadline Cloud](examples-jb-flux-lora.md)
+ [Benchmark LLMs with vLLM and lm-evaluation-harness on Deadline Cloud](examples-jb-vllm-leaderboard.md)
+ [Run batch LLM inference with vLLM on Deadline Cloud](examples-jb-vllm-batch.md)
+ [Generate images in batch with a diffusion model on Deadline Cloud](examples-jb-text-to-image-batch.md)
+ [Generate videos from text prompts with Wan2.2 on Deadline Cloud](examples-jb-wan22-video.md)
+ [Fine-tune Hugging Face LLMs with LoRA on Deadline Cloud](examples-jb-hf-finetune-lora.md)
+ [Predict protein structures with ESMFold on Deadline Cloud](examples-jb-esmfold.md)
+ [Classify satellite imagery in parallel on Deadline Cloud](examples-jb-satellite-classification.md)
+ [Run GROMACS molecular dynamics simulations on Deadline Cloud](examples-jb-gromacs.md)
+ [Run virtual screening with AutoDock Vina on Deadline Cloud](examples-jb-virtual-screening.md)
+ [Call genetic variants with bwa and bcftools on Deadline Cloud](examples-jb-variant-calling.md)
+ [Generate procedural 3D scenes with Infinigen on Deadline Cloud](examples-jb-infinigen.md)
+ [Train a robot manipulation policy with MuJoCo on Deadline Cloud](examples-jb-mujoco.md)
+ [Run autonomous driving simulations with CARLA on Deadline Cloud](examples-jb-carla.md)
+ [Generate synthetic data with Isaac Sim Replicator on Deadline Cloud](examples-jb-isaacsim-replicator-sdg.md)
+ [Run an Isaac Lab reinforcement learning sweep on Deadline Cloud](examples-jb-isaaclab-newton-rl-sweep.md)
+ [Publish renders to Autodesk Flow Production Tracking from Deadline Cloud](examples-jb-blender-turntable-flow.md)
+ [Run a VFX studio pipeline on Deadline Cloud](examples-jb-vfx-pipeline.md)
+ [Run VTK visualization scripts on Deadline Cloud](examples-jb-vtk.md)
+ [Encode a movie from another Deadline Cloud job's output with FFmpeg](examples-jb-ffmpeg-from-job.md)
+ [Run a bash script on Deadline Cloud](examples-jb-cli-job.md)
+ [Use every Open Job Description GUI control on Deadline Cloud](examples-jb-gui-controls.md)
+ [Use job environments on Deadline Cloud](examples-jb-job-environments.md)
+ [Job attachment tutorial bundles for Deadline Cloud](examples-jb-job-attachments-tutorial.md)
+ [Develop a job bundle through four stages on Deadline Cloud](examples-jb-job-progression.md)
+ [List available conda packages on Deadline Cloud](examples-jb-list-conda-packages.md)
+ [Copy an S3 prefix to job attachments on Deadline Cloud](examples-jb-copy-s3-to-attachments.md)
+ [SSH or RDP to a Deadline Cloud worker through Session Manager](examples-jb-ssh-to-worker.md)
+ [Build a custom submitter for Deadline Cloud](examples-jb-custom-submitters.md)
+ [Submit jobs and replay results from Isaac Sim on Deadline Cloud](examples-jb-isaac-sim-submitter.md)
+ [Train a GR00T humanoid policy from Quest 3 hand tracking on Deadline Cloud](examples-jb-quest3-to-policy.md)