

# Use an Agent Space in a different AWS account

You can connect a service to an Agent Space in a dedicated AWS account, separate from the account where you created the service. This setup has two independent access paths, and each one needs its own configuration:
+ **Resilience Hub to the Agent Space** – Resilience Hub starts, polls, and reads investigations in the Agent Space. To reach the Agent Space, Resilience Hub uses the same cross-account role chain as resource discovery. It assumes your invoker role, and then assumes a cross-account role in the Agent Space account. You configure this path in IAM and in the service's permission model.
+ **DevOps Agent to your resources** – During an investigation, DevOps Agent reads the resources in your application accounts. For this, DevOps Agent uses its own roles, not your Resilience Hub roles. You configure this path in DevOps Agent by adding each application account as a secondary account.

To set up both paths, see [Set up cross-account access to an Agent Space](next-gen-devops-agent-cross-account-setup.md).

**Topics**
+ [Set up cross-account access to an Agent Space](next-gen-devops-agent-cross-account-setup.md)