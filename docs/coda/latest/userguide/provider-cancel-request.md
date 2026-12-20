

# Cancel a delegation request

In AWS IAM Cross Organization Delegation and Access (IAM CODA), you can cancel a delegation request that the customer hasn't responded to. The status of the request must be `REQUESTED`. Canceling a request is permanent, and the customer can no longer accept it. To offer the package again, create a new delegation request. For more information, see [Delegation and capability grant lifecycle](concepts-lifecycle.md).

A canceled request no longer counts toward the quota for pending delegation requests. It still counts toward the quota for delegation requests that you send to the same target in 24 hours. For more information, see [IAM CODA service quotas](quotas.md).

To end a delegation that the customer accepted, see [Revoke a delegation as a service provider](provider-revoke.md).

IAM CODA sends an event when you cancel a request. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Delegations**.

1. Select the delegation request. Its status is **In progress** (`REQUESTED`).

1. Choose **Actions**, and then choose **Cancel request**.

1. In the **Cancel delegation request** dialog box, choose **Cancel request**.

The status of the delegation request changes to **Cancelled**.

------
#### [ AWS CLI ]

Run the following command. To find the Amazon Resource Name (ARN) of the delegation, see [List delegations](provider-delegation-request.md#provider-delegation-request-list).

```bash
aws coda cancel-delegation \
    --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}}
```

The command returns the delegation with a `Delegation.Status` of `CANCELLED`.

------