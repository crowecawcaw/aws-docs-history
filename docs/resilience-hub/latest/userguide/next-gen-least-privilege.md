

# Least privilege recommendations

Follow these recommendations to apply least privilege principles to your Next generation Resilience Hub configuration:

1. **Use ExternalId for cross-account roles** – The `ExternalId` condition in cross-account trust policies prevents confused deputy attacks.

1. **Use Organizations Service-Linked Roles** – Avoid manual cross-account role setup when possible. Service-Linked Roles provide automatically scoped, auditable access.

1. **Scope execution roles to the template's fault actions** – For a test created from a custom test template, grant only the permissions its fault actions need. Review the role again before you move the test to a new template version.

1. **Review shared templates before you use them** – A custom test template shared by your organization runs under the execution role in your account. Review its fault actions and the SSM documents it runs before you create a test from it.

1. **Limit who can share templates** – Only the management account and delegated administrator accounts can share a custom test template. Use IAM policies on `resiliencehub:CreateTestTemplate` and `resiliencehub:UpdateTestTemplate` to control who in those accounts can create and share templates.