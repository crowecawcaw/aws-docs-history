

# Trusted identity propagation in AWS Quick

Without trusted identity propagation, a service that AWS Quick calls on a user's behalf sees only the IAM role that Quick uses. The role determines what the request can do, but it doesn't identify the user, so the service can't authorize or audit the request based on who made it.

Trusted identity propagation passes the signed-in user's identity with the requests that Quick makes on that user's behalf. A service that supports it can then apply that user's own permissions, in addition to the permissions that you grant Quick. Services that log trusted identity propagation context record the user in AWS CloudTrail, so you can see which user made each request. For the AWS services that record this context, see [AWS services that support TIP](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_services.html) in the *IAM User Guide*.

Trusted identity propagation doesn't grant permissions by itself. Your policies and each service still decide what the user can access. For more information, see [Trusted identity propagation with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip.html) in the *IAM User Guide* and [Trusted identity propagation overview](https://docs.aws.amazon.com/singlesignon/latest/userguide/trustedidentitypropagation-overview.html) in the *AWS IAM Identity Center User Guide*.

## How Quick propagates the user's identity
<a name="trusted-identity-propagation-how-it-works"></a>

1. A user signs in to Quick. Quick gets the user's identity from the identity method that your account uses.

1. When the user works with a resource that uses a supported service, such as a dashboard, a dataset, or a knowledge base, Quick passes the user's identity with each request to that service.

1. The service evaluates the request against that user's permissions. If the service logs trusted identity propagation context, CloudTrail records the user.

The sign-in experience for users doesn't change.

## Setup by identity method
<a name="trusted-identity-propagation-setup"></a>

How you set up trusted identity propagation depends on the identity method that your Quick account uses. You choose it when you create the account. For more information, see [Choosing an identity method in AWS Quick](choosing-an-identity-method.md). Trusted identity propagation works with two identity methods: IAM Identity Center and IAM federation.


| Area | IAM Identity Center | IAM federation | 
| --- | --- | --- | 
| Prerequisite | Your Quick account uses IAM Identity Center. For setup, see [Configuring IAM Identity Center for AWS Quick](configuring-iam-identity-center.md). | Your Quick account uses IAM federation. For setup, see [Configuring IAM federation for AWS Quick](configuring-iam-federation.md). | 
| Admin setup | Integrate each service with the same IAM Identity Center instance as Quick. Then authorize Quick to propagate identities to it with the [`update-identity-propagation-config`](https://docs.aws.amazon.com/cli/latest/reference/quicksight/update-identity-propagation-config.html) AWS CLI command. For steps, see each service's page. | Configure trusted identity propagation on your IAM identity provider. For steps, see [Step 6 (recommended): Configure trusted identity propagation](setting-up-saml-identity-provider.md#external-identity-providers-tip). Then turn it on for each data source or knowledge base. For steps, see each service's page. | 
| AWS Quick on desktop | No additional setup. | No additional setup if the desktop connector uses **Use Quick's existing configured sign-in method**. If it uses **Configure Identity Provider** to sign in through your own identity provider, configure trusted identity propagation on that OpenID Connect (OIDC) identity provider. For steps, see [Configuring a dedicated identity provider](configuring-dedicated-identity-provider.md). | 