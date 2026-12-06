

# Example workflows

These examples assume you have configured the MCP server (see [Configuring your client](mcp-server.md#mcp-server-configure)) and installed the skill (see [Installing the skill](mcp-server.md#mcp-server-skill)). Because the skill teaches your client the correct sequence of calls, you can drive each workflow in plain language.

Start a session by seeing what you can work with:

```
What environments and projects do I have?
```

With the server and skill in place, you can make requests such as the following:
+ Enable a framework such as PCI DSS, SOC 2, NIST, or CIS on a project.
+ Discover the in-scope resources for a project.
+ Assess a single control and explain the result.
+ Upload a policy document as evidence with the AWS CLI, and then assess a document control against it.
+ Check a control’s readiness score and list what is still open.
+ Walk through and help close the remediation tasks from an assessment.
+ Review the daily assessments of a framework to stay audit-ready.

For the full skill content and the rules behind these flows, see [AWS Assurance skill](mcp-skill.md).

## Assess a control against a policy
<a name="mcp-examples-assess-control"></a>

Ask your assistant to check one control against a policy document. It resolves the framework and control, then gives you the AWS CLI command to upload the policy as evidence. After the assessment runs, it reports the score and findings.

```
Assess SOC 2 control CC6.1 against our access-control policy.
```

## Track and close readiness gaps
<a name="mcp-examples-close-gaps"></a>

When an assessment returns a score below 100 percent, ask your assistant to explain what tasks are still open. After you fix a gap, ask it to re-run the control and confirm whether the score improved.

```
SOC 2 control CC6.1 scored 80 percent. What tasks are still open, and how do I close them?
```

## More prompts to try
<a name="mcp-examples-more"></a>

Here are more requests you can make after the server and skill are set up:

```
Help me upload access-control-policy.pdf on my machine to {project-name}
```

```
Enable SOC 2 Oct-2023 in the {project-name} project.
```