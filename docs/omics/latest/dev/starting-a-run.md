

# Start a run in HealthOmics

When you start a run, you specify the resources that HealthOmics allocates for the run. The following settings are available:

1. **Output location** – Specify an Amazon S3 URI where the output files from the run are stored. If you run a high volume of workflows concurrently, use separate Amazon S3 output URIs for each workflow to avoid bucket throttling. By default, HealthOmics writes the outputs under prefixes that it adds within the output location, such as the run ID. To write the outputs directly to the output location, without these prefixes, set the output URI prefix mode. For more information, see [HealthOmics run outputs](workflows-run-outputs.md).

   The following rules apply to `outputUri`:
   + `outputUri` (`--output-uri`) is required and must be a valid Amazon S3 URI. Maximum 750 characters.
   + For the Region requirement on input and output locations, see [HealthOmics workflow definition requirements](workflow-defn-requirements.md).
   + The service role in `roleArn` (`--role-arn`) must have permission to write to the bucket.
   + A trailing slash is optional. HealthOmics treats `s3://amzn-s3-demo-bucket/output` and `s3://amzn-s3-demo-bucket/output/` as the same output location.

   For more information, see [Organizing objects using prefixes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-prefixes.html) in the *Amazon S3 User Guide* and [Scale Storage Connections Horizontally](https://docs.aws.amazon.com/whitepapers/latest/s3-optimizing-performance-best-practices/scale-storage-connections-horizontally.html) in the *Optimizing Amazon S3 Performance* whitepaper.

1. **Service role** – Specify an IAM service role that grants HealthOmics permissions to access the resources needed for the run. Optionally, the console can create the service role for you. You can also use session policies to further restrict permissions for individual runs. For more information, see [Service roles for AWS HealthOmics](permissions-service.md).

1. **Run storage** (optional, defaults to Dynamic) – Specify the run storage type and storage amount (for static storage). To ensure data isolation and security, HealthOmics provisions the storage at the start of each run, and deprovisions it at the end of the run. For more information, see [Run storage types in HealthOmics workflows](workflows-run-types.md).

1. **Run priority** (optional) – Assign a priority to the run. How priority impacts the run depends on whether the run is associated with a run group. For more information, see [Run priority](creating-run-groups.md#run-priority).

1. **Workflow version** (optional) – Select a specific workflow version for the run. If you don't specify a version, HealthOmics starts the [default workflow version](workflows-default-version.md).

1. **Nextflow engine settings** (optional, Nextflow only) – Specify engine settings such as version and syntax parser for Nextflow workflows during runtime. For more information, see [Specify Nextflow engine settings](#start-run-api-engine-settings).

1. **Input parameters** (optional) – Provide the workflow input parameters as a JSON file or inline values. Required parameters are defined by the workflow's parameter template. For more information, see [HealthOmics run inputs](workflows-run-inputs.md).

1. **Request ID** (optional, API and CLI only) – Provide a unique request ID for each run. The request ID is an idempotency token that HealthOmics uses to identify duplicate requests and start the run only once.

**Topics**
+ [Starting a run using the console](#starting-a-run-console)
+ [Starting a run using the API](#starting-a-run-api)
+ [Specify Nextflow engine settings](#start-run-api-engine-settings)
+ [VPC networking](#start-run-vpc-networking)
+ [Enable run metrics](#starting-a-run-metrics)

## Starting a run using the console
<a name="starting-a-run-console"></a>

The Start run wizard has four steps:

1. Specify run details

1. Add parameter values

1. Add run group, run cache, and tags

1. Review and start run

**To start a run**

1. Open the [HealthOmics console](https://console.aws.amazon.com/omics/).

1. If required, open the left navigation pane (≡). Choose **Runs**.

1. Choose **Start run**.

### Step 1: Specify run details
<a name="start-run-console-step1"></a>

Provide the following settings:


| \# | Setting | Required | Description | 
| --- | --- | --- | --- | 
| 1 | Choose workflow source | Required | Choose Owned workflow (private workflows you own) or Shared workflow (workflows shared with you). | 
| 2 | Workflow ID | Required | Select the workflow ID for this run. | 
| 3 | Run name | Required (optional on API and CLI) | A descriptive name for this run. Maximum 127 characters. A run ID is generated automatically once the workflow is run. | 
| 4 | Configuration | Optional | Choose a configuration to specify VPC settings (subnets, security groups) for internet connectivity and to include container registry mappings and Git repository connections. Cannot be changed after the run starts. | 
| 5 | Run priority | Optional | Sets the priority of a run in a run group. A higher number means a greater priority. Integers only, in the range 0–1,000. | 
| 6 | Run storage type | Optional | Choose Dynamic storage (default, recommended) or Static storage. Dynamic storage scales up and down per task. Static storage provisions a fixed amount. For more information, see [Run storage types in HealthOmics workflows](workflows-run-types.md). | 
| 7 | Run storage capacity | Conditional | For static storage only. Specify the amount in GiB. | 
| 8 | Select S3 output destination | Required | The Amazon S3 location where run outputs are delivered. Format: s3://bucket/prefix/object. | 
| 9 | Output bucket owner's account ID | Optional | If your account doesn't own the output bucket, enter the bucket owner's AWS account ID. | 
| 10 | Output URI prefix mode | Optional | Choose Service defined (default) to write the outputs under prefixes that HealthOmics adds to your output URI, such as the run ID, or None, with overwrite to write the outputs without any HealthOmics added prefixes. With None, with overwrite, if your run writes an output to an object key that already exists in your output location, HealthOmics overwrites the existing object. For more information, see [HealthOmics run outputs](workflows-run-outputs.md). | 
| 11 | Run metadata retention mode | Optional | Choose Retain run metadata (default) or Remove oldest automatically. RETAIN is the default value; in this mode HealthOmics doesn't delete the run metadata. If you choose REMOVE, HealthOmics permanently deletes the oldest run metadata when the run count reaches the maximum. For more information, see [Run retention mode for HealthOmics runs](run-retention.md). | 
| 12 | Network access | Optional | Choose Restricted (default) or Virtual Private Cloud (VPC). For more information, see [VPC networking](#start-run-vpc-networking). | 
| 13 | Service role | Required | Choose an existing service role or create a new one. HealthOmics requires permissions for Amazon S3 and KMS. For more information, see [Service roles for AWS HealthOmics](permissions-service.md). | 

Choose **Next** to proceed to Step 2.

### Step 2: Add parameter values
<a name="start-run-console-step2"></a>

On this page, enter the parameter values for the run, or select predefined values provided by the workflow author.

When you select a Nextflow workflow to start the run, additional sections for **Nextflow engine settings** and **Nextflow profiles** appear at the top of this step. For complete details on these settings (supported values, behavior, and profile precedence), see [Specify Nextflow engine settings](#start-run-api-engine-settings).

**Run parameter values**

Provide the run parameters. You can upload a JSON file or manually enter the values. The JSON file contains the exact name of each input parameter and a value for the parameter.

HealthOmics supports the following JSON types for parameter values.


| JSON type | Example key and value | Notes | 
| --- | --- | --- | 
| boolean | "b":true | Value is not in quotes, and all lowercase. | 
| integer | "i":7 | Value is not in quotes. | 
| number | "f":42.3 | Value is not in quotes. | 
| string | "s":"characters" | Value is in quotes. Use string type for text values and URIs. The URI target must be the expected input type. | 
| array | "a":[1,2,3] | Value is not in quotes. Array members must each have the type defined by the input parameter. | 
| object | "o":{"left":"a", "right":1} | In WDL, object maps to WDL Pair, Map, or Struct | 

For more information, see [HealthOmics run inputs](workflows-run-inputs.md) and [Managing run parameters size](workflows-run-inputs.md#run-input-file-options).

Choose **Next** to proceed to Step 3.

### Step 3: Add run group, run cache, and tags
<a name="start-run-console-step3"></a>

All settings on this page are optional.


| \# | Setting | Required | Description | 
| --- | --- | --- | --- | 
| 1 | Run group | Optional | Select an existing run group or create a new one. Run groups bundle runs by category and priority and set maximum vCPUs and run time. For more information, see [Using HealthOmics run groups](creating-run-groups.md). | 
| 2 | Run cache | Optional | Use a run cache to reuse completed task results rather than recomputing them. For more information, see [Configuring a run with run cache using the console](workflow-cache-startrun.md#workflow-cache-startrun-console). | 
| 3 | Tags | Optional | Add up to 50 key-value tags for search, filtering, and cost tracking. | 

Choose **Next** to proceed to Step 4.

### Step 4: Review and start run
<a name="start-run-console-step4"></a>

Review the run configuration from all previous steps. To modify a setting, choose **Edit** next to the relevant step. When you're ready, choose **Start run**.

## Starting a run using the API
<a name="starting-a-run-api"></a>

Use the **StartRun** API operation to create and start a run.

### Start a basic run
<a name="start-run-api-basic"></a>

The following example specifies the workflow ID, service role, and output URI. This example sets the retention mode to `REMOVE`. For more information about retention mode, see [Run retention mode for HealthOmics runs](run-retention.md).

```
aws omics start-run \
     --workflow-id {{workflow id}} \
     --role-arn arn:aws:iam::123456789012:role/OmicsRole \
     --output-uri s3://amzn-s3-demo-bucket/output \
     --name "my-workflow-run" \
     --retention-mode REMOVE
```

In response, you get the following output. The `uuid` is unique to the run, and along with `outputUri` can be used to track where output data is written.

```json
{
    "arn": "arn:aws:omics:us-west-2:123456789012:run/1234567",
    "id": "123456789",
    "uuid": "96c57683-74bf-9d6d-ae7e-f09b097db14a",
    "outputUri": "s3://bucket/folder/8405154/96c57683-74bf-9d6d-ae7e-f09b097db14a",
    "status": "PENDING"
}
```

### Common API options
<a name="start-run-api-common"></a>

**Include a parameter file**

If the parameter template for a workflow declares any required parameters, you can provide a local JSON file of the inputs when you start a workflow run. The JSON file contains the exact name of each input parameter and a value for the parameter.

Reference the input JSON file in the AWS CLI by adding `--parameters file://<input_file.json>` to your `start-run` request. For more information, see supported JSON types for parameter values in [Step 2: Add parameter values](#start-run-console-step2) and [HealthOmics run inputs](workflows-run-inputs.md).

If your run parameters are larger than the inline limit, store them in a JSON file in Amazon S3 and add `--parameters-uri s3://{{amzn-s3-demo-bucket}}/{{run-parameters.json}}` to your `start-run` request instead of `--parameters`. For more information, see [Specify run parameters by reference](workflows-run-inputs.md#run-parameters-uri).

If any of your inputs are in an Amazon S3 Requester Pays bucket that another account owns, add `--requester-pays-enabled` to your `start-run` request. For more information, see [Inputs in Amazon S3 Requester Pays buckets](workflows-run-inputs.md#s3-run-input-requester-pays).

**Provide a request ID**

You can provide a unique `requestId` for each run. The request ID is an idempotency token that HealthOmics uses to catch duplicate requests. It won't start a run if the request ID is a duplicate of a previous run.

If you use infrastructure (such as Lambda functions or step functions) for orchestrating run starts, best practice is to provide a unique request ID for each StartRun request. This ensures that if your infrastructure inadvertently starts a run that it already started, HealthOmics won't start the duplicate run.

```
aws omics start-run \
     --workflow-id {{workflow id}} \
     ... \
     --request-id "unique-request-id-12345"
```

**Choose a workflow version**

You can specify a workflow version for the run. If you don't specify a version, HealthOmics starts the run with the default workflow version.

```
aws omics start-run \
     --workflow-id {{workflow id}} \
     ... \
     --workflow-version-name '1.2.1'
```

**Override the run storage type**

You can override the default run storage type that was set in the workflow.

```
aws omics start-run \
     --workflow-id {{workflow id}} \
     ... \
     --storage-type STATIC \
     --storage-capacity 2400
```

### Enabling ephemeral storage
<a name="start-run-api-ephemeral-storage"></a>

To enable ephemeral storage for a run, set `--scratch-storage-mode` to `LOCAL` when you start the run. HealthOmics mounts a dedicated local storage volume at `/tmp` for each workflow task instance.

```
aws omics start-run \
    --workflow-id {{workflow-id}} \
    --role-arn {{arn:aws:iam::123456789012:role/OmicsServiceRole}} \
    --output-uri s3://{{amzn-s3-demo-bucket}}/{{output-folder}}/ \
    --parameters file://{{/path/to/parameters.json}} \
    --scratch-storage-mode LOCAL
```

To disable ephemeral storage for a specific run (for example, to isolate a failure), set `--scratch-storage-mode` to `SHARED`.

For the values that `scratchStorageMode` accepts, the default that applies when you omit the parameter, and how the setting applies to CPU and GPU tasks, see [Ephemeral storage for HealthOmics workflow tasks](workflows-ephemeral-storage.md).

For Nextflow engine settings (engine version, profiles, syntax parser), see [Specify Nextflow engine settings](#start-run-api-engine-settings).

## Specify Nextflow engine settings
<a name="start-run-api-engine-settings"></a>

For Nextflow workflows, you can pass an `engineSettings` map in the **StartRun** API request to control engine behavior without modifying your workflow source code. On the console, these settings are available in **Step 2: Add parameter values** as a separate section that appears for Nextflow workflows.

**Note**  
Engine settings apply only to Nextflow workflows. If you specify engine settings for WDL or CWL workflows in the API or CLI, they are silently ignored and are not available in **GetRun** responses.

### Supported keys
<a name="start-run-engine-settings-keys"></a>


| \# | Key | Valid values | Behavior | Version support | 
| --- | --- | --- | --- | --- | 
| 1 | engineVersion | "22.04.0" (or "22.04"), "23.10.0" (or "23.10"), "24.10.8" (or "24.10"), "25.10.0" (or "25.10"), "26.04.0" (or "26.04"), "26.10.0" (or "26.10") | Pins the Nextflow version for the run. Overrides the version detected from nextflow.config. Both full and short version formats are accepted. | All Nextflow versions | 
| 2 | syntaxVersion | "v1" (Legacy parser), "v2" (Strict syntax parser) | Selects the syntax parser. | v26.04 and later. Earlier versions support only "v1". | 
| 3 | outputFormat | "json", "text", "none" | Sets the engine stdout/stderr summary format. | v26.04 and later (ignored on earlier versions). | 
| 4 | agentMode | "true", "false" | Controls Nextflow agent mode. | v26.04 and later (ignored on earlier versions). | 
| 5 | profile | Comma-separated profile names, for example "test,docker" | Activates Nextflow profiles. For more information, see [Nextflow profiles](#start-run-nextflow-profiles). | All Nextflow versions | 
| 6 | engineConfig | An Amazon S3 URI to a Nextflow configuration file, for example "s3://amzn-s3-demo-bucket/my-nextflow.config" | Specifies a Nextflow configuration that overrides the configuration in the workflow definition where values conflict. Not supported for Ready2Run workflows or shared workflows. For more information, see [Specify Nextflow configuration at runtime](#start-run-engine-config). | All Nextflow versions | 

### Nextflow engine version pinning
<a name="start-run-engine-version-pinning"></a>

You can select a specific Nextflow engine version to run your workflow, enabling controlled migration across engine versions. The run-time version override ensures that even when a workflow definition specifies a version through its config or profile, the engine version that you specify at run time takes precedence. This enables you to test the same workflow across multiple engine versions without modifying the workflow source code.

Supported versions: 22.04.0 (or 22.04), 23.10.0 (or 23.10), 24.10.8 (or 24.10), 25.10.0 (or 25.10), 26.04.0 (or 26.04), and 26.10.0 (or 26.10). Both full and short version formats are accepted.

**API and CLI**

Use the `engineVersion` key in `--engine-settings`:

```
aws omics start-run \
    --workflow-id {{workflow id}} \
    --role-arn arn:aws:iam::123456789012:role/OmicsRole \
    --output-uri s3://amzn-s3-demo-bucket/output \
    --engine-settings '{"engineVersion":"26.04"}'
```

**Console**

In [Step 2: Add parameter values](#start-run-console-step2), select the version from the **Engine version** dropdown in the Nextflow engine settings section.

### Specify Nextflow configuration at runtime
<a name="start-run-engine-config"></a>

You can specify a Nextflow configuration file stored in Amazon S3 at run time for HealthOmics to apply to your run. Where its values conflict with the configuration in the workflow definition, the configuration that you specify takes precedence. You can then change run configuration without modifying the workflow definition.

You specify the runtime Nextflow configuration using the `engineConfig` parameter in `engineSettings` of **StartRun**. The configuration file specified in `engineConfig` must meet the following requirements:
+ The Amazon S3 URI must point to a `.config` file, whether you provide it through the API, CLI, or console.
+ The configuration file doesn't support the `includeConfig` directive.

**Note**  
HealthOmics rejects the run request in the following cases:  
The workflow definition declares a parameter as required and doesn't set a default value for it, and the runtime configuration sets a value for that parameter.
The workflow definition doesn't declare a parameter, the runtime configuration references that parameter, and you pass that parameter in **StartRun** using `--parameters`. HealthOmics rejects the request only when all three of these conditions are true together.

**API and CLI**

Use the `engineConfig` key in `--engine-settings`. Set the value to an Amazon S3 URI that points to your Nextflow configuration file:

```
aws omics start-run \
    --workflow-id {{workflow id}} \
    --role-arn arn:aws:iam::123456789012:role/OmicsRole \
    --output-uri s3://amzn-s3-demo-bucket/output \
    --engine-settings '{"engineConfig":"s3://amzn-s3-demo-bucket/my-nextflow.config"}'
```

**Note**  
The IAM service role that you pass in `--role-arn` must have permission to read the configuration object in Amazon S3.

For an example configuration file, see [Specify Nextflow configuration at runtime](workflow-definition-nextflow.md#nextflow-runtime-config) in [Nextflow workflow definition specifics](workflow-definition-nextflow.md).

**Console**

In [Step 2: Add parameter values](#start-run-console-step2), the **Runtime configuration** field, which corresponds to the `engineConfig` key, is the first field in the Nextflow engine settings section. Enter the Amazon S3 URI of the configuration file, or choose **Browse S3** to select the object from Amazon S3. To open the configuration file, choose **View**.

**Note**  
HealthOmics doesn't support Nextflow configuration overrides for Ready2Run workflows or shared workflows.

### Nextflow profiles
<a name="start-run-nextflow-profiles"></a>

Nextflow profiles are named sets of execution settings defined in your workflow's `nextflow.config`. You can activate one or more profiles at run time to apply environment-specific settings (for example, development, test, or production) without modifying the workflow source code.

**API and CLI**

Use the `profile` key in `--engine-settings`. Specify multiple profiles as a comma-separated list:

```
aws omics start-run \
    --workflow-id {{workflow id}} \
    --role-arn arn:aws:iam::123456789012:role/OmicsRole \
    --output-uri s3://amzn-s3-demo-bucket/output \
    --engine-settings '{"profile":"test,docker"}'
```

**Console**

In [Step 2: Add parameter values](#start-run-console-step2), the **Nextflow profiles** section appears below the engine settings. Select one or more profiles from the **Select profiles** dropdown. The console displays the profile application order. To remove a profile, choose the **×** next to its name.

**Profile application order**

When you specify multiple profiles, the application order depends on the Nextflow engine version and syntax parser:
+ **Nextflow v26.04 and later with the strict syntax parser (v2)** – Profiles are applied in the order specified in the `profile` value (left to right), or in your selection order on the console. Later profiles override earlier ones for conflicting settings.
+ **Nextflow versions earlier than v26.04, and v26.04 and later with the legacy parser (v1)** – Profiles are applied in the order defined in the `nextflow.config` file, regardless of the order specified in the API request or console selection.

**Configuration precedence**

Nextflow resolves parameters in the following order, with later layers overriding earlier ones:

1. `nextflow.config` defaults

1. Selected Nextflow profiles

1. Predefined values file

1. Run-time parameter overrides

**Note**  
**Recommendation** – To ensure consistent profile application behavior across runs, pin the Nextflow engine version using the `engineVersion` key in the API or **Engine version** on the console.

## VPC networking
<a name="start-run-vpc-networking"></a>

You can run workflows in your Virtual Private Cloud (VPC), which enables access to the public internet, cross-Region traffic, and communication with resources in your VPC.

To enable VPC networking:

1. Create a configuration that specifies VPC subnets and security groups.

1. When starting a run using the console, set **Network access** to **Virtual Private Cloud (VPC)** and select your configuration in Step 1.

1. When starting a run using the API, use `--networking-mode VPC` and reference your configuration with `--configuration-name`.

For the values that `networkingMode` (`--networking-mode`) accepts and its default, see [Networking modes](workflows-vpc-networking.md#vpc-networking-modes). For the `configurationName` (`--configuration-name`) parameter, see [Starting a run with VPC networking](vpc-running-workflows.md#vpc-start-run).

The following **StartRun** rules apply to `configurationName`:
+ For a `VPC` run, `configurationName` is required unless your tasks name their own configurations, and a configuration that you supply must define `vpcConfig`, or **StartRun** fails. For more information, see [Setting the network for each task](vpc-running-workflows.md#vpc-per-task-networking).
+ If you supply `configurationName` in any networking mode, the configuration must have status `ACTIVE`, or **StartRun** fails. For configuration statuses, see [CreateConfiguration](vpc-configuration-apis.md#vpc-create-configuration). For troubleshooting, see [Run fails to start with VPC networking](vpc-troubleshooting-guide.md#vpc-ts-run-fails).

## Enable run metrics
<a name="starting-a-run-metrics"></a>

Run metrics report near real-time resource utilization for a run. To enable run metrics, the service role that you use for the run must have the `cloudwatch:PutMetricData` permission. For more information, see [Run metrics for Private Workflows](monitoring-run-metrics.md).

Add the following permission to the service role that you use for the run.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "cloudwatch:PutMetricData",
      "Resource": "*"
    }
  ]
}
```