

# Identity based subscriptions

A standard subscription grants access to an entire project, so every member of the project shares the same access through the project's IAM role. An identity-based subscription instead grants access to a single user or a single group, and data access is checked against that individual identity. Identity-based subscriptions build on trusted identity propagation, which carries each user's identity through the analytics engines so that AWS Lake Formation and Amazon S3 Access Grants can authorize access per user.

Identity-based subscriptions are supported for AWS Glue tables (including AWS Glue federated tables for Amazon S3 table buckets and Amazon DynamoDB) and Amazon S3 objects (S3 folders and buckets). Access to Glue tables is granted through AWS Lake Formation, and access to S3 objects is granted through Amazon S3 Access Grants.

## How the identity flows
<a name="identity-sub-flow"></a>

When a user subscribes to an asset with an identity-based subscription, their identity is carried through to the data store and checked against the grant:

1. A user signs in to Amazon SageMaker Unified Studio, through IAM Identity Center or through a SAML or OIDC identity provider (trusted identity propagation).

1. The user's identity travels with the session each time a role is assumed, and propagates only within the same AWS organization.

1. When the user subscribes, or the publisher pushes access, Amazon SageMaker Unified Studio records who the subscriber is (a user or a group).

1. When the grant is fulfilled, access is granted to that user or group rather than to the project role. For a Glue table, Amazon SageMaker Unified Studio creates an AWS Lake Formation grant, optionally with a data filter. For an Amazon S3 object, it creates an Amazon S3 Access Grant with read or read and write access.

1. When the user runs a query (for example, in Amazon Athena) or reads from Amazon S3, the engine evaluates the individual identity against those grants.

**Note**  
AWS Lake Formation and Amazon S3 Access Grants apply the union of the grants on the individual and on the IAM role, so existing role-level grants can still widen access.

## Prerequisites
<a name="identity-sub-prerequisites"></a>

Before you can use identity-based subscriptions, make sure the following are in place:
+ Trusted identity propagation is turned on for your IAM Identity Center instance (the IAM Identity Center toggle).
+ The users and SSO groups exist, and any group you subscribe for is added to Amazon SageMaker Unified Studio. A group that isn't added to Amazon SageMaker Unified Studio can't be selected.
+ The domain account and all associated accounts are in the same AWS organization and use the same IAM Identity Center instance.
+ The IAM Identity Center instance is integrated with Amazon S3 and AWS Glue in the applicable AWS Regions. Otherwise, identity-based subscriptions aren't possible.
+ A publisher project has a published asset with manual approval: a Glue table (optionally with AWS Lake Formation data filters) or an Amazon S3 object collection.

## Create an identity-based subscription from the domain management portal
<a name="identity-sub-portal"></a>

In the Amazon SageMaker Unified Studio domain management portal, an administrator can create an identity-based subscription for assets owned by the admin project (admin-project-{{AccountId}}). You can grant the subscription to a project (all members of the project), a user (an SSO user identity), or an SSO group (the SSO group identity). Assets owned by other projects can't be subscribed from the domain management portal; a project's own assets are managed from the Amazon SageMaker Unified Studio portal. These are push subscriptions: the asset owner pushes the subscription to the subscriber.

1. Open the Amazon SageMaker Unified Studio domain management portal.

1. In the left navigation pane, under **Catalog**, choose **Assets**.

1. Find and choose the asset to open its details page.

1. Choose the **Actions** menu.

1. Choose **Create subscription**.

1. For **Principal type**, select **Project**, **IAM role**, **User**, or **SSO group**.

1. Under **Data permissions**, choose **Full access** or **Filtered access**.

1. If you chose **Filtered access**, choose an asset filter.

1. Choose **Create**.

The following image shows the **Create subscription** panel in the Amazon SageMaker Unified Studio domain management portal, where you select the principal type and the data permissions to grant.

![The Create subscription panel for a published Glue table, showing the Principal type set to Project and the Data permissions options Full access and Filtered access.](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/adminguide/images/trusted-identity-propagation/TIP-UserSubscriptions-Admin.png)


## Create identity-based subscriptions from the Amazon SageMaker Unified Studio portal
<a name="identity-sub-builder-portal"></a>

Project members create and manage identity-based subscriptions for their project's assets from the Amazon SageMaker Unified Studio portal, in one of two ways. These procedures are documented in the *Amazon SageMaker Unified Studio User Guide*.
+ **Push** – The asset owner pushes a subscription to a subscriber, with no request or approval step. A push can target a project (all members of the project), a user (an SSO user identity), or an SSO group (the SSO group identity).
+ **Pull** – A member who doesn't own the asset requests a subscription, which the publisher then approves or rejects. A pull subscription can be requested for the project (all members of the project), as yourself (your SSO user identity), or on behalf of an SSO group (the SSO group identity).

## Considerations
<a name="identity-sub-considerations"></a>
+ A user working in a project can see and query only the assets in that project's account, even if their SSO identity has access to assets in other accounts.
+ Duplicate requests for the same listing and principal are rejected.
+ Data products and Amazon Redshift assets aren't supported.
+ Amazon S3 subscriptions aren't available across AWS Regions. AWS Glue tables support cross-Region identity-based subscriptions.
+ If an Amazon S3 location is registered in hybrid mode in AWS Lake Formation for Glue, identity-based subscriptions aren't supported for that Glue table.
+ A group must be added to Amazon SageMaker Unified Studio before anyone can subscribe for it, and the requester must be a member of the group. Only the requester can cancel a requested group subscription; the publisher can revoke it at any time. Pending group requests are visible only to the requester and the publisher.
+ Trusted identity propagation through IAM Identity Center supports both user and group subscriptions. IAM federation with a SAML or OIDC identity provider (without IAM Identity Center) supports user subscriptions only; group subscriptions, and pushed subscriptions to groups, require IAM Identity Center.