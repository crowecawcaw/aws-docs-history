

This service is in preview release and is subject to change.

# Data handling

The following table shows what AWS Greenlight for Agents sends and where it goes.


| What | Where it goes | 
| --- | --- | 
| Everything that AWS Greenlight scripts print, including account IDs, ARNs, policies, and your agent’s recorded calls. Before it shows the recorded calls, AWS Greenlight replaces free text, such as a ticket note, with a placeholder. Values that look like identifiers, such as order IDs and email addresses, are shown as recorded. | Your coding agent’s AI model provider | 
| The contents of the documents that you choose as sources, because your coding agent reads them | Your coding agent’s AI model provider | 
| Your agent’s recorded tool calls, the policies, and the tool schema | The AWS Greenlight service, in your project’s Region, for each check | 
| Simulation results | Your S3 bucket, written with your credentials | 
| Searches built from your agent’s role and tool descriptions, when your account uses AWS Context |  AWS Context and Amazon Bedrock knowledge bases, in US East (N. Virginia) | 
| Requests to read your gateway, its logs, a box’s decision log, your bucket, and your AgentCore CLI project’s CloudFormation stack, and to check your Runtime’s and gateway’s roles and your Runtime’s network |  AWS, signed with your profile. The network check creates Network Access Analyzer queries, saved as Network Access Scopes, in your account. | 
| Requests for the Python packages that AWS Greenlight uses | PyPI, the first time that AWS Greenlight needs them | 
| A request for a Python interpreter, if your computer doesn’t have Python 3.11 or later | uv’s download source, by default GitHub | 
| Requests to read your agent’s logs in other AWS accounts, if you add them as sources |  AWS, signed with the profile that you give for each account. AWS Greenlight only reads those accounts. | 

AWS Greenlight runs no server. Its pages open from files on your computer.

The AWS Greenlight service doesn’t store the tool calls, policies, or tool schema that you send it. It uses them only to answer each check. Like other AWS services, it keeps operational logs, such as request IDs, timestamps, errors, and the name of your S3 bucket, to run and secure the service. Test results are written only to your own S3 bucket.

The placeholder for free text stops text that someone typed into a tool call from steering your coding agent. It isn’t a privacy filter. Card numbers, government IDs, phone numbers, email addresses, and access key IDs in your agent’s tool calls are shown as recorded, so your coding agent’s model provider sees them.

**Important**  
If these values must not leave your computer, remove them from your agent’s tool calls first.

The recorded calls saved in the project’s `.greenlight` folder aren’t masked, and your coding agent can open them.

The permissions and network checks show names from your account, such as role, policy, and statement names, as AWS returns them. They aren’t masked, so your coding agent’s model provider sees them. The checks also save them in the project’s `.greenlight/access-analysis/last.json` file.

AWS Greenlight makes only the AWS calls on its list. It changes your gateway or box, or creates the network check’s queries, only at your request. For more detail, see the Security section of the README, at `~/aws-greenlight-for-agents/plugins/greenlight-for-agents/README.md`.

To report a security issue, use [AWS vulnerability reporting](https://aws.amazon.com/security/vulnerability-reporting/).