

# Choose what the agent sees first

The first screen the guide shows depends on the contact's attributes, which the Find the record module reads when the guide starts.


**What the contact carries and the agent's first screen**  

| What the contact carries | First screen | Screenshot | 
| --- | --- | --- | 
| A case | The case view, marked **From this contact** | In [The case view](real-time-data-integration-agent-experience.md#real-time-data-integration-agent-case-view) | 
| One account | The account view | The agent workspace in [How real-time data integration works](real-time-data-integration-how-it-works.md) | 
| Two to five accounts | **Which record is this?** | The possible matches screen in [Find the customer](real-time-data-integration-agent-experience.md#real-time-data-integration-agent-find) | 
| Nothing, or nothing that matches | **Customer not found** on a chat, or **Unknown caller** on any other contact | The first screenshot in [Find the customer](real-time-data-integration-agent-experience.md#real-time-data-integration-agent-find) | 
| A record that couldn't be looked up | **We couldn't look up this contact's record** | The lookup-error screen in [Find the customer](real-time-data-integration-agent-experience.md#real-time-data-integration-agent-find) | 

Choose the first screen by what your flows know about the contact:
+ When the customer's issue is known, land the agent on the case. For example, a bot or an IVR collects a case number, or a self-service flow sets the case before it hands the contact to an agent. The stack's AI self-service flow sets no `accountId`, `caseId`, or `contactEmail`, so its hand-offs open the record that the flow routing the contact to it set, such as the account in `accountId`.
+ When only the customer is known, land the agent on the account.
+ When nothing about the customer is verified, let the agent search from **Customer not found** or **Unknown caller**, and verify the customer.

To change what the agent sees first, do one of the following:
+ Set the contact attributes the built-in module reads, `accountId`, `caseId`, or `contactEmail`, in your inbound flow; see [How the guide finds the record](real-time-data-integration-start.md#real-time-data-integration-find-record).
+ Write your own Find the record module for rules the built-in module doesn't have, such as a lookup by loyalty number or opening the customer's most recent open case, and set the stack's **FindRecordModuleArn** parameter to its ARN; see [Extend the guide with flow modules](real-time-data-integration-modules.md).