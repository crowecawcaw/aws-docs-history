

# Monitoring AWS Context

Monitoring is an important part of maintaining the reliability, availability, and performance of AWS Context and your other AWS solutions. Use the following tools to watch AWS Context, report when something is wrong, and take automatic action when appropriate:
+  *Amazon CloudWatch* monitors your AWS resources and the applications you run on AWS in near real time. You can collect and track metrics, build customized dashboards, and set alarms that notify you or take an action when a metric crosses a threshold that you specify. For more information, see the [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/).
+  *Amazon CloudWatch Logs* lets you monitor, store, and access log files from AWS services and other sources. CloudWatch Logs can monitor the information in your log files and notify you when a threshold is met, and it can archive log data in durable storage. For more information, see the [Amazon CloudWatch Logs User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/).
+  *Amazon EventBridge* can automate your AWS services and respond automatically to system events, such as resource changes. Events from AWS services are delivered to EventBridge in near real time. You write rules to indicate which events are of interest and which automated action to take when an event matches a rule. For more information, see the [Amazon EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/).
+  * AWS CloudTrail* captures API calls and related events made by or on behalf of your AWS account and delivers the log files to an Amazon S3 bucket that you specify. You can identify which users and accounts called AWS, the source IP address the calls were made from, and when the calls occurred. For more information, see the [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/).

When you monitor AWS Context, focus on three questions:
+  *Is ingestion healthy?* Are your connections syncing, and are ingestion events failing or falling behind?
+  *Is the build making progress?* Is the consolidated graph growing, and how large is the backlog of curation proposals waiting for review?
+  *Is retrieval serving your agents?* What are the latency and error rates of the retrieval and search operations your agents call?

**Topics**
+ [Monitoring AWS Context with traces](monitoring-traces.md)
+ [CloudTrail logs](monitoring-cloudtrail.md)
+ [Ingestion and build dashboards](monitoring-dashboards.md)
+ [Logging AWS Context API calls using AWS CloudTrail](logging-using-cloudtrail.md)