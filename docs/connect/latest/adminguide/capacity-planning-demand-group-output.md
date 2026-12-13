

# View capacity plan output by demand group in Connect Customer

If you generated a plan for a forecast group that has demand groups, you can choose which demand groups the plan output shows. Use the **Grouping or demand group** filter in the **Filter displayed data** section. It is the same for Hiring plans and Scheduling plans.
+ Choose one demand group to see the results for only that demand group, with the channels and goals of its own scenario.
+ Choose several demand groups, a grouping, or all demand groups to see their results added together. For more information about groupings, see [Combine demand groups into a grouping](#capacity-planning-groupings).

Some numbers can't be added together, for example average handling time, occupancy, and overtime and voluntary time off rates. When you view several demand groups together, the page leaves them out:
+ For Hiring plans, the **Staffing rates** section shows a message instead of a graph, and the **Hiring plan data** table is blank for forecasted average handling time, gap percentage, required overtime, required VTO, and forecasted occupancy.
+ For Scheduling plans, the **Optimization target performance** section shows a message instead of a graph, because service level, average speed of answer, and average time to complete depend on how the contacts of each demand group are routed. The **Scheduling plan data** table is blank for the metrics that can't be added together.

To see these numbers, choose one demand group.

## Combine demand groups into a grouping
<a name="capacity-planning-groupings"></a>

A grouping is a name you give to a set of demand groups so that you can view their combined results in one step. For example, you can combine the demand groups for all of your card products into a grouping named Cards. To create or change groupings, use the settings icon next to the **Grouping or demand group** filter on the plan page. The **Manage groupings** dialog opens. Choose **Add grouping**, enter a name, choose its demand groups, and then choose **Save**.
+ A demand group can be in only one grouping.
+ Each grouping needs a name, and no two groupings can have the same name.
+ If you later remove a demand group from the forecast group, it is taken out of its grouping. A grouping that becomes empty is removed.

The following image shows the Manage groupings dialog, with the Add grouping button and the Save and Cancel buttons.

![Manage groupings dialog.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-groupings.png)


**Groupings are saved in your browser only**  
Your web browser saves groupings only. They are not part of the capacity plan, they are not shared with other users, and they are not included in downloaded files. If you clear your browser data, or if you open Connect Customer in a different browser or on a different computer, your groupings are not there. Create them again when this happens.

## When your demand groups change
<a name="capacity-planning-demand-groups-change"></a>

If you change the demand groups of a forecast group after you generate a plan (add, remove, or rename a demand group), the plan page shows that the plan is out of date and lists each change. A demand group that was deleted stays in its row, marked as deleted, until you remove it. To update the plan, update the scenario rows, and then re-run the plan. If the plan is published, generate a new plan instead.

You can also compare two capacity plans by demand group. For more information about comparing plans, see [Compare two capacity plans](compare-capacity-plans.md).