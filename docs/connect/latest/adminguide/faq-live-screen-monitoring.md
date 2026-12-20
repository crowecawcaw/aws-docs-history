

# Frequently asked questions about live screen monitoring in Amazon Connect Customer

This topic provides frequently asked questions about live screen monitoring in Amazon Connect Customer. For questions about agent screen recording, see [FAQ for screen recording capabilities](faq-screenrecording.md).

**Topics**
+ [General specifications](#faq-lsm-general)
+ [Configuration](#faq-lsm-configuration)
+ [Monitoring sessions](#faq-lsm-sessions)
+ [Troubleshooting](#lsm-troubleshooting)

## General specifications
<a name="faq-lsm-general"></a>
+ **What is the difference between live screen monitoring and agent screen recording?**

  Live screen monitoring shows the agent's desktop to a supervisor in real time, during the contact. Agent screen recording records the agent's desktop, and the supervisor sees the recording after the contact ends. Both features use the same Amazon Connect Customer Client Application.
+ **Which operating systems does live screen monitoring support?**

  Currently, live screen monitoring supports only agent workstations that run Windows. The supervisor can monitor from any operating system that has a supported browser.
+ **Does live screen monitoring include audio?**

  No. Live screen monitoring sends only the agent's desktop. It does not use the microphone or camera on the agent workstation. To listen to the audio of a contact, a supervisor can use [silent monitoring](monitor-conversations-howto.md) or [barge-in](monitor-barge.md).
+ **Can the supervisor control the agent workstation?**

  No. The supervisor can only see the agent's desktop.
+ **Which part of the agent's desktop does the supervisor see?**

  The supervisor sees the full desktop, with all monitors together, at a maximum resolution of 3840 x 2160 pixels.
+ **Which contact channels does live screen monitoring support?**

  Live screen monitoring is not limited to specific contact channels. The agent must be on a contact.
+ **Are agents alerted during live screen monitoring?**

  No. The Amazon Connect Customer Client Application shows no window, icon, or notification on the agent workstation during live screen monitoring. The use of live screen monitoring can be subject to privacy and other laws. Speak to the organization's compliance team before supervisors use this feature.

## Configuration
<a name="faq-lsm-configuration"></a>
+ **How does an administrator turn on live screen monitoring?**

  The administrator assigns the **Live screen monitoring - Enable/Disable** security profile permission to the supervisors. For instructions, see [Set up live screen monitoring](set-up-live-screen-monitoring.md). The instance must also be on the Amazon Connect Customer tier. Amazon Connect Customer Basic does not include live screen monitoring. See [Features only available in Connect Customer](enable-nextgeneration-amazonconnect.md#connect-customer-only-features).
+ **Does live screen monitoring need agent screen recording or a flow block?**

  No. The two features are independent. Live screen monitoring does not depend on the screen recording setting in the flow. Only the optional step to save recordings of monitoring sessions uses the Amazon S3 bucket for screen recordings. See [Step 2: (Optional) Save recordings of monitoring sessions to Amazon S3](set-up-live-screen-monitoring.md#lsm-setup-step2).
+ **Does Amazon Connect Customer save recordings of live screen monitoring sessions?**

  Only if an administrator selects **Enable exporting live screen monitoring sessions to S3**. For instructions, see [Step 2: (Optional) Save recordings of monitoring sessions to Amazon S3](set-up-live-screen-monitoring.md#lsm-setup-step2).
+ **Does policy-based redaction apply to recordings of live screen monitoring sessions?**

  No. Recordings of live screen monitoring sessions do not support [policy-based redaction](rule-based-redaction-screen-recording.md).
+ **What network access does live screen monitoring need?**

  Live screen monitoring requires TCP port 443 to `*.chime.aws`. We strongly recommend that you also allow UDP port 3478 for better performance and lower latency. For the domains and ports, see [Live screen monitoring](sr-system-req.md#firewall-live-screen-monitoring) in [Network requirements](sr-system-req.md#network-requirements).

## Monitoring sessions
<a name="faq-lsm-sessions"></a>
+ **How many supervisors can monitor the same agent at the same time?**

  A maximum of 2 supervisors.
+ **How many agents can one supervisor monitor at the same time?**

  One agent. When a supervisor starts to monitor a second agent, that supervisor stops monitoring the first agent.
+ **Can a supervisor monitor an agent who is not on a contact?**

  No. The live screen monitoring icon is available only when the agent is on a contact.
+ **What happens when the agent's contact ends?**

  The monitoring session continues through After Contact Work (ACW). If the agent has more than one contact, the session continues until the last contact ends. The monitoring session ends automatically when the agent is no longer on any contact.
+ **What happens when the supervisor hides the monitoring window?**

  If the monitoring window stays hidden for more than 5 minutes, monitoring stops for that supervisor. For example, the supervisor minimizes the window. The supervisor can choose **Retry** to start monitoring again.

## Troubleshooting
<a name="lsm-troubleshooting"></a>

If the monitoring window shows a message, see [Messages in the monitoring window](monitor-agent-screen.md#lsm-messages). For other problems, use the following table.


| Problem | What to check | 
| --- | --- | 
| The dashboard does not show the live screen monitoring icon. |  +  The supervisor's security profile has the **Live screen monitoring - Enable/Disable** permission. <br />+  The supervisor uses a dashboard. The **Real-time metrics** page does not show the icon. <br />+  The instance is on the Amazon Connect Customer tier. Amazon Connect Customer Basic does not include live screen monitoring. See [Features only available in Connect Customer](enable-nextgeneration-amazonconnect.md#connect-customer-only-features).   | 
| The icon is not available. | The agent is on a contact. | 
| The monitoring window does not open. | The supervisor's browser allows pop-up windows for the instance's domain. | 
| The monitoring window does not show the agent's screen. |  +  The agent is signed in to the CCP, and the CCP page is open. <br />+  The `Amazon.Connect.Client.Service` process is running on the agent workstation. <br />+  The `AmazonConnectClientRecorder` process runs on the agent workstation during monitoring. The process can already be running before monitoring starts. <br />+  The agent's browser has the enterprise policy for local network access. Without the policy, the browser can show a prompt to the agent, or monitoring does not start. See [Browser enterprise policy for local network access](sr-system-req.md#browser-enterprise-policy). <br />+  The agent workstation and the supervisor workstation can connect to the domain for live screen monitoring on TCP port 443. See [Live screen monitoring](sr-system-req.md#firewall-live-screen-monitoring) in [Network requirements](sr-system-req.md#network-requirements).   | 

These logs help you find the cause of a problem:
+ **Amazon Connect Customer Client Application** – See [Amazon Connect Customer Client Application log files (Windows)](troubleshoot-sr.md#windows-client-logs).
+ **Screen recorder** – Find the log files in `%LOCALAPPDATA%\Amazon\Amazon.Connect.Client.Recorder\Logs` on the agent workstation.
+ **CCP shared worker** – See [Shared Worker logs (Windows and ChromeOS)](troubleshoot-sr.md#shared-worker-logs).
+ **Monitoring window** – Ask the supervisor to open the browser's developer tools in the monitoring window and to choose the **Console** tab, before the window closes.