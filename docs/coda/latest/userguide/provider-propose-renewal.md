

# Propose a delegation renewal

In AWS IAM Cross Organization Delegation and Access (IAM CODA), you renew a delegation to keep it in effect after its end date. You propose a new end date, and the customer accepts or rejects the renewal. The end date changes only after the customer accepts the renewal.

You can propose a renewal when the delegation's status is `ACCEPTED` and the delegation has no pending renewal. You can't cancel or replace a pending renewal. To propose a different end date, ask the customer to reject the pending renewal, and then propose a new one.

Your account must have an eligible AWS Support plan. For more information, see [AWS Support plan](provider-prerequisites.md#provider-prerequisites-support-plan).

The new end date must be later than the current end date and no more than 3 years after you propose the renewal. In the console, you choose a date, and the new end date is the end of that day in UTC.

While the renewal is pending, the status of the delegation stays `ACCEPTED`, and its renewal status is `PENDING_RENEWAL`. The renewal takes effect only if the customer accepts it before the current end date. If the customer rejects the renewal, or the delegation ends before the customer accepts it, the end date doesn't change. For more information, see [Renewal](concepts-lifecycle.md#concepts-lifecycle-renewal).

IAM CODA sends events when you propose a renewal and when the customer accepts or rejects it. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Delegations**.

1. Select the delegation. Its status is **Active** (`ACCEPTED`).

1. Choose **Actions**, and then choose **Renew delegation**.

1. On the **Select end date** page, for **New end date**, choose the new end date, and then choose **Next**.

1. On the **Review and submit** page, review the renewal.

1. Choose **Send renewal request**.

The status of the delegation stays **Active**. When you select the delegation, its details show a **Renewal status** of **Renewal requested** (`PENDING_RENEWAL`).

------
#### [ AWS CLI ]

Run the following command. To find the Amazon Resource Name (ARN) of the delegation, see [List delegations](provider-delegation-request.md#provider-delegation-request-list). For `--proposed-expires-at`, specify the new end date and time.

```bash
aws coda create-delegation-renewal \
    --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}} \
    --proposed-expires-at {{2028-03-18T23:59:59Z}}
```

The command returns the delegation with a `Delegation.RenewalStatus` of `PENDING_RENEWAL`. `Delegation.ProposedExpiresAt` is the end date that you proposed.

------