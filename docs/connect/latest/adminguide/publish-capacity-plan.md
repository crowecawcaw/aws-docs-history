

# Publish a capacity plan in Connect Customer

When you are satisfied with the results of a capacity plan, publish it to mark it as final. You can keep many plans in Connect Customer. Only the plans that you publish show a published date and the name of the person who published them, so you can tell your final plans from your drafts.

## Before you publish
<a name="publish-capacity-plan-requirements"></a>
+ Your security profile must have **Analytics**, **Capacity planning - Publish** permission. For more information, see [Assign permissions](required-optimization-permissions.md).
+ The plan must have finished generating. You can't publish a plan that is in progress or that failed.
+ The plan must show the latest results. If a re-run is running, wait for it to complete before you publish.

Connect Customer doesn't check whether the plan is out of date. If a plan shows that its scenarios, forecasts, or demand groups changed, re-run the plan before you publish it.

## To publish a plan
<a name="how-to-publish-capacity-plan"></a>

1. On the **Capacity Plans** tab, choose the name of the plan.

1. Review the plan results.

1. On the plan page, choose the **Publish plan** button.

1. In the **Confirm Publish** dialog, read the message, and then choose **Confirm**.

When publishing is complete, a message confirms that the plan was published. If the plan changed while you had the page open, for example because a re-run started, refresh the page and try again when the plan is complete.

The following image shows the Confirm Publish dialog, with the Cancel and Confirm buttons.

![Confirm Publish dialog.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-publish-confirm.png)


## After you publish a plan
<a name="publish-capacity-plan-after"></a>
+ You can't edit or re-run the plan. The plan inputs are read-only. To make changes, generate a new plan.
+ You can still view and download the plan.
+ If you later change a scenario that the plan used, or if new forecasts are published, the plan page suggests that you generate a new plan. The published plan doesn't change.
+ Connect Customer doesn't have an option to unpublish a plan. You can delete a published plan.

On the **Capacity Plans** tab, a published plan shows the date of publication in the **Published Date** column and your login name in the **Published By** column. These columns are empty for plans that are not published.