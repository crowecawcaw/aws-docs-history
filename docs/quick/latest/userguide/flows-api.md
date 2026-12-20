

# Managing flows with the API

You can create and manage published flows programmatically. Use the AWS Quick API and the AWS Command Line Interface (AWS CLI). The following operations apply to flows. For more information about requests and responses, see the [Quick API Reference](https://docs.aws.amazon.com/quicksight/latest/APIReference/Welcome.html).
+ [CreateFlow](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_CreateFlow.html) creates a flow and publishes its first version.
+ [UpdateFlow](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_UpdateFlow.html) publishes a new version of an existing flow.
+ [DescribeFlow](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_DescribeFlow.html) returns a flow's definition and details.
+ [ListFlows](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_ListFlows.html) lists the flows in an AWS account.
+ [SearchFlows](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_SearchFlows.html) searches for flows in an AWS account by name or other filters.
+ [DeleteFlow](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_DeleteFlow.html) deletes a published flow.
+ [GetFlowPermissions](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_GetFlowPermissions.html) returns who has access to a flow.
+ [UpdateFlowPermissions](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_UpdateFlowPermissions.html) grants or revokes access to a flow.
+ [GetFlowMetadata](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_GetFlowMetadata.html) returns a flow's metadata, such as its name and description.

Keep the following in mind when you use the API:
+ CreateFlow creates both a draft version and a published version, and it auto-publishes without going through publish approval.
+ UpdateFlow updates both the draft and the published version. When you provide a flow definition, it replaces all of the flow's steps. If an owner has unpublished changes in their draft in Quick, an UpdateFlow call overwrites those changes, so coordinate updates to avoid losing draft work.
+ Updating only the name or description doesn't change the flow's steps.
+ The flow definition format can change. Get the current format from DescribeFlow rather than building it by hand.