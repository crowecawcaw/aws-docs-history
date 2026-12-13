

# Build agents

The tutorials define the agent inline each time they create a session. When you build your own application, you usually want more control, such as the following:
+ Save an agent's model, instructions, and tools once, and start sessions from it.
+ Manage a session's lifecycle: send messages, stream progress, cancel a turn, and read the results.
+ Send images and ask for output that follows a JSON schema.
+ Give the agent tools, either MCP servers that run in its environment or tools behind an AgentCore Gateway, and reusable skills.
+ Let it split independent work across subagents.
+ Keep files and skills in storage that outlasts a session.

The topics in this section cover each of these. [Common patterns](bedrock-managed-agents-openai-patterns.md) shows how to run an agent on a schedule and score a session's results.

**Topics**
+ [Create and reuse saved agents](bedrock-managed-agents-openai-saved-agents.md)
+ [Run and manage sessions](bedrock-managed-agents-openai-sessions.md)
+ [Send images and get structured output](bedrock-managed-agents-openai-inputs-outputs.md)
+ [Add tools and skills](bedrock-managed-agents-openai-skills-tools.md)
+ [Split work across subagents](bedrock-managed-agents-openai-subagents.md)
+ [Manage files, storage, and the Runtime lifecycle](bedrock-managed-agents-openai-files-storage.md)
+ [Common patterns](bedrock-managed-agents-openai-patterns.md)