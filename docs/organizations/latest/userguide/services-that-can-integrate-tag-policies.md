

# Tag policies and AWS Organizations

*Tag policies* are a type of policy in AWS Organizations that can help you standardize tags across resources in your organization's accounts. For more information about tag policies, see [Tag policies](orgs_manage_policies_tag-policies.md). 

Use the following information to help you integrate tag policies with AWS Organizations.



## Service principals used by the service-linked roles
<a name="integrate-enable-svcprin-tag-policies"></a>

Organizations interacts with the tags attached to your resources using the following service principal.
+ `tagpolicies.tag.amazonaws.com`

## Enabling trusted access for tag policies
<a name="integrate-enable-ta-tag-policies"></a>

Enabling trusted access for tag policies is a separate step that you must complete on its own. You can enable trusted access in the AWS Organizations console by using the procedure that follows. You can also enable it by running the `EnableAWSServiceAccess` operation in the Organizations API, or the `enable-aws-service-access` command in the AWS CLI. In each case, specify `tagpolicies.tag.amazonaws.com` as the service principal.

**Important**  
Enabling the tag policy type does not enable trusted access, and neither does attaching a tag policy. You must enable trusted access separately. Enabling the tag policy type is required only before you can attach a tag policy to your organization.

You can enable trusted access by using either the AWS Organizations console, by running a AWS CLI command, or by calling an API operation in one of the AWS SDKs.

------
#### [ AWS Management Console ]

**To enable trusted service access using the Organizations console**

1. Sign in to the [AWS Organizations console](https://console.aws.amazon.com/organizations/v2). You must sign in as an IAM user, assume an IAM role, or sign in as the root user ([not recommended](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#lock-away-credentials)) in the organization’s management account.

1. In the navigation pane, choose **Services**.

1. Choose **tag policies** in the list of services.

1. Choose **Enable trusted access**.

1. In the **Enable trusted access for tag policies** dialog box, type **enable** to confirm, and then choose **Enable trusted access**.

1. If you are the administrator of only AWS Organizations, tell the administrator of tag policies that they can now enable that service to work with AWS Organizations from the service console .

------
#### [ AWS CLI, AWS API ]

**To enable trusted service access using the OrganizationsCLI/SDK**  
Use the following AWS CLI commands or API operations to enable trusted service access:
+ AWS CLI: [enable-aws-service-access](https://docs.aws.amazon.com/cli/latest/reference/organizations/enable-aws-service-access.html)

  Run the following command to enable tag policies as a trusted service with Organizations.

  ```bash
  $ aws organizations enable-aws-service-access \ 
      --service-principal tagpolicies.tag.amazonaws.com
  ```

  This command produces no output when successful.
+ AWS API: [EnableAWSServiceAccess](https://docs.aws.amazon.com/organizations/latest/APIReference/API_EnableAWSServiceAccess.html)

------

## Disabling trusted access with tag policies
<a name="integrate-disable-ta-tag-policies"></a>

You can disable trusted access for tag policies by disabling the tag policy type in the AWS Organizations console. For more information, see [Disabling a policy type](disable-policy-type.md). 