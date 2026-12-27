

# Set up shift rotation patterns in Connect Customer

Use shift rotation patterns to create a set of shift profiles that are rotated based on sequential order and a defined set of weeks. The shift rotation pattern includes the rotation step, shift profile, the time zone assigned to the shift profile, and a duration defined in weeks. 

This topic explains how to:
+ Set up a shift rotation pattern. In our example, the pattern contains at least 2 shift profiles, a start date, and a duration in weeks.
+ Assign agents to those shift rotations and to a starting step.
+ Generate schedules that use the shift rotation patterns assigned to agents.

**Tip**  
For the maximum number of shift rotation patterns per instance and other feature specifications, see [Forecasting, capacity planning, and scheduling feature specifications](feature-limits.md#forecasting-cap-planning-scheduling-specs).

## Set up shift rotation patterns
<a name="setup-shift-rotations"></a>

1. Log in to the Connect Customer admin website with an account that has security profile permissions for **Scheduling, Schedule manager - Edit**. 

1. On the Connect Customer navigation menu, select **Analytics and Optimization**, **Scheduling**. 

1. On the **Scheduling** page, choose the **Rotation patterns** tab, and then choose **Create shift rotation pattern**.

1. On the **Add shift rotation pattern** page, complete the following boxes:
   + **Shift rotation pattern name** and **Description (optional)**
   + **Start date**: The start date will be used as the reference point to rotate to the next shift in the pattern. 
   + **Define rotation**: For each rotation step, choose the **Shift profile** and the **Duration (weeks)**. The **Time zone** comes from the shift profile. To add a step, choose **Add rotation step**. To change the order of the steps, drag them.

   The following image shows an **Add shift rotation pattern** page. This pattern has two rotation steps, each 1 week long.  
![The Add shift rotation pattern page with two rotation steps, each one week long.](https://docs.aws.amazon.com/connect/latest/adminguide/images/shift-rotation-add.png)

    For example, if you set the start date to January 1, and the first rotation step is 1 week, the second rotation step will take place on January 8. You can add up to 51 additional steps and each step can be up to 51 weeks. 

1. On the **Add shift rotation pattern** page, choose **Save**.

## Assign agents to shift rotation patterns
<a name="assign-agents-shift-rotations"></a>

You assign agents to shift rotation patterns on the **Scheduling**, **Staff rules** page. There are two ways you can update the shift rotation pattern of an agent:
+ Individually, on the **Staff rules** page. This is a simple way to apply shift rotation patterns or staff rules overrides to up to 50 agents at the same time. 
+ In bulk, by uploading a .csv file.

These options are discussed next.

### Assign individual agents to shift rotation patterns
<a name="individual-agents-shift-rotations"></a>

1. On the **Staff rules** page, select the agents. In the **Shift profile** section, for **Shift profile override**, choose **Shift rotation pattern**.

1. Choose the agent's **Shift rotation pattern** and **Starting step**. The following image shows the **Weekly early-late swing** pattern with a starting step of **Step 1**.  
![The Shift profile section of the edit panel on the Staff rules tab.](https://docs.aws.amazon.com/connect/latest/adminguide/images/shift-rotation-apply.png)

1. When complete, choose **Save**.

### Bulk upload shift rotation pattern assignments
<a name="bulk-agents-shift-rotations"></a>

When managing a larger number of agents, use the bulk upload option to set the shift profile override, shift rotation pattern, and starting step in a .csv file.

**Note**  
Make sure that your pop-up blocker is off so you can download the .csv file template.
+ On the **Staff rules** page, choose one of the following options:
  + **Download**, and then under **Download snapshot**, choose **Shift profile override** to download a snapshot of existing shift rotation pattern assignments for your agents.
  + **Download**, and then under **Download template**, choose **Shift profile override** to download a blank .csv file.

  The following image shows an example **Staff rules** page, and the option to download a snapshot of existing shift rotation pattern assignments for your agents.  
![The Download menu on the Staff rules tab, with the Download template and Download snapshot groups.](https://docs.aws.amazon.com/connect/latest/adminguide/images/shift-rotation-download.png)

  The .csv templates contain key fields that you can update:
  + Login name
  + Shift profile name
  + Shift rotation pattern name
  + Shift rotation starting step

**Note**  
In the .csv template, you can't populate column B and column C in the same row. That is, you can't set both the SHIFT\_PROFILE\_NAME and SHIFT\_ROTATION\_PATTERN\_NAME for an agent in the same .csv file. You can set only one.   
To set the shift profile name for the agent, add it to column B and leave columns C and D blank.
To set the shift rotation pattern for an agent, set columns C and D, and leave column B blank, as shown in the following image. 

![The template with a sample shift rotation pattern name in column C and shift rotation in column D.](https://docs.aws.amazon.com/connect/latest/adminguide/images/shift-rotation-csv.png)


### Upload shift rotation and shift profiles
<a name="upload-agents-shift-rotations"></a>

To upload a .csv file that contains shift rotation overrides, on the **Staff rules** page, choose **Upload data**, **Shift profile override**, as shown in the following image. In the **Upload shift profile override data** dialog box, choose **Choose file**, select your .csv file, and then choose **Submit**.

![The Staff rules page, the Upload data option.](https://docs.aws.amazon.com/connect/latest/adminguide/images/shift-rotation-upload.png)


If there is a problem with your .csv file, Connect Customer displays an error message and doesn't let you submit the file. Choose **Show details** to see the row and column of each mismatch. This makes it easier for you to troubleshoot your file uploads. The following image shows example error messages.

![Error messages when a .csv file upload does not have the correct format.](https://docs.aws.amazon.com/connect/latest/adminguide/images/shift-rotation-error-handling.png)


After the .csv file is uploaded, a banner is displayed indicating that the data is being loaded into agent scheduling. That process can take up to 10 minutes for thousands of agents. The banner automatically refreshes when the shift profile override data has been successfully processed. This means the data has been loaded into agent scheduling. 

## Generate schedules that use shift rotation patterns
<a name="generate-schedules-shift-rotations"></a>

1. On the **Scheduling** page, choose **Schedule manager**, **Generate new**, **Schedule**.

1. Enter a name of the schedule, and an optional description.

1. In the **Details** section, for **Select forecast group**, choose the forecast group that you want to schedule. 

   The **Generate schedule** page is automatically updated with the data for that forecast group. It displays a table of the agents in the forecast group, with their staffing group, demand groups, shift profile, and shift rotation pattern, as shown in the following image.   
![The agent table on the Generate schedule page.](https://docs.aws.amazon.com/connect/latest/adminguide/images/shift-rotation-generate.png)

## Remove a shift rotation pattern
<a name="remove-shift-rotation-patterns"></a>

Before you can remove a shift rotation pattern, you must first remove all agents linked to the shift rotation pattern. You can unset up to 50 agents by using the **Staff rules** page.

You can also use the bulk upload and download to quickly unset hundreds or even thousands of agents.