

# Troubleshooting for service provider administrators

Use the following information to diagnose and resolve issues that you might encounter as a service provider administrator of AWS IAM Cross Organization Delegation and Access (IAM CODA).

## Creating a resource with tags fails
<a name="provider-troubleshooting-tagging"></a>

If you specify tags when you create a capability, package, access group, or delegation, the request can fail with `AccessDeniedException`. Make sure that you have permission for `coda:TagResource` in addition to the create action. For more information, see [How IAM CODA uses tags](provider-tagging.md#provider-tagging-rules).

## Capability grants are `FAILED` after the customer accepts a delegation request
<a name="provider-troubleshooting-grants-failed"></a>

If a role can't be created in a customer account, the capability grants for that account have the status `FAILED`, and IAM CODA sends you an event. You can't correct the deployment from your account. Contact the customer. For the causes and what the customer can do, see [Capability grants are `FAILED` after you accept a delegation request](customer-troubleshooting.md#customer-troubleshooting-grants-failed).

To find the accounts, view the capability grants of the delegation that have the status `FAILED`. For the console steps, see [List delegations](provider-delegation-request.md#provider-delegation-request-list). With the AWS Command Line Interface (AWS CLI), run the following command. The account ID is the last part of each `LinkedAccountArn`.

```bash
aws coda list-capability-grants \
    --delegation-arn Comparison=EQUALS,Value={{arn:aws:coda::111122223333:delegation/exampledelegation1}} \
    --status Comparison=EQUALS,Value=FAILED
```

## A customer can't accept a delegation request because your account is at a quota
<a name="provider-troubleshooting-accept-quota"></a>

IAM CODA checks your quota for active delegations when a customer accepts a delegation request. If your account is at the quota, the customer's request to accept fails with `ServiceQuotaExceededException`, and the status of the delegation request stays `REQUESTED`. Request a quota increase, or revoke a delegation that you no longer need. Then ask the customer to accept the request again. If the request expires before the customer accepts it, create a new delegation request. For more information, see [IAM CODA service quotas](quotas.md).

## Creating a delegation request or proposing a renewal fails with `AccessDeniedException`
<a name="provider-troubleshooting-support-plan"></a>

If your policies allow the action and the request still fails with `AccessDeniedException`, your account might not have an eligible AWS Support plan. For the eligible plans, see [AWS Support plan](provider-prerequisites.md#provider-prerequisites-support-plan).

## Creating a delegation request fails with `ValidationException`
<a name="provider-troubleshooting-daily-limit"></a>

Creating a delegation request can fail with `ValidationException` and the following error message:

```
Your account has reached the number of delegations that it can send in 24 hours.
```

You can send a limited number of delegation requests from your account in a rolling 24-hour period, across all targets. An account that doesn't have delegation requests enabled gets the same message. To enable delegation requests for your account or to request a higher limit, contact AWS Support or your Technical Account Manager.