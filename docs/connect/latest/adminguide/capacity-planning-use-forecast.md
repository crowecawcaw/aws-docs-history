

# Create capacity plans using forecasts and scenarios in Connect Customer

Before you can create a capacity plan, you must create a planning scenario and publish the forecasts required for your plan type. Hiring plans require a published long-term forecast and a published short-term forecast. Scheduling plans require only a published short-term forecast. For more information about forecast requirements, see [Forecast requirements by plan type](capacity-planning-plan-types.md#capacity-planning-plan-types-forecast-requirements).

Connect Customer uses the forecasts and planning scenarios as inputs for creating the capacity plan. If you haven't yet created a forecast and planning scenario, see [Getting started with forecasting](forecasting.md#getting-started-forecasting) and [Create capacity planning scenarios in Connect Customer](capacity-planning-create-scenarios.md). 

## How to create a capacity plan
<a name="how-to-create-capacity-plan"></a>

1. Navigate to the **Capacity Plans** tab, and choose **Generate Plan**.

1. For **Plan type**, choose the type of capacity plan to generate:
   + Choose **Hiring plan** for long-term FTE estimates focused on hiring requirements. This requires a forecast group with both published long-term and short-term forecasts.
   + Choose **Scheduling plan** for interval-level headcount requirements focused on scheduling and resource allocation. This requires a forecast group with a published short-term forecast only. The plan start and end dates must fall within the short-term forecast date range.

   For both plan types, you can enter a total shrinkage percentage in the **Shrinkage** field in the **Scenario inputs** section. For more information, see [Create capacity planning scenarios](capacity-planning-create-scenarios.md).

1. Provide the plan name, description, forecast group (which has the published forecasts required for your selected plan type), start/end date, and plan scenario. The following image shows example values for these fields.

   The following image shows the Generate Plan page. It has the plan inputs and the Scenarios by demand group section, with a scenario and its demand groups in each row.  
![Generate Plan page with scenario rows.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-create-plan.png)

1. If the forecast group you chose has demand groups, the page shows a **Scenarios by demand group** section instead of a single scenario field. The **Demand groups to assign** list shows the demand groups that are not in a row yet. Each row has one scenario and the demand groups that use it. For each row, choose a scenario, and then choose the demand groups it applies to. To see the inputs of a scenario, choose **View scenario inputs**. Choose **Add row** to add a row, or **Remove** to delete one.
   + Every demand group of the forecast group must be in exactly one row. You can't generate the plan until each demand group is in a row.
   + You can't have more rows than the forecast group has demand groups.
   + This applies to both Hiring plans and Scheduling plans. If the forecast group has no demand groups, you choose one scenario for the whole forecast group, as before.

   For more information about demand groups, see [Multi skill forecasting in Connect Customer](multiskill-forecasting.md).

1. Choose **Generate Capacity Plan**.

1. To quickly identify the plan that is in processing, choose **Last Computed** to sort the table list. In the following image, the status of the plan is **In Progress**.

   The following image shows the Capacity Plans tab with a list of plans and their status.  
![Capacity plans with their names and statuses.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-in-progress.png)

   It usually takes between 5-10 minutes for the plan to be generated. If the plan generation fails, check the forecasts for the selected forecast group, and then generate the capacity plan again. For Hiring plans, try publishing the selected long-term forecasts. For Scheduling plans, confirm that a short-term forecast is published and that it covers the plan date range.