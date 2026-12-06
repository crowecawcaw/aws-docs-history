

# TIP for AWS IAM Identity Center

If your workforce signs in through IAM Identity Center, you can propagate each user's identity to the analytics engines in Amazon SageMaker Unified Studio so that per-user access control and per-user audit apply even when users share an IAM role. Amazon SageMaker Unified Studio is a web application that users sign in to with IAM Identity Center, and the user's identity, including their username, carries from Amazon SageMaker Unified Studio to downstream services such as Amazon Athena, AWS Lake Formation, Amazon S3 Access Grants, Amazon Redshift, AWS Glue, and Amazon EMR, which authorize each request against the individual user.

The identity context propagates through role assumptions only within the same AWS organization, or within the same standalone account. When a request assumes a role in an account in a different AWS organization, AWS doesn't propagate the context, and authorization falls back to the role.

## Set up trusted identity propagation for IAM Identity Center
<a name="tip-idc-setup"></a>

Trusted identity propagation is turned on at the IAM Identity Center instance, not in Amazon SageMaker Unified Studio. As of November 20, 2026, you can turn on the simplified experience for trusted identity propagation, which reduces setup: you no longer need to configure OAuth scopes or add the `sts:SetContext` permission to role trust policies, and the user's identity context, including the username from your identity source, is carried on every IAM Identity Center access path.

Amazon SageMaker Unified Studio is an entry point application that users sign in to, so it needs an IAM Identity Center integration. In the simplified experience, the downstream analytics services that receive the identity, such as Amazon Athena and AWS Lake Formation, don't need their own application registration. After the simplified experience is turned on for the identity instance, identity propagates automatically for all IAM Identity Center users across all Amazon SageMaker Unified Studio domains that are associated with that instance.

**Note**  
The propagated username comes from the username attribute in your IAM Identity Center identity store. A username can have at most 128 characters and can contain only letters, numbers, spaces, and the characters `_ . : / = + - @`. Before you turn on the simplified experience, review the usernames in your identity store and update any that don't meet these requirements; otherwise, affected users can't sign in.

## Control access to your data
<a name="tip-idc-access"></a>

After identity propagation is active, a data owner grants data access based on the user's identity. You can use either of the following approaches:
+ **Group-based access (recommended)** – In services that have their own grant engines, such as AWS Lake Formation and Amazon S3 Access Grants, grant access directly to IAM Identity Center groups. When a user's group membership changes in your identity source, their access changes with it, so you don't have to update grants when someone joins or leaves a team.
+ **Username-based access** – Grant access to an individual user by username, in AWS Lake Formation and Amazon S3 Access Grants or in IAM policy conditions. Because these grants name individual users, you update them when someone joins, leaves, or is renamed.

AWS CloudTrail records the individual user, including the username, behind each request. For more information, see [Auditing with AWS CloudTrail](tip-auditing-cloudtrail.md).

## Background sessions
<a name="tip-idc-background"></a>

Services that support the simplified experience can use user background sessions so that long-running jobs and sessions in Amazon SageMaker Unified Studio continue after a user signs out. User background sessions are turned on by default for new IAM Identity Center instances, with a default duration of 7 days. An existing instance keeps its current background session setting when you turn on the simplified experience.

## More information
<a name="tip-idc-more-info"></a>

For the full configuration procedure, including turning on the simplified experience, username requirements, the available context keys, and the AWS CloudTrail identity context fields, see [Simplified experience for trusted identity propagation](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html) in the *AWS IAM Identity Center User Guide*.

**Note**  
If your IAM Identity Center instance hasn't turned on the simplified experience for trusted identity propagation, you can turn on identity propagation through a project profile instead. For more information, see [Setting identity in project profiles](setting-identity-in-project-profiles.md).