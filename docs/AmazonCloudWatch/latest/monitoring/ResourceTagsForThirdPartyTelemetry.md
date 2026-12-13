

# Resource tags for telemetry from other cloud providers

If you send telemetry from another cloud provider to CloudWatch, you can enrich it with the resource tags from that provider. CloudWatch adds the tags of each resource to the logs and metrics from that provider.

You manage resource tags for telemetry from other cloud providers with the following AWS CLI commands:
+ `start-third-party-telemetry-enrichment`
+ `get-third-party-telemetry-enrichment`
+ `list-third-party-telemetry-enrichments`
+ `stop-third-party-telemetry-enrichment`

The status of resource tags for telemetry is `Initializing`, `Running`, `Stopped`, or `Impaired`. Tags appear on telemetry about 10 minutes after the status is `Running`.

The following table lists the supported cloud providers.


| Cloud provider | Telemetry | Setup | 
| --- | --- | --- | 
| Microsoft Azure | Azure vended telemetry | [Azure](#ResourceTagsForAzureTelemetry) | 

## Azure
<a name="ResourceTagsForAzureTelemetry"></a>

For Azure, you must have an [AWS Config connector](https://docs.aws.amazon.com/config/latest/APIReference/API_PutConnector.html) for your Azure tenant. CloudWatch uses this connector to read your Azure resources and their tags.

To turn on resource tags for telemetry, use the following AWS CLI command. Replace {{EnrichmentName}} with a name of your choice. Replace the example Amazon Resource Name (ARN) with the ARN of your AWS Config connector.

```
aws observabilityadmin start-third-party-telemetry-enrichment \
    --name {{EnrichmentName}} \
    --telemetry-source-configuration '{"Azure":{"AwsConfigConnectorArn":"{{arn:aws:config:us-east-1:111122223333:connector/azure/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}}"}}'
```

For instructions on turning on resource tags for Azure, see [Step 2: Turn on topology and resource tags (optional)](omni-send-platform-telemetry-from-microsoft-azure.md#omni-send-platform-telemetry-from-microsoft-azure-step-2-turn-on-topology-and-resource-tags-optional) in [Send platform telemetry from Microsoft Azure](omni-send-platform-telemetry-from-microsoft-azure.md).