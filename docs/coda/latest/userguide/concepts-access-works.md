

# How access works

In AWS IAM Cross Organization Delegation and Access (IAM CODA), a service provider operator gets access to a customer account through a capability grant. IAM CODA doesn't issue credentials. It authorizes the operator and returns a grant context, which the operator presents to AWS Security Token Service (AWS STS) to get temporary credentials.

Operators can get programmatic access or console access to a customer account. For instructions, see [Get programmatic access to a customer account](operator-programmatic-access.md) and [Get console access to a customer account](operator-console-access.md).

## Steps
<a name="concepts-access-works-steps"></a>

Access works in the following steps:

1. The operator authenticates as an AWS Identity and Access Management (IAM) principal in the service provider account.

1. The operator requests access from IAM CODA, and specifies a capability grant and an access group.

1. IAM CODA checks that the operator is allowed to use the capability grant. It then applies the service provider's session context mapping to the operator's principal, for example to its principal tags, to get the values that identify the operator. It returns a grant context that contains those values and identifies the delegation.

1. The operator presents the grant context to AWS STS to assume the IAM role in the customer account, and gets temporary credentials. The values in the grant context become the session context keys of the role session.

1. The operator uses the credentials in the customer account.

When the operator assumes the role, AWS CloudTrail records the event in the customer account. The event shows the delegation and the operator. It also shows the request ID from when the operator requested the grant context, which CloudTrail records in the service provider account too. With that request ID, the service provider and the customer can match the two events. For more information, see [Matching a role session to its grant context request](logging-using-cloudtrail.md#logging-using-cloudtrail-correlate).

## Conditions for access
<a name="concepts-access-works-conditions"></a>

An operator can get access through a capability grant when the following are true:
+ The operator is a principal in the service provider account that owns the access group and the capability grant.
+ The capability grant is for a service provider managed *Delegation and access* capability, and its status is `ACTIVE`.
+ The delegation is `ACCEPTED` and has more than 15 minutes left before its end date.
+ The capability grant is associated with an access group whose resource policy allows the operator. For more information, see [Access groups](concepts-access-groups.md).
+ The service provider has defined a session context mapping, and the mapping provides the required operator and entity values for the operator. For more information, see [Managing the session context mapping](provider-session-context-mapping.md).
+ The operator has the IAM permissions that the request requires. For the permissions, see [Prerequisites for operators](operator-prerequisites.md).

These conditions don't cover changes that the customer makes to the role, so a grant context doesn't guarantee that the operator can assume the role. If the role was deleted, the operator can't assume it. If the role's trust policy was changed, the request to assume the role can fail. If the role's policies were changed, the permissions of the session differ from those of the capability.

## Grant contexts and sessions
<a name="concepts-access-works-sessions"></a>

A grant context is valid only for the IAM principal that requested it and only for the role that it identifies. For an operator who uses an IAM role, that principal is the role. A grant context expires shortly after IAM CODA returns it. Each grant context is for one capability grant, so an operator requests one for each capability in each customer account. The operator can't set or change the values in a grant context.

The session lasts up to 1 hour, or less if the delegation's end date is sooner. An operator can no longer get access through a capability grant after the delegation expires, is revoked, or is suspended. A session that has already started continues until it ends. For more information, see [Delegation and capability grant lifecycle](concepts-lifecycle.md).