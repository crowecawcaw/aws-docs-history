

# Running workflows with VPC networking

This section describes how to start a run with VPC networking, set the network for each task, and view the network configuration of a run.

## Starting a run with VPC networking
<a name="vpc-start-run"></a>

To use VPC networking in a workflow run, specify the `networking-mode` parameter and the `configuration-name`:

```
aws omics start-run \
  --workflow-id {{1234567}} \
  --role-arn arn:aws:iam::{{123456789012}}:role/{{OmicsWorkflowRole}} \
  --output-uri s3://{{my-bucket}}/outputs/ \
  --networking-mode VPC \
  --configuration-name {{my-vpc-config}} \
  --region {{us-west-2}}
```

**Parameters:**
+ **networking-mode** — Set to `VPC` to enable VPC networking. The default is `RESTRICTED`.
+ **configuration-name** — The name of the configuration to use. Required, unless your tasks name their own configurations. For more information, see [Setting the network for each task](#vpc-per-task-networking).

## Setting the network for each task
<a name="vpc-per-task-networking"></a>

A task's network comes from its run unless the task overrides it. Task directives apply only when the run uses `networkingMode=VPC`. On a `RESTRICTED` run, they're ignored. A task with no directive uses the run's configuration, or runs `RESTRICTED` if the run has none.

To give a task a different network, set `omicsConfigurationName` to a configuration in your account. To keep a task off the network, set `omicsNetworkingMode` to `RESTRICTED`. `omicsNetworkingMode` takes `RESTRICTED` or `VPC`, and isn't case-sensitive.

The following example, for Nextflow v23.10 and later, sends the `myTask` process to the `{{my-config}}` configuration, and keeps the `offlineTask` process off the network:

```
process myTask {
    omicsConfigurationName '{{my-config}}'
    omicsNetworkingMode 'VPC'

    script:
    """
    your-command-here
    """
}

process offlineTask {
    omicsNetworkingMode 'RESTRICTED'

    script:
    """
    your-command-here
    """
}
```

For the full syntax, including config files in Nextflow and expressions in WDL and CWL, see the page for your workflow language:
+ Nextflow – See [Setting a task's network in Nextflow](workflow-definition-nextflow.md#workflow-nextflow-per-task-networking).
+ WDL – See [Setting a task's network in WDL](workflow-languages-wdl.md#workflow-wdl-per-task-networking).
+ CWL – See [Setting a task's network in CWL](workflow-languages-cwl.md#workflow-cwl-per-task-networking).

The run's service role, and the run's session policy if you use one, must allow `omics:UseConfiguration` on every configuration that a task names, as the following example shows:

```json
{
  "Effect": "Allow",
  "Action": "omics:UseConfiguration",
  "Resource": "arn:aws:omics:{{region}}:{{account-id}}:configuration/{{my-config}}"
}
```

For more information, see [Service roles for AWS HealthOmics](permissions-service.md).

The run fails if a task sets `VPC` when neither the task nor the run names a configuration. The run also fails if a task names a configuration together with `RESTRICTED`.

When your tasks name their own configurations, **StartRun** and **StartRunBatch** can use `networkingMode` `VPC` without `configurationName`, and **GetRunTask** returns each task's `networkingMode` and configuration.

## Viewing run network configuration
<a name="vpc-get-run"></a>

Use `GetRun` to view the networking configuration for a run:

```
aws omics get-run \
  --id {{run-id}} \
  --region {{region}}
```

The response includes the networking mode, configuration details, and VPC configuration. The following example shows the VPC-related fields from the response:

```json
{
  "arn": "arn:aws:omics:{{region}}:{{account-id}}:run/{{run-id}}",
  "id": "{{run-id}}",
  "status": "{{status}}",
  "workflowId": "{{workflow-id}}",
  "networkingMode": "VPC",
  "configuration": {
    "name": "{{configuration-name}}",
    "arn": "arn:aws:omics:{{region}}:{{account-id}}:configuration/{{configuration-name}}",
    "uuid": "{{configuration-uuid}}"
  },
  "vpcConfig": {
    "subnets": ["{{subnet-id-1}}", "{{subnet-id-2}}"],
    "securityGroupIds": ["{{security-group-id}}"],
    "vpcId": "{{vpc-id}}"
  }
}
```

## Call caching considerations
<a name="vpc-call-caching"></a>

When using VPC networking with call caching, ensure your workflow engine is configured appropriately. For detailed guidance on call caching per engine, see [Engine-specific caching features](workflow-cache-per-engine.md).

**Important**  
When connecting to non-deterministic or dynamic resources (for example, third-party databases on the public internet), consider using the cache task opt-out feature in your workflows to avoid caching dynamic datasets that could impact run outputs.