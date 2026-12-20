

# Workflow language specification compatibility in HealthOmics

HealthOmics runs most features of WDL, CWL, and Nextflow as the language specifications define them. The following sections list, for each language, the features that HealthOmics does not support or runs differently, and what to do instead.

## WDL
<a name="workflows-spec-compatibility-wdl"></a>

The following table lists WDL features that HealthOmics does not support or runs differently from the WDL specification.


| Specification | Specification detail | Behavior in HealthOmics | Workaround | 
| --- | --- | --- | --- | 
| disks | The disks attribute requests one or more persistent volumes. Each volume has a minimum size and is mounted at a specific location with read and write permissions. If you specify a mount point, it must be an absolute path in the execution environment, that is, inside the container. (WDL 1.2) | disks sets the size of the task's ephemeral storage, which is always mounted at /tmp. HealthOmics ignores the mount point and the disk type (SSD, HDD). It adds the sizes of several entries into one /tmp volume, so disks: "/mnt/outputs 2 GiB" does not create /mnt/outputs. disks applies only when the run uses scratchStorageMode: LOCAL. | Request the size, and write the task's scratch data to /tmp. For more information, see [Supported WDL `disks` forms](workflow-languages-wdl.md#workflow-wdl-disks-forms) and [Ephemeral storage for HealthOmics workflow tasks](workflows-ephemeral-storage.md). | 
| glob() that matches broken symbolic links | glob() follows symbolic links to their targets. It includes links to files and excludes links to directories. It includes broken links, whose targets don't exist. (WDL 1.2) | glob() does not return broken symbolic links (links whose target does not exist). glob() returns links to files. | To get the names of broken links, write them to a file in the task command, and read the file with read\_lines(). | 
| Symbolic links in a Directory output | When a File or Directory is delocalized, it keeps its name and contents, including subdirectories, but not necessarily its local path. The engine must resolve hard and soft links into regular files and directories. (WDL 1.2) | A symbolic link inside a Directory that a task returns is not resolved into a regular file. | In the task command, copy the file into the output location instead of linking it. | 
| import over HTTP or HTTPS | Engines should support at least the http://, https://, and file:// protocols, and URIs with no protocol (WDL 1.0). Engines must support at least http:// and https:// (WDL 1.1, 1.2). | Not supported. HealthOmics reads imports only from the workflow definition, so an http:// or https:// import fails validation. | Download the imported documents, add them to the workflow definition ZIP file, and import them by relative path. | 

## CWL
<a name="workflows-spec-compatibility-cwl"></a>

The following table lists CWL features that HealthOmics does not support or runs differently from the CWL specification.


| Specification | Specification detail | Behavior in HealthOmics | Workaround | 
| --- | --- | --- | --- | 
| cwltool:MPIRequirement | Indicates that a process requires an MPI runtime. processes sets the number of MPI processes to start. (cwltool extension, not part of the CWL standard) | Not supported. HealthOmics ignores this extension in both hints and requirements. It runs the tool once, as a single process, without an MPI launcher. | Use the tool's own multithreading in a single task, and set the number of CPUs with ResourceRequirement (coresMin). | 
| NetworkAccess | Indicates whether a process requires outgoing IPv4 or IPv6 network access. If networkAccess is true, the tool must be able to make outgoing connections to network resources. Implementations and sites may apply their own security policies to restrict what the tool can reach. (CWL 1.1 and later) | Not supported. HealthOmics accepts the requirement, but networkAccess: true does not change the network access of the task. In the default RESTRICTED networking mode, a task can reach only Amazon S3 and Amazon ECR in the same AWS Region. | To give tasks access to the internet or to other resources, start the run in VPC networking mode. For more information, see [Connecting HealthOmics workflows to a VPC](workflows-vpc-networking.md). | 
| cwltool:ShmSize | Sets the size of /dev/shm in the format <number><unit>. The number must be greater than 0. The unit is optional: b (bytes), k (kilobytes), m (megabytes), or g (gigabytes). Without a unit, the size is in bytes. If you don't set a size, the default is 64m. (cwltool extension, not part of the CWL standard) | Not supported. HealthOmics ignores this hint, and /dev/shm stays at 64 MiB. | Write temporary files to /tmp instead of /dev/shm. | 

## Nextflow
<a name="workflows-spec-compatibility-nextflow"></a>

The following table lists Nextflow features that HealthOmics does not support or runs differently from the Nextflow specification.


| Specification | Specification detail | Behavior in HealthOmics | Workaround | 
| --- | --- | --- | --- | 
| Execution report, timeline, trace, and DAG (-with-report, -with-timeline, -with-trace, -with-dag) | -with-report creates an HTML execution report. -with-timeline creates an execution timeline. -with-trace creates an execution trace file. -with-dag creates a DAG file of the pipeline. (Nextflow command-line reference, run) | The command-line options are not available. HealthOmics exports only report files written under /mnt/workflow/output/ to the run's output location. | Enable each report in the Nextflow configuration (the report, timeline, trace, and dag scopes) with its file under /mnt/workflow/output/. Put the configuration in the workflow definition, or in a configuration file in Amazon S3 that you pass with the engineConfig engine setting at StartRun. For more information, see [Generate Nextflow execution reports](workflow-definition-nextflow.md#nextflow-execution-reports). | 
| containerOptions | The containerOptions directive passes extra options to the container runtime, such as Docker or Singularity. (Nextflow process reference) | Not supported. HealthOmics starts each task's container itself. | Set environment variables in the image or in the process script. For example, in the image's Dockerfile: ENV MY\_VAR=value; or at the start of the process script: export MY\_VAR=value. Other container runtime options, such as mounts, have no equivalent. | 
| conda | The conda directive defines the Conda packages that each task needs. (Nextflow process reference) | Not supported. HealthOmics runs every task in a container image. | Build an image that contains the environment, store it in Amazon ECR, and name it with container. | 
| spack | The spack directive defines the Spack packages that each task needs. (Nextflow process reference) | Not supported. HealthOmics runs every task in a container image. | Build an image that contains the environment, store it in Amazon ECR, and name it with container. | 
| storeDir | The storeDir directive stores task outputs in a permanent store directory instead of the work directory. On later runs, a task runs only if its declared output files are not in the store directory. If the files are there, Nextflow skips the task and uses them as the task outputs. (Nextflow process reference) | Not supported. HealthOmics does not keep a task's outputs between runs this way. | None | 
| secret | The secret directive lets a process access secrets. (Nextflow process reference) | Not supported. HealthOmics has no Nextflow secrets store, so a process that declares secret cannot get the value. | None | 