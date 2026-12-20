

# Use the Directory app in the agent workspace

With the Directory app, agents have one place in the agent workspace to find the users and queues of your Connect Customer instance. From the app, agents can do the following:
+ View the list of users, with their username, name, routing profile, and status.
+ Search for a user by name or username.
+ Call another user or a queue.
+ Add a user or a queue to a call, or transfer the call to them.

The Directory app works with voice contacts. It is available in the agent workspace, and is not available in the standalone Contact Control Panel (CCP).

The following steps explain how to provide your agents access to the Directory app, and what they can do in it.

**Topics**
+ [Required permissions](#directory-app-permissions)
+ [Open the Directory app](#directory-app-open)
+ [Find users](#directory-app-users)
+ [View queues](#directory-app-queues)
+ [Call a user or a queue](#directory-app-call)
+ [Add to a call or transfer a call](#directory-app-transfer)

## Required permissions
<a name="directory-app-permissions"></a>

An agent can use the Directory app only if they have a security profile with the required permissions in the following table.


| Permission | What it enables | 
| --- | --- | 
| **Agent Applications** - **Initiate user-to-user communications** - **Access** | The Directory app appears in the **Apps** menu of the agent workspace. The agent can call users and queues, and can add a user or queue to a call or transfer a call to a user or queue. | 
| **Users and Permissions** - **Users** - **View** | The agent can use the directory. Without this permission, the app shows the message "You do not have permission to view the directory." and no users or queues. | 
| **Analytics and Optimization** - **Access metrics** - **Access** (optional) | The list of users has a **Status** column: **Available** (the user can take a call), **Busy** (the user is signed in but can't take a call now, for example because the user is on a contact or in a non-routable status), or **Offline**. Without this permission, the app doesn't show the column. | 

The Directory app requires enhanced multi-party calling. For more information, see [Enable enhanced multi-party contact monitoring in Connect Customer](monitor-conversations.md).

**To provide access to the Directory app**

1. Create a security profile, or update one that your agents have, and select the two required permissions: **Initiate user-to-user communications** - **Access** and **Users** - **View**. To show the **Status** column, also select **Access metrics** - **Access**. The following image shows all three permissions selected. For instructions, see [Update security profiles in Connect Customer](update-security-profiles.md).  
![A security profile with the Users - View, Initiate user-to-user communications, and metrics permissions.](https://docs.aws.amazon.com/connect/latest/adminguide/images/directory-app-security-profile.png)

1. Assign the security profile to your agents.

1. Ask your agents to refresh the agent workspace, or to sign out and sign in again.

The security profile in the image also has the other metrics permissions selected. The Directory app doesn't need them.

## Open the Directory app
<a name="directory-app-open"></a>

**To open the Directory app**

1. In the agent workspace, choose **Apps**.

1. Choose **Directory**. The app opens in a tab.  
![The Apps menu in the Modern layout of the agent workspace, with the Directory app.](https://docs.aws.amazon.com/connect/latest/adminguide/images/directory-app-apps-menu.png)

1. (Optional) To keep the app open, on the **Directory** tab, choose **Tab actions**, and then choose **Pin tab**.  
![The Directory tab in the Modern layout of the agent workspace, with the Pin tab option.](https://docs.aws.amazon.com/connect/latest/adminguide/images/directory-app-pin-tab.png)

## Find users
<a name="directory-app-users"></a>

The **Users** view lists the users of the instance, with their username, name, and routing profile. For an agent who has the **Access metrics** permission, the view also has a **Status** column that shows whether each user is **Available**, **Busy**, or **Offline**. **Busy** means that the user is signed in but can't take a call now, for example because the user is on a contact or in a non-routable status. The following image shows the view with the **Status** column.

![The Users view of the Directory app in the Modern layout of the agent workspace, with the Status column.](https://docs.aws.amazon.com/connect/latest/adminguide/images/directory-app-users.png)


To find a user, enter 2 to 25 characters of the name or username in the search box, and then press **Enter**. The app shows the users whose name or username contains the text. The following image shows a search for **chen** and the two users that match.

![A search in the Directory app that shows the users whose name contains the search text.](https://docs.aws.amazon.com/connect/latest/adminguide/images/directory-app-search.png)


## View queues
<a name="directory-app-queues"></a>

The **Queues** view lists the queues that the agent can call or transfer to. An agent sees the queue quick connects that are assigned to the queues in the agent's routing profile, including the default outbound queue. For more information, see [Create quick connects in Connect Customer](quick-connects.md).

The following image shows the **Queues** view, with the name of each queue and a phone icon to call it.

![The Queues view of the Directory app in the Modern layout of the agent workspace.](https://docs.aws.amazon.com/connect/latest/adminguide/images/directory-app-queues.png)


## Call a user or a queue
<a name="directory-app-call"></a>

**To call a user or a queue**

1. In the **Users** view or the **Queues** view, choose the phone icon in the row of the user or queue.

1. Choose **Start new call**.  
![The Start new call option in the row of a user in the Directory app.](https://docs.aws.amazon.com/connect/latest/adminguide/images/directory-app-start-new-call.png)

An agent can call another user without a quick connect. The **Status** column shows whether the user is available, but the app doesn't stop a call to a user who isn't available. **Start new call** is available when the agent isn't on a call.

**Note**  
For a call from the Directory app to another user, the contact record of the user who starts the call has the initiation method `INTERNAL`.

## Add to a call or transfer a call
<a name="directory-app-transfer"></a>

During a connected call, the phone icon in each row changes to a transfer icon. The steps that follow use the names of the controls in the Modern layout.

**To add a user or a queue to a call, or to transfer the call**

1. During the call, open the Directory app.

1. Choose the transfer icon in the row of the user or queue, and then choose one of these options:
   + **Add to call**: Connect Customer puts the caller on hold and calls the user or queue. After the person answers, choose **Resume All** in **Participants** to talk with the caller and the new participant together. To complete the transfer, choose **Leave call**.
   + **Transfer and leave immediately**: Connect Customer transfers the caller to the user or queue. You leave the call and move to after contact work (ACW). This is commonly known as a blind transfer.

   The following image shows the two options in the row of a user.  
![The transfer options in the row of a user in the Directory app during a call.](https://docs.aws.amazon.com/connect/latest/adminguide/images/directory-app-transfer-options.png)

1. If you chose **Transfer and leave immediately**, choose **Transfer and leave** to confirm. You can't undo this transfer. The following image shows the confirmation message.  
![The confirmation dialog for Transfer and leave immediately in the Directory app.](https://docs.aws.amazon.com/connect/latest/adminguide/images/directory-app-transfer-confirm.png)

For other ways to transfer a call, see [Transfer a call](transfers.md).