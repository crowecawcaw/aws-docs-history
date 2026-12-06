

# Test Agentic CX Designer applications from the Agentic CX Designer console

If you build applications in Agentic CX Designer, you can create and run test cases that use a synthetic customer without leaving the Agentic CX Designer console. This enables you to validate each application in the same place you build it. A test case you create in the Agentic CX Designer console is an Connect Customer test case. It starts at the `AgenticCXSimulationEntryFlow` system-managed flow, and it appears on both the Test case management page and under the Test tab for the Agentic CX Designer application.

## What do you need before you start?
<a name="testing-simulation-agentic-cx-console-prereqs"></a>

A deployed application  
The test runs against the application version deployed to the alias you select, so deploy your changes before you run the test.

Permissions  
Access to Agentic CX Designer, Test Cases permissions in your security profile, and Agentic CX Designer permissions. For more information about Connect Customer console permissions, see [Assign permissions to create and run tests in Connect Customer](required-permissions.md).

Limits  
The same concurrency, queue, and 5-minute duration limits apply as for any other test cases created in the Connect Customer console. For more information, see [Execute test cases](testing-simulation-execute-test-cases.md).

## Agentic CX Designer permissions
<a name="testing-simulation-agentic-cx-console-permissions"></a>

Permissions to manage and run Simulation test cases in Agentic CX Designer must be configured in Admin Hub. Under **Roles**, **Applications**, **Test**, users configure permissions for Simulation test case actions:
+ Admins can control per-operation permissions for the Simulation test case Manage and Run APIs.

![Admin Hub role permissions with the Applications section expanded to Test.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-acxd-admin-hub-role.png)


![Admin Hub permission toggles for the simulation test case Manage and Run operations.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-acxd-admin-hub-permissions.png)


## How do you create an AI-driven simulation test case in the Agentic CX Designer console?
<a name="testing-simulation-agentic-cx-console-create"></a>

**To create an AI-driven simulation test case**

1. Open the Agentic CX Designer console, and open the workspace that contains your application.

1. Open the application you want to test, and choose the **Test** tab.

1. Select **AI driven simulations** from the left panel, and then choose **New test case**.

1. Configure the scenario and persona for the synthetic customer. For more information, see [Synthetic customer](testing-simulation-synthetic-customer.md) and [Write effective scenarios and personas](testing-simulation-write-scenarios-personas.md).

1. On the **Settings** tab, choose the channel and configure the Agentic CX session settings and any context variables the application expects.

1. Save the test case.

![The Agentic CX Designer console Test tab with AI driven simulations selected and the New test case dialog open.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-acxd-console-new-test-case.png)


![The Agentic CX Designer console simulation panel showing the Persona section.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-acxd-console-persona.png)


![The Agentic CX Designer console simulation panel showing the Scenario section.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-acxd-console-scenario.png)


## How do you run the test and review the results?
<a name="testing-simulation-agentic-cx-console-run"></a>

**To run the test and review results**

1. On the application's **Test** tab, choose the test case, and then choose **Run test**.

1. When the run ends, review the outcome, whether the expected outcome was reached and why, the result of each check, and the full conversation transcript.

![A completed test run result showing the outcome, metrics, persona, and expected outcome.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-run-result-retail-demo.png)


## Where else do these test cases appear?
<a name="testing-simulation-agentic-cx-console-appears"></a>

Test case management  
Test cases you create in the Agentic CX Designer console appear on the Test case management page in the Connect Customer console, with Agentic CX Designer as the starting point. You can view, edit, and run them there.