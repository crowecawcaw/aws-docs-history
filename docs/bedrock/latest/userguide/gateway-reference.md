

# Reference

IAM permissions determine who can call a gateway operation. The gateway policy defines how the gateway handles inference, and service quotas limit the resources you can create. For example, a policy can validate successfully while a caller still lacks permission to invoke the model it serves.

Which resources need an IAM grant?  
For an IAM caller, listing models requires `bedrock:ListGatewayModels` on the gateway. For inference through a Amazon Bedrock provider, grant `bedrock:InvokeModel` on the gateway, the inference profile, and the foundation model. OpenAI Responses also requires this action on the default project. Use the [data plane actions table](gateway-iam.md#gateway-iam-data-plane) to check the resources for the API your client calls.

Why did policy validation flag a field?  
Use the location in the dry-run finding to look up the field in the [policy reference](gateway-policy-reference.md). Check both its type and any required companion fields. For example, a `CUSTOM_JWT` authorizer requires `allowed_audience`, `allowed_clients`, or both. Add `allowed_scopes` to further restrict which tokens it accepts.

How does a third-party model count toward a spending limit?  
Publish a rate card in the gateway's Region and reference it from the model's provider entry. The gateway uses those rates to count usage against the limit. The provider bills you directly. See [Manage third-party rate cards](gateway-routing-rate-cards.md).

Why did creating a policy version exceed a quota?  
A gateway retains up to 1,000 policy versions, including versions in `FAILED` state. Dry runs do not consume a version. Check the [gateway and policy version quotas](gateway-quotas.md#gateway-quotas-gateways) before removing versions you no longer need.

**Topics**
+ [Identity and access management for gateways](gateway-iam.md)
+ [Gateway policy reference](gateway-policy-reference.md)
+ [Manage third-party rate cards](gateway-routing-rate-cards.md)
+ [Quotas for Amazon Bedrock Gateway](gateway-quotas.md)