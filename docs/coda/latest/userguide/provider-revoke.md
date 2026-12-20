

# Revoke a delegation as a service provider

In AWS IAM Cross Organization Delegation and Access (IAM CODA), you can revoke a delegation to end your access to a customer's accounts before the delegation's end date. The status of the delegation must be `ACCEPTED`. For more information, see [Delegation and capability grant lifecycle](concepts-lifecycle.md).

Revoking a delegation is permanent. After you revoke it, your operators can't get new access to the customer's accounts through it. Access that was already authorized can continue for up to about 1 hour. To restore access, create a new delegation request.

Revoking a delegation doesn't remove the AWS Identity and Access Management (IAM) roles from the customer's accounts. The customer removes them. For more information, see [Remove the resources for a delegation that has ended](customer-remove-resources.md).

To cancel a delegation request that the customer hasn't responded to, see [Cancel a delegation request](provider-cancel-request.md).

IAM CODA sends an event when a delegation is revoked. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Delegations**.

1. Select the delegation. Its status is **Active** (`ACCEPTED`).

1. Choose **Actions**, and then choose **Revoke delegation**.

1. In the **Revoke delegation** dialog box, choose **Revoke**.

The status of the delegation changes to **Revoked**.

------
#### [ AWS CLI ]

Run the following command. To find the Amazon Resource Name (ARN) of the delegation, see [List delegations](provider-delegation-request.md#provider-delegation-request-list).

```bash
aws coda revoke-delegation \
    --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}}
```

The command returns the delegation with a `Delegation.Status` of `REVOKED`.

------