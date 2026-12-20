

# Sharing custom test templates across your organization

From the management account or a delegated administrator account, you can share a custom test template with the member accounts in your organization. Service owners in those accounts can then create tests from it for their own services, so your organization tests the same scenarios without each account maintaining its own copy. For more information about custom test templates, see [Custom test templates](next-gen-custom-test-templates.md).

To share a template, AWS Organizations trusted access for the next generation of Resilience Hub must be enabled, and you must call from the management account or a delegated administrator account.

A shared template stays in the account that created it. Only that account can create new versions of it, update it, delete it, or stop sharing it. Member accounts can view every version of the template. They can create or update tests only on the latest version. Turning sharing on or off takes effect immediately and doesn't create a new version.

**Sharing a template**

In the console, select **Enable organization access** when you create the template, or choose **Enable organization access** on the template's details page.

The following AWS CLI command shares the template when you create it:

```
aws resiliencehubv2 create-test-template \
  --name org-az-instance-loss \
  --description "Stops instances in one Availability Zone" \
  --test-boundary AVAILABILITY_ZONE \
  --evaluation-criteria RTO \
  --actions file://actions.json \
  --sharing-enabled
```

The following AWS CLI command shares an existing template:

```
aws resiliencehubv2 update-test-template \
  --test-template-arn "arn:aws:resiliencehub:us-east-1:111122223333:test-template/org-az-instance-loss:{{template-id}}" \
  --sharing-enabled
```

**Using a shared template in a member account**

Member accounts see shared templates on the **Test templates** page. The following AWS CLI command lists the templates that other accounts share with you:

```
aws resiliencehubv2 list-test-templates --source CROSS_ACCOUNT
```

The following AWS CLI command creates a test from the shared template's ARN. The test uses the template's latest version:

```
aws resiliencehubv2 create-test \
  --service-arn "arn:aws:resiliencehub:us-east-1:444455556666:service/{{service-id}}" \
  --test-template-arn "arn:aws:resiliencehub:us-east-1:111122223333:test-template/org-az-instance-loss:{{template-id}}" \
  --parameters '{"availabilityZone": ["use1-az1"]}' \
  --role-name {{execution-role-name}}
```

When the owning account creates a new version, tests in member accounts keep running the version they were created from. To use the new version, the test owners update their tests.

**Stopping sharing**

To stop sharing, choose **Disable organization access** in the console, or run `update-test-template` with `--no-sharing-enabled`. Member accounts can no longer see the template or start new runs of the tests they created from it. Their tests and past test runs stay available, and they can delete the tests they no longer need. The following AWS CLI command stops sharing a template:

```
aws resiliencehubv2 update-test-template \
  --test-template-arn "arn:aws:resiliencehub:us-east-1:111122223333:test-template/org-az-instance-loss:{{template-id}}" \
  --no-sharing-enabled
```

The same applies when the owning account deletes a shared template.