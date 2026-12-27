

# Delegation and capability grant lifecycle

In AWS IAM Cross Organization Delegation and Access (IAM CODA), a delegation starts as a request, takes effect when the customer accepts it, and ends when it expires or is revoked. The status of a delegation shows which stage it is in. The status of each capability grant changes with its delegation and its account.

## Request
<a name="concepts-lifecycle-request"></a>

The service provider creates a delegation request, which starts in the `REQUESTED` status. The request includes an end date, which must be at least 8 days and at most 3 years after the request is created. The customer can accept or reject it, and the service provider can cancel it before the customer responds. The status becomes `ACCEPTED`, `REJECTED`, or `CANCELLED`. If the customer doesn't respond within 7 days, the status becomes `REQUEST_EXPIRED`.

After a delegation request is created, its package and capabilities, the parameter values that the service provider set, and its target can't be changed. To offer different terms, the service provider creates a new request. The end date can change only through a renewal that the customer accepts. The service provider can't delete a package or a capability while a delegation in `REQUESTED`, `ACCEPTED`, or `SUSPENDED` status uses it.

For instructions, see [Create a delegation request](provider-delegation-request.md) and [Cancel a delegation request](provider-cancel-request.md).

## Acceptance
<a name="concepts-lifecycle-acceptance"></a>

After the customer accepts the delegation request, IAM CODA creates the delegation's capability grants. Each capability grant appears after provisioning for its account completes, with the status `ACTIVE` or `FAILED`. The delegation stays `ACCEPTED` until it expires, is revoked, or is suspended.

For instructions, see [Accept or reject a delegation request](customer-delegation-request.md).

## Changes in organization membership
<a name="concepts-lifecycle-membership"></a>

When a delegation targets an organization in AWS Organizations or its organizational units, IAM CODA updates the capability grants when accounts join or leave. Neither the service provider nor the customer needs to act. The following changes can take some time to appear:
+ When an account joins the organization or the targeted organizational units, IAM CODA creates capability grants for the account and provisions the role for each capability that has one. A new delegation request isn't required.
+ When an account leaves the organization or moves out of the targeted organizational units, the capability grants for that account change to `INACTIVE`. The service provider can no longer use them to get access, and the roles that the delegation provisioned in that account are removed.

IAM CODA sends a `Grant Activated` or `Grant Activation Failed` event for each capability grant when an account joins, and a `Grant Deactivated` event for each capability grant when an account leaves.

## Renewal
<a name="concepts-lifecycle-renewal"></a>

To extend an accepted delegation, the service provider proposes a new end date, and the customer accepts or rejects it. Only the service provider can propose a renewal, and only while the delegation is `ACCEPTED` and has no pending renewal. A proposed renewal can't be canceled.

The new end date must be later than the current end date and at most 3 years after the renewal is proposed. The customer can respond at any time before the delegation ends. The delegation stays `ACCEPTED` throughout.

While the renewal is pending, the delegation's renewal status is `PENDING_RENEWAL`. The renewal status becomes `RENEWED` or `RENEWAL_REJECTED` when the customer responds, or `RENEWAL_REQUEST_EXPIRED` if the delegation expires or is revoked first. If the customer accepts the renewal, the delegation's end date changes to the proposed date. Otherwise, the delegation keeps its end date.

IAM CODA sends a `Delegation Renewal Requested`, `Delegation Renewal Accepted`, or `Delegation Renewal Rejected` event when a renewal is proposed, accepted, or rejected. If the delegation expires while a renewal is pending, IAM CODA also sends a `Delegation Renewal Expired` event. If the delegation is revoked while a renewal is pending, IAM CODA doesn't send that event.

For instructions, see [Propose a delegation renewal](provider-propose-renewal.md) and [Accept or reject a delegation renewal](customer-delegation-renewal.md).

## Suspension
<a name="concepts-lifecycle-suspension"></a>

If the target account of an accepted delegation is suspended or closed, the delegation's status becomes `SUSPENDED`. For a delegation that targets an organization or organizational units, the target account is the organization's management account. While a delegation is `SUSPENDED`, its capability grants are also `SUSPENDED` and can't be used to get access. Neither party can revoke or renew the delegation.

A delegation request that the customer hasn't accepted isn't affected when the target account is suspended. It expires if the customer doesn't respond within 7 days.

A suspended delegation changes in one of the following ways:
+ The target account is reinstated – The delegation returns to `ACCEPTED`.
+ The end date passes first – The status becomes `EXPIRED`.
+ The target account is permanently closed – IAM CODA deletes every delegation that targets the account, with its capability grants. It sends no delegation or capability grant events.

If another account that the delegation covers is suspended or closed, only the capability grants for that account become `SUSPENDED`, and the delegation's status doesn't change. If that account is permanently closed, IAM CODA deletes its capability grants. A permanent closure can also delete linked accounts. For more information, see [Linked account reference](#concepts-lifecycle-linked-accounts).

IAM CODA sends no delegation event when a delegation becomes `SUSPENDED` or returns to `ACCEPTED`. Instead, it sends a `Grant Deactivated` event for each capability grant that becomes `SUSPENDED` and a `Grant Activated` event for each capability grant that becomes `ACTIVE` again.

## Expiration and revocation
<a name="concepts-lifecycle-end"></a>

A delegation ends when it reaches its end date (`EXPIRED`) or when the service provider or the customer revokes it (`REVOKED`). To restore access, the service provider must create a new delegation request. To revoke a delegation, see [Revoke a delegation as a service provider](provider-revoke.md) and [Revoke a delegation as a customer](customer-revoke.md).

When a delegation expires, its capability grants become `INACTIVE`. When a delegation is revoked, its capability grants become `REVOKED`. In both cases, IAM CODA returns no new grant contexts for the delegation and disassociates its capability grants from all access groups.

IAM CODA limits each session to the time that remains before the delegation's end date. Revoking a delegation stops new access. Access that was already authorized can continue for a short time: a role session remains valid until it expires, which can take about 1 hour.

When a delegation ends for any reason, IAM CODA doesn't remove the AWS Identity and Access Management (IAM) roles or AWS CloudFormation stacks that it provisioned in customer accounts. To remove them, the customer deletes the stack. For more information, see [Remove the resources for a delegation that has ended](customer-remove-resources.md) and [Delete a stack from the CloudFormation console](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html) in the *AWS CloudFormation User Guide*.

## Events and notifications
<a name="concepts-lifecycle-events"></a>

IAM CODA publishes events for changes to delegations and capability grants. It sends the events to the service provider account and to the delegation's target account. Member accounts don't receive events. IAM CODA also publishes an event when it creates or deletes a linked account, which only the service provider account receives.

A delegation that covers more than one account has capability grants in each account, so one change to the delegation can send one event for each capability grant. For the event that each status sends, see [Delegation status reference](#concepts-lifecycle-statuses) and [Capability grant status reference](#concepts-lifecycle-grant-statuses). For the linked account events, see [Linked account reference](#concepts-lifecycle-linked-accounts).

While a delegation is `ACCEPTED`, IAM CODA sends `Delegation Expiring` events 30, 7, and 3 days before the end date. A reminder isn't sent if its day has already passed when the delegation is accepted. After the customer accepts a renewal, IAM CODA sends the reminders again for the new end date.

To be notified by email or chat, service providers and customers can configure AWS User Notifications. For more information, see [Receiving notifications for IAM CODA events](monitoring-notifications.md).

## Delegation status reference
<a name="concepts-lifecycle-statuses"></a>

The following table summarizes each delegation status and the event that IAM CODA sends when a delegation enters it. For more information about the events, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).


| Status | Meaning | Who can act | Possible next statuses | Event sent | 
| --- | --- | --- | --- | --- | 
| `REQUESTED` | The service provider created the delegation request, and the customer hasn't accepted or rejected it. | The customer can accept or reject. The service provider can cancel. | `ACCEPTED`, `REJECTED`, `CANCELLED`, `REQUEST_EXPIRED` | `Delegation Requested` | 
| `ACCEPTED` | The customer accepted the delegation request, and the delegation is in effect. | The service provider can propose a renewal. The customer can accept or reject a renewal. Either party can revoke. | `EXPIRED`, `REVOKED`, `SUSPENDED` | `Delegation Accepted`. Not sent when a suspended delegation returns to `ACCEPTED`. | 
| `SUSPENDED` | The delegation's target account is suspended or closed. | None | `ACCEPTED`, `EXPIRED` | None | 
| `REJECTED` | The customer rejected the delegation request. | None | None | `Delegation Rejected` | 
| `CANCELLED` | The service provider canceled the delegation request before the customer responded. | None | None | `Delegation Cancelled` | 
| `REQUEST_EXPIRED` | The customer didn't accept or reject the delegation request within 7 days. | None | None | `Delegation Request Expired` | 
| `EXPIRED` | The delegation reached its end date. | None | None | `Delegation Expired` | 
| `REVOKED` | The service provider or the customer revoked the delegation. | None | None | `Delegation Revoked` | 

## Capability grant status reference
<a name="concepts-lifecycle-grant-statuses"></a>

A capability grant follows its delegation and its account. The following table summarizes each capability grant status and the event that IAM CODA sends when a capability grant enters it. For more information about the events, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).


| Status | Meaning | When | Possible next statuses | Event sent | 
| --- | --- | --- | --- | --- | 
| `ACTIVE` | The capability grant can be used. | Provisioning for its account completed, after the customer accepted the delegation request or after the account joined the organization or the targeted organizational units. Also when a suspended account is reinstated. | `FAILED`, `SUSPENDED`, `INACTIVE`, `REVOKED` | `Grant Activated` | 
| `FAILED` | The capability grant couldn't be activated. | The role couldn't be created in the account, or isn't usable. | `ACTIVE`, `SUSPENDED`, `INACTIVE`, `REVOKED` | `Grant Activation Failed` | 
| `SUSPENDED` | The capability grant can't be used for now. | Its account, or the delegation's target account, is suspended or closed. | `ACTIVE`, `FAILED`, `INACTIVE`, `REVOKED` | `Grant Deactivated` | 
| `INACTIVE` | The capability grant ended. | The delegation expired, the account is no longer covered by the delegation, or the delegation's stack was deleted. | None | `Grant Deactivated` | 
| `REVOKED` | The capability grant ended. | The delegation was revoked. | None | `Grant Deactivated` | 

## Linked account reference
<a name="concepts-lifecycle-linked-accounts"></a>

A linked account follows the service provider's capability grants for a customer account, not a single delegation, and it has no status. It stays, with its name and tags, after those capability grants end.

The following table summarizes when IAM CODA creates and deletes a linked account and the event that it sends. Only the service provider receives these events. For more information about the events, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).


| Change | When | Event sent | 
| --- | --- | --- | 
| Created | IAM CODA creates the service provider's first capability grant for the account, after a delegation is accepted or the account joins a targeted organization or organizational unit. | `Linked Account Added` | 
| Deleted | The account, or the target account of a delegation that has capability grants for the account, is permanently closed. When a target account is closed, IAM CODA keeps the linked account if the service provider has capability grants for it, active or ended, from a delegation with a different target account. | `Linked Account Removed` | 