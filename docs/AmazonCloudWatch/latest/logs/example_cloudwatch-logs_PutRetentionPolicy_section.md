

# Use `PutRetentionPolicy` with an AWS SDK or CLI

The following code examples show how to use `PutRetentionPolicy`.

Action examples are code excerpts from larger programs and must be run in context. You can see this action in context in the following code example: 
+  [Account-level retention and Essentials log class scenario](example_cloudwatch-logs_Scenario_AccountRetention_section.md) 

------
#### [ CLI ]

**AWS CLI**  
**To set the retention policy of a log group**  
The following `put-retention-policy` example adds a 5 day retention policy to a log group named `my-logs`.  

```
aws logs put-retention-policy \
    --log-group-name {{my-logs}} \
    --retention-in-days {{5}}
```
This command produces no output.  
For more information, see [Working with log groups and log streams](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html) in the *Amazon CloudWatch Logs User Guide*.  
+  For API details, see [PutRetentionPolicy](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/logs/put-retention-policy.html) in *AWS CLI Command Reference*. 

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/cloudwatch-logs/scenarios/account_retention_essentials_log_class#code-examples). 

```python
    def put_retention_policy(
        self,
        log_group_name: str,
        retention_in_days: int,
    ) -> None:
        """
        Sets the retention period for a specific log group.

        :param log_group_name: The name of the log group.
        :param retention_in_days: Number of days to retain log events.
        :raises ClientError: If the API call fails.
        """
        try:
            self.client.put_retention_policy(
                logGroupName=log_group_name,
                retentionInDays=retention_in_days,
            )
            logger.info(
                "Set retention policy on '%s' to %d days.",
                log_group_name,
                retention_in_days,
            )
        except ClientError as error:
            if error.response["Error"]["Code"] == "ResourceNotFoundException":
                logger.error(
                    "Log group '%s' not found. Cannot set retention policy.",
                    log_group_name,
                )
            else:
                logger.error(
                    "Failed to set retention policy on '%s': %s",
                    log_group_name,
                    error,
                )
            raise
```
+  For API details, see [PutRetentionPolicy](https://docs.aws.amazon.com/goto/boto3/logs-2014-03-28/PutRetentionPolicy) in *AWS SDK for Python (Boto3) API Reference*. 

------

For a complete list of AWS SDK developer guides and code examples, see [Using CloudWatch Logs with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.