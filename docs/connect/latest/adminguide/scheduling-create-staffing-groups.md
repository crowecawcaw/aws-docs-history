

# Create groups and rules for staffing and scheduling in Connect Customer

A *staffing group* is a group or team of agents who are skilled to take specific types of contacts. 

You add agents who need a schedule generated for them, and supervisors who manage agent schedules. You can also add rules that apply at the staffing group level, such as the minimum staff required and the minimum working hours per day or week for the group. 

For example, say your contact center opens at 9AM but the forecast says no contacts arrive between 9-9:30AM. You can add a rule that says, despite what the forecast predicts, there should be a minimum of one agent during this time. 

If you don't have a shift start time rule, then the schedule is built using the predictions from the forecast.

For a list of staffing group limits, see [Forecasting, capacity planning, and scheduling feature specifications](feature-limits.md#forecasting-cap-planning-scheduling-specs).

## Example
<a name="example-staffing-groups"></a>

For example, you might create one staffing group named General Enquiry, and another named Tier 2 Support. Because you map one or more staffing groups to a forecast group, here's how you would create staffing groups in this case:

1. Group all General Enquiry queues to a General Enquiry forecast group.

1. Map the General Enquiry forecast group to multiple staffing groups that have agents who can take general enquiry contacts.

## Important things to know
<a name="important-things-to-know-staffing-groups"></a>
+ Every agent must be in a staffing group in order for a schedule to be generated for them. You can add and remove agents in between schedule cycles and manually add shifts. 
+ Even after an agent is in a staffing group, you can assign them their own shift profile by using the **Staff rules** tab. The agent-level shift profile overrides the profile set at the staffing group level. For more information, see [Create staff rules for scheduling in Connect Customer](scheduling-create-staff-rules.md).
+ If a user needs to view published agent schedules from the **Published** calendar view, then the user must be added to the staffing group as a supervisor. 
+ A user cannot be an agent in one staffing group AND a supervisor in another staffing group.
+ When you remove an agent from a staffing group, it does not automatically delete their shifts. Adherence will continue to be tracked. If you don't plan on adding them to another staffing group, we recommend removing the shifts for that agent before removing them from the staffing group.

## Create group and add staff
<a name="staffing-groups-add-staff"></a>

1. Log in to the Connect Customer admin website with an account that has security profile permissions for **Scheduling**, **Schedule manager - Edit**. 

   For more information, see [Assign permissions](required-optimization-permissions.md). 

1. On the Connect Customer navigation menu, select **Analytics and optimization**, **Scheduling**.

1. Choose the **Staffing groups** tab, and then choose **Create staffing group**.

1. On the **Create staffing group** page, enter a **Staffing group name** and an optional description. 

1. For **Forecast group**, choose the forecast group to associate with this staffing group. Contacts from the queues in the forecast group will be routed to the agents in this staffing group.

1. For **Primary shift profile**, choose the shift profile that is used for the automated schedule assignment. Optionally, for **Additional shift profiles**, choose the shift profiles that are presented as options to agents during shift bidding.

1. Choose **Add agent** to add agents to this staffing group, and choose **Add supervisor** to add supervisors. Only names for Connect Customer users appear in the list of staff. You can filter the list by agent name, routing profile, or hierarchy group, or turn on **Show only selected** to review your selections. The following image shows the **Add agents** dialog box with six agents selected, listed by first name, last name, and user name.   
![The Add agents dialog box with six agents selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-scheduling-add-staff.png)

1. Choose **Add**. The agents and supervisors appear in the **Staff members** and **Supervisors** lists on the page.

## Add rules
<a name="staffing-groups-add-rules"></a>

To generate a schedule, Connect Customer uses information from the forecast group, which reflects the historical demand pattern for your contact center. With staffing rules, you can specify conditions that must be accounted for in the schedule, regardless of what the forecast predicts.

For example, your contact center opens at 9AM but the forecast says no contacts arrive between 9AM-9:30AM. You can add a rule that, despite what the forecast predicts based on historical demand, there should be a minimum of one agent during this time. This forces Connect Customer to keep one agent in the schedule from 9-9:30AM. In addition, you can add a rule to set the **Working Hours** to start at 9AM, even though the forecast would start it at 9:30AM.

**To add rules**

1. In the **Rules** section, choose **Add rule**, and then for **Rule**, choose the type of rule to create for the staffing group. For example, you can specify:
   + **Minimum staff required**: Specify the minimum number of agents that should be available, despite what the forecast indicates. For example, if the forecast says that you do not need any agents in the first half hour that your contact center opens, you can make sure that there is a minimum of one agent during this time. 
   + **Shift start time: **
     + **Same start time**: This creates schedules with the same shift start time for all staff.
     + **Previous day's start time**: This creates schedules such that for each agent in the staffing group, a shift does not start earlier than previous day's shift.
   + **Working time**: Specify the group's minimum and maximum working hours per day or week. This setting applies to all staff in the staffing group. You can override this setting for individual staff. For instructions, see [Create staff rules for scheduling in Connect Customer](scheduling-create-staff-rules.md). 
   + **Minimum rest between shifts**: Specify the minimum number of hours of rest period a staff should receive between the end of one shift and start of next shift. This setting applies to all staff in the staffing group. You can override this setting for individual staff.
   + **Consecutive working days**: Specify the minimum and maximum consecutive days each staff in the staffing group should be scheduled for. This setting applies to all staff in the staffing group. You can override this setting for individual staff.
   + **Maximum consecutive day of the week worked**: For each day of the week, specify if staff should not be scheduled for more than the defined number of times consecutively. For example, do not schedule staff for more than 2 Sundays in a row. This setting applies to all staff in the staffing group.
   + **Minimum consecutive rest period per week**: Specify the rest period (in hours or days) a staff should receive each week. This setting applies to all staff in the staffing group. 

1. Choose **Create**. If you're editing an existing staffing group, choose **Save**.