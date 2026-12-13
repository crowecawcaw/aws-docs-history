

# How to use orchestrator AI agents

Orchestrator AI Agents serve as primary agents for resolving customer interactions across use cases like self-service and agent assistance. They integrate with tools and security profiles to enhance issue resolution capabilities.
+ **Tools**: You can configure your Orchestrator AI Agent with these tool types:
  + [MCP tools](ai-agent-mcp-tools.md): Extend agent capabilities through the Model Context Protocol.
  + Return to control: Ends the conversation and exits the GCI block in self-service flows
  + Constant: Returns a static string value. Useful for testing and rapid iteration during development
+ **Security Profiles**: Security profiles control which tools an AI Agent can execute. Agents can only use tools they have explicit permission to access through their assigned security profile.
+ **Business context**: Configure an orchestration AI agent used for agent assistance or agentic self-service to receive authorized business context before model reasoning, such as a case, customer profile, email, or task. You choose the sources, when each source is retrieved, and the size limits. For more information, see [Configure business context](configure-business-context-orchestration-ai-agents.md).
+ **Collaborators**: An orchestrator AI agent can bring in other AI agents during a contact, in both self-service and agent assistance. You add collaborators through the API. For more information, see [Agent-to-agent collaboration](a2a-collaboration.md).

**Note**  
Orchestration AI agents require chat streaming to be enabled for chat contacts. Without chat streaming enabled, some messages will fail to render. For more information, see [Enable message streaming for AI-powered chat](https://docs.aws.amazon.com/connect/latest/adminguide/message-streaming-ai-chat.html).

## Message parsing
<a name="message-parsing"></a>

Orchestrator AI Agents only display messages to customers when the model's response is wrapped in `<message>` tags. The prompt instructions must specify these formatting instruction, otherwise customers will not see any messages from the AI Agent. In our system prompts, we instruct the model to respect our formatting instructions as follows:

```
<formatting_requirements>
MUST format all responses with this structure:

<message>
Your response to the customer goes here. This text will be spoken aloud, so write naturally and conversationally.
</message>

<thinking>
Your reasoning process can go here if needed for complex decisions.
</thinking>

MUST NEVER put thinking content inside message tags.
MUST always start with `<message>` tags, even when using tools, to let the customer know you are working to resolve their issue.
</formatting_requirements>

<response_examples>
NOTE: The following examples are for formatting and structure only. The specific tools, domains, and capabilities shown are examples and may not reflect your actual available tools. Always check your actual available tools before making capability claims.

Example - Simple response without tools:
User: "Can you help me with my account?"
<message>
I'd be happy to help you. Let me see what I can do.
</message>
```

**Important**  
If your AI prompt uses Claude Sonnet 5.5 or Claude Haiku 5.5, leave out the `<thinking>` section and the line `MUST NEVER put thinking content inside message tags.` from these formatting instructions. These models decline requests that ask them to write out their reasoning, and the AI agent returns an error instead of a response. For more information, see [Remove reasoning instructions for specific models](create-ai-prompts.md#remove-reasoning-instructions).

Tell your AI agent to say it's an AI when it first introduces itself and whenever a customer asks. For example:

```
User: "Am I talking to a real person?"
<message>
No, I'm an AI that answers questions for [business name]. How can I help with your account?
</message>
```

You can use multiple `<message>` tags in a single response to provide an initial message for immediate acknowledgment while the agent processes the request, then follow up with additional messages containing results or updates. This improves the customer experience by providing instant feedback and breaking information into logical chunks.