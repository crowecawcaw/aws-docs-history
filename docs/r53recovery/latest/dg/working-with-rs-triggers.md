

# Create a trigger for a Region switch plan

If you want to automate recovery for your application in Region switch, you can create one or more triggers for your Region switch plan. Triggers automatically start executing a Region switch plan, based on CloudWatch alarm conditions that you choose.

**Note**  
Your plan's execution role needs permissions to read the CloudWatch alarms that your triggers use and to start the plan execution. For more information, see [Plan execution trigger permissions](security_iam_region_switch_triggers.md).

**Note**  
A trigger always starts a plan execution in graceful mode. You can't configure a trigger to start in ungraceful mode. After the execution starts, you can switch the entire execution to ungraceful mode in the console or with [UpdatePlanExecution](https://docs.aws.amazon.com/arc-region-switch/latest/api/API_UpdatePlanExecution.html). You can switch an individual step with [UpdatePlanExecutionStep](https://docs.aws.amazon.com/arc-region-switch/latest/api/API_UpdatePlanExecutionStep.html).

# To create a trigger for a Region switch plan


1. After you create a plan, on the **Plan details** page, select the **Triggers** tab.

1. Choose **Manage triggers**.

1. Select the workflows that you want to automate execution for, and then choose **Add trigger**.

1. Provide a description for the trigger.

1. Select a CloudWatch alarm, and then select up to 10 CloudWatch alarms to create the conditions for the trigger.

   When you select more than one condition, all conditions must be met before automated execution of the plan will start.

The trigger starts plan execution when a CloudWatch alarm transitions to meet the conditions for the trigger. When the trigger is added to the plan, if the conditions are already met, the plan does not execute, which prevents unintended failover events.

Trigger alarms don't have to be in US East (N. Virginia). They can be in other Regions, such as your plan Regions. For outage detection, use an alarm in a Region other than the one that the workflow deactivates, because an alarm in an impaired Region might not be available. For example, to deactivate us-west-2, use an alarm in us-east-2 on canaries that test your application in us-west-2.

Each trigger has a minimum delay between executions (`minDelayMinutesBetweenExecutions`). The delay counts from the start of the most recent execution of the plan in any of its Regions, manual or automatic. Each trigger compares its own delay against that same execution. If the delay hasn't passed when the alarm conditions are met, the trigger doesn't start an execution, and it doesn't try again later. It can start an execution the next time an alarm transitions to meet its conditions.