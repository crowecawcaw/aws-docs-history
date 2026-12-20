

# Telemetry enablement rules

You can create telemetry enablement rules to automatically configure telemetry collection for your AWS resources. Rules help you standardize telemetry collection across your organization or accounts and make sure consistent monitoring coverage.

**Topics**
+ [How rules work](#telemetry-config-rules-behavior)
+ [Creating a telemetry enablement rule](#telemetry-config-rules-create)
+ [Managing telemetry rules](#telemetry-config-rules-manage)
+ [Encrypting log groups with customer managed keys](#telemetry-config-rules-encryption)
+ [Supported data sources](#telemetry-config-troubleshoot-service)

## How rules work
<a name="telemetry-config-rules-behavior"></a>

Telemetry configuration follows specific patterns when evaluating and applying rules.

### Rule evaluation hierarchy
<a name="telemetry-config-rules-hierarchy"></a>

Enablement rules are evaluated according to a hierarchical pattern. Organizational rules are evaluated first, then rules that apply to organizational units (OUs), and finally rules that apply to individual accounts. Rules at the organizational level provide the baseline required telemetry for your organization. Rules at the OU and account level can collect additional telemetry data, but they cannot collect less telemetry data. If such a rule is created, it will create a rule conflict.

Within each scope (organization, OU, or account), rules must maintain uniqueness based on their resource type, telemetry type, and destination configuration. Duplicate rules trigger a conflict exception. If the same rule exists in different scopes, such as an organization level rule for Amazon VPC Flow logs to CloudWatch and an OU level rule for Amazon VPC Flow logs, the rule higher in the hierarchy is applied. However, if there are multiple conflicting rules, none of the rules are applied.

When multiple rules apply to the same resource, telemetry configuration resolves conflicts using these priorities:

1. Organizational-level rules take precedence over account-level rules

1. More specific tag matches take precedence over general rules

1. If there are multiple conflicting rules, none of the rules are applied. You must resolve the conflicts first.

### Rule behavior on updates
<a name="telemetry-config-rules-updates"></a>

If you update an enablement rule, only new resources that match the rule adopt the updated configuration. The existing telemetry settings remain unchanged for existing resources. If a resource becomes non-compliant with an existing rule due to manual deletion of telemetry data, the new enablement rule is adopted after the resource is brought back into compliance.

For Amazon VPC Flow logs, telemetry config only creates new flow logs for resources that match the rule scope. It does not delete or impact previously established Amazon VPC Flow logs, even if they differ from current rule parameters. For CloudWatch Logs, existing log groups are maintained provided they match the resource pattern.

### Integration with AWS Config
<a name="telemetry-config-automated"></a>

CloudWatch telemetry auditing and configuration integrates with AWS Config to automatically discover resources that match your enablement rule and apply it to your telemetry data collection. When you create an enablement rule, the telemetry configuration creates a corresponding AWS Config recorder. This recorder includes configuration items for the specific resource types you define in the enablement rule.

Amazon CloudWatch uses AWS Config Internal service linked recorder. You are not charged for CIs that CloudWatch uses as part of the Internal Service Linked Recorders.

**Note**  
When you create an enablement rule, we discover non-compliant resources (those without telemetry enabled) through AWS Config Configuration Items (CIs) before turning them on based on your enablement rule scope. The initial discovery of the resources may take up to 24 hours to complete in some cases.

Telemetry config uses AWS Config to:
+ Discover resources across your organization or accounts
+ Track telemetry configuration changes

### Rules across Regions
<a name="telemetry-config-rules-multi-region"></a>

When you create a rule with target Regions, the current Region becomes the *home Region* for that rule. The rule is automatically replicated to the spoke Regions you select.

Key concepts for multi-Region rules:
+ Replicated rules cannot be edited or deleted in spoke Regions. You must navigate to the home Region to modify or remove them.
+ If you select **All regions**, new Regions are automatically included when you opt in to them.
+ The system periodically reconciles rules across Regions to correct any drift between the home Region and spoke Regions.
+ Tags applied to rules in the home Region are replicated to spoke Regions.

When a replicated rule is created, updated, or deleted in a spoke Region, AWS CloudTrail records an `AwsServiceEvent` in the spoke Region. These events are logged with `observabilityadmin.amazonaws.com` as the invoking service and include the rule ARN in the spoke Region. You can use these events to audit multi-Region rule replication activity.

The following is an example AWS CloudTrail event recorded when a replicated rule is created in a spoke Region:

```JSON
{
    "eventVersion": "1.11",
    "userIdentity": {
        "accountId": "{{123456789012}}",
        "invokedBy": "observabilityadmin.amazonaws.com"
    },
    "eventTime": "2026-04-06T19:50:37Z",
    "eventSource": "observabilityadmin.amazonaws.com",
    "eventName": "CreateTelemetryRule",
    "awsRegion": "{{us-east-1}}",
    "sourceIPAddress": "observabilityadmin.amazonaws.com",
    "userAgent": "observabilityadmin.amazonaws.com",
    "requestParameters": null,
    "responseElements": null,
    "eventID": "{{435d6da2-d099-4775-8944-1e039418de6f}}",
    "readOnly": false,
    "resources": [
        {
            "accountId": "{{123456789012}}",
            "type": "AWS::ObservabilityAdmin::TelemetryRule",
            "ARN": "arn:aws:observabilityadmin:{{us-east-1}}:{{123456789012}}:telemetry-rule/{{my-multi-region-rule}}"
        }
    ],
    "eventType": "AwsServiceEvent",
    "managementEvent": true,
    "recipientAccountId": "{{123456789012}}",
    "eventCategory": "Management"
}
```

The `eventName` field reflects the operation performed on the replicated rule: `CreateTelemetryRule`, `UpdateTelemetryRule`, or `DeleteTelemetryRule`. The `eventType` is always `AwsServiceEvent` because the operation is performed by the ObservabilityAdmin service on behalf of the customer, not by a direct customer API call.

## Creating a telemetry enablement rule
<a name="telemetry-config-rules-create"></a>

When you create a telemetry enablement rule, you specify:
+ The scope of the rule (organization, organizational unit, or account)
+ The resource types the rule applies to
+ The telemetry types to enable (metrics, logs, or traces)
+ Optional tags to filter which resources the rule affects
+ Optional target Regions to replicate the rule across multiple Regions
+ Optional AWS KMS key ARN to encrypt log groups created by the rule with a customer managed key

Amazon Bedrock data sources, including Amazon Bedrock Knowledge Base and all Amazon Bedrock AgentCore data sources, support only the account scope. To enable telemetry for these data sources in multiple accounts, create an account-level rule in each account.

**To create a telemetry enablement rule**

1. Open the CloudWatch console at [https://console.aws.amazon.com/cloudwatch/](https://console.aws.amazon.com/cloudwatch/).

1. In the navigation pane, choose **Ingestion**.

1. Choose the **Enablement rules** tab.

1. Choose **Add rule**.

1. For **Rule name**, enter a name for your rule.

1. For **Rule scope**, choose one of the following:
   + **Organization** – Rule applies across your entire AWS Organizations
   + **Organizational unit** – Rule applies to a specific OU
   + **Account** – Rule applies to a single account

1. For **Data source**, select the AWS service to configure.

1. For **Telemetry type**, select the types of telemetry to enable.

1. (Optional) Add tags to filter which resources the rule affects.

1. (Optional) For **Target regions**, select the Regions where you want this rule to apply. The current Region is automatically designated as the home Region for the rule. If you select **All regions**, new Regions are automatically included when you opt in to them.

1. (Optional) For **KMS key ARN**, enter the ARN of an AWS KMS key to encrypt log groups created by this rule. For cross-Region rules, you must use a multi-Region key (key ID starts with `mrk-`). For more information, see [Encrypting log groups with customer managed keys](#telemetry-config-rules-encryption).

1. Choose **Create rule**.

## Managing telemetry rules
<a name="telemetry-config-rules-manage"></a>

After creating rules, you can edit or delete them. You can also view which resources each rule affects and monitor rule compliance.

**To manage an existing rule**

1. Open the CloudWatch console at [https://console.aws.amazon.com/cloudwatch/](https://console.aws.amazon.com/cloudwatch/).

1. In the navigation pane, choose **Ingestion**.

1. Choose the **Enablement rules** tab.

1. Select a rule to view its details or choose one of these actions:
   + **Edit rule** – Modify rule settings
   + **Delete** – Remove the rule

### Managing replicated rules
<a name="telemetry-config-rules-manage-replicated"></a>

When you view a replicated rule in a spoke Region, the console displays an informational alert indicating that the rule was replicated from another Region. The **Edit rule** and **Delete** actions are disabled for replicated rules in spoke Regions.

To edit or delete a replicated rule, navigate to the home Region where the rule was originally created. The home Region is displayed in the informational alert.

You can add or modify tags on replicated rules in spoke Regions. Tag changes made in spoke Regions apply only to the local copy of the rule and are not replicated back to the home Region.

## Encrypting log groups with customer managed keys
<a name="telemetry-config-rules-encryption"></a>

You can encrypt log groups created by telemetry enablement rules using a customer managed AWS KMS key. Encrypting log groups with a customer managed key gives you control over key rotation and helps meet compliance requirements. When you specify a AWS KMS key ARN in your rule's destination configuration, CloudWatch automatically associates the key with each log group created during remediation.

### Requirements for KMS keys
<a name="telemetry-config-rules-encryption-requirements"></a>
+ For cross-Region rules, you must use a multi-Region AWS KMS key. Multi-Region keys have a key ID that starts with `mrk-`. This ensures consistent encryption across all Regions where the rule is applied.
+ For rules that target a single Region, both single-Region and multi-Region keys are accepted.
+ The AWS KMS key must be enabled and accessible to the service-linked role used by telemetry rules.
+ When you create or update a rule with a AWS KMS key ARN, the service validates that the key exists and is enabled by calling `kms:DescribeKey`.

### Required KMS key policy
<a name="telemetry-config-rules-encryption-key-policy"></a>

Your AWS KMS key policy must allow the CloudWatch Logs service to use the key for encryption. Add the following statement to your key policy:

```JSON
{
    "Sid": "AllowCloudWatchLogsToUseKey",
    "Effect": "Allow",
    "Principal": { "Service": "logs.amazonaws.com" },
    "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:GenerateDataKey*",
        "kms:DescribeKey"
    ],
    "Resource": "*",
    "Condition": {
        "StringEquals": {
            "aws:SourceOrgID": "{{your-organization-id}}"
        },
        "ArnLike": {
            "kms:EncryptionContext:aws:logs:arn": "arn:aws:logs:*:*:log-group:*"
        }
    }
}
```

Replace `{{your-organization-id}}` with your AWS Organizations organization ID. The `aws:SourceOrgID` condition ensures that only accounts in your organization can use the key for log group encryption.

**Note**  
For organization-scope rules that remediate across member accounts, this key policy grants the CloudWatch Logs service in member accounts permission to encrypt and decrypt log data using your key. The telemetry rules service-linked role does not directly perform encryption or decryption—it only associates the key with the log group.

### Service-linked role permissions for encryption
<a name="telemetry-config-rules-encryption-slr-permissions"></a>

The telemetry rules service-linked role requires additional permissions to support AWS KMS key encryption. The following permissions are automatically added to the service-linked role when you use AWS KMS encryption with telemetry rules:
+ `kms:DescribeKey` – Allows the service to validate that the AWS KMS key exists, is enabled, and is a multi-Region key (for cross-Region rules). This permission is used during rule creation and update validation. The call is always same-account (the service-linked role describes the key in the rule creator's own account).
+ `logs:AssociateKmsKey` – Allows the service to associate the AWS KMS key with log groups created during remediation. This permission is scoped to log groups that are tagged with `CloudWatchTelemetryRuleManaged: true`, which limits the association to log groups managed by telemetry rules.

**Note**  
The service-linked role does not perform encryption or decryption of log data directly. After the service associates the AWS KMS key with a log group, CloudWatch Logs uses the key for all subsequent encrypt and decrypt operations on that log group. Cross-account AWS KMS access during remediation is handled by the AWS KMS key policy (granting the `logs.amazonaws.com` service principal access), not by the service-linked role.

### How multi-Region keys work with telemetry rules
<a name="telemetry-config-rules-encryption-multi-region"></a>

Multi-Region AWS KMS keys share the same key ID across Regions. When a telemetry rule with a AWS KMS key is applied in multiple Regions, the service automatically resolves the key ARN to the target Region. For example, if you provide the key ARN `arn:aws:kms:us-east-1:123456789012:key/mrk-1234abcd` and the rule creates a log group in `eu-west-1`, the service uses `arn:aws:kms:eu-west-1:123456789012:key/mrk-1234abcd` for encryption in that Region.

You must make sure that the multi-Region key is replicated to all Regions where the rule applies. If the key has not been replicated to a target Region, remediation for resources in that Region fails, and the service retries the operation.

### Updating encryption settings
<a name="telemetry-config-rules-encryption-update"></a>

When you update a rule to add a AWS KMS key, the service applies the key only to log groups that the rule creates after the update. The service does not retroactively encrypt log groups that the rule created before you added the key.

When you remove the AWS KMS key ARN from a rule, the service changes the encryption configuration that it previously applied to the rule's managed log groups.

## Supported data sources
<a name="telemetry-config-troubleshoot-service"></a>

The following data sources are supported by telemetry enablement rules. Each data source has specific behavior and configuration considerations.

**Amazon VPC Flow Logs**  
When creating flow logs:  
+ Uses default pattern /aws/vpc/vpc-id if none specified
+ Existing customer-created flow logs are preserved
+ Rule updates only affect new flow logs
+ You can use <vpc-id>, <account-id> macros to split log groups.
+ CloudWatch does not create flow logs for VPCs that already are ingesting logs to CloudWatch Logs
+ You can include the Amazon EC2 tag fields `${interface-tag}`, `${interface-tag-2}`, `${instance-tag}`, `${instance-tag-2}`, `${asg-tag}`, and `${asg-tag-2}` in the log format. To use them, specify `TagFieldSpecifications` in the rule's `VPCFlowLogParameters`. Each entry names a resource type and one or two tag keys:  
`network-interface`  
Keys for `${interface-tag}` and `${interface-tag-2}`  
`instance`  
Keys for `${instance-tag}` and `${instance-tag-2}`  
`auto-scaling-group`  
Keys for `${asg-tag}` and `${asg-tag-2}`

  The first key populates the first tag field of the resource type, and the second key populates the second tag field. Specify one entry for each resource type whose tag fields you use. The number of keys must match the number of tag fields for that resource type in the log format, and you can use a second tag field only together with the first.
+ The first time a rule creates a flow log with Amazon EC2 tag fields in an account, Amazon EC2 creates the `AWSServiceRoleForVPCFlowLogs` service-linked role, which Flow Logs uses to read the tags. If a rule covers several Regions, flow log creation in another Region can briefly fail while the new role becomes available. CloudWatch retries automatically, and no action is needed.
+ When you enable automatic configuration updates on a rule, CloudWatch monitors the flow logs it created and remediates configuration drift. Drift occurs when the log format, traffic type, maximum aggregation interval, Amazon EC2 tag field specifications, or destination log group name pattern of a rule-managed flow log no longer matches the rule. To remediate, CloudWatch creates a new flow log with the correct configuration and then deletes the outdated one.
+ Automatic configuration updates apply only to Amazon VPC Flow Logs. CloudWatch never modifies or deletes flow logs that you created.

**Amazon EKS Control Plane Logs**  
When enabling control plane logging:  
+ Uses default CloudWatch log group pattern /aws/eks/<cluster-name>/cluster. Amazon EKS creates Log Group per Cluster automatically.
+ Rule updates only affect new clusters or only clusters that do not have the scoped log types enabled
+ Can enable specific log types: api, audit, authenticator, controllerManager, scheduler

**Amazon EKS Container Insights**  
When enabling Container Insights:  
+ Supports the INSIGHTS telemetry type on the `AWS::EKS::Cluster` resource type. The rule enables Container Insights as a whole and ignores any telemetry source types that you specify.
+ Does not support a destination configuration. CloudWatch installs the Amazon CloudWatch Observability EKS add-on on each matching cluster, and the add-on sends metrics and logs to CloudWatch. For more information, see [Install the CloudWatch agent with the Amazon CloudWatch Observability EKS add-on or the Helm chart](install-CloudWatch-Observability-EKS-addon.md).
+ CloudWatch creates one service role named **CloudWatchTelemetryRuleEKSAddonRole** that every matching cluster in the account shares. CloudWatch always creates this role from an AWS managed IAM role template, so you cannot direct CloudWatch to use a different role or a different configuration.
+ CloudWatch identifies the role it created by the `CloudWatchTelemetryRuleManaged` tag. If your account already has a role with this name that does not have that tag, CloudWatch does not install the add-on on any cluster in the account, and does not report an error. Rename or delete the conflicting role, and CloudWatch installs the add-on on the next evaluation.
+ You can create only one Container Insights rule per account or organization in each Region. This limit does not apply to Amazon EKS control plane logs rules.
+ Deleting the rule does not stop telemetry collection or the associated charges. To stop collection, uninstall the add-on from each cluster, which also removes the add-on-managed Amazon EKS Pod Identity association, and then delete the IAM role if no cluster still needs it.
+ Available only in the commercial AWS Regions where CloudWatch telemetry configuration is available. Not available in the AWS GovCloud (US) Regions or in the European Sovereign Cloud. In other Regions, `CreateTelemetryRule` returns a validation error and the option does not appear in the console.

**AWS WAF Web ACL Logs**  
When creating WAF logs:  
+ Uses default CloudWatch log group pattern and always prefixes with aws-waf-logs-
+ Rule updates only affect new Web ACLs or existing Web ACLs that do not have logging enabled to CloudWatch Logs
+ CloudWatch does not enable logs for Web ACLs that already are ingesting logs to CloudWatch Logs

**Amazon Route 53 Resolver Logs**  
When enabling resolver query logging:  
+ Uses default CloudWatch log group pattern /aws/route53resolver if none specified
+ You can use <account-id> macros to split log groups.
+ CloudWatch does not create resolver query logs for VPCs that already are ingesting logs to CloudWatch Logs
+ Enablement rules configure Route 53 query logging for your VPCs based on rule scope. CloudWatch does not discover Route 53 profiles and related configurations.

**NLB Access Logs**  
When enabling access logs:  
+ Uses default CloudWatch log group pattern with prefix /aws/nlb/access-logs if none specified
+ CloudWatch does not enable log deliveries for NLBs that already are ingesting logs to CloudWatch Logs

**CloudTrail Logs using service-linked channel**  
When enabling CloudTrail logs using the SLC path:  
+ Uses managed CloudWatch log groups aws/cloudtrail/<event-types>
+ Existing customer-created CloudTrail Trail forwarding configurations are preserved
+ CloudWatch Enablement Rules only uses service-linked channel to ingest logs
+ Events use the retention period configured for the log group
+ For CloudTrail events, as part of the enablement wizard, you can choose at least one event type to ingest to CloudWatch.
+ If events are delivered with delay (indicated by addendum reason DELIVERY\_DELAY) and you previously configured a shorter retention period, delayed events might only be available for the duration of the shorter retention period.
To configure CloudTrail logs across multiple Regions, use the **Target regions** selector when creating your enablement rule. This replicates the rule to your selected Regions automatically from the home Region.

**Amazon Amazon EC2 Detailed Metrics**  
When enabling detailed monitoring:  
+ Instance state changes may affect metric collection

**AWS Security Hub**  
When enabling Security Hub logging:  
+ Uses managed CloudWatch log group pattern aws/securityhub\_cspm/findings
+ CloudWatch does not enable log deliveries for Security Hub that already are ingesting logs to managed CloudWatch Logs

**Amazon Bedrock AgentCore**  
+ Supports only account-level rules (`CreateTelemetryRule`).
+ Enable both logs and traces emitted from all available Bedrock AgentCore primitives such as Runtime, Browser Tools, Code Interpreter Tools, and so on. Follow the Telemetry Configure console experience for creating a logs delivery rule then followed by creating a traces delivery rule.
+ When creating a trace delivery rule, Transaction Search will be enabled and additional permission policy will be created to allow for CloudWatch X-Ray to send correlated trace to managed log group in your account. In addition, X-Ray resource policy will be created to allow for current and new Bedrock AgentCore primitives to deliver traces to your account.

**Amazon Bedrock AgentCore Gateway**  
When enabling Bedrock AgentCore Gateway logging:  
+ Supports only account-level rules (`CreateTelemetryRule`)
+ Uses default CloudWatch log group pattern /aws/bedrock/agentcore if none specified
+ CloudWatch does not enable log deliveries for Bedrock AgentCore Gateway that already are ingesting logs to CloudWatch Logs

**Amazon Bedrock AgentCore Memory**  
When enabling Bedrock AgentCore Memory logging:  
+ Supports only account-level rules (`CreateTelemetryRule`)
+ Uses default CloudWatch log group pattern /aws/bedrock/agentcore if none specified
+ CloudWatch does not enable log deliveries for Bedrock AgentCore Memory that already are ingesting logs to CloudWatch Logs

**Amazon CloudFront Distribution**  
When enabling CloudFront Distribution logging:  
+ CloudWatch does not enable log deliveries for CloudFront distributions that already are ingesting logs to CloudWatch Logs

**Amazon S3 Server Access Logs**  
S3 server access logging has the following constraints:  
+ Supports the LOGS telemetry type with log type `S3_SERVER_ACCESS_LOGS` only.
+ Supports only CloudWatch Logs as the destination type.
+ Supports only tag-based selection criteria to target specific S3 buckets.

**Amazon MSK Cluster Metrics**  
When enabling MSK Cluster metrics:  
+ Only supports METRICS telemetry type
+ You can configure enhanced monitoring levels (PER\_BROKER, PER\_TOPIC\_PER\_BROKER, and so on) to control the granularity of metrics collected
+ Rules with different enhanced monitoring levels can coexist for the same MSK cluster

**OpenTelemetry Enrichment Metrics**  
When enabling OpenTelemetry Enrichment metrics:  
+ Only supports METRICS telemetry type
+ This is an account-level enablement with no user-configurable destination
+ Resource-level selection criteria is not supported

**Amazon Bedrock AgentCore Workload Identity**  
When enabling Bedrock AgentCore Workload Identity logging:  
+ Supports only account-level rules (`CreateTelemetryRule`)
+ Uses default CloudWatch log group pattern /aws/bedrock/agentcore if none specified
+ CloudWatch does not enable log deliveries for Bedrock AgentCore Workload Identity that already are ingesting logs to CloudWatch Logs

**Elastic Load Balancing Application Load Balancer Logs**  
When enabling Application Load Balancer logging:  
+ Supports the LOGS telemetry type with log types `ALB_ACCESS_LOGS`, `ALB_CONNECTION_LOGS`, and `ALB_HEALTH_CHECK_LOGS`.
+ Supports only CloudWatch Logs as the destination type.
+ CloudWatch does not enable log deliveries for Application Load Balancers that already are ingesting the specified log types to CloudWatch Logs

**Amazon Bedrock Knowledge Base**  
When enabling Bedrock Knowledge Base telemetry:  
+ Supports only account-level rules (`CreateTelemetryRule`).
+ Supports the LOGS telemetry type with log type `APPLICATION_LOGS`.
+ Supports the TRACES telemetry type.
+ For LOGS, supports only CloudWatch Logs as the destination type.
+ CloudWatch does not enable log deliveries for Bedrock Knowledge Bases that already are ingesting the specified log types to CloudWatch Logs

**Amazon Bedrock AgentCore Payment Manager**  
When enabling Bedrock AgentCore Payment Manager telemetry:  
+ Supports only account-level rules (`CreateTelemetryRule`).
+ Supports the LOGS telemetry type with log type `APPLICATION_LOGS`. Payment Manager does not support `USAGE_LOGS`.
+ Supports the TRACES telemetry type.
+ For LOGS, supports only CloudWatch Logs as the destination type.
+ CloudWatch does not enable log deliveries for payment managers that already are ingesting the specified log types to CloudWatch Logs

**AWS X-Ray Transaction Search**  
When enabling Transaction Search:  
+ Supports the TRACES telemetry type on the `AWS::XRay::TransactionSearchConfig` resource type. This resource type is the mechanism that enables Transaction Search, so telemetry source types do not apply and the rule ignores any that you specify. For more information, see [Transaction Search](CloudWatch-Transaction-Search.md).
+ Transaction Search is an account-wide setting. Enabling it switches all span ingestion for the account through X-Ray into CloudWatch Logs, which changes how that span data is billed.
+ Does not support a destination configuration. Transaction Search always sends spans to the service-managed `aws/spans` log group.
+ CloudWatch creates the `aws/spans` and `/aws/application-signals/data` log groups if they do not already exist, and attaches a resource policy to each one that allows X-Ray to call `logs:PutLogEvents` on it.
+ If either log group already exists and CloudWatch telemetry rules did not create it, CloudWatch does not modify the log group or its resource policy.
+ CloudWatch does not change your span indexing configuration. Transaction Search uses whatever indexing rate the account already has.
+ CloudWatch does not change accounts that already have Transaction Search enabled.
+ You can create only one Transaction Search rule per scope. An account-level rule and an organization-level rule are tracked separately, so both can exist at the same time and both act on the same account-wide setting.
+ Deleting the rule does not turn Transaction Search off, and does not delete the log groups or their resource policies. To turn Transaction Search off, set the X-Ray trace segment destination back to X-Ray yourself.

**AWS Network Firewall Logs**  
When enabling AWS Network Firewall logging:  
+ Supports the LOGS telemetry type on the `AWS::NetworkFirewall::Firewall` resource type, with log types `FLOW_LOGS`, `ALERT_LOGS`, and `TLS_LOGS`. If you do not specify log types, the rule enables `FLOW_LOGS` and `ALERT_LOGS`. `TLS_LOGS` requires TLS inspection on the firewall.
+ Supports only CloudWatch Logs as the destination type. Uses default CloudWatch log group pattern /aws/network-firewall/<firewall-name> if none specified.
+ CloudWatch does not change log types that already have a logging destination, such as Amazon S3, Firehose, or CloudWatch Logs. The rule adds only the missing log types.
+ If a log group with the destination name already exists and CloudWatch telemetry rules did not create it, CloudWatch does not modify the log group or enable logging for that firewall.
+ Deleting the rule does not remove the logging configuration from your firewalls. Log delivery and the associated charges continue until you remove the logging destinations from each firewall.

**AWS Config Configuration Item Logs**  
The following apply when you enable AWS Config configuration item logs.  
+ This data source supports the LOGS telemetry type on the `AWS::Config::ConfigurationRecorder` resource type, with log type `AWS_CONFIG_CONFIGURATION_ITEM_LOGS`.
+ This data source applies only to customer managed configuration recorders. CloudWatch does not modify service-linked configuration recorders, including the recorders that CloudWatch telemetry configuration creates.
+ This data source supports account-level and organization-level telemetry rules. It does not support selection criteria.
+ This data source supports only CloudWatch Logs as the destination type. If you don't specify a log group, CloudWatch uses the default log group /aws/config/configuration-recorder/, so all configuration recorders in the account and Region deliver to the same log group. To use one log group for each configuration recorder, specify a destination pattern such as /aws/config/configuration-recorder/<resourceId>, which resolves to the recorder name. The CloudWatch console suggests this pattern.
+ CloudWatch delivers the logs through a CloudWatch Logs vended log delivery for each configuration recorder. CloudWatch does not create a delivery for configuration recorders that already deliver configuration item logs to a destination.
+ If you delete a log delivery that a telemetry rule created, CloudWatch typically restores it within 6 hours.
+ Deleting the telemetry rule does not remove the log deliveries from your configuration recorders. Log delivery and the associated charges continue until you delete the deliveries.

**CloudWatch Omni Events**  
When enabling CloudWatch Omni Events:  
+ Supports the LOGS telemetry type on the `AWS::CloudWatchOmni` resource type. CloudWatch rejects a rule that specifies any other telemetry type.
+ Does not support a destination configuration. CloudWatch rejects a rule that specifies one, because CloudWatch Omni Events always sends events to the service-managed `aws/cloudwatch-omni/events` log group.
+ CloudWatch creates the `aws/cloudwatch-omni/events` log group if it does not already exist, with a retention period of 30 days. CloudWatch also attaches a resource policy that allows only the CloudWatch managed rule to deliver events to the log group. Deliveries from rules that you own are denied.
+ CloudWatch creates a managed Amazon EventBridge rule named `aws-events-managed-omni-rule` in your account. The rule matches a curated set of events and sends them to the log group.
+ If a rule with the name `aws-events-managed-omni-rule` already exists and CloudWatch telemetry rules did not create it, CloudWatch replaces it with the managed rule while your telemetry rule is enabled.
+ If you delete or change the managed rule, the log group, or the log group resource policy, CloudWatch restores it the next time it evaluates your telemetry rule.
+ You can create only one CloudWatch Omni Events rule per scope.
+ Deleting the telemetry rule removes the managed Amazon EventBridge rule and its target, so CloudWatch stops sending new events. It does not delete the log group, so you keep the events that CloudWatch already captured. If you recreated a rule named `aws-events-managed-omni-rule` yourself, deleting the telemetry rule does not remove it.