

# Create a template for an agent's weekly shift in Connect Customer

Use shift profiles to create templates for weekly shifts. The template includes the days of the week worked, the earliest start time and the latest end times the staff can be scheduled, the activities they would do during their shift, and various roles. 

1. Log in to the Connect Customer admin website with an account that has security profile permissions for **Scheduling**, **Schedule manager - Edit**. 

   For more information, see [Assign permissions](required-optimization-permissions.md). 

1. On the Connect Customer navigation menu, select **Analytics and optimization**, **Scheduling**.

1. On the **Scheduling** page, choose the **Profiles** tab, and then choose **Add shift profile**. 

1. On the **Add shift profile** page, enter a **Shift profile name** and a **Description (optional)**, and then choose a **Time zone** for this shift profile. This time-zone configuration will automatically adjust agent shifts for daylight saving changes. For example, an 8AM - 5PM (8:00 - 17:00) shift profile for US/Pacific time-zone will automatically switch from 8AM - 5PM (8:00 - 17:00) Pacific Standard Time to 8AM - 5PM (8:00 - 17:00) Pacific Daylight Savings Time.

1. In the **Schedule Window** section, complete the section as follows:
   + **Day**: Select the check box for each day that staff can be scheduled.
   + For **Work status**, choose one of the following options:
     + **Working**: This means when Connect Customer generates the schedule, it must schedule the staff to work between the specified hours and minutes.
     + **Flex**: This means if Connect Customer predicts enough contact volume to warrant scheduling the agent, it might schedule them to work between the specified hours and minutes.

     The following image shows the **Schedule Window** section of the **Add shift profile** page. It shows examples of Flex, Working (with a shift length of 8 hours and 30 minutes), and the Default activity.  
![The Schedule Window section of the Add shift profile page.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-schedule-flex.png)
   + **Start time increment**: The interval (15, 30, 45, or 60 minutes) between possible shift start times.
   + **Start Time** and **End Time**: Specify the earliest start time and the latest end time for each day in the selected time zone.
   + **Shift length (Optional)**: Specify the maximum shift length that an agent can be scheduled on a specific day. This option is especially useful if your contact center is open for long periods of time, such as 24 hours, but each shift is shorter than that, such as 8 hours.
   + **Default activity**: Specify the default activity for each day. Only activities set up as work activities can be selected as default activities. For more information about work activities, see [Create shift activities](scheduling-create-shift-activities.md). 

   Depending on the contact demand pattern forecast, Connect Customer determines the best possible start and end times for shifts, while adhering to the minimum and maximum hours per day and week worked.

1. In the **Daily shift activities** section, under **Default shift activity group**, choose **Add shift activities**. In the **Add shift activities** dialog box, select the shift activities the staff will do during their shift, and then choose **Add**. (You [create the shift activities](scheduling-create-shift-activities.md) that appear in the list, such as Productive, Time off, and Non-Productive.) 

   The shift activities in the default group apply to everyone in the shift.

1. For each activity, set placement rules to specify when activities such as lunch breaks and training should be scheduled during the shift. The rules include:
   + **Placement reference**: Choose whether placement is measured from the **Shift Start** or the **Shift End**.
   + **Place after (hours / minutes)**: The time duration from the placement reference where the activity needs to be placed.
   + **Placement window (hours / minutes)**: The time window for Connect Customer to pick the best spot to maximize efficiency of the generated schedules to meet the goals, such as the service level percent (SL%) targets.

   For example, you can schedule agents for a **Break** 2 hours after the start of their shift, within a 1-hour window, and for **Lunch** 4 hours after the start of their shift, within a 1-hour window. The following image shows this example.  
![The Default shift activity group in the Daily shift activities section.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-schedule-dailyshiftactivities.png)

1. (Optional) Choose **Add new group** to add a group of shift activities that applies only to shifts of a specific length. In the following image, **Shift activity group 2** applies to shifts that are 1–3 hours long, and no activities are specified. This means agents who are scheduled for a shift of that length don't get a break.   
![A shift activity group with no shift activities specified.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-schedule-noshiftactivities.png)

1. (Optional) Complete the **Rules (optional)** section as follows: 
**Important**  
These rules override the settings in the **Schedule Window** section.  
![The optional Rules section.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-schedule-rules.png)

   Choose **Add rule**, and then for **Rule type**, choose from the following options:
   + **Minimum break distance**
   + **Maximum break distance**
   + **Days worked**: If you list multiple days, they are separated by OR.
   + **Days off**: If you list multiple days, they are separated by OR. 

1. Choose **Save**. After saving the shift profile, you can edit, copy, or remove it from the list view.

For example, if you set break to start 6 hours after the start of a shift and lunch to start 3 hours after the start of a shift, the lunch is scheduled to occur first.

