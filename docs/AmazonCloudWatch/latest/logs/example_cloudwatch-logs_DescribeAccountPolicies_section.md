

# Use `DescribeAccountPolicies` with an AWS SDK

The following code example shows how to use `DescribeAccountPolicies`.

Action examples are code excerpts from larger programs and must be run in context. You can see this action in context in the following code example: 
+  [Account-level retention and Essentials log class scenario](example_cloudwatch-logs_Scenario_AccountRetention_section.md) 

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/cloudwatch-logs/scenarios/account_retention_essentials_log_class#code-examples). 

```python
    def describe_account_policies(
        self,
        policy_type: str,
        policy_name: Optional[str] = None,
    ) -> list[dict[str, Any]]:
        """
        Returns a list of account policies filtered by policy type.

        :param policy_type: The type of policy to retrieve.
        :param policy_name: Optional filter to only the policy with this name.
        :return: A list of account policy dictionaries.
        :raises ClientError: If the API call fails.
        """
        try:
            params = dict()
            params["policyType"] = policy_type
            if policy_name is not None:
                params["policyName"] = policy_name
            response = self.client.describe_account_policies(**params)
            policies = response.get("accountPolicies", list())
            logger.info(
                "Described %d account policies of type '%s'.",
                len(policies),
                policy_type,
            )
            return policies
        except ClientError as error:
            if error.response["Error"]["Code"] == "ResourceNotFoundException":
                logger.error(
                    "Account policy '%s' not found.", policy_name or policy_type
                )
            else:
                logger.error("Failed to describe account policies: %s", error)
            raise
```
+  For API details, see [DescribeAccountPolicies](https://docs.aws.amazon.com/goto/boto3/logs-2014-03-28/DescribeAccountPolicies) in *AWS SDK for Python (Boto3) API Reference*. 

------

For a complete list of AWS SDK developer guides and code examples, see [Using CloudWatch Logs with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.