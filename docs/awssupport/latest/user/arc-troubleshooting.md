

# Troubleshooting Account Resolution Center

## You cannot open Account Resolution Center
<a name="arc-ts-cannot-open"></a>

Account Resolution Center is available only to the root user. If you signed in as an AWS Identity and Access Management (IAM) user or an IAM role, sign out and sign back in as the root user of the affected account.

## An action card is blocked
<a name="arc-ts-blocked-card"></a>

A blocked action card shows the reason it is not yet available, such as a prerequisite you must complete first. Complete the prerequisite the card describes, then return to the action. For example, if your account must be reactivated, complete the **Reactivate account** action before you start account recovery.

## Identity capture does not load
<a name="arc-ts-capture-not-load"></a>

If the identity capture experience does not load:

1. Choose **Retry** in Account Resolution Center.

1. If you use a QR code, scan the current code again. Confirm that your browser and camera permissions are enabled.

## You cannot continue to the next identity step
<a name="arc-ts-next-identity-step"></a>

Account Resolution Center stops at the first required step that is not complete. Return to that step and finish the identity capture or document upload that the page identifies.

## The IAM scan asks you to wait, retry, or re-enable a Region
<a name="arc-ts-iam-scan"></a>

The scan for IAM resources might not finish on the first try. Follow the on-screen instruction:
+ If the scan asks you to wait, wait and let it finish.
+ If the scan asks you to retry, retry the scan.
+ If the scan asks you to re-enable a named Region, re-enable that Region, then retry.

## The other-resource scan is incomplete
<a name="arc-ts-other-scan-incomplete"></a>

You cannot submit while the resource list is incomplete or while a decision has not been saved. Retry the scan or save operation that the page identifies, then make a decision for every listed resource.

## You left before finishing
<a name="arc-ts-left-before-finishing"></a>

Return to the Account Resolution Center home page and choose **Continue** on the workflow card. The workflow resumes at the current step.

## IAM deletion did not finish
<a name="arc-ts-iam-deletion-not-finish"></a>

IAM deletion runs in your browser and can be interrupted if you close or refresh the page. Return to the **Delete IAM resources** screen and follow the on-screen steps to continue.

## Some resources were not deleted
<a name="arc-ts-resources-not-deleted"></a>

If the final deletion cannot remove some resources, Account Resolution Center lists them under **Resources not deleted**. Retry the deletion, check the status, or choose **Get help**. You can also remove the remaining resources manually.

## A resource shows Ready to delete
<a name="arc-ts-ready-to-delete"></a>

Some resources cannot be deleted while your account is restricted. After AWS restores access, open the outcome page, find resources with a **Ready to delete** status, and start deletion. Follow the displayed status until cleanup finishes.

## AWS requested additional information
<a name="arc-ts-additional-info"></a>

If AWS requests more information during identity verification, Account Resolution Center shows what is needed and the deadline. Provide the requested information before the displayed deadline so your review can continue.