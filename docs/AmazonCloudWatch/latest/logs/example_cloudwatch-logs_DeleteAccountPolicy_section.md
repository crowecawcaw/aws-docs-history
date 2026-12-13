

# Use `DeleteAccountPolicy` with an AWS SDK

The following code example shows how to use `DeleteAccountPolicy`.

Action examples are code excerpts from larger programs and must be run in context. You can see this action in context in the following code example: 
+  [Account-level retention and Essentials log class scenario](example_cloudwatch-logs_Scenario_AccountRetention_section.md) 

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/cloudwatch-logs/scenarios/account_retention_essentials_log_class#code-examples). 

```python
    def delete_account_policy(
        self,
        policy_name: str,
        policy_type: str,
        dry_run: bool = False,
    ) -> dict[str, Any]:
        """
        Deletes an account-level policy or previews the impact of deletion.

        :param policy_name: The name of the policy to delete.
        :param policy_type: The type of policy to delete.
        :param dry_run: When True, previews impact without deleting.
        :return: The response from DeleteAccountPolicy.
        :raises ClientError: If the API call fails.
        """
        try:
            params = dict()
            params["policyName"] = policy_name
            params["policyType"] = policy_type
            params["dryRun"] = dry_run
            response = self.client.delete_account_policy(**params)
            if dry_run:
                logger.info(
                    "Dry run completed for deleting account policy '%s'.",
                    policy_name,
                )
            else:
                logger.info("Deleted account policy '%s'.", policy_name)
            return response
        except ClientError as error:
            if error.response["Error"]["Code"] == "ResourceNotFoundException":
                logger.error(
                    "Account policy '%s' not found. It may have already been deleted.",
                    policy_name,
                )
            else:
                logger.error(
                    "Failed to delete account policy '%s': %s",
                    policy_name,
                    error,
                )
            raise
```
+  For API details, see [DeleteAccountPolicy](https://docs.aws.amazon.com/goto/boto3/logs-2014-03-28/DeleteAccountPolicy) in *AWS SDK for Python (Boto3) API Reference*. 

------

For a complete list of AWS SDK developer guides and code examples, see [Using CloudWatch Logs with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.