

# Analyze profiles in CloudWatch Omni

**Public preview**  
Amazon CloudWatch Profiles is available as a public preview. Features and APIs described in this topic are subject to change before general availability.

CloudWatch Omni reads the same profile data as the CloudWatch console. By default, profiles that your applications already send appear in your space with nothing to reconfigure. For how to send profile data, see [Publish profile data to Amazon CloudWatch](CloudWatch-Profiles-publish.md).

Omni adds three things to the profile data itself:
+ **Ask instead of query** – The Omni agent answers profiling questions in plain language, from your own profile data. See [Ask the Omni agent about profiles](omni-profiles-ask-the-agent.md).
+ **Profiles where you already are** – Open the profile of a service from the application map, a chart, or a dashboard, without naming the service yourself. See [Open a profile](omni-profiles-open.md).
+ **Traces to profiles** – Go from a slow span to the profile of the service that ran it. See [Go from a trace to a profile](omni-profiles-traces.md).

You can also build, save, and share profile queries the same way you do for logs and traces. See [Query profiles in Explore](omni-profiles-explore.md).

Your coding agent can also work with Amazon CloudWatch Profiles through the `aws-observability` skill of the [Agent Toolkit for AWS](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/quick-start.html), which uses the CloudWatch tools of the [AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/mcp-server.html) to list profiled services, analyze a profile, and read a profile time series.

**Note**  
A profile in Omni and a profile in the CloudWatch console are the same record, read with the same IAM permission. Omni doesn't store a copy of your profile data. It keeps only the list of services that send profiles and the labels it uses to find them. For the query operations behind both experiences, see [Query profile data in Amazon CloudWatch](CloudWatch-Profiles-query.md).

**Topics**
+ [Prerequisites](omni-profiles-get-started.md)
+ [Open a profile](omni-profiles-open.md)
+ [Read a flame graph](omni-profiles-read.md)
+ [Traces and profiles](omni-profiles-traces.md)
+ [Query profiles in Explore](omni-profiles-explore.md)
+ [Ask the Omni agent](omni-profiles-ask-the-agent.md)