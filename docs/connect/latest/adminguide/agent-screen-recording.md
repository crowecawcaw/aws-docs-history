

# Set up and review agent screen recording and live screen monitoring in Amazon Connect Customer

To help coach your agents to provide great customer service, you can use the live screen monitoring and agent screen recording features to gain quality management insights. Supervisors can see the agent's desktop in real time or watch a recording of it later, which helps you identify opportunities to improve performance. This information is also useful for ensuring compliance.
+ **Live screen monitoring** – Shows the agent's desktop to a supervisor in real time, during a contact.
+ **Agent screen recording** – Records the agent's desktop during a contact. The supervisor sees the recording after the contact ends.

The following diagram shows the two features. For both features, the Amazon Connect Customer Client Application on the agent workstation captures the agent's desktop. The agent workstation sends the live view or the screen recording to Amazon Connect Customer.

![The agent workstation sends the live view and the screen recording of the agent's desktop to Amazon Connect Customer.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-desktop-monitoring-overview.png)


For example, a customer calls to get a refund. The agent Jane Doe answers the call. During the call, Connect Customer conversational analytics detects that [customer sentiment](sentiment-scores.md) becomes negative. A [real-time alert](add-rules-for-alerts.md) tells the supervisor that Jane Doe might need help.

With live screen monitoring, the supervisor can help during the contact. The supervisor starts live screen monitoring for Jane Doe and sees which step she cannot complete.

With agent screen recording, the supervisor acts after the contact ends. The recording shows each step that Jane Doe took during the contact. The supervisor finds the cause of the problem and uses the recording to train Jane Doe and other agents.

Both features use the same Amazon Connect Customer Client Application on the agent workstation. You install the application once, and then set up each feature separately. For installation instructions, see [Amazon Connect Customer Client Application](amazon-connect-client-app.md).

**Topics**
+ [Amazon Connect Customer Client Application](amazon-connect-client-app.md)
+ [Live screen monitoring in Amazon Connect Customer](live-screen-monitoring.md)
+ [Agent screen recording in Amazon Connect Customer](screen-recording-overview.md)