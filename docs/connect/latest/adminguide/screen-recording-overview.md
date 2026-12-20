

# Agent screen recording in Amazon Connect Customer

Agent screen recording records the agent's desktop during a contact. After the contact ends, supervisors who have the necessary permissions can see the recording. Administrators can use policy-based redaction to hide sensitive content in the recording.

Agent screen recording uses the Amazon Connect Customer Client Application on the agent workstation. For the installation instructions, see [Amazon Connect Customer Client Application](amazon-connect-client-app.md).

The following diagram shows the high-level components of agent screen recording. For a sequence diagram that shows the network calls between different components, see [Network requirements](sr-system-req.md#network-requirements). 

![The screen recording flow.](https://docs.aws.amazon.com/connect/latest/adminguide/images/screen-recording-flow.png)


**Topics**
+ [Enable screen recording for your Connect Customer instance](enable-sr.md)
+ [Review agent screen recordings in the Amazon Connect Customer Client Application](review-screen-recordings.md)
+ [Policy-based redaction for agent screen recordings in Connect Customer](rule-based-redaction-screen-recording.md)
+ [Screen recording with Connect Customer Global Resiliency](screen-recording-global-resiliency.md)
+ [Use Amazon EventBridge events to track screen recording status](track-screen-recording-status.md)
+ [Frequently asked questions about Connect Customer screen recording capabilities](faq-screenrecording.md)