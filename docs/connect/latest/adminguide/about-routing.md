

# How routing works in Connect Customer

Contacts are routed through your contact center based on these factors: 
+ The routing profile assigned to the agent.
+ The hours of operation for a given queue.
+ The routing logic you define in your flows.

For example, you use routing profiles to route specific types of contacts to agents with specific skill sets. If no agent with the required skill set is available, you can place the contact in the queue defined in the flow. 

Here's the logic Connect Customer uses to route contacts:
+ Contacts in a queue are automatically prioritized and forwarded to the next available agent (that is, the agent who has been idle longest).
+ Contacts are placed on hold if there are no available agents. The order in which they are serviced is determined by their time in queue, on a first-come, first-served basis.
+ If multiple agents are ready for a contact, by default an inbound contact is routed to the agent who has been in the **Available** status for the longest time.
**Tip**  
For information about how queue priority and delay work, see [Queues: priority and delay examples](concepts-routing-profiles-priority.md).

  Handling either inbound or outbound contacts causes agents to drop to the bottom of the list for inbound contacts. You can set up your [routing profile](routing-profiles.md) to ignore outbound contacts in this calculation by choosing the **Outbound calls should not impact routing order** option. Consider choosing this option if your organization wants agents to take outbound calls and still get a fair share of inbound contacts. 

  For example:
  + An agent named Joe is idle. He is third in line to receive an inbound contact. He would rather handle an inbound contact than an outbound contact because he knows he will speak to a customer, whereas an outbound contact might not pick up the phone. Talking to an inbound contact increases his odds of getting recognition in his role. 
  + Because he is idle, Joe decides to make an outbound contact to chip away at the backlog. He might or might not reach someone.
  + By default, when Joe makes the outbound contact, he moves from third in line to the bottom of the list of agents waiting to receive an inbound contact. (If there are 10 agents, he is moved to 10th place). If instead he should remain in third place, you can override the default behavior.
+ A routing profile might assign a priority to one queue over another, but the priority within the queue is always set by the order the contact was added to the queue.
+ If the contact belongs to a queue and channel combination that is **only** listed under the manually assigned section of a routing profile, that contact is **not** routed automatically to agents assigned to that routing profile.

## How routing transfers works
<a name="routing-transfers-works"></a>

As the previous section explains, the order in which contacts in queue are handled depends on the contact's priority, its enqueue time, and any routing age adjustment. When a contact is transferred, Connect Customer creates a new contact. Whether the new contact keeps the original contact's priority, routing age adjustment, and enqueue time depends on the channel and on how the contact was transferred.
+ **Agent transfer**: an agent transfers the contact to a queue or another agent by using a quick connect.
+ **Queue-to-queue transfer**: while the contact is waiting in a queue, a **Transfer to queue** block in the customer queue flow moves it to a different queue.

Consider a contact that is first enqueued at time X and transferred at time Y.


|  | Voice | Chat | Tasks | Email | 
| --- | --- | --- | --- | --- | 
| **Agent transfer** |  |  |  |  | 
| Priority | Reset to default (5) | Kept | Kept | Kept | 
| Routing age adjustment | Removed | Kept | Kept | Kept | 
| Contact age is measured from | X | X | Y | Y | 
| **Queue-to-queue transfer** |  |  |  |  | 
| Priority | Kept | Kept | Kept | Kept | 
| Routing age adjustment | Kept | Kept | Kept | Kept | 
| Contact age is measured from | Y | Y | Y | Y | 

**Note**  
The routing age adjustment is applied relative to the time the contact's age is measured from, as shown in the table.
A task or email contact transferred by using the [TransferContact](https://docs.aws.amazon.com/connect/latest/APIReference/API_TransferContact.html) API, from a queue or an agent to a queue or an agent, keeps its priority and routing age adjustment. Its age is measured from the transfer time.
To set a different priority or routing age adjustment on the transferred contact, use a [Change routing priority / age](change-routing-priority.md) block in the transfer flow or the customer queue flow. For voice agent transfers, which reset both values, set them again in the transfer flow if you want to keep them.

## How routing works with multiple channels
<a name="routing-profile-channels-works"></a>

When you set up a routing profile to handle multiple channels, you must specify whether agents can handle contacts while already on another channel. This is called cross-channel concurrency. 

When using cross-channel concurrency, Connect Customer checks which contact to offer the agent as follows: 

1. It checks what contacts/channels the agent is currently handling.

1. Based on what channels they are currently handling, and the cross-channel configuration in the agent's routing profile, it determines whether the agent can be routed the next contact.

For a detailed example of how Connect Customer routes contacts when cross-channel concurrency is set up, see [Example of how a contact is routed with cross-channel concurrency](routing-profiles.md#example-routing-concurrency). 

## How routing works with manual assignment
<a name="routing-profile-manual-assignment-works"></a>

When you set up a routing profile that has queues and channels listed for manual assignment, Connect Customer does not automatically route these contacts.

Agents with this routing profile can view queued contacts (currently only supported for Tasks, Emails, and Chats) in the worklist app on the agent workspace based on their security profile settings and determine the next important work item to assign to themselves.

## Learn more about routing
<a name="learn-more-about-routing"></a>

See the following topics to learn more about routing:
+  [Queues: priority and delay examples](concepts-routing-profiles-priority.md).
+ [How Connect Customer uses routing profiles](concepts-routing.md) 
+ [Queue-based routing to route customers to a specific contact center agent](concepts-queue-based-routing.md)
+ [Set up queue-based routing](set-up-queue-based-routing.md) 