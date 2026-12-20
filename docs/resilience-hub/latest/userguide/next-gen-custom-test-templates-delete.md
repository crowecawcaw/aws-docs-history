

# Deleting a custom test template

Deleting a custom test template deletes all of its versions. You can't delete a single version.

Tests created from the template aren't deleted, and their past test runs and reports stay available. You can't start new runs of those tests. If the template was shared with your organization, this also applies to the tests that member accounts created from it. Delete the tests you no longer need.

```
aws resiliencehubv2 delete-test-template \
  --test-template-arn "{{template-arn}}" \
  --region {{region}}
```