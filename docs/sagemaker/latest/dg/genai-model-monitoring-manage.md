

# Change, pause, or delete monitoring

To change, pause, resume, or delete a monitoring configuration, ask the agent in SageMaker AI optimizer. The agent reads the current configuration, shows you the change, and waits for your confirmation. To make these changes without the agent, call the [UpdateModelMonitorConfig](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_UpdateModelMonitorConfig.html) and [DeleteModelMonitorConfig](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_DeleteModelMonitorConfig.html) API operations. To pause a configuration with the API, set `Enabled` to `false` when you call `UpdateModelMonitorConfig`. To resume it, set `Enabled` to `true`.

The following table shows example requests to the agent. In the example requests on this page, replace {{endpoint-name}} with the name of your endpoint.


**Example requests to manage monitoring**  

| Task | Example request | 
| --- | --- | 
| Change the schedule | Change monitoring for {{endpoint-name}} to run every 6 hours. | 
| Change the sample | Change monitoring for {{endpoint-name}} to evaluate 20 percent of the captured traces, up to 100 traces in each run. | 
| Change the quality bar | Raise the quality bar for {{endpoint-name}}. | 
| Pause monitoring | Pause monitoring for {{endpoint-name}}. | 
| Resume monitoring | Resume monitoring for {{endpoint-name}}. | 
| Delete a configuration | Delete the monitoring configuration for {{endpoint-name}}. | 

You can also pause or resume a monitoring configuration on the monitoring pages of SageMaker AI optimizer. For more information, see [Pause or resume monitoring](sagemaker-ai-optimizer-project-monitoring.md#sagemaker-ai-optimizer-project-monitoring-pause).

Keep the following in mind when you change monitoring:
+ Pausing keeps the configuration and its settings. While a configuration is paused, its status is `Inactive` and no runs occur.
**Note**  
While a configuration is paused, your endpoint and its trace capture keep running and incur charges.
+ To resume a configuration, its endpoint must be `InService` and have trace capture enabled. After you resume it, the first run evaluates only the traces captured in the schedule interval that ends 5 minutes before that run starts. Traces captured between the last run before the pause and the start of that interval aren't evaluated.
+ To change the quality bar, tell the agent the new threshold, and which pass condition to change if your evaluation criteria have more than one. The agent keeps the evaluator and the other pass conditions. It registers evaluation criteria that have the changed pass condition, and then updates the configuration to use them. You confirm the evaluation criteria first, and then the change to the configuration.
+ After a configuration has a maximum number of traces to evaluate in each run, you can change the maximum, but you can't remove it. To evaluate traces without a maximum, create a new configuration.
+ Before the agent changes a configuration's schedule or quality bar, or pauses or deletes a configuration, it checks for Amazon CloudWatch alarms that use the configuration's metrics and offers to update or delete them. The monitoring pages in SageMaker AI optimizer don't check alarms. If you pause a configuration there, update its alarms yourself.
+ Deleting a configuration stops future runs. The results that runs already wrote to CloudWatch remain. If you ask the agent to turn off monitoring without saying whether to keep the configuration, it asks whether you want to pause the configuration instead of deleting it.
+ If a deletion can't finish, the configuration's status becomes `DeleteFailed`. To retry, delete the configuration again.
+ Deleting a configuration doesn't delete the endpoint, its trace capture, or the alarms, notification topics, and datasets that you created for it. To stop all charges, also delete the resources that you no longer need.
+ You can't change the name of a configuration, or the endpoint or variant that it monitors. To monitor another endpoint or variant, create a new configuration.