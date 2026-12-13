

# Use `PutLogEvents` with an AWS SDK or CLI

The following code examples show how to use `PutLogEvents`.

Action examples are code excerpts from larger programs and must be run in context. You can see this action in context in the following code example: 
+  [Account-level retention and Essentials log class scenario](example_cloudwatch-logs_Scenario_AccountRetention_section.md) 

------
#### [ CLI ]

**AWS CLI**  
**To put log events into a log stream**  
The following `put-log-events` example puts log events to a log stream named `20150601` in the log group `my-logs`. The command reads a JSON array of events from a file named `events` in the current directory.  

```
aws logs put-log-events \
    --log-group-name {{my-logs}} \
    --log-stream-name {{20150601}} \
    --log-events {{file://events}}
```
Contents of `events`:  

```
[
    {
        "timestamp": 1433190184356,
        "message": "Example Event 1"
    },
    {
        "timestamp": 1433190184358,
        "message": "Example Event 2"
    },
    {
        "timestamp": 1433190184360,
        "message": "Example Event 3"
    }
]
```
Output:  

```
{
    "nextSequenceToken": "49542672486831074009579604567656788214806863282469607346"
}
```
Each subsequent call requires the next sequence token provided by the previous call to be specified with the sequence token option.  

```
aws logs put-log-events \
    --log-group-name {{my-logs}} \
    --log-stream-name {{20150601}} \
    --log-events {{file://events2}} \
    --sequence-token {{"49542672486831074009579604567656788214806863282469607346"}}
```
Contents of `events2`:  

```
[
    {
        "timestamp": 1433190184362,
        "message": "Example Event 4"
    },
    {
        "timestamp": 1433190184364,
        "message": "Example Event 5"
    }
]
```
Output:  

```
{
    "nextSequenceToken": "49542672486831074009579604567900991230369019956308219826"
}
```
For more information, see [Working with log groups and log streams](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html) in the *Amazon CloudWatch Logs User Guide*.  
+  For API details, see [PutLogEvents](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/logs/put-log-events.html) in *AWS CLI Command Reference*. 

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/cloudwatch-logs/scenarios/account_retention_essentials_log_class#code-examples). 

```python
    def put_log_events(
        self,
        log_group_name: str,
        log_stream_name: str,
        messages: list[str],
    ) -> dict[str, Any]:
        """
        Uploads a batch of log events to a specified log stream.

        :param log_group_name: The name of the log group.
        :param log_stream_name: The name of the log stream.
        :param messages: A list of log event messages.
        :return: The response from PutLogEvents.
        :raises ClientError: If the API call fails.
        """
        try:
            timestamp = int(time.time() * 1000)
            log_events = list()
            for i, message in enumerate(messages):
                log_events.append({"timestamp": timestamp + i, "message": message})
            response = self.client.put_log_events(
                logGroupName=log_group_name,
                logStreamName=log_stream_name,
                logEvents=log_events,
            )
            logger.info(
                "Put %d log events into '%s/%s'.",
                len(messages),
                log_group_name,
                log_stream_name,
            )
            return response
        except ClientError as error:
            if error.response["Error"]["Code"] == "InvalidParameterException":
                logger.error("Invalid parameters for PutLogEvents: %s", error)
            else:
                logger.error("Failed to put log events: %s", error)
            raise
```
+  For API details, see [PutLogEvents](https://docs.aws.amazon.com/goto/boto3/logs-2014-03-28/PutLogEvents) in *AWS SDK for Python (Boto3) API Reference*. 

------

For a complete list of AWS SDK developer guides and code examples, see [Using CloudWatch Logs with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.