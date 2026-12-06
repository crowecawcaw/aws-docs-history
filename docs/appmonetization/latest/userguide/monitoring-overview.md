

# Monitoring AWS App Monetization

With AWS App Monetization, you can meter your customers' usage, enforce plan limits, and bill your customers. Monitoring is an important part of maintaining the reliability, availability, and performance of AWS App Monetization and your other AWS solutions. You can use the following tools to monitor your apps and the API calls that you make to AWS App Monetization:
+ *Amazon CloudWatch* receives a metric from AWS App Monetization that reports the number of active subscriptions to each of your apps. You can query the metric, graph it on a dashboard, and set alarms on it. For more information, see [Monitoring AWS App Monetization with Amazon CloudWatch](monitoring-cloudwatch.md) and [Creating an alarm on the metric](monitoring-cloudwatch.md#monitoring-cloudwatch-alarms).
+ *AWS CloudTrail* records the AWS App Monetization API calls that you make with AWS credentials. You can see who made a request, when, from which IP address, and with which parameters. For more information, see [Logging AWS App Monetization API calls using AWS CloudTrail](logging-using-cloudtrail.md).