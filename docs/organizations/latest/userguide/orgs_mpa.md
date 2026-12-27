

# Multi-party approval for AWS Organizations

Multi-party approval is a capability of [AWS Organizations](https://aws.amazon.com/organizations) that allows you to protect a predefined list of operations through a distributed approval process. Use Multi-party approval to establish approval workflows and transform security processes into team-based decisions.

**When to use Multi-party approval**:
+ You need to align with the Zero Trust principle of "never trust, always verify"
+ You need to make sure that the right humans have access to the right things in the right way
+ You need distributed decision-making for sensitive or critical operations
+ You need to protect against unintended operations on sensitive or critical resources
+ You need formal reviews and approvals for auditing or compliance reasons

For more information, see [What is Multi-party approval](https://docs.aws.amazon.com/mpa/latest/userguide/what-is.html) in the *Multi-party approval User Guide*.

## Protect the root user email address of the management account
<a name="orgs_mpa_root_email"></a>

You can use Multi-party approval to protect the primary email address of the root user of your organization's management account. When protection is turned on, your approval team must approve any change to the primary email address before the change takes effect. For more information about turning on protection, see [Protect the root user email address of the management account with Multi-party approval](https://docs.aws.amazon.com/accounts/latest/reference/root-user-email-mpa.html) in the *AWS Account Management Reference Guide*.

For the list of supported operations, see [Supported operations](https://docs.aws.amazon.com/mpa/latest/userguide/what-is.html#mpa-integrations-supported) in the *Multi-party approval User Guide*.