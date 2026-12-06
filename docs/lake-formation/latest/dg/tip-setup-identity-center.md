

# Granting permissions to IAM Identity Center users and groups

When users sign in through AWS IAM Identity Center, enable enhanced trusted identity propagation once in IAM Identity Center, and then grant Lake Formation permissions to user names and group names. You don't need to connect Lake Formation with IAM Identity Center or register an application, and CloudTrail logs and the Lake Formation console show user names instead of Identity Store IDs.

If you already use legacy trusted identity propagation, your existing grants continue to work after you enable enhanced trusted identity propagation. For more information, see [Moving from legacy to enhanced trusted identity propagation](tip-migrating-grants.md).

**Topics**
+ [Using enhanced trusted identity propagation with IAM Identity Center](tip-enhanced-identity-center.md)
+ [Moving from legacy to enhanced trusted identity propagation](tip-migrating-grants.md)
+ [Managing legacy trusted identity propagation with IAM Identity Center](tip-legacy-identity-center.md)