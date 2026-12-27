

# Add policies to the Policy Engine

You can create one or more policies in your policy engine to control how agents interact with your enterprise tools and data through Amazon Bedrock AgentCore Gateway. Use the policy engine ID from the previous step.

The validation mode controls how findings are handled. Schema checks always run regardless of the validation mode. `FAIL_ON_ANY_FINDINGS` runs both schema checks and semantic validation, rejecting the policy if either produces findings. `IGNORE_ALL_FINDINGS` runs only schema checks, and policies are accepted as long as they pass. For more information about validation and the types of findings, see [Validate and test policies](policy-validate-policies.md).

Validation resolves the actions in your statement against the gateways associated with the policy engine, so the principal that calls `CreatePolicy` or `UpdatePolicy` needs `bedrock-agentcore:InvokeGateway` on each of those gateway ARNs. Without it, the policy transitions to `CREATE_FAILED` with `Insufficient permissions to call gateway with ID <gateway-id>`. For more information, see [Insufficient permissions to call gateway on CreatePolicy](policy-permissions.md#policy-permissions-error-create-policy-invoke).

**Note**  
Where the gateway gets those actions depends on each target’s listing mode. For targets in DEFAULT listing mode, the gateway uses the capabilities it stored during synchronization. For targets in DYNAMIC listing mode, the gateway attempts to retrieve them directly from the MCP server. For more information, see [MCP servers targets](gateway-target-MCPservers.md).

**Warning**  
If the new policy is a temporal policy, adding it invalidates the engine’s active temporal policy sessions. In-flight sessions return an HTTP 409 `ConflictException` and must be restarted. For more information, see [Session invalidation](policy-temporal.md#policy-temporal-session-invalidation).

Select one of the following methods:

**Example**  

------
#### [  AWS CLI ]

1. Run the following code in a terminal to create a policy using the AWS CLI:

   ```bash
   aws bedrock-agentcore-control create-policy \
     --policy-engine-id my-policy-engine-id \
     --name my_policy \
     --validation-mode FAIL_ON_ANY_FINDINGS \
     --description "My Policy" \
     --definition '{
       "cedar": {
         "statement": "my-cedar-policy-statement"
       }
     }'
   ```

------
#### [  AWS Python SDK (Boto3) ]

1. The following Python code shows how to create a policy using the AWS Python SDK (Boto3):

   ```python
   import boto3
   
   client = boto3.client('bedrock-agentcore-control')
   
   response = client.create_policy(
       policyEngineId='my-policy-engine-id',
       name='my_policy',
       validationMode='FAIL_ON_ANY_FINDINGS',
       description='My Policy',
       definition={
           'cedar': {
               'statement': 'my-cedar-policy-statement'
           }
       }
   )
   print(f"Policy ID: {response['policyId']}")
   ```

------