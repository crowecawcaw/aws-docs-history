

# Troubleshooting trusted identity propagation

This topic helps you resolve common issues when you grant permissions to users and groups with trusted identity propagation. These issues include access that is denied or broader than expected, and principal or condition formats that Lake Formation rejects. For more information, see [How trusted identity propagation works](tip-how-it-works.md).

**Topics**
+ [AccessDeniedException](#tip-trouble-accessdenied)
+ [A user sees data they weren't granted](#tip-trouble-extra-data)
+ [Not a supported datalake principal identifier format](#tip-trouble-unsupported-format)
+ [Unsupported condition expression](#tip-trouble-unsupported-condition)

## AccessDeniedException
<a name="tip-trouble-accessdenied"></a>

A user who has a grant receives an `AccessDeniedException`. This error usually means that the identity in the session doesn't match the grant, or that the session doesn't carry a user identity.

**To resolve an AccessDeniedException for a user who has a grant**

1. Compare the subject in the `user:` grant with the `subject` in the `onBehalfOf` element of the user's CloudTrail events. Update the grant so that the values match exactly.

1. For a `group:` grant, confirm that the user belongs to the group and that the group name in the grant matches exactly.

1. For a grant with a condition, confirm that the session carries the attribute with the exact key and value.

1. For database operations such as `GetDatabase`, grant `DESCRIBE` on the database. A grant with a condition on a table doesn't give `DESCRIBE` on its database.

1. Confirm that the application calls Lake Formation with a session that carries the user's identity. If the application uses the carrier role only, Lake Formation evaluates the carrier role's permissions.

## A user sees data they weren't granted
<a name="tip-trouble-extra-data"></a>

A grant to the carrier role, a grant to the `IAM_ALLOWED_PRINCIPALS` group, or a grant to `IdpUsers` without a condition applies to the user. Remove data grants from carrier roles, revoke `IAM_ALLOWED_PRINCIPALS` on governed resources, and add conditions to `IdpUsers` grants. For more information, see [How Lake Formation combines user and carrier role permissions](tip-how-it-works.md#tip-grant-union).

## Not a supported datalake principal identifier format
<a name="tip-trouble-unsupported-format"></a>

The principal is misspelled. Use the `user:`, `group:`, or `workload:` prefix, or the exact value `IdpUsers`. For more information, see [Specifying principals in Lake Formation](tip-principals.md).

## Unsupported condition expression
<a name="tip-trouble-unsupported-condition"></a>

The condition reads an attribute with `getTag` without first checking it with `hasTag`, or the condition doesn't start with `context has idp`. For more information, see [Granting permissions based on user attributes](tip-setup-iam-federation.md#tip-abac-idp-attributes).