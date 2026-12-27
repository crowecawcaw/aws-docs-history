

# Schedule Adherence for agent productivity in Connect Customer

Contact center supervisors or managers track schedule adherence to understand when agents are following the schedule that you have created. This helps make sure you achieve your service level targets, while improving agent productivity and customer satisfaction.

Before you begin, note the following:

1. Schedule Adherence requires that schedules are created and published. For more information, see [Scheduling in Connect Customer](scheduling.md).

1. Make sure you have the right permissions to access metrics and scheduling information. For more information about the required permissions, see [Assign permissions](required-optimization-permissions.md). 

**Topics**
+ [How adherence is determined](#schedule-adherence-determined)
+ [Configure adherence thresholds](#schedule-adherence-configure)
+ [Where you can view schedule adherence](#schedule-adherence-view)
+ [Monitor adherence with thresholds](#monitor-adherence-thresholds)
+ [Set up schedule adherence notifications](#schedule-adherence-notifications)
+ [What happens when ....](#schedule-adherence-what-happens)
+ [Schedule Adherence metrics in Connect Customer](scheduling-metrics.md)
+ [Real-time Schedule Adherence in Connect Customer](definition-real-time-schedule-adherence.md)
+ [Examples of Agent Adherence calculations in Connect Customer](calculating-agents-productivity-time.md)
+ [Examples of adherence thresholds for agent shifts in Connect Customer](schedule-adherence-examples.md)

## How adherence is determined
<a name="schedule-adherence-determined"></a>

Connect Customer begins generating schedule adherence automatically as soon as a published schedule starts that has shift activities where `Adherence = yes`.

Adherence for a given shift activity is determined using the **Default** or **Custom** methods.
+ The **Default** method uses the Productive/Non-productive flag on shift activities.

  An agent is considered adherent when they are scheduled for Productive activities and have the "Available" status, or when they are scheduled for Non-Productive activities and have the "Offline" status or any custom status. 

  For example, when an agent is scheduled for the Productive activity "Back-office work" and their status in Connect Customer is "Offline," they are considered non-adherent to their schedule.
+ With the **Custom** method, you can map specific shift activities to agent statuses for determining adherence. 

  An agent is adherent when their current status matches any of the mapped statuses for their scheduled activity. 

   For example, if you map the "Back-office work" activity to both the "Back-office work" and "Offline" statuses, an agent is considered adherent when they are in either of these statuses during their scheduled "Back-office work" activity. Any unmapped agent status (such as "Available" in this example) is considered non-adherent.

If an agent has no schedule, their adherence status will be marked as "Unscheduled" to indicate the absence of a defined schedule for that time period.

For examples that show how Adherent and Non-adherent time are calculated, see [Examples of Agent Adherence calculations](calculating-agents-productivity-time.md).

You can configure adherence thresholds for individual activities like Break, Training, and Lunch using the following activity threshold settings:
+ **Allowed to:** Choose whether the threshold applies to activity Start or End time.
+ **Minutes:** Select the threshold duration (1–10 minutes).
+ **When:** Specify if agents can be Early, Late, or Early or late while remaining adherent.

Each activity can have its own threshold configuration to accommodate different operational needs. For example, you might configure a 5-minute early/late threshold for breaks to accommodate agents who are finishing customer interactions. The following image shows these options for a staffing group.

![The For activities tab of a staffing group, with thresholds for Break, Lunch, and Training.](https://docs.aws.amazon.com/connect/latest/adminguide/images/configure-thresholds.png)


## Configure adherence thresholds
<a name="schedule-adherence-configure"></a>

Complete the following steps to configure activity-based thresholds.

1. In Connect Customer admin website, navigate to **Analytics and optimization**, **Scheduling**, and then choose the **Activities** tab.

1. Choose the name of an activity.

1. On the **Edit shift activities** page, under **Adherence**, set **Adherence** to **Yes**.  
![The Adherence and Thresholds sections of the Edit shift activities page, with a threshold of 5 minutes.](https://docs.aws.amazon.com/connect/latest/adminguide/images/configure-thresholds-2.png)

1. In the **Thresholds** section, choose **Add threshold**.

1. Configure the following options:
   + **Allowed to**: Choose whether the threshold applies to the activity **Start** or **End** time.
   + **Minutes**: Select the threshold duration (1–10 minutes).
   + **When**: Specify if agents can be **Early**, **Late**, or **Early or late** while remaining adherent.

1. On the **Edit shift activities** page, choose **Save**.

### Staffing group threshold configuration
<a name="staffing-group-threshold-configuration"></a>

 You can configure specific thresholds for activities within a staffing group. Complete the following steps.

1. In Connect Customer admin website, navigate to **Analytics and optimization**, **Scheduling**, and then choose the **Staffing groups** tab.

1. Choose the name of a staffing group.

1. Under **Adherence thresholds**, choose the **For activities** tab. You can:
   + For **Choose activities**, select which activities to override (for example, Break, Training, Lunch)
   + Configure specific thresholds for the selected activities:
     + **Allowed to**: Start or End time
     + **Minutes**: 1–10 minutes
     + **When**: Early, Late, or Early or late
   + Apply the changes only to selected activities within the staffing group.

   To define thresholds for shifts instead of activities, choose the **For shifts** tab, and then choose **Define threshold**.

1. On the **Edit staffing group** page, choose **Save**.

You can see which thresholds are active in the **Queue and agent performance** dashboard's **Using thresholds** status.

**Important**  
The maximum threshold value is 10 minutes.
Each activity can have its own threshold settings.
Thresholds apply to all agents assigned to the staffing group.
Changes to thresholds apply to future adherence calculations only.

## Where you can view schedule adherence
<a name="schedule-adherence-view"></a>

### Real-time and historical metrics reports
<a name="schedule-adherence-reports"></a>

You can view Schedule Adherence metrics on the **Historical metrics** and **Real-Time metrics** pages. The Schedule Adherence metrics are: 
+ [Adherent time](scheduling-metrics.md#adherent-time-hmetric)
+ [Adherence](scheduling-metrics.md#adherence-hmetric)
+ [Scheduled time](scheduling-metrics.md#scheduled-time-hmetric)
+ [Non-adherent time](scheduling-metrics.md#non-adherent-time-hmetric)

The following image shows an example of choosing Schedule Adherence metrics to appear in a historical metrics report.

![The historical metrics page for agents, the table settings box, the schedule adherence metrics.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-schedule-adherence-metrics.png)


### Published calendar view
<a name="schedule-adherence-calendarview"></a>

You can also view schedule adherence data in a calendar view. This view provides a visual and intuitive representation of adherence breaches by agent and day, for up to 30 days in the past, alongside their shifts. With this visualization, you can immediately spot adherence breaches across your team, prioritize the most critical incidents, compare with past agent behavior, and take steps to address concerns with the agent. For more information, see [How supervisors view published schedules](scheduling-view-schedule-supervisors.md). 

The following image shows an example of adherence on a calendar view. 

![An example of the adherence view where all the agents have breached their schedule during all blocks of time.](https://docs.aws.amazon.com/connect/latest/adminguide/images/scheduling-dailyview1.png)


### Queue and agent performance dashboard
<a name="schedule-adherence-dashboardview"></a>

Real-time agent adherence is available in the **Agent adherence** widget on the [Queue and agent performance dashboard](queue-performance-dashboard.md). This widget provides detailed agent adherence information that you can filter and sort. It also provides conditional formatting to help you proactively manage and optimize workforce performance.

The following image shows an example of the **Agent adherence** widget. The red highlight is conditional formatting applied on the **Adherence status duration**.

![The Agent adherence widget with conditional formatting.](https://docs.aws.amazon.com/connect/latest/adminguide/images/dashboard-adherence-widget.png)


### Adherence threshold reports
<a name="adherence-threshold-reports"></a>

The **Queue and agent performance** dashboard includes threshold-specific information:
+ Visual indicators for agents operating within thresholds
+ Remaining threshold time available
+ Threshold use percentage
+ Option to toggle between strict and threshold-based adherence views

Historical reports can display:
+ Adherence percentage with and without thresholds
+ Time spent within configured thresholds
+ Threshold use patterns

## Monitor adherence with thresholds
<a name="monitor-adherence-thresholds"></a>

In the **Queue and agent performance** dashboard, the **Agent Adherence** widget shows how agents are performing against configured thresholds:
+ The **Adherence status** column shows:
  + Non-adherent (red indicator)
  + Using thresholds (yellow warning icon) - indicates the agent is operating within configured threshold windows
  + Adherent (green indicator)
+ The **Status duration** column shows how long an agent has been in their current adherence state.
+ The **Schedule adherence percent** shows the adherence calculation taking thresholds into account.

You can pause on the **Using thresholds** indicator to see details about the threshold being used.

The following image shows an example **Queue and agent performance** dashboard, with an **Adherent** status, and the **Using thresholds** message. One message is general, the other message shows X minutes as a placeholder for what would be your adherence threshold.

![The Using thresholds messages.](https://docs.aws.amazon.com/connect/latest/adminguide/images/adherence-thresholds-dashboard.png)


## Set up schedule adherence notifications
<a name="schedule-adherence-notifications"></a>

You can use conversational analytics rules to configure notifications to be sent when agents are out of adherence. 

1. In the Connect Customer admin website, navigate to **Analytics and Optimization**, **conversational analytics**, **Rules**, and then choose **Create a rule**, **Real-time metrics**.

1. For **When**, choose **There is an update in agent metrics** from the dropdown list.

1. Select **Trailing window of time** and then select the following metric:
   + Adherence: >= or <= X%
   + Non-adherent time: >= or <= X seconds

   For example, in trailing 15 minutes, if adherence for a certain group of agents is <= 80%, then take one of these actions: **Create a task**, **Generate EventBridge event**, or **Send email**.

1. Choose **Next**.

1. Specify the action to take, choose **Next**, and then choose **Save**. 

For more information about creating rules, see [Create alerts on real-time metrics](rule-real-time-metrics.md).

## What happens when ....
<a name="schedule-adherence-what-happens"></a>
+ **An agent starts working before their schedule starts**

  If an agent does not have a schedule, their adherence status will be marked as "Unscheduled" to indicate the absence of a defined schedule for that time. This means that if an agent starts working 5 minutes before or 5 minutes after their schedule, it will not count against their adherence. However, if they decide to leave work 5 minutes early because they started 5 minutes early, they would be considered non-adherent for that 5 minute interval.
+ **An agent flips to offline when they are supposed to be a non-productive state**

  This would be considered non-adherent because the agent state is offline, rather than Non-Productive Time. 
+ **An agent leaves training to answer contacts because of high contact volume**

  In this scenario, the agent would be marked as non-adherent. However, if leaving training is intended, you can adjust the schedule retroactively and adherence will be re-calculated with the new shift.
+ **A historical schedule is changed**

  If an agent's schedule is changed within the last 30 days from the current date (not the date of the schedule), adherence is re-calculated with the new schedule. With this re-calculation, you can make real-time adjustments to an agent's shift and correctly evaluate their adherence.
+ **An agent starts an activity within the configured threshold**
  + The agent is considered adherent.
  + Their status shows **Using thresholds** in the dashboard.
  + The time spent within the threshold counts as adherent time.
  + The adherence percentage calculation includes time within configured thresholds.