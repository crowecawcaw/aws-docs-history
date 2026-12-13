

# Receiving model logs and metrics

To receive logs and metrics from custom model training or inference, members must have [created an ML Configuration](https://docs.aws.amazon.com/clean-rooms/latest/userguide/create-custom-ml-collaboration.html) with a valid role that provides the necessary CloudWatch permissions (see [Create a service role for custom ML modeling - ML Configuration](https://docs.aws.amazon.com/clean-rooms/latest/userguide/ml-roles.html#ml-roles-custom-configure)).

## System metric
<a name="custom-model-logs-system-metric"></a>

System metrics for both training and inference, such as CPU and memory utilization, are published to all members in the collaboration with valid ML Configurations. These metrics can be viewed as the job progresses through CloudWatch Metrics in the `/aws/cleanroomsml/TrainedModels` or `/aws/cleanroomsml/TrainedModelInferenceJobs` namespaces, respectively.

## Model logs
<a name="custom-model-logs-model-logs"></a>

Access to the model logs is provided by the privacy configuration policy of each configured model algorithm. The model author sets the privacy configuration policy when associating a configured model algorithm (either through the console or the `CreateConfiguredModelAlgorithmAssociation` API) to a collaboration. Setting the privacy configuration policy controls which members can receive the model logs.

Additionally, the model author can set a filter pattern in the privacy configuration policy to filter log events. All logs that a model container sends to `stdout` or `stderr` and that match the filter pattern (if set), are sent to Amazon CloudWatch Logs. Model logs are available in CloudWatch log groups `/aws/cleanroomsml/TrainedModels` or `/aws/cleanroomsml/TrainedModelInferenceJobs`, respectively.

## Custom defined metrics
<a name="custom-model-logs-custom-defined-metrics"></a>

When you configure a model algorithm (either through the console or the `CreateConfiguredModelAlgorithm` API), the model author can provide specific metric names and regex statements to search for in the output logs. These can be viewed as the job progresses through CloudWatch Metrics in the `/aws/cleanroomsml/TrainedModels` namespace. When associating a configured model algorithm, the model author can set an optional noise level in the metrics privacy configuration to avoid outputting raw data while still providing visibility into custom metric trends. If a noise level is set, the metrics are published at the end of the job rather than in real time.

**Note**  
The noise level helps obscure raw values in custom metrics. It isn't designed to provide a formal privacy guarantee, such as differential privacy. Don't rely on the noise level alone to protect sensitive data. Use it together with other privacy controls, such as limiting which members can receive metrics.  
The model author sets the noise level when they associate the configured model algorithm. Training data providers can review the association's privacy configuration, including the noise level, before they allow the association to use their configured table. For more information, see [Associating the configured model algorithm in AWS Clean Rooms ML](https://docs.aws.amazon.com/clean-rooms/latest/userguide/associate-model-algorithm.html).