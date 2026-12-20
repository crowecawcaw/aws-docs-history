

# Test and route customers to the AI self-service flow

Test with a chat, a call, or both, in the same way as the guide; see [Test the guide with the inbound flow](real-time-data-integration-start.md#real-time-data-integration-test-chat). Use the flow that the `SampleFlowName` output names instead of the stack's inbound flow. For the test tools, see [Test voice, chat, and task experiences](chat-testing.md).

The article test needs a knowledge base on the assistant. If the assistant check printed `NO KNOWLEDGE BASE`, add one with your articles first, as in [Choose the assistant and the knowledge base](real-time-data-integration-ai-setup.md).

On the test chat page, choose the flow that `SampleFlowName` names, and set `accountId` to a test account's ID, which stands in for a verified customer.

1. As the customer, ask a question your articles answer. The answer comes from your article.

1. If you made the account agent the default, ask about a case that isn't on the test account. The AI agent says it can't see that case and offers to connect you to an agent.

1. Ask for an agent. The chat goes to the test queue, and when the test agent accepts it, the guide opens the test account.

1. As the agent, ask the Connect assistant panel to summarize the account. It answers from Read the account, which returns the account, its six newest contacts, and its open and closed case totals. Read the account also returns up to six of the account's other cases, and the case the contact named, if any.

If the contact goes to an agent after the first question, or the AI agent says it is having trouble, see [Self-service and the Connect assistant](real-time-data-integration-troubleshoot.md#real-time-data-integration-troubleshoot-assistant). Test against a sandbox org before you route real customers.

To route customers, add a [Transfer to flow](transfer-to-flow.md) block to your inbound flow after the block that verifies the customer, so that every contact reaches the flow with a verified `accountId`; route phone numbers and chat entry points to your inbound flow, which then transfers to this one. On `Escalate`, the flow opens the guide on the verified `accountId` and transfers the contact to **Test queue ARN**. For another queue, save a copy of the flow, change its queue, and route contacts to the copy; a stack update rewrites the stack's flow, not your copy.