

# Accept or reject a delegation renewal

In AWS IAM Cross Organization Delegation and Access (IAM CODA), a service provider can propose a new end date for a delegation that you accepted. You accept or reject the renewal in the delegation's target account, before the delegation's current end date. For more information, see [Renewal](concepts-lifecycle.md#concepts-lifecycle-renewal).

If you accept the renewal, the delegation's end date changes to the proposed date. If you reject it, or don't respond before the current end date, the delegation keeps its end date and ends on that date.

IAM CODA sends events when you receive a renewal and when you accept or reject it. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a customer**. In the navigation pane, choose **Delegations**.

1. Under **Pending delegation requests**, find the delegation that has the **Renewal requested** label (`PENDING_RENEWAL`), and then choose **View**.

1. Under **Delegation details**, review the values for **Current end date** and **Proposed end date**.

1. Choose **Accept renewal** or **Reject renewal**.

If you accept, **End date** shows the proposed date.

------
#### [ AWS CLI ]

1. To review the current end date and the proposed end date, run the following command. To find the Amazon Resource Name (ARN) of the delegation, see [List delegations](customer-delegation-request.md#customer-delegation-request-list).

   ```bash
   aws coda get-delegation \
       --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}}
   ```

   In the output, `Delegation.ExpiresAt` is the current end date and `Delegation.ProposedExpiresAt` is the proposed end date.

1. Do one of the following:
   + To accept the renewal, run the following command.

     ```bash
     aws coda accept-delegation-renewal \
         --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}}
     ```
   + To reject the renewal, run the following command.

     ```bash
     aws coda reject-delegation-renewal \
         --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}}
     ```

   If you accept the renewal, the command returns the delegation with a `Delegation.RenewalStatus` of `RENEWED` and the new end date in `Delegation.ExpiresAt`. If you reject it, the `Delegation.RenewalStatus` is `RENEWAL_REJECTED`.

------