

# Re-run a capacity plan in Connect Customer

Re-run a capacity plan to calculate it again with your latest inputs. A re-run replaces the plan results with new ones. The previous results stay available until the new results are ready. If the re-run fails, you keep the previous results.

## When you can re-run a plan
<a name="rerun-capacity-plan-conditions"></a>

The **Re-run plan** option is available only when both of the following are true:

1. The plan is not published and is not being generated. You can re-run a plan that finished generating or that failed.

1. At least one input of the plan changed since Connect Customer last generated it.

The following changes make a plan available for a re-run:
+ A scenario that the plan uses was changed.
+ You or another user published a new forecast for the forecast group of the plan. For a Hiring plan, this is a long-term forecast. For a Scheduling plan, this is a short-term forecast.
+ You changed the scenario, the forecast group, or the start or end date on the plan page, and you didn't re-run the plan yet.
+ You added, removed, or renamed a demand group of the forecast group, or you changed which scenario a demand group uses.

The following image shows a plan with changed demand groups. A message above the scenario rows says that the demand groups changed after Connect Customer generated the plan, and a demand group that you removed stays in its row, marked as deleted.

![Plan page with changed demand groups.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-stale-demand-groups.png)


When you open a plan that has one of these changes, the **Re-run plan** option in the **Actions** menu is available, and the page tells you what changed. For example, if you changed a scenario, the page shows *The scenario "Peak season" has been updated. Please consider clicking "Rerun plan" under Actions to see the latest plan outputs.* If you save a scenario without changing any value, the plan doesn't become available for a re-run.

The following image shows the plan page with the Actions menu open. The Re-run plan option is available.

![Plan page Actions menu with Re-run plan available.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-rerun-plan-page.png)


## When you can't re-run a plan
<a name="rerun-capacity-plan-unavailable"></a>

The **Re-run plan** option is not available in the following cases:

The following image shows the Actions menu on the Capacity Plans tab. The Re-run plan option is not available for the selected plan.

![Actions menu with Re-run plan not available.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-rerun-plan-unavailable.png)

+ Nothing changed. The option is not available, and the list page shows: *Cannot be re-ran. There are no changes from the forecasted group, scenario inputs, and capacity plan inputs.*
+ The plan is published. You can't re-run or edit a published plan. Generate a new plan instead. The list page shows the same message as when nothing changed.
+ The plan is still being generated.
+ A headcount and shrinkage upload, or another data upload, is in progress. The page shows: *A data upload is in progress. Plan generation is temporarily unavailable.* Try again when the upload is complete.
+ The forecast group of the plan was deleted.
+ The forecast group now has demand groups and the plan was generated without them, or the reverse. On the list page, the option shows: *Open the plan to choose a scenario for each demand group first.*
+ You selected no plan, or more than one plan.

## To re-run a plan
<a name="how-to-rerun-capacity-plan"></a>

1. On the **Capacity Plans** tab, choose the name of the plan.

1. If you want to change the plan, change the start or end date, select a different scenario, or change the scenario of a demand group.

1. Choose **Actions**, **Re-run plan**.

1. Review the confirmation message. The plan results are replaced after the re-run. To keep the current results, download the plan first. Then, in the dialog, choose **Confirm**.

   The following image shows the Confirm re-run dialog, with the Cancel and Confirm buttons.  
![Confirm re-run dialog.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-rerun-confirm.png)

A re-run takes up to 10 minutes. You can leave the page while the plan is in progress. When the plan is ready, its status changes from **In Progress** to **Unpublished**. If the page shows validation errors, for example because a forecast is not published, fix them and try again.