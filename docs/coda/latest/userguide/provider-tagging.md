

# Tagging IAM CODA resources as a service provider

As a service provider, you can tag the AWS IAM Cross Organization Delegation and Access (IAM CODA) resources in your account to identify and organize them, and to control access to them. For general information about tags, including tag limits and best practices, see [What is Tag Editor?](https://docs.aws.amazon.com/tag-editor/latest/userguide/tagging.html) and [Best practices and strategies](https://docs.aws.amazon.com/tag-editor/latest/userguide/best-practices-and-strats.html) in the *Tagging AWS Resources and Tag Editor User Guide*.

## Resources that you can tag
<a name="provider-tagging-resources"></a>

You can tag the following resources in your service provider account: access groups, capabilities, packages, delegations, capability grants, and linked accounts. You can't tag AWS managed capabilities. IAM CODA creates capability grants and linked accounts without tags, so you add their tags afterward.

The general limits for tags apply to IAM CODA resources. For example, a resource can have up to 50 tags, and tag keys can't begin with `aws:`.

## How IAM CODA uses tags
<a name="provider-tagging-rules"></a>

The following rules are specific to IAM CODA:
+ A customer can't tag a delegation or view its tags. Only you can.
+ A capability grant doesn't inherit the tags of its delegation or of an access group.
+ When an operator requests access, IAM CODA evaluates tag conditions against the tags of the capability grant, not the tags of the access group. To use tags to control which operators can use a capability grant, tag the capability grant.
+ To add tags when you create a resource, you need permission for `coda:TagResource` in addition to the create action.

For information about the condition keys that you can use to control access based on tags, see [Controlling access to AWS resources using tags](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_tags.html) in the *IAM User Guide*. To see which actions support each condition key, see [Actions defined by AWS IAM CODA](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda.html#list_coda-actions-as-permissions) and [Actions defined by AWS IAM CODA Access](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda-access.html#list_coda-access-actions-as-permissions) in the *Service Authorization Reference*.

To add, change, or remove tags, call `TagResource` and `UntagResource` with the resource's Amazon Resource Name (ARN). To view tags, call `ListTagsForResource`. In the console, you can edit the tags of access groups and capability grants, and you can add tags to a delegation when you create the delegation request. For an example, see [Rename or tag an access group](provider-access-groups.md#provider-access-groups-update).

## Delegation tags and role tags
<a name="provider-tagging-role-tags"></a>

A delegation can have two sets of tags:
+ **Delegation tags** – Tags on the delegation in your account. Only you can view them. IAM CODA doesn't copy them to capability grants or to the AWS Identity and Access Management (IAM) roles that it provisions.
+ **Role tags** – Tags that IAM CODA applies to the IAM roles that it provisions in customer accounts for the delegation. You specify role tags when you create the delegation request, and you can't change them later. A delegation can have up to 25 role tags. Their keys can't begin with `aws:` or `coda:`, and two keys can't differ only in case.

  The customer can view the role tags of a delegation. IAM CODA also adds its own tags, whose keys begin with `coda:`, to the roles. For those tags, see [What IAM CODA creates when you accept](customer-role-deployment.md#customer-role-deployment-resources).

In the console, you set one role tag by entering a value for **AWS Marketplace product code** in a delegation request. To specify other role tags, use the AWS Command Line Interface (AWS CLI) or the API.

The following example shows delegation tags that a service provider uses to organize its delegations.

```json
{
    "segment": "enterprise",
    "environment": "production",
    "year": "2026",
    "engagement": "ENG-0818-0318",
    "owner": "managed-services@example.com",
    "name": "example-corp-cloud-operations",
    "geo": "emea"
}
```

The following example shows role tags, which the customer can see on the roles in its accounts.

```json
{
    "job-function": "billing-support",
    "issuer": "AnyCompany",
    "year": "2026",
    "owner": "billing-support@example.com",
    "usage": "invoice-review",
    "name": "AnyCompany-BillingReadOnly",
    "group": "finance"
}
```