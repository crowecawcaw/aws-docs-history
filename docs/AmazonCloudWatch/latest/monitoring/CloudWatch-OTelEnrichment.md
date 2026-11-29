

# AWS vended metrics in OpenTelemetry format

**Tip**  
To learn more about OpenTelemetry on CloudWatch, check out the [Cloud Operations Enablement workshop and event series](https://aws-experience.com/amer/smb/events/series/Cloud-Operations-Enablement) on the AWS Experience website.

You can enable OTel enrichment to make classic vended metrics queryable through PromQL. For the resources and metrics that support this, see [Supported AWS resources and metrics for OpenTelemetry enrichment](CloudWatch-OTelEnrichment-SupportedMetrics.md). After you enable OTel enrichment, metrics that contain a resource identifier dimension (for example, EC2 CPUUtilization with an InstanceId dimension) are converted to OTel data points and become queryable using PromQL.

**Note**  
OTel enrichment applies only to classic vended metrics. These are the metrics that AWS services publish to CloudWatch in the classic namespace and dimension model. For more information, see [CloudWatch Metrics (Classic)](metrics-classic.md). Some AWS services also send vended metrics natively in OTel format to the OTLP endpoint. You don't need OTel enrichment to query those metrics through PromQL.

OTel enrichment has two levels. You choose the level when you start enrichment, and you can change it at any time. The following table describes the two levels.


| Level | What it adds | Cost | 
| --- | --- | --- | 
| **Basic enrichment** | Maps vended metrics to OTel data points with resource attributes (including the resource ARN) and instrumentation scope. Resource tags are not added. | No additional charge. | 
| **Resource tag enrichment** | Everything in basic enrichment, plus the AWS resource tags of each resource as PromQL labels. | Charged as **OTel Vended Metric Enrichment**. The charge applies only to data points that receive one or more resource tag labels. When a metric matches no AWS resource tags, for any reason, CloudWatch passes its data points through at no charge. For more information, see [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/) on the AWS website. | 

In most cases, the enriched metric keeps the original CloudWatch metric name. CloudWatch publishes some metrics under a rewritten name, for example `4XXErrorByMethod` for the API Gateway `4XXError` metric with the `Method` dimension. For each metric's OpenTelemetry name, see [Supported AWS resources and metrics for OpenTelemetry enrichment](CloudWatch-OTelEnrichment-SupportedMetrics.md). The enriched metric preserves the original CloudWatch dimensions as data point attributes, and adds:
+ **Resource attributes** – the resource ARN (`cloud.resource_id`), cloud provider, region, and account ID. Added at both levels.
+ **Instrumentation scope** – identifies the source service and marks the metric as OTel-enriched. Added at both levels.
+ **Resource tags** – any AWS resource tags associated with the resource, queryable as PromQL labels. Added only with resource tag enrichment.

The original classic CloudWatch metric is not modified and remains available through existing CloudWatch APIs.

## Enabling OpenTelemetry enrichment for vended metrics
<a name="CloudWatch-OTelEnrichment-Enable"></a>

Basic enrichment has no prerequisites. Before you start resource tag enrichment, you must [enable resource tags on telemetry](EnableResourceTagsOnTelemetry.md) for your account.

You can enable OTel enrichment for your account in a specific region using the CloudWatch console, AWS CLI, CloudFormation, Terraform, or AWS SDK.

You will need permissions for the following operation: `cloudwatch:StartOTelEnrichment`

The `EnableTagEnrichment` parameter sets the level. Set it to `false` for basic enrichment, or `true` for resource tag enrichment. If you omit it when you start enrichment, CloudWatch uses resource tag enrichment.

**Important**  
Resource tag enrichment is the default, and it's charged. If you want only basic enrichment, explicitly set `EnableTagEnrichment` to `false`.

**To enable OTel enrichment for AWS metrics (CloudWatch Console)**

1. Open the CloudWatch console at [https://console.aws.amazon.com/cloudwatch/](https://console.aws.amazon.com/cloudwatch/).

1. In the navigation pane, choose **CloudWatch**, then choose **Settings**.

1. In the **Enable OTel Enrichment for AWS Metrics** pane, do one of the following:
   + To enable basic enrichment, turn on **Basic enrichment**.
   + To enable resource tag enrichment, turn on **Resource tag enrichment**. If basic enrichment is off, the console turns on both levels. If resource tags on telemetry is not already enabled, the console also enables it.

1. In the confirmation dialog box, confirm your choice.

**AWS CLI**

The following AWS CLI command starts basic enrichment.

```
aws cloudwatch start-otel-enrichment --no-enable-tag-enrichment
```

The following AWS CLI command starts resource tag enrichment.

```
aws cloudwatch start-otel-enrichment --enable-tag-enrichment
```

**CloudFormation**

The following example starts basic enrichment.

```
Resources:
  OTelEnrichmentExample:
    Type: AWS::CloudWatch::OTelEnrichment
    Properties:
      EnableTagEnrichment: false
```

The following example starts resource tag enrichment. Resource tag enrichment requires the `AWS::ObservabilityAdmin::TelemetryEnrichment` resource to be configured first. For more information, see [enable resource tags on telemetry](EnableResourceTagsOnTelemetry.md).

```
Resources:
  TelemetryEnrichmentExample:
    Type: AWS::ObservabilityAdmin::TelemetryEnrichment
  OTelEnrichmentExample:
    Type: AWS::CloudWatch::OTelEnrichment
    DependsOn: TelemetryEnrichmentExample
    Properties:
      EnableTagEnrichment: true
```

If you omit `EnableTagEnrichment` when you create the resource, the default is `true`. If you later remove `EnableTagEnrichment` from the template, the stored level doesn't change.

**Terraform**

**Note**  
The following example starts resource tag enrichment, so the `aws_cloudwatch_otel_enrichment` Terraform resource requires the `aws_observabilityadmin_telemetry_enrichment` resource to be configured first.

```
resource "aws_observabilityadmin_telemetry_enrichment" "example" {
}

resource "aws_cloudwatch_otel_enrichment" "example" {
  depends_on = [aws_observabilityadmin_telemetry_enrichment.example]
}
```

For more information, see [aws\_cloudwatch\_otel\_enrichment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_otel_enrichment) in the Terraform Registry.

To enable across multiple regions, create the same resource in each regional stack or invoke the API in each region of interest.

After enrichment is enabled, you can start querying vended metrics through PromQL. See: [Querying vended AWS metrics with PromQL](CloudWatch-PromQL-Querying.md#CloudWatch-PromQL-Querying-Vended).

### Changing the enrichment level
<a name="CloudWatch-OTelEnrichment-ChangeLevel"></a>

To switch between basic enrichment and resource tag enrichment on an account that is already running enrichment, use `UpdateOTelEnrichment` with `EnableTagEnrichment`. In the console, turn **Resource tag enrichment** on or off. Turning off resource tag enrichment doesn't stop basic enrichment.

To switch from basic enrichment to resource tag enrichment, you must first [enable resource tags on telemetry](EnableResourceTagsOnTelemetry.md) for your account. The console does this for you.

Don't use `StartOTelEnrichment` to change the level. On an account that is already running enrichment, it's a no-op and ignores `EnableTagEnrichment`.

Unlike the filters, `EnableTagEnrichment` is not cleared when you omit it. If an `UpdateOTelEnrichment` request omits `EnableTagEnrichment`, the stored level doesn't change. However, the request still replaces both filter lists, so include the current filters if you want to keep them. For more information, see [Updating filters](CloudWatch-OTelEnrichment-Filtering.md#CloudWatch-OTelEnrichment-Filtering-Update).

The following example switches to basic enrichment and keeps an existing include filter.

```
aws cloudwatch update-otel-enrichment \
    --no-enable-tag-enrichment \
    --include-filters '[{"Namespace": "AWS/EC2"}]'
```

After you switch to basic enrichment, new metric data stops carrying resource tag labels within about six minutes. Data that is already stored keeps its tag labels. PromQL queries, dashboards, and alarms that filter or group by tag labels might stop matching new data.

To check the current level, call `GetOTelEnrichment`. The response includes `EnableTagEnrichment` when enrichment is running.