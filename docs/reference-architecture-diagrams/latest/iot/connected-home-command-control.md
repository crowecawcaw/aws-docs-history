

# Connected home command and control on AWS

Publication date: **March 24, 2021 ([Diagram history](diagram-history.md))**

This reference architecture diagram shows how to integrate Alexa with your connected home devices by using AWS.

## Connected home command and control diagram
<a name="command-control-diagram"></a>

![Alexa command and notification flow through API Gateway, Lambda, AWS IoT Core, and Kinesis Data Streams.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/iot/images/connected-home-command-control.png)


1. An Alexa-enabled device, such as an Amazon Echo, creates an Alexa invocation.

1. The Alexa skill uses [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) as its backend logic. [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) validates authorization and access control for the Alexa skill before routing data to the correct skill handler.

1. [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) holds user authorization data that associates your users with their skill and devices while API Gateway verifies whether to accept the request.

1. With [AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html), you can connect devices to the cloud. AWS IoT Core sends and receives updates based on Alexa invocations.

1. Each Alexa invocation triggers an AWS IoT rule, which evaluates each invocation and routes the message to other AWS services.

1. Each Alexa invocation triggers a message to the [AWS IoT Device Shadow service](https://docs.aws.amazon.com/iot/latest/developerguide/iot-device-shadows.html). The Device Shadow service then sends the device a message with the settings that it must change to match the Alexa request.

1. AWS IoT Core securely sends IoT data to the devices that need to take action based on the Alexa command.

1. In addition to commands, Alexa can receive device data updates that happen locally. Your devices can send data to AWS IoT Core by using the [AWS IoT Device SDK](https://docs.aws.amazon.com/iot/latest/developerguide/iot-sdks.html), [AWS IoT Greengrass](https://docs.aws.amazon.com/greengrass/v2/developerguide/what-is-iot-greengrass.html), or [FreeRTOS](https://docs.aws.amazon.com/freertos/latest/userguide/what-is-freertos.html).

1. The devices send messages to AWS IoT Core, which uses an AWS IoT rule to write data to [Amazon Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/introduction.html).

1. Kinesis Data Streams delivers real-time data. [Amazon Managed Service for Apache Flink](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html), Apache Spark on [Amazon EMR](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html), [Amazon Elastic Compute Cloud (Amazon EC2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html), Lambda, and other services read the data for processing.

1. The Lambda function invokes the proactive notifications interface for the Alexa Voice Service. The notification gives you a visual or audio indication that new content is available from an Alexa domain or an enabled Alexa skill.

## Further reading
<a name="command-control-further-reading"></a>

For additional information, see the following resources:
+ [AWS Architecture Icons](https://aws.amazon.com/architecture/icons)
+ [AWS Architecture Center](https://aws.amazon.com/architecture)
+ [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected)
+ [AWS IoT](https://aws.amazon.com/iot/)