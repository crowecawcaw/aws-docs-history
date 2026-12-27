

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Secure agent access

Treat each agent as a user with its own identity, so that you can control what it can access and trace what it did. Limit the scope and visibility of each agent to its intended purpose following the principle of least privilege. Use the following best practices to secure agentic access to your Amazon Redshift data warehouse.

## Give each agent its own identity
<a name="agentic-workloads-secure-access-give-each-agent-its-own-identity"></a>

Don't reuse a person's account, and don't connect an agent as a superuser. A superuser bypasses row-level security and dynamic data masking, which removes the controls that protect sensitive data. A separate identity also makes it easy to see which agent ran a query when you investigate a problem or review an audit. For more information, see [Superusers](r_superusers.md).

## Grant access that matches the agent's purpose
<a name="agentic-workloads-secure-access-grant-access-that-matches-the-agent"></a>

Follow the principle of least privilege: give the agent only the permissions it needs, on only the schemas and tables it uses. An agent that answers questions typically needs only read access. If an agent needs to write, limit write access to the specific objects it needs, to reduce the risk of unintended changes to your data. For more information, see [GRANT](r_GRANT.md).

## Protect sensitive data in the warehouse, not in the agent
<a name="agentic-workloads-secure-access-protect-sensitive-data-in-the-warehouse"></a>

Anything an agent reads can end up in a model's input and in an answer, so control what it can see before the data leaves Amazon Redshift. Three controls work together:
+ **Row-level security** limits the rows that a user or role can read, based on policies that you attach to a role. Use it when different agents or people should see different subsets of the same table, such as one region's orders.
+ **Dynamic data masking** hides or partially reveals the values in a column at query time, for example showing only the last four digits of an account number. Use it to let an agent query a column without exposing its real values.
+ **Column-level privileges** let you grant `SELECT` on specific columns instead of the whole table. Use them to block access to columns that an agent shouldn't read.

These controls apply to an agent's queries when the agent connects as its own user or role. Attach the policies and privileges to that identity, and test them by running representative queries as the agent. Policies also don't carry over to datashare consumers, so see [Isolate agent workloads](agentic-workloads-isolate.md) before you share protected tables. For more information, see [Row-level security](t_rls.md), [Dynamic data masking](t_ddm.md), and [Database security](r_Database_objects.md).