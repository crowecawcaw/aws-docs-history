

# Considerations for EMR Serverless Trusted-Identity-Propagation integration

Consider the following when you use IAM Identity Center Trusted-Identity-Propagation with EMR Serverless application:
+ Trusted Identity Propagation through Identity Center is supported on Amazon EMR 7.8.0 and higher, and only with Apache Spark.
+ Trusted Identity Propagation can be used for [interactive workloads with EMR Serverless through an Apache Livy endpoint](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/interactive-workloads-livy-endpoints.html) or an [interactive Spark Connect session](spark-connect.md). Interactive workloads through EMR Studio don't support Trusted Identity Propagation
+ This version of trusted identity propagation doesn't support batch jobs or streaming jobs. To propagate identity to batch jobs, use simplified trusted identity propagation. For more information, see [Supported workloads, releases, and entry points](emr-serverless-tip-simplified.md#emr-serverless-tip-simplified-support). Streaming jobs don't support trusted identity propagation in either version.
+ Fine-grained access controls using AWS Lake Formation that use Trusted Identity Propagation are available for [interactive workloads with EMR Serverless through an Apache Livy endpoint](interactive-workloads-livy-endpoints.html) or an [interactive Spark Connect session](spark-connect.md). For fine-grained access control with batch jobs, use simplified trusted identity propagation. For more information, see [Supported workloads, releases, and entry points](emr-serverless-tip-simplified.md#emr-serverless-tip-simplified-support).
+ Trusted Identity Propagation with Amazon EMR is supported in the following AWS Regions:
  + af-south-1 – Africa (Cape Town)
  + ap-east-1 – Asia Pacific (Hong Kong)
  + ap-northeast-1 – Asia Pacific (Tokyo)
  + ap-northeast-2 – Asia Pacific (Seoul)
  + ap-northeast-3 – Asia Pacific (Osaka)
  + ap-south-1 – Asia Pacific (Mumbai)
  + ap-southeast-1 – Asia Pacific (Singapore)
  + ap-southeast-2 – Asia Pacific (Sydney)
  + ap-southeast-3 – Asia Pacific (Jakarta)
  + ca-central-1 – Canada (Central)
  + ca-west-1 – Canada (Calgary)
  + eu-central-1 – Europe (Frankfurt)
  + eu-north-1 – Europe (Stockholm)
  + eu-south-1 – Europe (Milan)
  + eu-south-2 – Europe (Spain)
  + eu-west-1 – Europe (Ireland)
  + eu-west-2 – Europe (London)
  + eu-west-3 – Europe (Paris)
  + me-central-1 – Middle East (UAE)
  + me-south-1 – Middle East (Bahrain)
  + sa-east-1 – South America (São Paulo)
  + us-east-1 – US East (N. Virginia)
  + us-east-2 – US East (Ohio)
  + us-west-1 – US West (N. California)
  + us-west-2 – US West (Oregon)