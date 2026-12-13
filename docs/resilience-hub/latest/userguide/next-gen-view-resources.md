

# View discovered resources

**To view resources (console)**

1. Open the Next generation Resilience Hub console and navigate to your service.

1. Choose **Service topology**.

1. The resources graph and resources list show all discovered resources with their type, Region, and associated service function.

1. Use the filters to narrow by Region or service function.

**To list resources (AWS CLI)**

1. Open a terminal where the AWS CLI is installed and configured.

1. Run the following AWS CLI command. Replace {{my-service-arn}} with the Amazon Resource Name (ARN) of your service:

   ```
   aws resiliencehubv2 list-resources \
     --service-arn "{{my-service-arn}}"
   ```

   To filter by Region, also replace {{my-region}} with the Region code:

   ```
   aws resiliencehubv2 list-resources \
     --service-arn "{{my-service-arn}}" \
     --aws-region "{{my-region}}"
   ```

1. (Optional) To include the resources that the next generation of Resilience Hub doesn't bill, add `--no-billable`. Replace {{my-service-arn}} as in the previous step:

   ```
   aws resiliencehubv2 list-resources \
     --service-arn "{{my-service-arn}}" \
     --no-billable
   ```

   By default, `list-resources` returns only billable resources. For more information about the resources that the next generation of Resilience Hub doesn't bill, see [EC2 instances or ECS tasks not appearing as billable resources](next-gen-troubleshoot-ephemeral-resources.md) and [Resource types stored but not billed](next-gen-troubleshoot-non-billable.md).