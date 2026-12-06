

# TIP for AWS IAM federation

If your workforce signs in through an external identity provider, such as Okta, Microsoft Entra ID, or Ping Identity, using IAM federation, you can propagate each user's identity to the analytics engines in Amazon SageMaker Unified Studio, even when many users share the same IAM role. When a user signs in, AWS attaches their identity, along with the attributes you choose, to the IAM role session. The identity can't be changed during the session, and it carries through the role and service hops in your analytics workflows.

The identity context includes a Subject that identifies the user. You can also map additional attributes from your identity provider, such as department or cost center, which AWS Lake Formation can use for attribute-based grants. The context propagates through the role and service role assumptions in your Amazon SageMaker Unified Studio analytics workflows only within the same AWS organization, or within the same standalone account. When a workflow assumes a role in an account in a different AWS organization, AWS drops the context, and authorization falls back to the role.

## Set up trusted identity propagation for IAM federation
<a name="tip-federation-setup"></a>

You configure TIP for IAM federation on the IAM identity provider, not in Amazon SageMaker Unified Studio. You configure it per identity provider; to propagate identity in more than one account, repeat the following steps in each account. An administrator completes these steps in the AWS IAM console:

1. Create a context provider that maps the identity attributes to propagate from your SAML assertion or OIDC token. At a minimum, map the user's email address or principal name to the subject. You can also map up to 10 additional attributes, such as department or cost center.

1. Update the trust policy on your IAM federation role to add the `sts:SetContext` permission for your identity provider. Prebuilt trust policy templates are available for Okta, Microsoft Entra ID, and Ping Identity.

1. Turn on the identity propagation toggle in the AWS IAM console. The toggle takes effect immediately for new sessions. Existing sessions aren't affected.

**Note**  
AWS recommends that you select an opaque, immutable identifier as the subject, and that you don't include personally identifying, confidential, or sensitive information in the subject or in runtime claims.

## Grant access based on group membership
<a name="tip-federation-groups"></a>

TIP for IAM federation doesn't require IAM Identity Center. However, if you want to grant Amazon SageMaker Unified Studio data access based on a user's group membership, you can associate an IAM Identity Center instance with your IAM identity provider by choosing **Allow granting permissions to groups** when you configure TIP. Your external identity provider remains the authentication source, and IAM Identity Center provides the directory that resolves the user's group membership.

## Grant access and audit activity
<a name="tip-federation-grant-audit"></a>

After the toggle is on, identity attributes flow automatically through the analytics engines in your Amazon SageMaker Unified Studio projects for every IAM-federated session in the account. A data custodian can then grant data access in AWS Lake Formation or Amazon S3 Access Grants to the propagated user, group, or attribute, and AWS CloudTrail records the individual user in the `onBehalfOf` field of each event. For more information, see [Auditing with AWS CloudTrail](tip-auditing-cloudtrail.md).

## More information
<a name="tip-federation-availability"></a>

You configure and manage TIP for IAM federation in IAM. For the full configuration procedure, including SAML and OIDC identity provider setup, the trust policy and IAM policy requirements, and AWS CloudTrail logging, see [TIP for IAM federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_federation.html) in the *AWS Identity and Access Management User Guide*.