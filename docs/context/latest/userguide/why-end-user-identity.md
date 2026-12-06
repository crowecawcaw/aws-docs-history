

# Why end-user identity matters

An agent often calls AWS Context on behalf of a person. If the agent calls with only its own IAM role credentials, every user of the agent receives the same context. That context is scoped to the role, not to the person. With identity propagation, the request carries the person’s identity, so each connection can return only the data that the person can access.

Identity propagation and IAM work together:
+  IAM policies, and the Agent Context’s resource policy, control which AWS Context operations a caller can use.
+ The user’s identity controls which data each connection returns.

A user identity limits what connections return. It doesn’t grant access to any operation.