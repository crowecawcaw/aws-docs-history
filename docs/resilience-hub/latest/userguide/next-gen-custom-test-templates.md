

# Custom test templates

The AWS recommended test templates cover the failure modes that are common to most architectures. If your services have failure modes of their own, or you must prove specific recovery scenarios to meet compliance requirements, you can create a custom test template.

A custom test template defines what to impair: the AWS FIS actions to run, their parameters, and the order they run in. It isn't tied to a service. You create it once and then create tests from it for any compatible service, the same way you create tests from a recommended template. When you create a test, you choose the service, the Availability Zone or Regions to impair, the success alarms, and the execution role.

Next generation Resilience Hub still manages the rest of the test for you. It discovers the resources each action targets, evaluates the result against your success criteria and resilience policy, and produces a test report for each run.

Runs of tests created from custom test templates don't count toward the test run success rate signal of the resilience score. For more information, see [Signals](next-gen-resilience-score-signals.md).

The following table compares custom test templates with recommended test templates.


| Feature | Recommended test templates | Custom test templates | 
| --- | --- | --- | 
| Created by | AWS | You | 
| Fault actions and parameters | Defined by AWS. You can set some parameters, such as dependencies to block, when you create a test. | Defined by you in the template. They're used exactly as written for every test created from the template. | 
| Test duration | Set when you create a test | Calculated from the template's fault actions | 
| Availability Zone or Regions to impair | Set when you create a test | Set when you create a test | 
| Target resources | Discovered in your service at the start of each run | Discovered in your service at the start of each run | 
| Versions | Managed by AWS | Each change to the fault actions or evaluation criteria creates a new version | 
| Visibility | Every account | The account that created it, or every account in your organization if you share it | 
| Tags | Not supported | Supported | 
| Resilience score | Runs count toward the test run success rate signal | Runs don't count toward the score | 

There is no charge for custom test templates. Test runs are charged based on AWS FIS action-minute pricing, the same as for recommended tests. For details, see [AWS Fault Injection Service pricing](https://aws.amazon.com/fis/pricing/) on the AWS website.

**Note**  
A custom test template isn't an AWS FIS experiment template. Next generation Resilience Hub reads your template at the start of each run and builds a new AWS FIS experiment from it, with the resources discovered in your service and the Region or Availability Zone set on the test. You can't import an existing AWS FIS experiment template.

**Topics**
+ [Creating a custom test template](next-gen-custom-test-templates-create.md)
+ [Fault actions and parameters](next-gen-custom-test-templates-actions.md)
+ [Ordering fault actions](next-gen-custom-test-templates-sequencing.md)
+ [Updating a custom test template and managing versions](next-gen-custom-test-templates-versions.md)
+ [Creating a test from a custom test template](next-gen-custom-test-templates-tests.md)
+ [Deleting a custom test template](next-gen-custom-test-templates-delete.md)
+ [Permissions to manage custom test templates](next-gen-custom-test-templates-permissions.md)