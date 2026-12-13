

# Run a conversation-only session

A session with no execution environment can answer questions, return structured output, read images, and use Gateway MCP tools. It needs initial input.

```bash
SESSION_ID=$(bma POST agents/sessions -d '{
  "role_arn": "'"$SESSION_ROLE_ARN"'",
  "agent": {"model": "us.openai.gpt-5.4",
            "instructions": "You are a concise assistant."},
  "environment": {"type": "none"},
  "input": "Name three AWS Regions in the US."
}' | jq -r .id)
```

Wait for the turn to finish, then read the items:

```bash
bma GET "agents/sessions/${SESSION_ID}" | jq .status
bma GET "agents/sessions/${SESSION_ID}/items?order=asc" \
  | jq -r '.data[] | select(.type=="message" and .role=="assistant") | .content[].text'
```

The first command prints the session status and the second prints the assistant's reply, for example:

```
"idle"
US East (N. Virginia), US East (Ohio), and US West (Oregon).
```

Send a follow-up. The session keeps the conversation:

```bash
bma POST "agents/sessions/${SESSION_ID}/events" -d '{
  "events": [{"type": "agent.session.input.message",
              "input": [{"role": "user",
                         "content": [{"type": "input_text", "text": "Which of those is newest?"}]}]}]
}'
```