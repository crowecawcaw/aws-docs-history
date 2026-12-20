

# Submit jobs and replay results from Isaac Sim on Deadline Cloud

The [Isaac Sim submitter](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/job_bundles/custom_submitters/isaac_sim) on the GitHub website is an early preview, published as a sample, of an app and an Isaac Sim extension for working with Deadline Cloud jobs. It is not ready for production use. The app (`deadline-physical-ai gui`) runs on its own on Windows, Linux, and macOS. The `isaacsim.deadline.submitter` extension adds **Tools** > **Deadline Cloud** > **Open Deadline Cloud** to Isaac Sim, which opens the same app connected to Isaac Sim. The app has the following tabs:
+ **Job outputs** downloads the items you choose from a finished job. From Isaac Sim, trajectories replay under PhysX in the open stage and USD files are added to it.
+ **Evaluations** reads `eval_summary.json` or LeRobot `eval_info.json` files from the queue's completed jobs into one table.
+ **Submit** opens the standard `deadline bundle gui-submit` dialog, prefilled from what you downloaded and, from Isaac Sim, the open stage.

The app requires Python 3.10 or later and Deadline Cloud credentials. Jobs must use job attachments for their outputs to be listed. The Isaac Sim actions require Isaac Sim 5.1.0 through 6.2, on Windows or Linux. Install the package from a checkout of the repository into the Python environment you run Isaac Sim from, then link the extension with Isaac Sim closed:

```bash
git clone https://github.com/aws-deadline/deadline-cloud-samples.git
pip install "./deadline-cloud-samples/job_bundles/custom_submitters/isaac_sim[gui]"
deadline-physical-ai isaac-sim install-extension --enable
```

If Isaac Sim isn't installed as the `isaacsim` pip package, add `--isaac-sim-version` with your Isaac Sim version, such as `--isaac-sim-version 5.1`.

For more information about a bundle to submit from the app, see [Train a GR00T humanoid policy from Quest 3 hand tracking on Deadline Cloud](examples-jb-quest3-to-policy.md). For information about other custom submitters, see [Build a custom submitter for Deadline Cloud](examples-jb-custom-submitters.md). For other robotics samples, see [Physical AI and robotics examples for Deadline Cloud](examples-physical-ai.md). For more information about the bundles the app submits, see [Open Job Description (OpenJD) templates for Deadline Cloud](build-job-bundle.md).