

# Monitor an agent's screen in real time in Amazon Connect Customer

To help an agent during a contact, you can start live screen monitoring from a dashboard that shows real-time agent data.

**Topics**
+ [Start live screen monitoring](#lsm-start-monitoring)
+ [Controls in the monitoring window](#lsm-window-controls)
+ [Live screen monitoring limits](#lsm-limits)
+ [When a monitoring session stops](#lsm-session-end)
+ [Messages in the monitoring window](#lsm-messages)

## Start live screen monitoring
<a name="lsm-start-monitoring"></a>

Before you start monitoring, check the following requirements:
+ An administrator must complete the setup. For more information, see [Set up live screen monitoring](set-up-live-screen-monitoring.md).
+ You must have the **Live screen monitoring - Enable/Disable** security profile permission. Without it, the dashboard does not show the live screen monitoring icon.
+ The agent must have the Contact Control Panel (CCP) open and be on a contact. The contact can be connected, on hold, paused, or in After Contact Work (ACW).

1. On the navigation menu of the Connect Customer admin website, choose **Analytics and optimization**, **Dashboards and reports**.

1. On the **Dashboards** tab, choose **Queue and agent performance dashboard**.

1. In the **Current agent performance** table, find the agent to monitor.

1. Choose the live screen monitoring icon next to the agent name. The icon shows a computer display, and its tooltip is **Click to start monitoring this agent's screen**.

   The monitoring window opens as a separate browser window. Its heading is **Live Screen Monitor**. The window shows **Connecting…**, then **Waiting for agent…**, and then **Live** with the agent's screen.

The path to the dashboard has three items, numbered in the following image:

![The navigation menu with Analytics and optimization and Dashboards and reports, and the link to the Queue and agent performance dashboard.](https://docs.aws.amazon.com/connect/latest/adminguide/images/live-screen-monitoring-navigation.png)


1. **Analytics and optimization** – The entry in the navigation menu.

1. **Dashboards and reports** – The page that lists the dashboards.

1. **Queue and agent performance dashboard** – The dashboard that has the **Current agent performance** table.

The **Current agent performance** table has two items for this procedure, numbered in the following image:

![The Current agent performance table with the live screen monitoring icon next to the agent name.](https://docs.aws.amazon.com/connect/latest/adminguide/images/live-screen-monitoring-start-icon.png)


1. **Live screen monitoring icon** – Available because the agent is on a contact.

1. **Agent's activity** – **On contact**.

Note the following about the icon:
+ The icon is available only when the agent is on a contact. Otherwise, the tooltip is **Screen monitoring is unavailable. The agent is not currently on a contact**.
+ The icon is not available in your own row. The tooltip is **You cannot monitor your own screen**.
+ The icon starts live screen monitoring only, not voice or chat monitoring.
+ The icon is on dashboards only. The **Real-time metrics** page does not show it.

## Controls in the monitoring window
<a name="lsm-window-controls"></a>

The monitoring window has seven components, numbered in the following image:

![The Live Screen Monitor window with the agent's screen and the controls.](https://docs.aws.amazon.com/connect/latest/adminguide/images/live-screen-monitoring-window.png)


1. **Agent name** – The agent that you monitor.

1. **Status** – **Live** with the elapsed time while the agent's screen is visible. If the connection is interrupted, the status changes to **Reconnecting…**, and the window tries to reconnect automatically.

1. **Agent's screen** – All monitors, in the same layout as on the agent workstation.

1. **Stop monitoring** – Stops monitoring for you. The window closes after 3 seconds.

1. **Zoom out**, zoom level menu, and **Zoom in** – The buttons change the zoom level in steps of 25 percent, from 50 percent to 300 percent. The menu sets the zoom level to **Fit to window**, 50, 100, 150, 200, or 300 percent.

1. **Enter full screen** – Shows the agent's screen on your full display. The controls are not visible in full screen. To exit full screen, press Esc.

1. **Enable pan tool** and **Disable pan tool** – Turn the pan tool on and off. With the pan tool, you can drag the agent's screen in the monitoring window.

The zoom, full-screen, and pan controls are available only when the status is **Live**. When monitoring stops or cannot start, the window shows **Close window** in place of **Stop monitoring**. For most messages, the window also shows **Retry**, which starts monitoring the same agent again.

## Live screen monitoring limits
<a name="lsm-limits"></a>
+ Up to 2 supervisors can monitor the same agent at the same time.
+ You can monitor only 1 agent at a time. When you start to monitor a second agent, you stop monitoring the first agent. If the second agent already has 2 supervisors, Amazon Connect Customer rejects the start request, and you continue to monitor the first agent.

## When a monitoring session stops
<a name="lsm-session-end"></a>

A monitoring session continues through After Contact Work (ACW). If the agent has more than one contact, the session continues until the last contact ends.

Monitoring usually stops for one of the following reasons:
+ You choose **Stop monitoring** or close the monitoring window.
+ The agent has no more contacts.
+ You start to monitor a different agent.
+ The monitoring window stays hidden for more than 5 minutes. For example, you minimize the window.
+ The agent's screen sharing stops. For example, the agent closes the CCP, or the Amazon Connect Customer Client Application closes.
+ Either you or the agent loses the connection and does not reconnect within approximately 90 seconds.

When the last supervisor leaves the monitoring session, the session ends, and the agent's screen sharing stops. This does not stop screen recording. If the flow enables screen recording for the contact, the screen recording continues.

For information about the messages that the monitoring window shows, see [Messages in the monitoring window](#lsm-messages). After the contact ends, a user can review the recording, if Amazon Connect Customer saved one. For more information, see [Review live screen monitoring recordings](review-lsm-recordings.md).

## Messages in the monitoring window
<a name="lsm-messages"></a>

The monitoring window shows a message when live screen monitoring cannot start and when a monitoring session stops. The message explains what happened.

For example, the agent closes the CCP during a monitoring session. The monitoring window then shows four items, numbered in the following image:

![The Live Screen Monitor window with a message that the screen capture stopped.](https://docs.aws.amazon.com/connect/latest/adminguide/images/live-screen-monitoring-message.png)


1. **Message** – **Screen capture has stopped. The agent may have closed the application or gone offline.**

1. **Retry** – Starts monitoring again.

1. **Session status** – **Monitoring session ended**.

1. **Close window** – Closes the monitoring window.

Monitoring can also stop, or fail to start, for other reasons. The following tables list the messages with the cause and the action to take. The window shows the messages in your language. The tables give the English text.

**Messages when monitoring cannot start**


| Message | Cause and action | 
| --- | --- | 
| You do not have permission to monitor this agent. | You do not have the Live screen monitoring - Enable/Disable security profile permission, or your access controls do not permit access to this agent. Ask your administrator to check your security profile. | 
| This agent is already being monitored by the maximum number of supervisors. | The agent already has the maximum of 2 supervisors. Try again after one of them stops monitoring. | 
| You can only monitor an agent while they're handling a live contact. Check that the agent is on a contact, then try again. | The agent is not on a contact, or the agent has not accepted the incoming contact. The window also shows this message when the start request is not valid. | 
| The agent is not connected. Check that the agent has their Contact Control Panel open and is handling a contact, then try again. | Make sure that the agent has the CCP open and is on a contact. Then try again. | 
| Monitored agent is currently not connected. Please try again later or contact your IT admin. | The agent workstation did not join the session within approximately 30 seconds after the monitoring window connected. Ask your administrator to check that the agent workstation meets all the prerequisites in [Set up live screen monitoring](set-up-live-screen-monitoring.md). | 
| The monitoring session timed out before a connection could be established. Please try again. | The monitoring window did not connect within approximately 60 seconds. Make sure that your computer can connect to the domain for live screen monitoring on TCP port 443. For more information, see [Live screen monitoring](sr-system-req.md#firewall-live-screen-monitoring) in [Network requirements](sr-system-req.md#network-requirements). | 
| Another monitoring session is being set up for this agent. Please try again in a moment. | A different start request for the same agent was in progress at the same time. | 
| Your request was sent too quickly. Please wait a moment and try again. | Amazon Connect Customer received too many start requests in a short time. | 
| A temporary error occurred. Please try again. | The start request failed because of a temporary error. | 
| Unable to start monitoring. Please try again. | The start request failed, and the window has no specific message for the cause. | 
| Unable to authenticate. Please close this window and try again. | The monitoring window could not get your session data. Close the window, and then start monitoring again from the dashboard. | 

**Messages when monitoring stops**


| Message | Cause and action | 
| --- | --- | 
| Screen capture has stopped. The agent may have closed the application or gone offline. | The agent's screen sharing stopped, or did not start. For example, the agent closed the CCP, or the Amazon Connect Customer Client Application closed. | 
| Monitored agent went offline. Please try again later or contact your IT admin. | The monitoring window stopped receiving the agent's screen. For example, the agent workstation lost its network connection. | 
| Agent disconnected unexpectedly. The application may have closed or lost connectivity. | The agent workstation left the monitoring session unexpectedly. Make sure that the agent workstation has a network connection and that the Amazon Connect Customer Client Application is running. | 
| The agent disconnected and did not reconnect. The session has ended. | The agent lost the connection and did not reconnect within approximately 90 seconds. | 
| Your connection to the monitoring session was lost. Choose Retry to start monitoring again. | You lost the connection and did not reconnect within approximately 90 seconds. | 
| You started monitoring another agent. This session has ended. | You started to monitor a different agent. | 
| You were away from the monitoring page for more than 5 minutes. The session was ended automatically. | The monitoring window was hidden for more than 5 minutes. | 
| Agent's contact ended. Monitoring session complete. | The agent has no more contacts. The window can also show this message when the monitoring session ended for a different reason. | 
| This session reached the maximum duration limit and was ended automatically. | You can start monitoring again from the dashboard. | 