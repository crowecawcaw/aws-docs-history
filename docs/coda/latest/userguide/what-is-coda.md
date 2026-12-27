

# What is AWS IAM Cross Organization Delegation and Access?

AWS Identity and Access Management (IAM) Cross Organization Delegation and Access (IAM CODA) is designed to help managed service providers (MSPs) securely access their customers' AWS accounts with the customers' approval, at scale. IAM CODA provides customer-approved delegation, automated IAM role provisioning, temporary access through AWS Security Token Service (AWS STS), and dual-account AWS CloudTrail logging, without requiring custom integrations or credential sharing. Although the service name includes "Cross Organization," a managed service provider can use IAM CODA for customer-approved access to both standalone AWS accounts and accounts in AWS Organizations.

**Topics**
+ [How IAM CODA works](#what-is-coda-how-it-works)
+ [Features of IAM CODA](#what-is-coda-features)
+ [Accessing IAM CODA](#what-is-coda-accessing)
+ [Related services](#what-is-coda-related-services)

## How IAM CODA works
<a name="what-is-coda-how-it-works"></a>

Service providers use IAM CODA to deliver managed services, such as technical support or operations, in their customers' accounts. The service provider defines capabilities and bundles them into packages. To offer a package to a customer, the service provider creates a delegation request that includes the package and a target. The target can be one of the following:
+ A single account, either a standalone account or a member account of an organization in AWS Organizations
+ One or more organizational units (OUs), up to 100 in one organization, and the OUs nested under them
+ The customer's entire organization in AWS Organizations

For a single account, that account receives the request. For an organization or OUs, the organization's management account receives it. The customer reviews the request, and then accepts or rejects it.

When the customer accepts the request, IAM CODA creates a capability grant for each capability in each account that the delegation covers. If a capability has an IAM role, IAM CODA also provisions that role in each of those accounts. Authorized operators and services of the service provider can then assume the role to access the customer account. After a delegation is revoked or expires, operators can no longer get access through its capability grants. For definitions of these terms, see [Key terms](concepts-key-terms.md).

IAM CODA has two APIs that work together:
+ The *IAM CODA API* manages the arrangement between the service provider and the customer. Service providers use it to manage capabilities, packages, delegations, and access groups. Customers use it to respond to delegation requests and renewals and to revoke delegations.
+ The *IAM CODA Access API* provides operator access. It returns a *grant context* to authorized service provider operators or services. The grant context identifies the IAM role to assume and contains the context to provide to AWS STS when assuming that role to get temporary credentials.

To get started, see [Getting started with IAM CODA](getting-started.md).

## Features of IAM CODA
<a name="what-is-coda-features"></a>

IAM CODA provides the following features for service providers and customers:

Capabilities and packages  
Service providers can create and manage capabilities, which represent the services that they deliver in customer accounts. With packages, service providers can group capabilities into reusable service offerings.

Request, review, and accept workflow  
Service providers submit delegation requests that customers can inspect and accept or reject. Customers can review the IAM policies before accepting.

Automated IAM role provisioning  
When a customer accepts a delegation request, IAM CODA uses AWS CloudFormation stacks and StackSets to provision the IAM role for each capability that has one. Accounts that are later added to an organizational unit (OU) or organization receive the roles without manual configuration.

Time-bound access with expiration and renewal  
Delegations expire on a date that the service provider defines in the delegation request. Service providers can propose a renewal, which takes effect only if the customer accepts it. For more information, see [Delegation and capability grant lifecycle](concepts-lifecycle.md).

Full lifecycle visibility  
IAM CODA records API activity in CloudTrail and publishes events for delegations, capability grants, and linked accounts to Amazon EventBridge. You can also receive the events through AWS User Notifications. For more information, see [Monitoring IAM CODA](monitoring-overview.md).

Centralized access management  
Service providers use access groups to control which of their operators can access which customer accounts. After IAM CODA authorizes an operator, the operator gets temporary credentials from AWS STS, so service providers don't manage long-lived credentials or rely on implicit trust relationships. For more information, see [How access works](concepts-access-works.md).

## Accessing IAM CODA
<a name="what-is-coda-accessing"></a>

You can use IAM CODA in the following ways:

AWS Management Console  
In the IAM console, choose **Managed delegation** in the navigation pane, and then choose **Manage as a customer** or **Manage as a service provider**.

IAM CODA API  
The IAM CODA API is global and has a single endpoint, `https://coda.global.api.aws`.

IAM CODA Access API  
The IAM CODA Access API is Regional. Its endpoints have the form `https://coda-access.{{region}}.api.aws`.

AWS Command Line Interface  
Use the AWS CLI to call both APIs from the command line. The commands are `aws coda` for the IAM CODA API and `aws coda-access` for the IAM CODA Access API. For more information, see the [AWS Command Line Interface User Guide](https://docs.aws.amazon.com/cli/latest/userguide/).

AWS SDKs  
Use the AWS SDKs to call both APIs from your code. The SDKs sign requests, handle errors, and retry requests for you. For more information, see the [AWS SDKs and Tools Reference Guide](https://docs.aws.amazon.com/sdkref/latest/guide/overview.html).

For more information about both APIs, see the [AWS IAM Cross Organization Delegation and Access API Reference](https://docs.aws.amazon.com/coda/latest/APIReference/). For the AWS Regions that each API uses, see [Supported AWS Regions for IAM CODA](supported-regions.md).

## Related services
<a name="what-is-coda-related-services"></a>

IAM CODA works with the following AWS services:

AWS Identity and Access Management  
For each capability that provisions an IAM role, IAM CODA provisions the role in customer accounts. The role defines the service provider's permissions in the account. For more information, see the [AWS Identity and Access Management User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/).

AWS Security Token Service  
IAM CODA returns a grant context that service provider operators and services present to AWS STS to assume a provisioned role and get temporary credentials for a customer account. For more information, see [AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) in the *AWS Security Token Service API Reference*.

AWS Organizations  
When a delegation targets the customer's organization or its OUs, IAM CODA uses the organization's structure and CloudFormation StackSets to deploy IAM roles to the accounts that the delegation covers. A delegation that targets a single account doesn't require Organizations. For more information, see the [AWS Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/).

AWS CloudFormation  
IAM CODA uses CloudFormation stacks and StackSets to deploy IAM roles in customer accounts when a customer accepts a delegation request. For more information, see [How IAM CODA deploys roles in your accounts](customer-role-deployment.md).

AWS CloudTrail  
IAM CODA records API activity in CloudTrail. Some events are recorded in both the service provider and customer accounts. For more information, see [Logging IAM CODA API calls using AWS CloudTrail](logging-using-cloudtrail.md).

Amazon EventBridge  
IAM CODA publishes events for delegations, capability grants, and linked accounts to EventBridge so that service providers and customers can monitor and respond to changes. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

AWS User Notifications  
You can configure AWS User Notifications to deliver IAM CODA events to the Console Notifications Center, by email, or in chat applications. For more information, see [Receiving notifications for IAM CODA events](monitoring-notifications.md).

Amazon CloudWatch  
IAM CODA reports API usage metrics and quota usage metrics to CloudWatch in the `AWS/Usage` namespace, so that you can graph usage and set alarms. For more information, see [Monitoring IAM CODA usage with Amazon CloudWatch](monitoring-usage.md).

Service Quotas  
IAM CODA quotas are available in Service Quotas, where you can view them and request increases for adjustable quotas. For more information, see [IAM CODA service quotas](quotas.md).

IAM CODA is separate from IAM temporary delegation, which is also available in the IAM console. With IAM temporary delegation, an Amazon product or an AWS Partner product requests temporary permissions in an account, for up to 12 hours, to complete setup tasks. With IAM CODA, a service provider's operators get access through IAM roles until the delegation's end date. For more information, see [IAM temporary delegation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-temporary-delegation.html) in the *IAM User Guide*.