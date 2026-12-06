

# Moving from legacy to enhanced trusted identity propagation

You don't need to migrate your existing Lake Formation permissions. After you enable enhanced trusted identity propagation, grants to Identity Store user and group IDs continue to apply, and you can add grants to user names and group names. Both kinds of permissions coexist and continue to work.

**To move to enhanced trusted identity propagation**

1. Enable enhanced trusted identity propagation in IAM Identity Center. For more information, see [Using enhanced trusted identity propagation with IAM Identity Center](tip-enhanced-identity-center.md).

1. Make new grants to user names and group names, such as `user:{{mary_major@example.com}}` and `group:{{data-analysts}}`.

1. Verify that users can access their data, and that CloudTrail events show user names. For more information, see [Auditing user access in CloudTrail logs](identity-center-ct-logs.md).

1. Remove data grants from carrier roles after per-user access works. Because Lake Formation combines carrier role grants with user grants, a carrier role grant gives every user of the role the same access. For more information, see [How Lake Formation combines user and carrier role permissions](tip-how-it-works.md#tip-grant-union).

Your existing Lake Formation connection with IAM Identity Center and your grants to Identity Store user and group IDs continue to work with legacy trusted identity propagation features. Keep them in place while you add grants to user names and group names.

**Note**  
When you move from legacy to enhanced trusted identity propagation, Lake Formation uses only grants to users and groups by default, and ignores carrier role grants. For more information, see [Using only user and group permissions](tip-idp-settings.md#tip-idp-settings-union).

**Important**  
To avoid interrupting access, verify per-user access before you remove grants from carrier roles.