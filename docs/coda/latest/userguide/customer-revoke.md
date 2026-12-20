

# Revoke a delegation as a customer

In AWS IAM Cross Organization Delegation and Access (IAM CODA), you can revoke a delegation to end a service provider's access before the delegation's end date. You revoke it in the delegation's target account, and its status must be `ACCEPTED`. For more information, see [Delegation and capability grant lifecycle](concepts-lifecycle.md).

Revoking a delegation is permanent. After you revoke it, the service provider can't get new access through it. Access that was already authorized can continue for up to about 1 hour. To give access again, the service provider must send a new delegation request.

Revoking a delegation doesn't remove the AWS Identity and Access Management (IAM) roles or the AWS CloudFormation stack from your accounts. To remove them, see [Remove the resources for a delegation that has ended](customer-remove-resources.md). After the roles are deleted, access that was already authorized ends.

IAM CODA sends an event when a delegation is revoked. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a customer**. In the navigation pane, choose **Delegations**.

1. In the **Delegations** table, choose the ID of a delegation whose status is **Accepted**.

1. Choose **Revoke**.

1. In the **Revoke delegation** dialog box, choose **Revoke**.

The status of the delegation changes to **Access revoked** (`REVOKED`).

------
#### [ AWS CLI ]

Run the following command. To find the Amazon Resource Name (ARN) of the delegation, see [List delegations](customer-delegation-request.md#customer-delegation-request-list).

```bash
aws coda revoke-delegation \
    --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}}
```

The command returns the delegation with a `Delegation.Status` of `REVOKED`.

------