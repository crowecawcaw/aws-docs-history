

# What is AWS Ops Agent for networking?

AWS Ops Agent for networking is the Networking specialist in AWS Ops Agent, an AWS managed agent that maps the network resources in the accounts and Regions that you choose. It investigates connectivity, routing, hybrid connectivity, and network security issues. AWS Ops Agent for networking is read-only. It reads your resources and never changes your network configuration.

When you add the Networking specialist to an Agent Space, AWS Ops Agent hands networking questions to it during investigations, chat, and custom agent runs. AWS Ops Agent for networking returns findings that AWS Ops Agent uses in its answer. For example, when an investigation finds that an application can't reach its database, AWS Ops Agent asks AWS Ops Agent for networking to check the network path.

**Note**  
AWS Ops Agent for networking is in preview and is subject to change. In the AWS Ops Agent console, AWS Ops Agent for networking appears as the Networking specialist.

During the public preview, AWS Ops Agent for networking is available at no charge.

## Use cases
<a name="ops-agent-networking-what-is-use-cases"></a>

You can use AWS Ops Agent for networking to do the following:
+ **Troubleshoot connectivity** – Find out why resources can't reach each other, or why traffic to or from the internet is blocked.
+ **Investigate hybrid connectivity** – Review Direct Connect, AWS Site-to-Site VPN, and BGP sessions, and determine whether an issue is on the AWS side of the connection.
+ **Review network security analysis** – Discover missing or misconfigured firewalls and evaluate them against AWS best practices to deliver prioritized findings and remediation recommendations that improve your network security.
+ **Improve resilience and monitoring** – Identify single points of failure, Availability Zone coverage gaps, and unmonitored paths.
+ **Explain your network** – Describe how your VPCs connect through transit gateways and AWS Cloud WAN, review route tables, and see what changed. You can also get setup and configuration guidance.

## Issues that AWS Ops Agent for networking investigates
<a name="ops-agent-networking-what-is-issues"></a>

AWS Ops Agent for networking investigates issues such as the following:
+ Connection timeouts, refused connections, and reset connections.
+ Resources that can't reach each other, or that reach each other only intermittently.
+ Latency and packet loss.
+ Direct Connect, AWS Site-to-Site VPN, or transit gateways that are down.
+ Routes that are missing, blackholed, or unexpectedly propagated.
+ Resources that are exposed to the internet, or traffic that bypasses inspection.
+ Load balancer errors and unhealthy targets.

## Key concepts
<a name="ops-agent-networking-what-is-concepts"></a>

The following concepts are important for understanding AWS Ops Agent for networking:

**Agent Space**  
A workspace in AWS Ops Agent where you add specialists such as AWS Ops Agent for networking. For more information, see the *AWS Ops Agent User Guide*.

**Networking specialist**  
The name under which AWS Ops Agent for networking appears in the AWS Ops Agent console.

**Network scope**  
A resource that is created in AWS Network Manager when you add AWS Ops Agent for networking. A network scope defines the principals and Regions that AWS Ops Agent for networking analyzes.

**Principal**  
An account that is included in a network scope. You add accounts individually, or through an organizational unit (OU) or organization, which adds the member accounts as principals.

**Delegated administrator**  
A member account that the management account designates to manage AWS Ops Agent for networking across an organization, without management-account credentials.

## Accessing AWS Ops Agent for networking
<a name="ops-agent-networking-what-is-accessing"></a>

You don't call AWS Ops Agent for networking directly. You work with it through AWS Ops Agent, using any of the following:
+ **AWS Ops Agent console** – Add or remove the Networking specialist and choose the Regions to analyze.
+ **Web app** – Ask questions in chat and review investigations.
+ **Collaboration tools** – Work with AWS Ops Agent in Slack, Microsoft Teams, and PagerDuty.
+ **AWS CLI and SDKs** – View network scopes with the AWS Network Manager APIs. You can't create or update a network scope, or associate a principal, with the AWS CLI. To add or remove the Networking specialist and choose Regions, use the AWS Ops Agent console.

## Related resources
<a name="ops-agent-networking-what-is-related"></a>
+ For the resources that AWS Ops Agent for networking supports, see [Supported resources](ops-agent-networking-supported-resources.md).
+ For how network scopes work, see [Working with network scopes](ops-agent-networking-network-scopes.md).
+ For the network scope API operations, see the [AWS Network Manager API Reference](https://docs.aws.amazon.com/networkmanager/latest/APIReference/).
+ For Agent Spaces, specialists, and the Networking specialist, see the [AWS Ops Agent User Guide](https://docs.aws.amazon.com/devopsagent/latest/userguide/about-aws-devops-agent.html).