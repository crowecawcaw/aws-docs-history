

# Actions, resources, and condition keys for AWS App Monetization

AWS App Monetization (service prefix: `appmonetization`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/appmonetization/latest/userguide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/appmonetization/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/appmonetization/latest/userguide/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/appmonetization/appmonetization.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS App Monetization](#list_appmonetization-operations)
+ [Actions defined by AWS App Monetization](#list_appmonetization-actions-as-permissions)
+ [Permission-only actions for AWS App Monetization](#list_appmonetization-permission-only-actions)
+ [Resource types defined by AWS App Monetization](#list_appmonetization-resources-for-iam-policies)
+ [Condition keys for AWS App Monetization](#list_appmonetization-policy-keys)

## API operations defined by AWS App Monetization
<a name="list_appmonetization-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_appmonetization-actions-as-permissions).




- **   ArchiveMetric  **
  - **IAM action:**  [appmonetization:ArchiveMetric](#list_appmonetization-action-ArchiveMetric) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   ArchivePlan  **
  - **IAM action:**  [appmonetization:ArchivePlan](#list_appmonetization-action-ArchivePlan) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelSubscription  **
  - **IAM action:**  [appmonetization:CancelSubscription](#list_appmonetization-action-CancelSubscription) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateApp  **
  - **IAM action:**  [appmonetization:CreateApp](#list_appmonetization-action-CreateApp)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [appmonetization:TagResource](#list_appmonetization-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** appmonetization.amazonaws.com / **Access level:** Write

- **   CreateAppPaymentRegistration  **
  - **IAM action:**  [appmonetization:CreateAppPaymentRegistration](#list_appmonetization-action-CreateAppPaymentRegistration) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateBillingPortalSession  **
  - **IAM action:**  [appmonetization:CreateBillingPortalSession](#list_appmonetization-action-CreateBillingPortalSession) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateMetric  **
  - **IAM action:**  [appmonetization:CreateMetric](#list_appmonetization-action-CreateMetric)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [appmonetization:TagResource](#list_appmonetization-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateOneTimeCheckoutSession  **
  - **IAM action:**  [appmonetization:CreateOneTimeCheckoutSession](#list_appmonetization-action-CreateOneTimeCheckoutSession) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateOneTimePrice  **
  - **IAM action:**  [appmonetization:CreateOneTimePrice](#list_appmonetization-action-CreateOneTimePrice)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [appmonetization:TagResource](#list_appmonetization-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreatePlan  **
  - **IAM action:**  [appmonetization:CreatePlan](#list_appmonetization-action-CreatePlan)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [appmonetization:TagResource](#list_appmonetization-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateSubscriptionCheckoutSession  **
  - **IAM action:**  [appmonetization:CreateSubscriptionCheckoutSession](#list_appmonetization-action-CreateSubscriptionCheckoutSession) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteApp  **
  - **IAM action:**  [appmonetization:DeleteApp](#list_appmonetization-action-DeleteApp) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteOneTimePrice  **
  - **IAM action:**  [appmonetization:DeleteOneTimePrice](#list_appmonetization-action-DeleteOneTimePrice) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteThirdPartyCost  **
  - **IAM action:**  [appmonetization:DeleteThirdPartyCost](#list_appmonetization-action-DeleteThirdPartyCost) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetApp  **
  - **IAM action:**  [appmonetization:GetApp](#list_appmonetization-action-GetApp) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetAppInfraCostSummary  **
  - **IAM action:**  [appmonetization:GetAppInfraCostSummary](#list_appmonetization-action-GetAppInfraCostSummary)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [ce:GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read

- **   GetAppPaymentRegistration  **
  - **IAM action:**  [appmonetization:GetAppPaymentRegistration](#list_appmonetization-action-GetAppPaymentRegistration) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetAppRevenueSummary  **
  - **IAM action:**  [appmonetization:GetAppRevenueSummary](#list_appmonetization-action-GetAppRevenueSummary) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetAppSubscriptionSummary  **
  - **IAM action:**  [appmonetization:GetAppSubscriptionSummary](#list_appmonetization-action-GetAppSubscriptionSummary) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetAppUsageSummary  **
  - **IAM action:**  [appmonetization:GetAppUsageSummary](#list_appmonetization-action-GetAppUsageSummary) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetEntitlementDecision  **
  - **IAM action:**  [appmonetization:GetEntitlementDecision](#list_appmonetization-action-GetEntitlementDecision) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetMetric  **
  - **IAM action:**  [appmonetization:GetMetric](#list_appmonetization-action-GetMetric) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetMetricUsage  **
  - **IAM action:**  [appmonetization:GetMetricUsage](#list_appmonetization-action-GetMetricUsage) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetOneTimePrice  **
  - **IAM action:**  [appmonetization:GetOneTimePrice](#list_appmonetization-action-GetOneTimePrice) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetPlan  **
  - **IAM action:**  [appmonetization:GetPlan](#list_appmonetization-action-GetPlan) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetPlanRecommendation  **
  - **IAM action:**  [appmonetization:GetPlanRecommendation](#list_appmonetization-action-GetPlanRecommendation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetSubscription  **
  - **IAM action:**  [appmonetization:GetSubscription](#list_appmonetization-action-GetSubscription) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetSubscriptionHistory  **
  - **IAM action:**  [appmonetization:GetSubscriptionHistory](#list_appmonetization-action-GetSubscriptionHistory) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetThirdPartyCost  **
  - **IAM action:**  [appmonetization:GetThirdPartyCost](#list_appmonetization-action-GetThirdPartyCost) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListApps  **
  - **IAM action:**  [appmonetization:ListApps](#list_appmonetization-action-ListApps) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListMetrics  **
  - **IAM action:**  [appmonetization:ListMetrics](#list_appmonetization-action-ListMetrics) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListOneTimePrices  **
  - **IAM action:**  [appmonetization:ListOneTimePrices](#list_appmonetization-action-ListOneTimePrices) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListPlans  **
  - **IAM action:**  [appmonetization:ListPlans](#list_appmonetization-action-ListPlans) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListSubscriptions  **
  - **IAM action:**  [appmonetization:ListSubscriptions](#list_appmonetization-action-ListSubscriptions) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListTagsForResource  **
  - **IAM action:**  [appmonetization:ListTagsForResource](#list_appmonetization-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListThirdPartyCosts  **
  - **IAM action:**  [appmonetization:ListThirdPartyCosts](#list_appmonetization-action-ListThirdPartyCosts) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   PublishDraft  **
  - **IAM action:**  [appmonetization:PublishDraft](#list_appmonetization-action-PublishDraft) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   PutAwsServiceEvent  **
  - **IAM action:**  [appmonetization:PutAwsServiceEvent](#list_appmonetization-action-PutAwsServiceEvent) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   PutCustomCharges  **
  - **IAM action:**  [appmonetization:PutCustomCharges](#list_appmonetization-action-PutCustomCharges) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   PutEvent  **
  - **IAM action:**  [appmonetization:PutEvent](#list_appmonetization-action-PutEvent) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   PutThirdPartyCost  **
  - **IAM action:**  [appmonetization:PutThirdPartyCost](#list_appmonetization-action-PutThirdPartyCost) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **IAM action:**  [appmonetization:TagResource](#list_appmonetization-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **IAM action:**  [appmonetization:UntagResource](#list_appmonetization-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateApp  **
  - **IAM action:**  [appmonetization:UpdateApp](#list_appmonetization-action-UpdateApp)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** appmonetization.amazonaws.com / **Access level:** Write

- **   UpdateAppPaymentRegistration  **
  - **IAM action:**  [appmonetization:UpdateAppPaymentRegistration](#list_appmonetization-action-UpdateAppPaymentRegistration) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateMetric  **
  - **IAM action:**  [appmonetization:UpdateMetric](#list_appmonetization-action-UpdateMetric) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateOneTimePrice  **
  - **IAM action:**  [appmonetization:UpdateOneTimePrice](#list_appmonetization-action-UpdateOneTimePrice) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdatePlan  **
  - **IAM action:**  [appmonetization:UpdatePlan](#list_appmonetization-action-UpdatePlan) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by AWS App Monetization
<a name="list_appmonetization-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [ArchiveMetric](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_ArchiveMetric.html)  **
  - **Description:** Grants permission to archive a billing metric
  - **Resource types (\*required):** [metrics\*](#list_appmonetization-resource-metrics)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [ArchivePlan](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_ArchivePlan.html)  **
  - **Description:** Grants permission to archive a pricing plan
  - **Resource types (\*required):** [plans\*](#list_appmonetization-resource-plans)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CancelSubscription](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_CancelSubscription.html)  **
  - **Description:** Grants permission to cancel a subscription
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateApp](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_CreateApp.html)  **
  - **Description:** Grants permission to create a monetization app
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Access level:** Write

- **   [CreateAppPaymentRegistration](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_CreateAppPaymentRegistration.html)  **
  - **Description:** Grants permission to create a payment registration
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateBillingPortalSession](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_CreateBillingPortalSession.html)  **
  - **Description:** Grants permission to create a hosted billing portal session for an app end user
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateMetric](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_CreateMetric.html)  **
  - **Description:** Grants permission to create a billing metric
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Access level:** Write

- **   [CreateOneTimeCheckoutSession](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_CreateOneTimeCheckoutSession.html)  **
  - **Description:** Grants permission to create a one-time checkout session
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [one-time-price](#list_appmonetization-resource-one-time-price) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateOneTimePrice](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_CreateOneTimePrice.html)  **
  - **Description:** Grants permission to create a one-time price
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Resource types (\*required):** [metrics](#list_appmonetization-resource-metrics) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Access level:** Write

- **   [CreatePlan](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_CreatePlan.html)  **
  - **Description:** Grants permission to create a pricing plan
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Resource types (\*required):** [metrics](#list_appmonetization-resource-metrics) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Resource types (\*required):** [plans](#list_appmonetization-resource-plans) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Access level:** Write

- **   [CreateSubscriptionCheckoutSession](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_CreateSubscriptionCheckoutSession.html)  **
  - **Description:** Grants permission to create a subscription checkout session
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [plans](#list_appmonetization-resource-plans) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteApp](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_DeleteApp.html)  **
  - **Description:** Grants permission to delete a monetization app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteOneTimePrice](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_DeleteOneTimePrice.html)  **
  - **Description:** Grants permission to delete a one-time price
  - **Resource types (\*required):** [one-time-price\*](#list_appmonetization-resource-one-time-price)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteThirdPartyCost](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_DeleteThirdPartyCost.html)  **
  - **Description:** Grants permission to delete a third-party cost for an app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [GetApp](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetApp.html)  **
  - **Description:** Grants permission to get a monetization app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAppInfraCostSummary](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetAppInfraCostSummary.html)  **
  - **Description:** Grants permission to get infrastructure cost analytics for an app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAppPaymentRegistration](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetAppPaymentRegistration.html)  **
  - **Description:** Grants permission to get an app payment registration
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAppRevenueSummary](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetAppRevenueSummary.html)  **
  - **Description:** Grants permission to get revenue analytics for an app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [plans](#list_appmonetization-resource-plans) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAppSubscriptionSummary](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetAppSubscriptionSummary.html)  **
  - **Description:** Grants permission to get subscription analytics for an app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [plans](#list_appmonetization-resource-plans) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAppUsageSummary](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetAppUsageSummary.html)  **
  - **Description:** Grants permission to get usage analytics for an app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [metrics](#list_appmonetization-resource-metrics) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetEntitlementDecision](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetEntitlementDecision.html)  **
  - **Description:** Grants permission to get an entitlement decision
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [GetMetric](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetMetric.html)  **
  - **Description:** Grants permission to get a billing metric
  - **Resource types (\*required):** [metrics\*](#list_appmonetization-resource-metrics)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetMetricUsage](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetMetricUsage.html)  **
  - **Description:** Grants permission to get a user's raw per-metric usage for an app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetOneTimePrice](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetOneTimePrice.html)  **
  - **Description:** Grants permission to get a one-time price
  - **Resource types (\*required):** [one-time-price\*](#list_appmonetization-resource-one-time-price)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetPlan](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetPlan.html)  **
  - **Description:** Grants permission to get a pricing plan
  - **Resource types (\*required):** [plans\*](#list_appmonetization-resource-plans)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetPlanRecommendation](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetPlanRecommendation.html)  **
  - **Description:** Grants permission to get a recommended pricing model and plan set calculated from the inputs in the request
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetSubscription](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetSubscription.html)  **
  - **Description:** Grants permission to get a subscription
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSubscriptionHistory](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetSubscriptionHistory.html)  **
  - **Description:** Grants permission to get subscription history
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetThirdPartyCost](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_GetThirdPartyCost.html)  **
  - **Description:** Grants permission to get a third-party cost for an app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListApps](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_ListApps.html)  **
  - **Description:** Grants permission to list monetization apps
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListMetrics](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_ListMetrics.html)  **
  - **Description:** Grants permission to list billing metrics
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListOneTimePrices](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_ListOneTimePrices.html)  **
  - **Description:** Grants permission to list one-time prices
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListPlans](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_ListPlans.html)  **
  - **Description:** Grants permission to list pricing plans
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListSubscriptions](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_ListSubscriptions.html)  **
  - **Description:** Grants permission to list subscriptions
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListTagsForResource](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to list the tags on an app, pricing plan, billing metric or one-time price
  - **Resource types (\*required):** [apps](#list_appmonetization-resource-apps) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [metrics](#list_appmonetization-resource-metrics) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [one-time-price](#list_appmonetization-resource-one-time-price) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [plans](#list_appmonetization-resource-plans) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListThirdPartyCosts](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_ListThirdPartyCosts.html)  **
  - **Description:** Grants permission to list third-party costs for an app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [PublishDraft](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_PublishDraft.html)  **
  - **Description:** Grants permission to publish an app's draft configuration to live
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [PutAwsServiceEvent](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_PutAwsServiceEvent.html)  **
  - **Description:** Grants permission to submit an AWS service event
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [PutCustomCharges](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_PutCustomCharges.html)  **
  - **Description:** Grants permission to submit developer-computed custom charges for a user
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [PutEvent](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_PutEvent.html)  **
  - **Description:** Grants permission to submit a usage event
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [PutThirdPartyCost](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_PutThirdPartyCost.html)  **
  - **Description:** Grants permission to create or update a third-party cost for an app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [TagResource](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_TagResource.html)  **
  - **Description:** Grants permission to add or overwrite tags on an app, pricing plan, billing metric or one-time price
  - **Resource types (\*required):** [apps](#list_appmonetization-resource-apps) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Resource types (\*required):** [metrics](#list_appmonetization-resource-metrics) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Resource types (\*required):** [one-time-price](#list_appmonetization-resource-one-time-price) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Resource types (\*required):** [plans](#list_appmonetization-resource-plans) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_appmonetization-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UntagResource](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_UntagResource.html)  **
  - **Description:** Grants permission to remove tags from an app, pricing plan, billing metric or one-time price
  - **Resource types (\*required):** [apps](#list_appmonetization-resource-apps) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Resource types (\*required):** [metrics](#list_appmonetization-resource-metrics) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Resource types (\*required):** [one-time-price](#list_appmonetization-resource-one-time-price) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Resource types (\*required):** [plans](#list_appmonetization-resource-plans) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_appmonetization-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateApp](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_UpdateApp.html)  **
  - **Description:** Grants permission to update a monetization app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateAppPaymentRegistration](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_UpdateAppPaymentRegistration.html)  **
  - **Description:** Grants permission to update an app payment registration
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateMetric](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_UpdateMetric.html)  **
  - **Description:** Grants permission to update a billing metric
  - **Resource types (\*required):** [metrics\*](#list_appmonetization-resource-metrics)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateOneTimePrice](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_UpdateOneTimePrice.html)  **
  - **Description:** Grants permission to update a one-time price
  - **Resource types (\*required):** [metrics](#list_appmonetization-resource-metrics) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [one-time-price\*](#list_appmonetization-resource-one-time-price) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdatePlan](https://docs.aws.amazon.com/appmonetization/latest/APIReference/API_UpdatePlan.html)  **
  - **Description:** Grants permission to update a pricing plan
  - **Resource types (\*required):** [metrics](#list_appmonetization-resource-metrics) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [plans\*](#list_appmonetization-resource-plans) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Permission-only actions for AWS App Monetization
<a name="list_appmonetization-permission-only-actions"></a>

The following actions are defined by AWS App Monetization but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.




- **   [AllowVendedLogDeliveryForResource](https://docs.aws.amazon.com/appmonetization/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to allow vended log delivery for an app
  - **Resource types (\*required):** [apps\*](#list_appmonetization-resource-apps)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Resource types defined by AWS App Monetization
<a name="list_appmonetization-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [apps](https://docs.aws.amazon.com/appmonetization/latest/userguide/apps.html)  | arn:${Partition}:appmonetization:${Region}:${Account}:apps/${AppId} | [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_) | 
|  [metrics](https://docs.aws.amazon.com/appmonetization/latest/userguide/metrics.html)  | arn:${Partition}:appmonetization:${Region}:${Account}:apps/${AppId}/metrics/${MetricId} | [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_) | 
|  [one-time-price](https://docs.aws.amazon.com/appmonetization/latest/userguide/one-time-prices.html)  | arn:${Partition}:appmonetization:${Region}:${Account}:apps/${AppId}/one-time-price/${OneTimePriceId} | [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_) | 
|  [plans](https://docs.aws.amazon.com/appmonetization/latest/userguide/plans.html)  | arn:${Partition}:appmonetization:${Region}:${Account}:apps/${AppId}/plans/${PlanId} | [aws:ResourceTag/${TagKey}](#list_appmonetization-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS App Monetization
<a name="list_appmonetization-policy-keys"></a>

AWS App Monetization defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/appmonetization/latest/userguide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by tag key-value pairs in the request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/appmonetization/latest/userguide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by tag key-value pairs attached to the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/appmonetization/latest/userguide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by tag keys in the request | ArrayOfString | 