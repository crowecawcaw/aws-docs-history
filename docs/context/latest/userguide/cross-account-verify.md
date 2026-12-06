

# Verify the connection

Verify the connection as you would for a source in the same account:

1. Check that the connection’s status is `ACTIVE`. See [Check connection status](check-connection-status.md).

1. After you bind the connection into the Agent Context, confirm that ingestion applied changes from the connection. See [Monitor build status](monitor-build-status.md).

1. Confirm that the assets you expect appear in the Agent Context, for example the tables and columns of the database in the connection’s scope. See [View the consolidated graph](view-the-consolidated-graph.md).

1. If you set up real-time retrieval, ask a question that uses a table in the source account. For example, use **Chat with context** in the console (see [To ask a question in the console](ask-a-question-with-agentic-retrieval.md#to-ask-a-question-in-the-console)). Confirm that the answer includes data from that table.