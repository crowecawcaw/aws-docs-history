

# AWS Assurance data events in CloudTrail

Data events provide information about the resource operations performed on or in a resource. These are also known as data plane operations. AWS Assurance does not log data events by default. To record AWS Assurance data events, you must configure advanced event selectors on your trail or event data store, and add the AWS Assurance data event type. Additional charges apply for data events. For more information, see [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html) in the *AWS CloudTrail User Guide*.

To log AWS Assurance data events, add the `AWS::Assurance::Environment` resource type to your advanced event selectors. The following table shows the data event type and the corresponding `resources.type` value.


| Data event type (console) |  `resources.type` value | 
| --- | --- | 
| AWS Assurance environment |  `AWS::Assurance::Environment`  | 

AWS Assurance records data events for operations on the following categories of resources:
+ Annotations
+ Comments
+ Tasks
+ Assessments
+ Evidence
+ Chat
+ Resource discovery results

For the full list of AWS Assurance API operations, see the [AWS Assurance API Reference](https://docs.aws.amazon.com/assurance/latest/APIReference/).

Data events reference the `AWS::Assurance::Environment` resource type. The resource ARN uses the following format, where {{region}} is the AWS Region, {{account-id}} is your AWS account ID, and {{environment-id}} is the environment identifier:

 `arn:aws:assurance:region:account-id:environment/environment-id` 

For example, `arn:aws:assurance:us-east-1:111122223333:environment/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111`.