

# Policy resources for AWS End User Messaging

**Supports policy resources: Yes**

Administrators can use AWS JSON policies to specify who has access to what. That is, which principal can perform actions on what resources, and under what conditions. The `Resource` JSON policy element specifies the object or objects to which the action applies. To see a list of AWS End User Messaging resource types and their ARNs, see the [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/).

An agreement acceptance is an account-wide resource, so its ARN has no Region: `arn:aws:end-user-messaging::{{account-id}}:agreement-acceptance/{{acceptance-id}}`. A policy that names a Region in this ARN, or uses a Regional wildcard such as `arn:aws:end-user-messaging:us-east-1:*`, matches no agreement acceptance. To match all of your agreement acceptances, use `arn:aws:end-user-messaging::{{account-id}}:agreement-acceptance/*`.

The `GetAgreement`, `ListAgreements`, and `ListAgreementAcceptances` actions don't act on a specific resource. In a policy, they require `"Resource": "*"`.