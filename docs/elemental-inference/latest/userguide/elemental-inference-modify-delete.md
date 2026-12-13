

# Work with existing Elemental Inference feeds

You can make the following changes to an existing feed:
+ Edit a feed. You can change the configuration of its outputs, add outputs, remove outputs, and enable or disable outputs. The Enabled outputs per feed and Total outputs per feed quotas limit how many outputs a feed can have. For information about viewing quotas, see [Quotas for AWS Elemental Inference](quotas.md). Each feature also has rules for its own outputs, which aren't quotas. For example, a feed can have one event clipping output. For how to set up each feature, see [Configuring each feature](create-feed-outputs.md). For the rules that the API Reference states for output types, such as one cropping output per feed, see [OutputConfig](https://docs.aws.amazon.com/elemental-inference/latest/APIReference/API_OutputConfig.html) in the *AWS Elemental Inference API Reference*. You can't change the type of an existing output, for example from smart cropping to contextual metadata. To use another type, add an output with a new name and that type, and then remove the existing output. For information about the status of outputs, see [Status of an output](monitor-inference-feed-lifecycle.md#monitor-inference-status-output).
+ Archive a feed.
+ Delete a feed.
+ Set up or change the destination for the feed's logs, using the CloudWatch Logs delivery APIs. For more information, see [Monitoring AWS Elemental Inference with vended logs](monitoring-vended-logs.md).

You can make these changes using the Elemental Inference console or the AWS CLI. 

**Topics**
+ [Editing, archiving, and deleting feeds using the console](modify-delete-feed-console.md)
+ [Revising using the CLI](modify-delete-feed-cli.md)