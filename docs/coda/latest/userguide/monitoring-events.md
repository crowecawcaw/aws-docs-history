

# Monitoring IAM CODA events in Amazon EventBridge

You can incorporate AWS IAM Cross Organization Delegation and Access (IAM CODA) into event-driven applications (EDAs) that use events that occur in IAM CODA to communicate between application components and initiate downstream processes.

For example, you could invoke other AWS services or custom components when the following IAM CODA events occur in your account:
+ A delegation request is created, accepted, or rejected.
+ A delegation is revoked, or reaches its end date soon.
+ A capability grant fails to activate.
+ A linked account is created or deleted.

You do this by using Amazon EventBridge to route events from IAM CODA to other software components. Amazon EventBridge is a serverless service that uses events to connect application components together, making it easier for you to integrate AWS services like IAM CODA into event-driven architectures without additional code and operations.

## How EventBridge routes IAM CODA events
<a name="monitoring-events-routing"></a>

Here's how EventBridge works with IAM CODA events:

Many AWS services generate events and send them to the EventBridge default *event bus*. IAM CODA does the same. An event bus is a router that receives events and routes them to the destinations, or *targets*, that you specify. Targets can include other AWS services, custom applications, and SaaS partner applications.

EventBridge routes events according to *rules* you create on the event bus. For each rule, you specify a filter, or *event pattern*, to select only the events you want. Whenever an event is sent to the event bus, EventBridge compares it against each rule. If the event matches the rule, EventBridge routes the event to the specified targets.

For more information, see [Rules in Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) in the *Amazon EventBridge User Guide*.

The IAM CODA API is global and operates in the US East (N. Virginia) Region (us-east-1), whereas the IAM CODA Access API is Regional. EventBridge events originate from the IAM CODA API's AWS Region, us-east-1, and are delivered to your account's default event bus in that AWS Region. Subscribe to events once, in US East (N. Virginia), to receive events for all delegations regardless of which Region the service provider or customer operates in.

## IAM CODA events
<a name="monitoring-events-list"></a>

IAM CODA sends the following events to the default EventBridge event bus automatically.


| Event detail type | Description | 
| --- | --- | 
| `Delegation Requested` | A service provider created a delegation request for a customer account, organizational unit, or organization. | 
| `Delegation Accepted` | The customer accepted the delegation request. Capability grant provisioning starts. | 
| `Delegation Rejected` | The customer rejected the delegation request. No capability grants are created. | 
| `Delegation Cancelled` | The service provider canceled the request before the customer responded. | 
| `Delegation Request Expired` | The customer didn't respond before the request expired. | 
| `Delegation Expiring` | A reminder that an accepted delegation reaches its end date soon. IAM CODA sends it 30, 7, and 3 days before the end date. A reminder isn't sent if its day has already passed when the delegation is accepted. | 
| `Delegation Expired` | An accepted delegation reached its end date. Its capability grants become `INACTIVE`. | 
| `Delegation Revoked` | The service provider or the customer revoked an accepted delegation. Its capability grants can no longer be used. | 
| `Delegation Renewal Requested` | The service provider proposed a later end date. | 
| `Delegation Renewal Accepted` | The customer accepted the new end date. | 
| `Delegation Renewal Rejected` | The customer rejected the renewal. The delegation keeps its end date. | 
| `Delegation Renewal Expired` | The delegation reached its end date before the customer responded to the renewal. | 
| `Grant Activated` | A capability grant is usable. For a capability grant with a role, the role is deployed. | 
| `Grant Activation Failed` | Provisioning failed for a capability grant. Capability grants in other accounts in the same delegation aren't affected. | 
| `Grant Deactivated` | A capability grant is no longer usable. | 
| `Linked Account Added` | IAM CODA created a linked account, when the service provider got its first capability grant for a customer account. | 
| `Linked Account Removed` | IAM CODA deleted a linked account, after an account was permanently closed. | 

The service provider account that owns the delegation receives all of the events. The delegation's target account receives all of them except `Linked Account Added` and `Linked Account Removed`.

For a delegation that targets an organization in AWS Organizations or its organizational units, the target account is the organization's management account, which also receives the capability grant events for member accounts. Member accounts don't receive events.

For the status that each event reports, see [Delegation status reference](concepts-lifecycle.md#concepts-lifecycle-statuses) and [Capability grant status reference](concepts-lifecycle.md#concepts-lifecycle-grant-statuses). For when IAM CODA creates and deletes a linked account, see [Linked account reference](concepts-lifecycle.md#concepts-lifecycle-linked-accounts).

IAM CODA doesn't send a delegation event when a delegation becomes `SUSPENDED` or returns to `ACCEPTED`. Instead, it sends a `Grant Deactivated` event for each capability grant that becomes `SUSPENDED` and a `Grant Activated` event for each capability grant that becomes `ACTIVE` again. It doesn't send reminders while a delegation is `SUSPENDED`.

An event can be delivered more than once, and events can arrive out of order, so make sure that your rules and targets handle both.

### Event structure
<a name="monitoring-events-structure"></a>

All events from AWS services contain two types of data:
+ Common fields that contain metadata about the event. For example, these fields tell you which AWS service sent the event, when the event was generated, and the account and Region where the event took place. For definitions of these fields, see [Event structure](https://docs.aws.amazon.com/eventbridge/latest/ref/overiew-event-structure.html) in the *Amazon EventBridge Events Reference*.
+ A `detail` field that contains data that's specific to the service event.

The following example shows the `Delegation Accepted` event that the target account receives for a delegation that targets a single account.

```json
{
    "version": "0",
    "id": "6a69796f-756e-672b-7365-79656f6e672e",
    "detail-type": "Delegation Accepted",
    "source": "aws.coda",
    "account": "444455556666",
    "time": "2026-12-16T10:02:12Z",
    "region": "us-east-1",
    "resources": [
        "arn:aws:coda::111122223333:delegation/exampledelegation1"
    ],
    "detail": {
        "eventVersion": "1.0",
        "occurredAt": "2026-12-16T10:02:11Z",
        "serviceProviderAccountId": "111122223333",
        "delegationArn": "arn:aws:coda::111122223333:delegation/exampledelegation1",
        "recipientType": "END_CUSTOMER",
        "delegationStatus": "ACCEPTED",
        "packageArn": "arn:aws:coda::111122223333:package/examplepackage1",
        "targetAccountId": "444455556666",
        "target": {
            "account": "444455556666"
        },
        "expiresAt": "2027-08-18T23:59:59Z"
    }
}
```

The `resources` field lists the Amazon Resource Names (ARNs) of the resources that the event is about. A delegation event lists the delegation. A capability grant event lists the capability grant, its delegation, and its linked account. A linked account event lists the linked account.

An event omits a field that doesn't apply to it. The `detail` object of every event has the following fields:
+ `eventVersion` – The version of the `detail` format.
+ `occurredAt` – The time of the change that the event reports.
+ `serviceProviderAccountId` – The service provider's account.
+ `recipientType` – Who receives this copy of the event: `SERVICE_PROVIDER` or `END_CUSTOMER`.

Delegation events also have the following fields:
+ `delegationArn`, `packageArn` – The delegation and its package.
+ `delegationStatus` – The status of the delegation.
+ `renewalStatus`, `proposedExpiresAt` – The status of a renewal, and the proposed end date while a renewal is pending.
+ `targetAccountId` – The delegation's target account. For a delegation that targets an organization or organizational units, this is the organization's management account.
+ `target` – The target of the delegation. It has one of the following members: `account` (the account ID), `organization` (with `managementAccountId`), or `organizationalUnits` (with `managementAccountId` and `organizationalUnitIds`).
+ `expiresAt` – The end date of the delegation.
+ `daysBeforeExpiry` – In a `Delegation Expiring` event, the number of days before the end date.
+ `targetName`, `accessGroupArn` – The target name and the access group. Only the service provider's copy of the event has these fields.

Capability grant events also have the following fields:
+ `capabilityGrantArn`, `delegationArn`, `capabilityArn` – The capability grant, its delegation, and its capability.
+ `grantStatus` – `ACTIVE`, `FAILED`, or `INACTIVE`. An event reports a capability grant whose status is `SUSPENDED` or `REVOKED` as `INACTIVE`.
+ `type` – The type of the capability grant.
+ `linkedAccountId` – The account that the capability grant is for.
+ `roleArn`, `parameters` – The role, if the capability provisions one, and the parameter values, if the capability has parameters.
+ `accessGroupArn` – The access group that was specified in the delegation request. It doesn't change when the capability grant is associated with or disassociated from an access group. Only the service provider's copy of the event has this field.

Linked account events also have the following fields:
+ `linkedAccountArn`, `linkedAccountId` – The linked account and its account ID.
+ `displayName` – The name of the linked account, if it has one.

### IAM CODA event delivery via AWS CloudTrail
<a name="monitoring-events-cloudtrail"></a>

AWS services can send events directly to the EventBridge default event bus. In addition, AWS CloudTrail sends events originating from numerous AWS services to EventBridge as well. These events can include API calls, console sign-ins and actions, service events, and CloudTrail Insights. For more information, see [AWS service events delivered via AWS CloudTrail](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-service-event-cloudtrail.html) in the *Amazon EventBridge User Guide*.

EventBridge can match the calls to the IAM CODA API and the IAM CODA Access API that CloudTrail records, as `AWS API Call via CloudTrail` events. For the calls that CloudTrail records, see [Logging IAM CODA API calls using AWS CloudTrail](logging-using-cloudtrail.md).

To match these events, your account must have a trail, and the rule must be in the Region where CloudTrail records the call. CloudTrail records calls to the IAM CODA API in US East (N. Virginia) and calls to the IAM CODA Access API in the Region where the call is made. To match read-only calls, such as `IssueGrantContext`, the rule must be enabled for all CloudTrail management events.

## Creating event patterns that match IAM CODA events
<a name="monitoring-events-patterns"></a>

Event patterns are filters where you specify what data the events you want to select should contain.

Each event pattern is a JSON object that contains:
+ A `source` attribute that identifies the service sending the event. For IAM CODA events, the source is `aws.coda`.
+ (Optional): A `detail-type` attribute that contains an array of the event names to match.
+ (Optional): A `detail` attribute containing any other event data on which to match.

For example, the following event pattern would select all `Delegation Requested` events from IAM CODA:

```json
{
    "source": ["aws.coda"],
    "detail-type": ["Delegation Requested"]
}
```

The following event pattern matches the events that are sent when capability grants fail to activate.

```json
{
    "source": ["aws.coda"],
    "detail-type": ["Grant Activation Failed"]
}
```

For more information on writing event patterns, see [Event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) in the *Amazon EventBridge User Guide*.

Creating the event pattern is a step in the larger process of creating the rule. For more information, see [Rules in Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) in the *Amazon EventBridge User Guide*.