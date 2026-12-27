

# Create staff rules for scheduling in Connect Customer

Use staff rules to specify optional details for individual agents and supervisors, such as their local time zone, start and end dates, and contract details. 

**Note**  
The individual staff rules you specify here override any staffing group rules when their schedule is generated. 

For example, you might set up the staffing group to generate a schedule where everyone works 40 hours per week. In the staff rules, you can choose specific employees to schedule for 20 hours per week.

**Topics**
+ [Create staff rules for individuals](#individual-rules)
+ [Import time off balance for individuals](#scheduling-upload-ic-timeoff)

The following image shows an example of the options that you can set for a staff member on the **Staff rules** tab, in the **Staff details - optional**, **Shift profile**, **Staff contract rules - optional**, and **Demand groups** sections.

![The edit panel for one staff member on the Staff rules tab.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-scheduling-staffrules-tab2.png)


## Create staff rules for individuals
<a name="individual-rules"></a>

1. Log in to the Connect Customer admin website with an account that has security profile permissions for **Scheduling**, **Schedule manager - Edit**. 

   For more information, see [Assign permissions](required-optimization-permissions.md). 

1. On the Connect Customer navigation menu, select **Analytics and optimization**, **Scheduling**.

1. On the **Scheduling** page, choose the **Staff rules** tab, and then search for and select one or more staff members from the **Staff members** list. To narrow the list, you can filter it by staff properties, such as staffing group.
   + If you select one staff member, the edit panel displays all of their staff rules.
   + If you select more than one staff member, under **Select fields to edit**, choose the fields that you want to change. Your changes apply to all the selected staff members.

   The following image of the **Scheduling** page shows the **Staff rules** tab, the list of staff members, and the **Save** button. In this example, the list is filtered to the six staff members in the Tier 1 Support staffing group.  
![The Staff rules tab with one staff member selected and their staff details open.](https://docs.aws.amazon.com/connect/latest/adminguide/images/staff-rules-page1.png)

1. In the **Staff details** section, specify optional details such as:
   + **Time zone**: Render schedules in the local time zone of the agent.
   + **Access to all published schedules**: Select **Yes** to give this user access to all published schedules without being a supervisor in staffing groups. Note that the user still needs **Scheduling, Schedule manager - Edit** permission in their security profile.
   + **Start date** and **End date**: Schedule agents based on respective start and end dates. For example, if someone is starting on May 15th, set this start date as May 15th to make sure that schedules are not generated for this agent before this date.
   + **Eligible to request time-off**: Specify whether this agent is eligible to request time-off.
   + **Eligible to trade shifts**: Specify whether this agent eligible to trade shifts.

1. In the **Shift profile** section, for **Shift profile override**, choose **Shift profile** or **Shift rotation pattern** to define a specific shift profile or shift rotation pattern for the agent. Optionally, for **Additional shift profiles**, choose the shift profiles to present as options to the agent during shift bidding.

1. In the **Staff contract rules** section, define rules that must be applied when scheduling this agent. For example, they must get 2 consecutive days off every week, they cannot work more than 40 hours per week, they must have a gap of 11 hours between consecutive shifts, and more.

1. Choose **Save**. This saves the rules, and makes sure they are applied during the next scheduling cycle.

## Import time off balance for individuals
<a name="scheduling-upload-ic-timeoff"></a>

For the maximum file size that you can upload, see *File size per upload of agent time off data* in [Forecasting, capacity planning, and scheduling feature specifications](feature-limits.md#forecasting-cap-planning-scheduling-specs). 

1. Log in to the Connect Customer admin website with an account that has security profile permissions for **Scheduling**, **Schedule manager - Edit**. 

   For more information, see [Assign permissions](required-optimization-permissions.md). 

1. On the Connect Customer navigation menu, select **Analytics and optimization**, **Scheduling**.

1. On the **Scheduling** page, choose the **Staff Rules** tab.

1. Choose **Download**, and then under **Download template**, choose **Time off balance**. Store the .csv file on your desktop. The template contains three columns: `LOGIN`, `TIME_OFF_ACTIVITY_NAME`, and `TIME_OFF_BALANCE_IN_HOURS`. Add one row for each combination of agent and time off activity. The following example shows the file with data added for two agents:

   ```
   LOGIN,TIME_OFF_ACTIVITY_NAME,TIME_OFF_BALANCE_IN_HOURS
   mmajor,Vacation,80
   mmajor,Sick day,40
   csalazar,Vacation,120.5
   csalazar,Sick day,36
   ```

1. Add data or make changes to the .csv file as needed and then save to your desktop with a new file name.

1. Choose **Upload data**, **Time off balance**, and then upload the .csv file. Connect Customer does the following: 
   + Validates the data and provides details if there are errors.
   + Prompts you for confirmation that you want to upload the data.
   + Uploads the file and displays a confirmation message when complete.

After the .csv file is successfully uploaded, Connect Customer checks the available time off balance when time off requests are submitted. If there is enough time off balance it approves the request. Otherwise, the request is declined.

**Note**  
The time off balance for the requested time off type must be equal to or greater than the duration of the requested time off.