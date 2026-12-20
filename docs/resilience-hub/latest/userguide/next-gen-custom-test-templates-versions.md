

# Updating a custom test template and managing versions

Creating a template creates version 1. To change the fault actions or the evaluation criteria, create a new version. A version can't be changed after it's created, and you can view every version of a template. Each version can have a version description that says what changed. The version description is optional, but you must supply at least one of the fault actions, the evaluation criteria, or a version description when you create a version.

You can change the template's description and its organization access at any time. These changes apply to the template, not to a version, so they don't create a new version. You can't change the name or the test boundary.

A test records the template version it was created from, and copies that version's fault actions, evaluation criteria, and test duration. When a newer version exists, the test keeps running the version it was created from until you update it. The console shows a **New template version available** message on the test.

If you own the template, you can create or update a test on any of its versions. If your organization shared a template with you, you can view every version, but you can create or update tests only on the latest version.

**To create a new version (CLI)**

Supply the fields to change. If you supply the actions, supply the complete list, because it replaces the actions of the latest version.

```
aws resiliencehubv2 create-test-template-version \
  --test-template-arn "{{template-arn}}" \
  --actions '{{actions-json}}' \
  --version-description "Stop instances for 25 minutes" \
  --region {{region}}
```

**To update the description (CLI)**

```
aws resiliencehubv2 update-test-template \
  --test-template-arn "{{template-arn}}" \
  --description "Stops instances in one Availability Zone and observes recovery" \
  --region {{region}}
```

**To list the versions of a custom test template (CLI)**

```
aws resiliencehubv2 list-test-template-versions \
  --test-template-arn "{{template-arn}}" \
  --region {{region}}
```

To view a specific version, add `--test-template-version` with the version number to `get-test-template`. Without it, you get the latest version.

**To move a test to another template version (CLI)**

Set the version number on the test. Next generation Resilience Hub copies that version's fault actions, evaluation criteria, and test duration onto the test, and checks the test against the version again.

```
aws resiliencehubv2 update-test \
  --service-arn "{{service-arn}}" \
  --test-id {{test-id}} \
  --test-template-version 3 \
  --region {{region}}
```

Before you move a test, check that its execution role has the permissions the new version's fault actions need.