

# Observations in CloudWatch Omni

Observations continuously analyzes the telemetry that you send to Amazon CloudWatch. It learns what normal looks like for each service and AI agent in your environment and detects anomalies as data arrives. It then groups related anomalies into observations that describe what is likely happening, where it probably started, and what to check next.

CloudWatch also decides which signals to monitor for each service, sets baselines, and tunes them as your traffic changes. You don't set thresholds or write detection rules.

You and your AI agents both use observations to begin triage and troubleshooting sooner, instead of searching raw telemetry.

You can use Observations in all AWS Regions where CloudWatch Omni is available. For the list of Regions, see [Supported Regions for CloudWatch Omni](omni-supported-regions.md).

**Note**  
Observations is in preview and subject to change.

**Important**  
Observations is available at no additional charge during preview.

## Key concepts
<a name="omni-observations-key-concepts"></a>

**Anomalies** — An anomaly is a deviation in a single signal: a metric, a log pattern, or a trace operation of one service. CloudWatch automatically prioritizes which signals to monitor for each service and which detectors to run. Once a signal has a learned baseline, CloudWatch reports an anomaly when the signal moves outside that baseline for long enough.

**Observations** — An observation is a group of related anomalies that together describe what is likely happening. CloudWatch groups anomalies that occur close together in time and connects them across services using the context graph. Other signals, such as change events, code from your repositories, and profile telemetry, strengthen the correlation when they're available. For more information, see [Enrich your observations](omni-observations-turn-on.md#omni-observations-turn-on-optional-change-context).

Each observation includes a title, a summary, the causal reasoning behind it, the affected services, and supporting evidence, such as anomalies, related changes, and profile telemetry.

**Severity** — Each observation has a severity of High, Medium, or Low. Severity describes how much of your system is at risk. It reflects how degraded the affected component is, and how many entry points (the APIs and pages your customers call) depend on it. It doesn't describe how confident CloudWatch is in the diagnosis. Headroom means the spare capacity a component has left.


| Severity | Meaning | Example | 
| --- | --- | --- | 
| High | A critical-path dependency is badly degraded with little headroom left, or heading there; or data loss is confirmed. | The checkout database is throttling and every customer API depends on it. | 
| Medium | A component on a serving path is degraded, but headroom or redundancy remains; or redundancy is used up even though nothing is failing yet. | One of three cache nodes is failing; the other two carry the load. | 
| Low | A minor or performance anomaly that doesn't directly block usage, often short-lived or self-resolving, with nothing on a critical path at risk. | A brief latency spike on a reporting job that recovered on its own. | 

## How Observations works
<a name="omni-observations-how-it-works"></a>

1. **Learn** — CloudWatch chooses which signals to monitor for each service and learns a baseline for each one.

1. **Detect** — CloudWatch reports an anomaly when a signal moves outside its baseline.

1. **Correlate** — CloudWatch connects related anomalies using the context graph and other signals, such as change events, code from your repositories, and profile telemetry.

1. **Explain** — CloudWatch describes each group as one observation, with its likely cause, affected services, and supporting evidence.

1. **Act** — You review observations in the Omni web UI, get them through the API, receive them as notifications, or hand them to an agent to investigate.

## When observations start
<a name="omni-observations-when-they-start"></a>

Each signal needs a baseline before anomalies appear. CloudWatch starts surfacing anomalies after a short learning period (about 2 hours), and baselines become stable after about 24 hours of data. Baselines for low-traffic services might take longer.

## Use Observations with agents
<a name="omni-observations-use-with-agents"></a>

Agents such as the AWS DevOps Agent, Resolve AI, and other third-party agents can read observations and anomalies when they investigate. With auto-trigger investigations turned on, CloudWatch also starts an investigation for each new observation at or above the severity you choose. For more information, see [Automatically trigger investigations with agents](omni-observations-auto-investigations.md) and [Investigate observations with your coding agent](omni-observations-investigate-with-coding-agent.md).