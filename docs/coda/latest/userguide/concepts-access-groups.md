

# Access groups

In AWS IAM Cross Organization Delegation and Access (IAM CODA), an access group controls which principals in the service provider account can use a set of capability grants. The service provider creates and manages access groups in the service provider account. With access groups, a service provider can give different teams access to different customers or capabilities, for example by AWS Region, customer segment, or line of business, without changing anything in the customers' accounts.

For instructions, see [Managing access groups](provider-access-groups.md). For information about how an operator uses an access group to get access, see [How access works](concepts-access-works.md).

## Resource policy
<a name="concepts-access-groups-policy"></a>

Every access group has a resource policy. When the service provider creates an access group, IAM CODA attaches a default policy that allows the principals in the service provider account whose AWS Identity and Access Management (IAM) permissions also allow them to request access. To restrict access, the service provider replaces the default policy. Setting an empty policy returns the access group to the default policy. A policy can use conditions, such as conditions on a principal's tags, to restrict access further. For more information, see [Set the resource policy](provider-access-groups.md#provider-access-groups-policy) and [Resource-based policy examples for IAM CODA](security_iam_resource-based-policy-examples.md).

Only principals in the service provider account can use an access group. A statement that names a principal in another account has no effect.

## Default access group
<a name="concepts-access-groups-default"></a>

When the service provider creates a delegation request, it specifies a default access group. When the customer accepts the request, IAM CODA creates a capability grant for each capability in each account that the delegation covers, and associates the capability grants with that access group. The default access group of a delegation can't be changed.

## Associating capability grants
<a name="concepts-access-groups-associations"></a>

The service provider can associate a capability grant with an access group only while the capability grant is `ACTIVE`. A capability grant can be associated with more than one access group. To move a capability grant without losing access, the service provider associates it with the new access group, and then disassociates it from the old one. A capability grant that isn't associated with any access group can't be used to get access.

When a capability grant ends, with the status `INACTIVE` or `REVOKED`, IAM CODA disassociates it from all access groups.

## Deleting an access group
<a name="concepts-access-groups-delete"></a>

The service provider can delete an access group only when no capability grants are associated with it and no delegation in `REQUESTED`, `ACCEPTED`, or `SUSPENDED` status specifies it as the default access group. The service provider must disassociate the remaining capability grants before deleting the access group.