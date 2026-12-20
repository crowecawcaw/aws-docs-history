

# Handle multiple participants on an ongoing customer service call

You can add up to four participants to an ongoing customer service call, for a total of six: you, the caller, and four other people. You add participants with quick connects or the number pad in the Contact Control Panel (CCP) or agent workspace. In the agent workspace, you can also add an agent or a queue from the [Directory app](directory-app.md).

For example, to close a mortgage, an agent at a financial services company can add a mortgage broker, the customer's spouse, a translator, and a supervisor to the call.

Multi-party calls work differently from the default three-party calls. For more information, see [Comparison of enhanced contact monitoring (multi-party) and three-party functionality in Connect Customer](three-party-multi-party-comparison.md).

Your administrator turns on multi-party calls, and multi-user web, in-app, and video calls. For more information, see [Enable enhanced multi-party contact monitoring in Connect Customer](monitor-conversations.md) and [Enable multi-user in-app, web, and video calling](enable-multiuser-inapp.md).

## Multi-party call behavior
<a name="important-things-multi-party-calls"></a>
+ Any agent on the call can add more participants.
+ Every agent on the call can see all participants and can hold, mute, or disconnect any of them.
+ Each new participant connects to you first, so you can greet them.

## Add participants to a call
<a name="add-participants-multi-party-calls"></a>

------
#### [ CCP ]

**To add participants**

1. While you're connected to the caller, choose **Quick connect**, and then choose an agent or an external number. Or, choose **Number pad** and dial a number. The caller goes on hold.  
![A call between you and the caller in the CCP, with the Quick connect button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-two-people-ccp.png)

1. Talk to the new participant while the caller waits on hold. For example, explain why you're adding them to the call.

1. Choose **Join** to take all parties off hold. Or, choose **Swap** to switch between the caller and the new participant. **Swap** is available only on three-party calls: you, the caller, and one other participant.  
![The caller on hold while you talk to a new participant in the CCP, with the Join and Swap buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-join-second-person-ccp.png)

1. To add more participants, repeat steps 1 to 3. On a multi-party call, choose the quick connect icon at the bottom of the CCP, or choose the More icon (three dots) and then **Number pad**. With more than three parties, only **Join** appears.  
![Two participants on hold while you talk to a third in the CCP, with only the Join button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-join-third-person-ccp.png)

------
#### [ Agent workspace: legacy layout ]

**To add participants**

1. While you're connected to the caller, choose **Quick connect** in the contact controls, and then choose an agent or an external number. Or, choose **Number pad** and dial a number. The caller goes on hold.  
![A call between you and the caller in the legacy layout, with the Quick connect button in the contact controls.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-two-people-agent-workspace-original.png)

1. Talk to the new participant while the caller waits on hold. For example, explain why you're adding them to the call.

1. Choose **Join** to take all parties off hold. Or, choose **Swap** to switch between the caller and the new participant. **Swap** is available only on three-party calls: you, the caller, and one other participant.  
![The caller on hold while you talk to a new participant in the legacy layout, with the Join and Swap buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-join-second-person-agent-workspace-original.png)

1. To add more participants, repeat steps 1 to 3. On a multi-party call, choose the quick connect icon at the bottom of the contact controls, or choose the More icon (three dots) and then **Number pad**. With more than three parties, only **Join** appears.  
![Two participants on hold while you talk to a third in the legacy layout, with only the Join button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-join-third-person-agent-workspace-original.png)

------
#### [ Agent workspace: Classic layout ]

**To add participants**

1. While you're connected to the caller, choose **Quick connect** in the contact controls, and then choose an agent or an external number. Or, choose **Number pad** and dial a number. The caller goes on hold.  
![A call between you and the caller in the Classic layout, with the Quick connect button in the contact controls.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-two-people-agent-workspace-classic.png)

1. Talk to the new participant while the caller waits on hold. For example, explain why you're adding them to the call.

1. Choose **Join** to take all parties off hold. Or, choose **Swap** to switch between the caller and the new participant. **Swap** is available only on three-party calls: you, the caller, and one other participant.  
![The caller on hold while you talk to a new participant in the Classic layout, with the Join and Swap buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-join-second-person-agent-workspace-classic.png)

1. To add more participants, repeat steps 1 to 3. On a multi-party call, choose the quick connect icon at the bottom of the contact controls, or choose the More icon (three dots) and then **Number pad**. With more than three parties, only **Join** appears.  
![Two participants on hold while you talk to a third in the Classic layout, with only the Join button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-join-third-person-agent-workspace-classic.png)

------
#### [ Agent workspace: Modern layout ]

**To add participants**

1. While you're connected to the caller, choose **Transfer** in the contact control bar, and then choose an agent or an external number. Or, choose the More icon (three dots), choose **Number pad**, and dial a number. The caller goes on hold.  
![A call between you and the caller in the Modern layout, with the Transfer button in the contact control bar.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-two-people-agent-workspace-modern.png)
**Tip**  
To find an agent by name or to see whether the agent is available, open the Directory app, choose the transfer icon in the row of the agent, and then choose **Add to call**.

1. Talk to the new participant while the caller waits on hold. For example, explain why you're adding them to the call. The contact control bar shows "1 participant on hold".

1. Choose the participants icon next to the participant names to open the participant list.

1. Choose **Resume All** to take all parties off hold. Or, choose **Swap hold** to take the participants who are on hold off hold, and put the others on hold.  
![The participant list in the Modern layout, with the caller on hold and the Resume All and Swap hold buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-join-second-person-agent-workspace-modern.png)

1. To add more participants, repeat steps 1 to 4. The contact control bar lists every participant and shows how many are on hold.  
![A call with three participants in the Modern layout, two of them on hold.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-join-third-person-agent-workspace-modern.png)

------

## Manage participants
<a name="manage-participants-multi-party-calls"></a>

------
#### [ CCP ]

The participant list shows every participant on the call. The caller appears first. When the call reaches six participants, the quick connect icon no longer appears.

![A call with five participants in the CCP, with the caller listed first.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-overview-ccp.png)


To mute, hold, or disconnect a participant, choose the button in that participant's row.

![The mute, hold, and disconnect buttons for one participant in the CCP.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-participant-controls-ccp.png)


**To transfer the call to another agent**

1. Add the agent to the call, and then choose **Join**.

1. Choose **End call** at the bottom of the CCP. The caller and the other agent stay on the call.

To leave the call without transferring it, choose **End call**.

The More icon (three dots) opens **Number pad**, **Create task**, and **Create email**.

![The More menu open on a multi-party call in the CCP.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-more-options-ccp.png)


------
#### [ Agent workspace: legacy layout ]

The participant list in the contact controls shows every participant on the call. The caller appears first. When the call reaches six participants, the quick connect icon no longer appears.

![A call with five participants in the legacy layout, with the caller listed first.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-overview-agent-workspace-original.png)


To mute, hold, or disconnect a participant, choose the button in that participant's row.

![The mute, hold, and disconnect buttons for one participant in the legacy layout.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-participant-controls-agent-workspace-original.png)


**To transfer the call to another agent**

1. Add the agent to the call, and then choose **Join**.

1. Choose **End call** at the bottom of the contact controls. The caller and the other agent stay on the call.

To leave the call without transferring it, choose **End call**.

The More icon (three dots) opens **Number pad**, **Create task**, and **Create email**.

![The More menu open on a multi-party call in the legacy layout.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-more-options-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

The participant list in the contact controls shows every participant on the call. The caller appears first. When the call reaches six participants, the quick connect icon no longer appears.

![A call with five participants in the Classic layout, with the caller listed first.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-overview-agent-workspace-classic.png)


To mute, hold, or disconnect a participant, choose the button in that participant's row.

![The mute, hold, and disconnect buttons for one participant in the Classic layout.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-participant-controls-agent-workspace-classic.png)


**To transfer the call to another agent**

1. Add the agent to the call, and then choose **Join**.

1. Choose **End call** at the bottom of the contact controls. The caller and the other agent stay on the call.

To leave the call without transferring it, choose **End call**.

The More icon (three dots) opens **Number pad**, **Create task**, and **Create email**.

![The More menu open on a multi-party call in the Classic layout.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-more-options-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

Choose the participants icon next to the participant names to open the participant list. The caller appears first. When the call reaches six participants, **Transfer** is unavailable.

![The participant list for a call with five participants in the Modern layout.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-overview-agent-workspace-modern.png)


To mute, hold, or disconnect a participant, choose the button in that participant's row.

![The mute, hold, and disconnect buttons for one participant in the Modern layout's participant list.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-participant-controls-agent-workspace-modern.png)


**To transfer the call to another agent**

1. Add the agent to the call, and then choose **Resume All**.

1. Choose **Leave call**. The caller and the other agent stay on the call.

To leave the call without transferring it, choose **Leave call**.

The More icon (three dots) opens **Number pad**, **Create task**, and two email options: **Create linked email** and **Create unlinked email**.

![The More menu open on a multi-party call in the Modern layout.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-more-options-agent-workspace-modern.png)


------

## When a multi-party call ends
<a name="end-multi-party-calls"></a>

The call continues while the caller or an agent is on it. If you add an external party and then disconnect, the caller and the external party stay connected. If only third parties remain, the call ends.