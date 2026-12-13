

# ComfyUI

ComfyUI is an open-source, node-based application for generative AI workflows, such as image and video generation. The AWS Deadline Cloud (Deadline Cloud) for ComfyUI submitter adds a **Submit to Deadline Cloud** button next to **Run** in ComfyUI. It submits the open workflow as a job, together with the models, input files, and custom nodes that the workflow uses. On Linux service-managed fleets with NVIDIA GPUs, workers install ComfyUI from the `comfy` conda package, so you don't build or maintain a worker image.

## Support overview
<a name="comfyui-support-overview"></a>

ComfyUI is supported by the following components:
+ **Submitter**: A ComfyUI extension for Windows, macOS, and Linux workstations. It adds a quick submit popover and a Deadline Cloud panel to ComfyUI.
+ **Conda package**: `comfy` in the `deadline-cloud-v2` conda channel, for Linux service-managed fleets. It contains ComfyUI, PyTorch with CUDA, and comfy-cli.
+ **Fleets**: Linux service-managed fleets with NVIDIA GPUs. Customer-managed Linux and macOS workers can also run the job with a ComfyUI that you install. Windows workers can't run the job.
+ **Adaptor**: None. The job starts ComfyUI once for each session with comfy-cli, and then runs the workflow with `comfy run`.
+ **Usage-based licensing**: Not needed. ComfyUI is open-source software that you don't need a license to run.

## ComfyUI version compatibility
<a name="comfyui-version-compatibility"></a>

The following table shows the supported ComfyUI versions:


| ComfyUI Version | Submitter Support | Conda Support | GPU Requirement | 
| --- | --- | --- | --- | 
| 0.45 or later | Windows, macOS, Linux | Linux | NVIDIA GPU | 

When you submit from a ComfyUI version earlier than 0.45, the job installs the newest `comfy` package, and the panel warns that your custom nodes might not work with it.

## Deadline Cloud conda channel
<a name="comfyui-conda-channel"></a>

The following table lists the conda packages for ComfyUI in the `deadline-cloud-v2` conda channel:


| OS | Package | Version | Notes | 
| --- | --- | --- | --- | 
| Linux | comfy | 0.45 | NVIDIA GPU | 
| Linux | comfy | 0.46 | NVIDIA GPU | 
| Linux | comfy | 0.47 | NVIDIA GPU | 

Each `comfy` package contains one ComfyUI release, built for Linux x86\_64 workers with NVIDIA GPUs. It runs on the `python` package from the same channel. It doesn't include ComfyUI-Manager.

The submitter fills in the conda queue environment's parameters for you:
+ **Conda Packages** is a `comfy` package no newer than the ComfyUI that you submit from, for example `comfy<0.47` for ComfyUI 0.46.4. A newer ComfyUI on the worker can break custom nodes that work on your workstation.
+ **Conda Channels** is the queue's default list of channels, with `deadline-cloud-v2` added before `deadline-cloud`.

You can change both parameters in the panel, under **Job submission settings**. To add packages, keep the `comfy` package in the list, for example `comfy<0.47 my-custom-nodes`. If you change the channels, include a channel that has the `comfy` package.

## Getting started
<a name="comfyui-getting-started"></a>

To use ComfyUI with Deadline Cloud:

1. Create a Linux service-managed fleet that uses an NVIDIA GPU accelerator. For more information, see [Use a GPU accelerator](smf-gpu.md).

1. Associate the fleet with a queue that has the default conda queue environment. For more information, see [Default conda queue environment](create-queue-environment.md#conda-queue-environment).

1. Install the ComfyUI submitter on the workstation that runs ComfyUI. If you log in with a Deadline Cloud monitor profile, also install the Deadline Cloud monitor there. For more information, see [Installing the ComfyUI submitter](#comfyui-installation).

1. Submit your workflow from ComfyUI. For more information, see [Using the ComfyUI submitter](#comfyui-using-submitter).

1. Follow the job and download its outputs with the Deadline Cloud monitor. For more information, see [Download finished output in Deadline Cloud](download-finished-output.md).

## Installing the ComfyUI submitter
<a name="comfyui-installation"></a>

To install the Deadline Cloud for ComfyUI submitter, you need:
+ A Windows x64, macOS on Apple silicon, or Linux x86\_64 workstation.
+ ComfyUI 0.45 or later on that workstation. For installation instructions, see [ComfyUI installation](https://docs.comfy.org/installation) on the ComfyUI website.
+ ComfyUI running on Python 3.13 or 3.14. The installer includes the dependencies that the submitter needs for those Python versions. For another Python version, also install the Deadline Cloud CLI on the workstation.
+ A Deadline Cloud monitor profile that you can log in to, with the Deadline Cloud monitor installed on the same workstation, or an AWS profile with credentials.
+ A browser on the same workstation. The submitter uses that workstation's Deadline Cloud credentials, so it accepts requests only from a browser that opens ComfyUI through `localhost`.
+ On Linux, a desktop with `zenity` installed, for the file dialogs that add attachments and choose folders.

The Deadline Cloud submitter installer includes the ComfyUI submitter.

**To install the submitter**

1. Quit ComfyUI.

1. Download and run the Deadline Cloud submitter installer for your operating system. For the steps, see [Step 1: Install the Deadline Cloud submitter](submitter.md#submitter-installation).

1. When the installer lists the submitters, select **Deadline Cloud for ComfyUI**.

1. On the **ComfyUI** page, for **ComfyUI folder**, choose the folder whose `custom_nodes` folder ComfyUI loads extensions from:
   + For Comfy Desktop, choose the `ComfyUI` folder inside the folder of the build that you use.
   + For a git clone or the Windows portable build, choose the `ComfyUI` folder that contains `main.py`.
   + If you start ComfyUI with `--base-directory`, choose that folder.

   The installer suggests the folder that you chose in an earlier installation. On a first installation, it suggests the `ComfyUI` folder in your home folder, or the first build that Comfy Desktop lists.

1. Finish the installation. Then start ComfyUI, and check that the **Submit to Deadline Cloud** button appears next to **Run**.

The installer keeps the extension in `Submitters/ComfyUI` in its installation folder, and adds a small loader to the `custom_nodes` folder that you chose. Don't move or delete the installation folder. To upgrade, run a newer Deadline Cloud submitter installer, and then restart ComfyUI.

You can also install the submitter from source, for example to develop the extension. For instructions, see [Installing from source](https://github.com/aws-deadline/deadline-cloud-for-comfyui/blob/main/docs/installation.md#installing-from-source) on the GitHub website.

## Using the ComfyUI submitter
<a name="comfyui-using-submitter"></a>

To submit a workflow, you need a Deadline Cloud farm and a queue to submit to, set up as described in [Getting started](#comfyui-getting-started).

### Submit a workflow
<a name="comfyui-submit-workflow"></a>

**To submit a workflow from ComfyUI to Deadline Cloud**

1. Open the workflow in ComfyUI. The workflow needs at least one node that saves its outputs, such as **Save Image**.

1. Choose **Submit to Deadline Cloud** next to **Run**, or on the **Workflow** menu, choose **Submit to Deadline Cloud**. The quick submit popover opens, with a **Job name** field and the **Additional settings** and **Submit** buttons.  
![The Submit to Deadline Cloud popover with a job name field and the Additional settings and Submit buttons.](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/images/comfyui-quick-submit-ready.png)

   If you aren't logged in, or your credentials don't work, the Deadline Cloud panel opens instead. Under **Job submission settings**, choose **Log in**. The Deadline Cloud monitor opens on the workstation so that you can log in.

1. (Optional) Change the **Job name**. The default is `ComfyUI - {{workflow-name}}`.

1. Choose **Submit**. If a note in the popover says what to set first, such as the farm and queue, choose **Additional settings** to open the panel.

1. While the submitter hashes and uploads the job's files, the popover shows their progress and a **Cancel** button. To stop the submission, choose **Cancel**. If Deadline Cloud asks you to confirm a choice, for example to upload files outside the storage profile's locations, choose **Continue** or **Don't submit**.

After Deadline Cloud creates your job, you see its name and ID in the popover, next to a copy button. To copy the ID, choose **Copy job ID**.

![The popover after submitting, showing the job name and job ID with a copy button.](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/images/comfyui-quick-submit-submitted.png)


To follow the job and view its task logs, use the Deadline Cloud monitor. For more information, see [View and manage job details in Deadline Cloud](view-a-job.md).

### Use the Deadline Cloud panel
<a name="comfyui-panel"></a>

The Deadline Cloud panel shows every setting for the job. To open it, choose **Additional settings** in the popover, choose the Deadline Cloud tab in the ComfyUI sidebar, or on the **Workflow** menu, choose **Deadline Cloud Panel**. The panel opens with the job name, the **Job Properties** section open, and the **Submit to Deadline Cloud** button at the bottom:

![The Deadline Cloud panel with the job name, the open Job Properties section, and the Submit to Deadline Cloud button.](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/images/comfyui-panel-overview.png)


The panel has the following sections:

**Job name**  
The job's name, with any errors or warnings about the workflow, for example a model that isn't on your workstation.

**Job Properties**  
The job's description, priority, and initial state, **Maximum retries per task**, **Maximum failed tasks count**, **Maximum worker count**, and **Output Directory**. This section is open when the panel opens.

**Job submission settings**  
The farm and queue, your login status, the **Default storage profile** when the queue has storage profiles, and the queue environment's parameters, such as the conda packages and channels to install. The farm, queue, and storage profile that you choose become your Deadline Cloud defaults on the workstation.  

![The Job submission settings section with the farm, queue, login status, storage profile, and conda queue environment parameters.](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/images/comfyui-panel-job-submission-settings.png)


**Advanced settings**  
The following settings:  
+ **Attachments**: The input files, models, and custom node packs that the job attaches. For more information, see [What the job attaches](#comfyui-attachments).
+ **Timeouts**: **Server Start Timeout**, 10 minutes by default, and **Workflow Timeout**, the time that each task can run the workflow, 6 hours by default and up to 23 hours.
+ **Host requirements**: The workers that can run the job. For more information, see [Choosing workers for ComfyUI jobs](#comfyui-workers).
+ **Job parameters**: Other parameters of a custom job template, if it has any.

When you submit, the panel saves the job's settings in the workflow, such as the job name, priority, timeouts, **Output Directory**, and host requirements. It doesn't save the farm, queue, storage profile, queue environment parameters, or attachments.

## What the job attaches
<a name="comfyui-attachments"></a>

Workers get the files that the workflow uses as job attachments, uploaded from your workstation. For more information, see [Job attachments in Deadline Cloud](storage-job-attachments.md).
+ **Input files**: The files that the workflow's load nodes read from the ComfyUI input, output, and temp folders, such as the image of a **Load Image** node, and the files in the folders that folder loaders read. Every input file that the job attaches must exist. To attach other files, choose **Add files…** or **Add folder…** under **Attachments**.
+ **Models**: Each model file that the workflow loads, from the ComfyUI model folders on your workstation. Each file is uploaded once, and later jobs reuse it. The job doesn't download models from the internet. If a model isn't on your workstation, the panel warns about it, and the job fails unless the workers already have the model.
+ **Custom nodes**: The custom node pack of each custom node that the workflow runs. On the worker, the job installs each pack's `requirements.txt` into a virtual environment on top of the conda environment.

Under **Advanced settings**, **Attachments**, you can remove a file, model, or custom node pack that the workers already have, so that it isn't uploaded.

![The Attachments section listing the workflow's model files, a custom node pack, and an input image.](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/images/comfyui-panel-attachments.png)


Anyone who can use the queue can read a job's attachments. The submitter leaves out files in custom node packs that are named like credential files, such as `.env` and `*.pem`. A pack's settings files, such as `config.json`, are attached as they are, so keep API keys in environment variables on the workers instead.

The job returns its outputs through job attachments. To download them, see [Download finished output in Deadline Cloud](download-finished-output.md).

## Choosing workers for ComfyUI jobs
<a name="comfyui-workers"></a>

The submitter's job template sets no host requirements, so the job can run on any worker in the queue's fleets. Under **Advanced settings**, **Host requirements**, ask for workers that fit the workflow:
+ **GPUs**: A minimum of 1.
+ **GPU memory (GiB)**: A minimum that fits the workflow's models.
+ **Memory (GiB)**: At least twice the GPU memory. Larger workflows can need more.
+ **Operating system**: `linux`, if the queue's fleets also have other workers.

For example, a video model with a large text encoder can run out of memory on a GPU with 16 GiB of memory, such as the T4. For those workflows, ask for at least 24 GiB of GPU memory and 64 GiB of memory. Host requirements only select workers. The fleet's instance capabilities set the GPU and memory that each worker has. For more information, see [Use a GPU accelerator](smf-gpu.md).

### Customer-managed workers
<a name="comfyui-worker-setup"></a>

Customer-managed Linux and macOS workers can run the job with a ComfyUI that you install. Each worker needs the following:
+ `bash` and `curl`.
+ ComfyUI with comfy-cli 1.22 or later. The `comfy` command and the `python` that ComfyUI runs with must be on the `PATH`.
+ The `COMFYUI_LOCATION` environment variable, set to the ComfyUI folder.

A conda queue environment installs the job's conda packages, `comfy` by default, on these workers too. Use a queue without a conda queue environment, or channels with a `comfy` package built for your workers.

## Troubleshooting ComfyUI jobs
<a name="comfyui-troubleshooting"></a>

The following problems can happen when you install the submitter or run ComfyUI jobs. Each entry says what to check or change.

The **Submit to Deadline Cloud** button doesn't appear in ComfyUI  
Restart ComfyUI after you install the submitter. If the button still doesn't appear, check the ComfyUI server log for lines that start with `Deadline Cloud Submitter:`.

The panel doesn't work when I open ComfyUI from another computer  
The submitter accepts requests only from a browser on the workstation that runs ComfyUI, through `localhost`. Use a browser on that workstation, for example through a remote desktop.

I can't log out or switch profiles in the panel  
The panel doesn't log out or switch profiles. Use the `deadline config gui` command of the Deadline Cloud CLI.

**Add files…** doesn't open a file dialog on Linux  
Install `zenity` on the workstation that runs ComfyUI. Without it, the submitter reports `There's no file dialog on the ComfyUI machine. On Linux, install zenity.`

A task fails because ComfyUI ran out of system memory  
The task log shows `ComfyUI may require more system RAM to run this workflow.` Use a fleet with more memory for each worker, and then resubmit the job. Start with system memory that is at least twice the GPU memory.

A task fails with `A custom node failed to import`  
A custom node pack didn't load on the worker. The task log shows the import error. Check that the pack's `requirements.txt` lists the packages that the pack imports. A single-file custom node has no `requirements.txt`, so its imports must already be on the worker.

A task fails with `The workflow produced no output files.`  
Add a node that saves the workflow's outputs, such as **Save Image**, and then resubmit the job.

## Open source resources
<a name="comfyui-open-source"></a>

The submitter and samples are open source and available on the GitHub website:
+ [Deadline Cloud for ComfyUI](https://github.com/aws-deadline/deadline-cloud-for-comfyui), the submitter's source code and reference documentation.
+ [comfy conda recipe](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/conda_recipes/comfy), to build the `comfy` package for your own conda channel. The recipe's ComfyUI version can be older than the submitter supports, so set `version` in its `recipe.yaml` to 0.45 or later before you build.
+ [comfy\_workflow job bundle](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/job_bundles/comfy_workflow), to run a ComfyUI workflow from the Deadline Cloud CLI.

ComfyUI is licensed under the GPL-3.0. The submitter doesn't include or distribute ComfyUI.