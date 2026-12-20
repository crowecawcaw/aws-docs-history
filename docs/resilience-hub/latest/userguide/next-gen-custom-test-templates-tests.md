

# Creating a test from a custom test template

You create a test from a custom template the same way as from a recommended template, from your service's **Testing** tab or with `CreateTest`. Each service can have one test for each template. The fault actions, evaluation criteria, and test duration come from the template version, so you don't set them on the test.

You provide the following:
+ **Template version** (optional) – The version to create the test from. Without it, the test uses the latest version.
+ **Location to impair** – Depends on the template's test boundary:


<table>
<thead>
  <tr><th>Test boundary</th><th>Parameters</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td>Single AZ</td><td><code>availabilityZone</code></td><td>The ID of the Availability Zone to impair, such as <code>use1-az1</code>. The test runs in the Region of that Availability Zone.</td></tr>
  <tr><td>Single Region</td><td><code>region</code></td><td>The Region to impair.</td></tr>
  <tr><td>Multi-Region</td><td><code>primaryRegion</code>, <code>secondaryRegion</code></td><td>The impaired Region and the recovery Region. They must be different.</td></tr>
</tbody>
</table>

+ **Success alarms** – CloudWatch alarms that decide whether the test passes, as described by the template's evaluation criteria. At least one is required.
+ **Execution role** – The IAM role that the next generation of Resilience Hub uses to run the fault actions. For more information, see [Execution roles for custom test templates](next-gen-resilience-testing-iam-custom.md).
+ **Stop conditions and logs** (optional) – The same as for recommended tests. For more information, see [Configuring a test](next-gen-resilience-testing-configuring.md).

When you create or update the test, the next generation of Resilience Hub checks the following:
+ The Availability Zone or Regions are ones your service is deployed in.
+ If the template uses RTO evaluation criteria, the service's resilience policy has the RTO the test needs (Multi-AZ RTO for Single AZ and Single Region, Multi-Region RTO for Multi-Region), and the RTO isn't longer than the test duration.
+ SSM documents you own are in the test's Region.

**To create a test from a custom test template (CLI)**

```
aws resiliencehubv2 create-test \
  --service-arn "{{service-arn}}" \
  --test-template-arn "{{template-arn}}" \
  --test-template-version 2 \
  --parameters '{"availabilityZone": ["use1-az1"]}' \
  --role-name {{execution-role-name}} \
  --region {{region}}
```

Then add the success alarms with `PutTestSources`, as for a recommended test.