

# Set up live screen monitoring in Amazon Connect Customer

Set up live screen monitoring so that supervisors can see an agent's desktop during a contact. You choose which supervisors can monitor agents by granting them the **Live screen monitoring - Enable/Disable** security profile permission. You also choose whether the instance saves recordings of monitoring sessions.

**Topics**
+ [Prerequisites](#lsm-prerequisites)
+ [Step 1: Assign the security profile permission](#lsm-setup-step1)
+ [Step 2: (Optional) Save recordings of monitoring sessions to Amazon S3](#lsm-setup-step2)
+ [Step 3: Verify the setup](#lsm-verify-setup)

## Prerequisites
<a name="lsm-prerequisites"></a>

**Instance**
+ The instance must be on the Amazon Connect Customer tier. Amazon Connect Customer Basic does not include live screen monitoring. See [Features only available in Connect Customer](enable-nextgeneration-amazonconnect.md#connect-customer-only-features).

**Agent workstation**
+ Each agent workstation runs Windows and has version 4.0.0 or later of the Amazon Connect Customer Client Application installed. For instructions on installing the application, see [Client installation instructions](amazon-connect-client-app.md#client-install).
+ The Amazon Connect Customer domains allowlist for the Amazon Connect Customer Client Application includes the instance's domain. If the instance uses Amazon Connect Customer Global Resiliency, the allowlist includes the Region-specific sub-domains for both Regions of the instance pair. See [Guidelines for specifying your Connect Customer domains allowlist](amazon-connect-client-app.md#domain-allowlist-guidelines).
+ The agent's browser has the enterprise policy for local network access. See [Browser enterprise policy for local network access](sr-system-req.md#browser-enterprise-policy).
+ If the agent workstation has endpoint security or application control software, the software allows `AmazonConnectClientRecorder.exe`. This file is in the `Recorder` folder inside the installation folder of the Amazon Connect Customer Client Application.
+ The agent workstation can connect to the URL for Client App authentication. See [Client App authentication](sr-system-req.md#firewall-client-app-authentication).
+ The agent workstation can connect to the domain for live screen monitoring on TCP port 443. We strongly recommend that you also allow UDP port 3478 for better performance and lower latency. See [Live screen monitoring](sr-system-req.md#firewall-live-screen-monitoring) in [Network requirements](sr-system-req.md#network-requirements).
+ If the agent workstation uses a web proxy, see [Proxy support](sr-system-req.md#proxy-support).

**Supervisor workstation**
+ The supervisor workstation can run any operating system. It does not need the Amazon Connect Customer Client Application.
+ The supervisor uses one of the three latest versions of Google Chrome, Microsoft Edge, or Mozilla Firefox.
+ The supervisor's browser allows pop-up windows for the instance's domain.
+ The supervisor workstation can connect to the domain for live screen monitoring on TCP port 443, the same as the agent workstation. We strongly recommend that you also allow UDP port 3478. See [Live screen monitoring](sr-system-req.md#firewall-live-screen-monitoring).

## Step 1: Assign the security profile permission
<a name="lsm-setup-step1"></a>

To monitor an agent's screen, a supervisor needs the following permissions granted:
+ The **Live screen monitoring - Enable/Disable** security profile permission. Use the following procedure to assign it.
+ The permissions to access a dashboard with a table of real-time agent data. See [Assign permissions to view dashboards and reports in Connect Customer](dashboard-required-permissions.md).

1. On the navigation menu of the Connect Customer admin website, choose **Users**, **Security profiles**.

1. Choose the security profile that the supervisors use.

1. On the **Permissions** tab, choose **Edit permissions**.

1. In the **Analytics and Optimization** section, find **Live screen monitoring**. To find the permission quickly, enter **live screen** in the filter box.

1. Select **Enable/Disable**.

1. Choose **Save**.

The procedure uses three items in the security profile, numbered in the following image:

![The Live screen monitoring permission in the Analytics and Optimization section of a security profile.](https://docs.aws.amazon.com/connect/latest/adminguide/images/live-screen-monitoring-security-profile.png)


1. **Filter box** – Finds the permission.

1. **Live screen monitoring** – The permission. In this example, it is not selected yet.

1. **Save** – Saves the security profile.

This permission is independent of the **Real-time contact monitoring** and **Real-time contact barge-in** permissions.

A security profile can limit access to users by tags or by agent hierarchy. The supervisor can monitor only the agents that these access controls permit. See [Apply tag-based access control in Connect Customer](tag-based-access-control.md) and [Apply hierarchy-based access control in Connect Customer](hierarchy-based-access-control.md).

For more information about security profiles, see [Update security profiles in Connect Customer](update-security-profiles.md).

## Step 2: (Optional) Save recordings of monitoring sessions to Amazon S3
<a name="lsm-setup-step2"></a>

This step controls whether Amazon Connect Customer saves recordings of monitoring sessions to Amazon S3. It does not turn live screen monitoring on or off.

**Important**  
Amazon Connect Customer does not apply policy-based redaction to a recording that it makes only because of live screen monitoring. The recording can show sensitive data that was on the agent's screen while a supervisor monitored the agent.

Before starting this step, make sure of the following:
+ The instance has an Amazon S3 bucket for screen recordings. For instructions on setting up the bucket and encryption, see [Step 1: Enable screen recording for your instance](enable-sr.md#install-sr-step1).
+ You have the `connect:DescribeInstanceAttribute` and `connect:UpdateInstanceAttribute` IAM permissions.
+ The agent's browser can connect to the endpoints for screen recording upload. See [Screen recording upload (from CCP)](sr-system-req.md#firewall-screen-recording-upload).

1. Open the Connect Customer console at [https://console.aws.amazon.com/connect/](https://console.aws.amazon.com/connect/).

1. Choose the instance alias.

1. In the navigation pane, choose **Data storage**.

1. In the **Screen recording and live screen monitoring** section, choose **Edit**.

   If the section name is **Screen recordings**, make sure that you have the `connect:DescribeInstanceAttribute` permission.

1. If **Enable exporting screen recordings to S3** is not selected, select it. The **Live screen monitoring** section then appears.

1. In the **Live screen monitoring** section, select **Enable exporting live screen monitoring sessions to S3**.

1. Choose **Save**.

The following image shows **Data storage** in the navigation pane (circled) and three numbered settings:

![The Data storage page with the two export settings and the encryption setting selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/live-screen-monitoring-data-storage.png)


1. **Enable exporting screen recordings to S3** – Must be selected.

1. **Enable encryption** – Optional.

1. **Enable exporting live screen monitoring sessions to S3** – Saves recordings of monitoring sessions to the Amazon S3 bucket for screen recordings.

If the setting is off, or if the instance has no Amazon S3 bucket for screen recordings, Amazon Connect Customer does not save recordings of monitoring sessions. Live screen monitoring still works.

You can also change this setting with the `UpdateInstanceAttribute` API operation. Set the `LIVE_SCREEN_MONITORING` attribute to `true` or `false`. For more information, see [UpdateInstanceAttribute](https://docs.aws.amazon.com/connect/latest/APIReference/API_UpdateInstanceAttribute.html) in the *Connect Customer API Reference Guide*.

If the instance uses Amazon Connect Customer Global Resiliency, do this step on the source instance and on the replica instance. See [Screen recording with Global Resiliency](screen-recording-global-resiliency.md).

Amazon Connect Customer saves the recording of a contact's monitoring sessions as one MP4 file in the Amazon S3 bucket for screen recordings. If screen recordings use a KMS key, Amazon Connect Customer encrypts the recording with the same key. With the default path prefix, the path of the file is:

```
{{your-s3-bucket}}/connect/{{instance-alias}}/LiveScreenMonitoring/yyyy/MM/dd/{{contact-id}}_yyyyMMddTHH:mm_UTC.mp4
```

To play the recording on the **Contact details** page, a user needs the **Screen recording - Access** security profile permission. The **Live screen monitoring - Enable/Disable** permission does not give access to the recording. See [Step 1: Assign permissions to review screen recordings in the Amazon Connect Customer Client Application](review-screen-recordings.md#assign-permissions-sr). The recording timeline shows when a supervisor monitored the screen. See [Observer row in the recording timeline](review-lsm-recordings.md#lsm-observer-row).

## Step 3: Verify the setup
<a name="lsm-verify-setup"></a>

1. Ask an agent to sign in to the Contact Control Panel (CCP) on a prepared workstation and to accept a test contact. To test Step 2, use a flow that does not turn on screen recording.

1. Ask a supervisor to start monitoring the agent. The supervisor must have the **Live screen monitoring - Enable/Disable** permission. See [Start live screen monitoring](monitor-agent-screen.md#lsm-start-monitoring).

1. Ask the supervisor to confirm that the status in the monitoring window changes to **Live** and that the window shows the agent's screen.

1. If Step 2 is complete, wait until the contact ends. Then make sure that the recording plays on the **Contact details** page of the contact. You need the **Contact search - View** and **Screen recording - Access** permissions.

If the setup does not work, see [Troubleshooting](faq-live-screen-monitoring.md#lsm-troubleshooting) in [FAQ for live screen monitoring](faq-live-screen-monitoring.md).

Next, show supervisors how to use the feature. See [Monitor an agent's screen](monitor-agent-screen.md).