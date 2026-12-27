

# Key terms

The following terms describe the parties and accounts in AWS IAM Cross Organization Delegation and Access (IAM CODA), what a service provider offers, the delegation, and how operators get access.

## Parties and accounts
<a name="concepts-key-terms-parties"></a>

IAM CODA involves two parties, a service provider and a customer, and the AWS accounts that each one uses.

Service provider  
A managed service provider (MSP), which is a company that delivers capabilities, such as technical support, operations, billing, or security services, in its customers' accounts. This guide refers to MSPs as service providers. The service provider defines the capabilities, bundles them into packages, and offers a package to a customer through a delegation request. In this guide, a service provider administrator is a person who sets up the service offering and manages delegations for the service provider.

Operator  
A principal in the service provider account, such as a support engineer, an operations engineer, or a service, that uses IAM CODA to access customer accounts. Operators authenticate in the service provider account, not in the customer's account.

Customer  
A company that receives capabilities from a service provider in its standalone AWS account or in accounts in its organization in AWS Organizations. The customer reviews each delegation request and decides whether to accept it, and can revoke a delegation that it has accepted.

Service provider account  
The AWS account that the service provider uses to work with IAM CODA. It owns the service provider's capabilities, packages, delegations, capability grants, access groups, and linked accounts.

Target account  
The customer's AWS account that receives a delegation request and accepts it. For a delegation that targets a single account, this is that account. For a delegation that targets an organization or organizational unit (OU) in AWS Organizations, this is the organization's management account.

Customer account  
An AWS account that the customer owns and that a delegation covers. A delegation covers one account, every account in an organization (including the management account), or the member accounts in one or more OUs and in the OUs nested under them (not the management account). The service provider delivers capabilities in the customer accounts that the delegation covers.

## Capabilities and packages
<a name="concepts-key-terms-offering"></a>

A service provider defines what it offers to customers as capabilities, and groups them into packages.

Capability  
A service, function, or operation that the service provider delivers in customer accounts. Except for its tags, a capability can't be changed after it's created.  
A capability has one of two types:  
+ *Delegation and access* (`DELEGATION_AND_ACCESS` in the API) – Provisions an AWS Identity and Access Management (IAM) role in customer accounts. An example is billing read access.
+ *Delegation only* (`DELEGATION_ONLY`) – Records the customer's authorization without provisioning a role. An example is an escalated support service, which needs the customer's authorization but no access to the customer's accounts.
A capability is managed by one of the following:  
+ AWS – *AWS managed capabilities* are defined and owned by AWS.
+ The service provider – *Service provider managed capabilities*, which the console calls *custom capabilities*, are defined and managed by the service provider.

Configuration parameter  
A named value that a service provider defines on a capability and sets in each delegation request. A parameter can be required or optional. With parameters, one capability can be reused across customers with different values.

Package  
A set of capabilities that the service provider offers together. With a package, the service provider can define an offering once and propose it to many customers. Each delegation request includes one package. Except for its tags, a package can't be changed after it's created.

## Delegations
<a name="concepts-key-terms-delegations"></a>

The following terms describe a delegation, from the request to what IAM CODA creates when the customer accepts it. For information about how a delegation changes over time, see [Delegation and capability grant lifecycle](concepts-lifecycle.md).

Delegation request  
A proposal from the service provider to a customer to deliver the capabilities in a package. The request names the package, the accounts that it covers, and an end date. It gives the customer the chance to review what is proposed before anything is provisioned.

Delegation  
The digital record of the arrangement between a service provider and a customer. A delegation starts as a delegation request and takes effect when the customer accepts it. It defines which capabilities the service provider delivers and which customer accounts it covers, until it expires or is revoked.

Delegation renewal  
A proposal by the service provider to extend an accepted delegation to a later end date. The customer accepts or rejects it. The delegation stays in effect while the renewal is pending. For more information, see [Renewal](concepts-lifecycle.md#concepts-lifecycle-renewal).

Capability grant  
The authorization for one capability in one customer account. IAM CODA creates a capability grant for each capability in each account that an accepted delegation covers. Capability grants are what access groups control. Operators use the capability grants for service provider managed *Delegation and access* capabilities to get access.

Linked account  
A resource in the service provider account that represents a customer account for which the service provider has, or has had, a capability grant. The service provider uses linked accounts to find, name, and tag the customer accounts that it works in. IAM CODA creates a linked account with the service provider's first capability grant for the customer account. The linked account remains after those capability grants end. IAM CODA deletes it only after the customer account, or the target account of a delegation that has capability grants for the customer account, is permanently closed. For instructions, see [Managing linked accounts](provider-linked-accounts.md).

## Access
<a name="concepts-key-terms-access"></a>

Access is getting temporary credentials for a customer account through an accepted delegation. For information about the sequence of steps, see [How access works](concepts-access-works.md).

Access group  
A resource in the service provider account that groups capability grants and controls which of the service provider's principals can use them. With access groups, a service provider can give different teams access to different customers or capabilities, without changing anything in the customers' accounts. For more information, see [Access groups](concepts-access-groups.md).

Access group resource policy  
A policy that is attached to an access group and that defines which principals in the service provider account can use the capability grants in that access group. The service provider can use it to control access with the same policy language as IAM, including conditions on a principal's attributes.

Session context mapping  
The service provider's account-wide setting that defines how attributes of an operator's principal, such as principal tags, become session context keys. A service provider must define the mapping before its operators can get access. For instructions, see [Managing the session context mapping](provider-session-context-mapping.md).

Grant context  
The information that IAM CODA returns when it authorizes an operator to use a capability grant. It identifies the IAM role to assume and contains the context to pass to AWS Security Token Service (AWS STS) to assume that role. A grant context isn't a credential. The operator presents it to AWS STS, before it expires, to get temporary credentials.

Session context keys  
Key-value pairs that IAM CODA includes in a grant context to identify the delegation and the operator. With these keys, the customer can see who accessed its accounts. For more information about each key, see [Context keys in customer CloudTrail logs](logging-using-cloudtrail.md#logging-using-cloudtrail-context-keys).