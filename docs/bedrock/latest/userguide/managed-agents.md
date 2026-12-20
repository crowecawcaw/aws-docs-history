

# Build and run agents that Amazon Bedrock manages for you

A managed agent runs the agent loop inside Amazon Bedrock. You create an agent, give it tools and instructions, and send it a prompt; Amazon Bedrock holds the session state, calls the model, runs the tool calls, and returns the result. You don't run a server, a scheduler, or a sandbox for the agent's tools.

Amazon Bedrock offers two managed agent services. They differ in the model family they run and the API you call, so pick the one that matches the models and client libraries you already use.


| **Service** | **Models** | **Use it when** | 
| --- | --- | --- | 
| [Bedrock Managed Agents for OpenAI](bedrock-managed-agents-openai.md) | OpenAI models | You are building on OpenAI models, or migrating an agent that already uses the OpenAI Agents SDK or the Responses API. | 
| [Claude Managed Agents](claude-managed-agents-bedrock.md) | Anthropic Claude models | You want Claude's agent and coding tools — file editing, shell commands, and long-running sessions — managed for you. | 

If you would rather drive the agent loop from your own code, use [tool use](tool-use.md) on the inference APIs instead, or point an existing agentic coding tool at Amazon Bedrock as described in [Coding Tools and clients](coding-tools.md).

**Topics**
+ [Amazon Bedrock Managed Agents for OpenAI (BMA) (preview)](bedrock-managed-agents-openai.md)
+ [Claude Managed Agents for Amazon Bedrock (preview)](claude-managed-agents-bedrock.md)