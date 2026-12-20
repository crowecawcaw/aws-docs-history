

# Troubleshooting telemetry configuration

This section describes common issues you might encounter when using telemetry configuration and how to resolve them.

## Resources not appearing
<a name="telemetry-config-troubleshoot-common"></a>

If resources are not appearing in discovery, verify the following:
+ The resource type is supported by telemetry configuration. For a list of supported data sources, see [Supported data sources](telemetry-config-rules.md#telemetry-config-troubleshoot-service).
+ The AWS Config recorder is enabled in your account. Telemetry configuration requires AWS Config service-linked recorders to discover resources.
+ You have appropriate IAM permissions to view the resources.
+ Sufficient time has elapsed since enabling telemetry configuration. The initial discovery of resources may take up to 24 hours to complete in some cases.

## Rules not applying
<a name="telemetry-config-troubleshoot-rules"></a>

If enablement rules are not applying to your resources, check the following:
+ Verify the rule scope configuration. Make sure the rule targets the correct organization, OU, or account.
+ Check tag filters. If the rule uses tag-based filtering, verify that the target resources have the expected tags.
+ Check for rule conflicts. If multiple conflicting rules exist, none of the conflicting rules are applied. For more information, see [Rule evaluation hierarchy](telemetry-config-rules.md#telemetry-config-rules-hierarchy).
+ For Amazon EKS Container Insights, check the cluster state. A rule does not apply to a cluster until the cluster reaches the `ACTIVE` state. CloudWatch retries on a later evaluation cycle.
+ For Amazon EKS Container Insights, check the add-on state. The Amazon CloudWatch Observability EKS add-on deploys the CloudWatch agent as a DaemonSet, so on a cluster that has no nodes the add-on installs but reports `DEGRADED` in the Amazon EKS `DescribeAddon` response and sends no telemetry. CloudWatch treats the rule as satisfied and does not retry. The add-on starts sending telemetry when a node becomes available.
+ If the rule sends logs from many resources, such as Application Load Balancers or Amazon CloudFront distributions, to one log group, check whether the resource policy of that log group is full. CloudWatch adds an entry to this policy for each resource, so one log group can receive logs from about 550 resources. After the policy reaches its size limit, CloudWatch can't enable logging for more resources. For more information about the size limit, see [Logs sent to CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-infrastructure-V2-CloudWatchLogs.html#AWS-logs-infrastructure-V2-CloudWatchLogs-log-group-resource-policy) in the CloudWatch Logs User Guide.

  To fix this, configure your telemetry rules to distribute the resources across more than one log group, for example by using separate rules whose selection criteria match different resources, such as different tag values, or a destination pattern with the `<resourceId>` macro.

  To keep one log group instead, update the resource policy of the log group in a single change. Add the following JSON policy statement, and remove the statements whose `Sid` is `AWSLogDeliveryWrite` followed by a number. Keep the `TrustAWSLogsDeliveryForLogsIngestion` statement and any other statements. The new statement stays the same size no matter how many resources send logs to the log group. Replace {{region}} with your AWS Region, {{account-id}} with your account ID, and {{log-group-name}} with the name of the log group:

  ```JSON
  {
      "Sid": "SharedLogDeliveryWrite",
      "Effect": "Allow",
      "Principal": {
          "Service": "delivery.logs.amazonaws.com"
      },
      "Action": [
          "logs:CreateLogStream",
          "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:{{region}}:{{account-id}}:log-group:{{log-group-name}}:log-stream:*",
      "Condition": {
          "StringEquals": {
              "aws:SourceAccount": "{{account-id}}"
          },
          "ArnLike": {
              "aws:SourceArn": "arn:aws:logs:{{region}}:{{account-id}}:delivery-source:*"
          }
      }
  }
  ```

**Note**  
When you create an enablement rule, we discover non-compliant resources (those without telemetry enabled) through AWS Config Configuration Items (CIs) before turning them on based on your enablement rule scope. The initial discovery of the resources may take up to 24 hours to complete in some cases.

## Multi-Region issues
<a name="telemetry-config-troubleshoot-multi-region"></a>

When using multi-Region telemetry configuration, you might encounter the following issues:
+ **Spoke Region failures** – If a rule fails to replicate to a spoke Region, the failure is visible in the rule status dashboard. The system automatically retries failed replications. Check the per-Region status in the console or by using the API to identify which Regions are affected.
+ **Delayed resource discovery** – Resources from spoke Regions may take longer to appear in the home Region view because CloudWatch uses a AWS Config aggregator to collect resource data across Regions.
+ **Reconciliation drift** – The system periodically reconciles rules across Regions to correct drift. If you notice inconsistencies between the home Region and spoke Regions, allow time for the reconciliation process to complete.

## Home Region conflicts
<a name="telemetry-config-troubleshoot-home-region"></a>

You might encounter errors when attempting to edit or delete a rule from a Region that is not the home Region for that rule. Replicated rules can only be modified in the home Region where they were originally created.

To resolve home Region conflicts:
+ Check the informational alert displayed on the rule in the console. The alert identifies the home Region for the rule.
+ Navigate to the home Region in the CloudWatch console to edit or delete the rule.
+ If you need to create a different rule in the spoke Region, create a new rule with a different name and scope that does not conflict with the replicated rule.