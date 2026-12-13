

# Use `PutAccountPolicy` with an AWS SDK

The following code example shows how to use `PutAccountPolicy`.

Action examples are code excerpts from larger programs and must be run in context. You can see this action in context in the following code example: 
+  [Account-level retention and Essentials log class scenario](example_cloudwatch-logs_Scenario_AccountRetention_section.md) 

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/cloudwatch-logs/scenarios/account_retention_essentials_log_class#code-examples). 

```python
    def put_account_policy(
        self,
        policy_name: str,
        policy_document: str,
        policy_type: str,
        selection_criteria: Optional[str] = None,
        dry_run: bool = False,
    ) -> dict[str, Any]:
        """
        Creates or updates an account-level policy.

        :param policy_name: The name of the policy.
        :param policy_document: Policy configuration as a JSON string.
        :param policy_type: The type of policy (e.g., RETENTION_POLICY).
        :param selection_criteria: Limits the policy to a subset of log groups.
        :param dry_run: When True, previews impact without creating the policy.
        :return: The response from PutAccountPolicy.
        :raises ClientError: If the API call fails.
        """
        try:
            params = dict()
            params["policyName"] = policy_name
            params["policyDocument"] = policy_document
            params["policyType"] = policy_type
            if selection_criteria is not None:
                params["selectionCriteria"] = selection_criteria
            params["dryRun"] = dry_run
            response = self.client.put_account_policy(**params)
            if dry_run:
                logger.info("Dry run completed for account policy '%s'.", policy_name)
            else:
                logger.info("Created account policy '%s'.", policy_name)
            return response
        except ClientError as error:
            if error.response["Error"]["Code"] == "InvalidParameterException":
                logger.error("Invalid parameters for PutAccountPolicy: %s", error)
            else:
                logger.error(
                    "Failed to put account policy '%s': %s", policy_name, error
                )
            raise
```
+  For API details, see [PutAccountPolicy](https://docs.aws.amazon.com/goto/boto3/logs-2014-03-28/PutAccountPolicy) in *AWS SDK for Python (Boto3) API Reference*. 

------

For a complete list of AWS SDK developer guides and code examples, see [Using CloudWatch Logs with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.