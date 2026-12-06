

# Java examples for CAs for AWS IAM for agents and workloads

You can use the AWS Private Certificate Authority API to create, replicate, and delete a certificate authority (CA) for AWS IAM for agents and workloads programmatically. The following Java examples cover the lifecycle of such a CA. The first example creates and activates the primary CA. The second replicates it to the Regions where your workloads run. The third deletes the replicas and then the primary CA. For the equivalent AWS CLI procedures, see [Set up a CA for AWS IAM for agents and workloads (AWS CLI)](PcaWorkloadIdentity-get-started.md) and [Tear down a CA for AWS IAM for agents and workloads](PcaWorkloadIdentity-teardown.md).

The examples use the [AWS SDK for Java 2.x](https://aws.amazon.com/sdk-for-java/) and the `software.amazon.awssdk:acmpca` artifact. Each example is a complete program that you can compile and run as is. It takes its inputs as command-line arguments and uses the default credential provider chain. The activation example sets the AWS Region to US East (N. Virginia) (`us-east-1`), because you must create the primary CA in that Region. The other two examples read the Region from the primary CA Amazon Resource Name (ARN).

**Topics**
+ [Create and activate a CA for AWS IAM for agents and workloads](JavaApiWI-ActivateCA.md)
+ [Replicate a CA for AWS IAM for agents and workloads](JavaApiWI-ReplicateCA.md)
+ [Delete a CA for AWS IAM for agents and workloads](JavaApiWI-DeleteCA.md)