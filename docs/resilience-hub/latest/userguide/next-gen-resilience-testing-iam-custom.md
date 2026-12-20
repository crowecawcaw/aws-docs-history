

# Execution roles for custom test templates

You choose the fault actions in a custom test template, so the permissions its execution role needs depend on those actions. Resilience Hub can't create this role for you.

The trust policies are the same as for recommended tests. For a single-account test, see [Single-account execution role](next-gen-resilience-testing-iam-single-account.md). For a multi-account test, see [Multi-account execution roles](next-gen-resilience-testing-iam-multi-account.md). For the permissions policy, grant the permissions that each fault action in the template needs.

To get these permissions in the console, open the role instructions when you create a test from the template. The console lists the permissions for each fault action in the template. Where AWS FIS provides an AWS managed policy for an action, the console names that policy so you can attach it. For other actions, it shows a policy you can copy into the role. In a multi-account test, add these permissions to the target role in each target account.

For the permissions each AWS FIS action requires, see [AWS FIS actions reference](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html).

When the template changes, check the role again before you move a test to the new version. A new version might add actions that need more permissions.