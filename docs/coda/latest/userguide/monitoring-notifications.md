

# Receiving notifications for IAM CODA events

You can use [AWS User Notifications](https://docs.aws.amazon.com/notifications/latest/userguide/what-is-service.html) to set up delivery channels to get notified about AWS IAM Cross Organization Delegation and Access (IAM CODA) events. You receive a notification when an event matches a rule that you specify. You can receive notifications for events through multiple channels, including email, [Amazon Q Developer in chat applications](https://docs.aws.amazon.com/chatbot/latest/adminguide/what-is.html) chat notifications, or [AWS Console Mobile Application](https://docs.aws.amazon.com/consolemobileapp/latest/userguide/what-is-consolemobileapp.html) push notifications. You can also see notifications in the [Console Notifications Center](https://console.aws.amazon.com/notifications/). User Notifications supports aggregation, which can reduce the number of notifications you receive during specific events.

To use AWS User Notifications, configure the correct AWS Identity and Access Management (IAM) permissions. For more information, see [Creating a notification configuration](https://docs.aws.amazon.com/notifications/latest/userguide/getting-started.html#getting-started-step1) in the *AWS User Notifications User Guide*.

Service providers and customers each configure notifications in their own account, for the events that are delivered to that account.

To receive notifications, create a notification configuration in AWS User Notifications with an event rule that has the following values:
+ **AWS service name** – IAM CODA (`aws.coda`).
+ **Event type** – The event types that you want to be notified about, as listed in [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).
+ **Regions** – US East (N. Virginia), which is where IAM CODA delivers events.

For instructions, see [Creating your first notification configuration in AWS User Notifications](https://docs.aws.amazon.com/notifications/latest/userguide/getting-started.html) in the *AWS User Notifications User Guide*.