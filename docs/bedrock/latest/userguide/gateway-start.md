

# Get started

To try a gateway, choose one application and one model you already have permission to invoke. You'll create the gateway in a Region where your account has preview access, activate a policy that serves the model, and send a prompt through the gateway. You can test it with one client while your other applications continue to call Amazon Bedrock directly.


**Choose a first request**  

| Goal | What you need | What you'll try | 
| --- | --- | --- | 
| [Deploy with CloudFormation](gateway-cloudformation-quickstart.md) | Stack deployment permissions in us-east-1, model access, and a short-term Amazon Bedrock API key. | Deploy the sample stack with the AWS CLI. Read its connection output, send a prompt, and verify the gateway ARN. | 
| [Deploy with Terraform](gateway-terraform-quickstart.md) | The same stack permissions and model access, a short-term Amazon Bedrock API key, and an AWS provider configured for your project. | Apply the module, send a prompt using the Terraform output, and remove the deployment from your project when you finish. | 
| Try a spending limit with the [API tutorial](gateway-getting-started.md) | IAM credentials for signed requests, permission to create a gateway and policy version, and access to the example Claude Haiku 4.5 inference profile. | Set a $10 daily limit per role session, send a Messages request, and inspect the limit headers. The tutorial also lets you simulate an exhausted balance. | 

A newly created gateway can show `ACTIVE` before it has a policy. If you're using the API, check `activePolicyVersion` in `GetGateway` before sending the prompt. On a successful inference response, compare `x-amzn-gateway-arn` with the ARN you created to confirm which gateway handled the request.

**Topics**
+ [Deploy a Bedrock gateway with CloudFormation](gateway-cloudformation-quickstart.md)
+ [Deploy a Bedrock gateway with Terraform](gateway-terraform-quickstart.md)
+ [Getting started with Amazon Bedrock Gateway](gateway-getting-started.md)