

# Managing delegations as a service provider

As a service provider administrator, you use AWS IAM Cross Organization Delegation and Access (IAM CODA) to set up the service offering and send delegation requests to customers. After a customer accepts a request, you control which of your operators can use the customer-approved access.

To set up your service offering and send your first delegation request, complete the following tasks in order:

1. Complete the prerequisites. For instructions, see [Prerequisites for service providers](provider-prerequisites.md).

1. Define how your operators are identified in customer accounts. For instructions, see [Managing the session context mapping](provider-session-context-mapping.md).

1. Create an access group for the capability grants that you receive. For instructions, see [Managing access groups](provider-access-groups.md).

1. Create the capabilities that you offer, unless you offer only AWS managed capabilities. For instructions, see [Managing capabilities](provider-capabilities.md).

1. Bundle the capabilities into a package. For instructions, see [Managing packages](provider-packages.md).

1. Send a delegation request to the customer. For instructions, see [Create a delegation request](provider-delegation-request.md).

After you create a delegation request, you can do the following:
+ Cancel the request before the customer responds. For instructions, see [Cancel a delegation request](provider-cancel-request.md).
+ Limit which operators can use the capability grants. For instructions, see [Managing access groups](provider-access-groups.md).
+ Extend the delegation before its end date. For instructions, see [Propose a delegation renewal](provider-propose-renewal.md).
+ End the delegation. For instructions, see [Revoke a delegation as a service provider](provider-revoke.md).
+ Find and name the customer accounts that you work in. For instructions, see [Managing linked accounts](provider-linked-accounts.md).

For information about how your operators get access to customer accounts, see [Accessing customer accounts](operator-accessing-accounts.md).

**Topics**
+ [Prerequisites for service providers](provider-prerequisites.md)
+ [Managing the session context mapping](provider-session-context-mapping.md)
+ [Managing access groups](provider-access-groups.md)
+ [Managing capabilities](provider-capabilities.md)
+ [Managing packages](provider-packages.md)
+ [Create a delegation request](provider-delegation-request.md)
+ [Cancel a delegation request](provider-cancel-request.md)
+ [Propose a delegation renewal](provider-propose-renewal.md)
+ [Revoke a delegation as a service provider](provider-revoke.md)
+ [Managing linked accounts](provider-linked-accounts.md)
+ [Tagging IAM CODA resources as a service provider](provider-tagging.md)
+ [Troubleshooting for service provider administrators](provider-troubleshooting.md)