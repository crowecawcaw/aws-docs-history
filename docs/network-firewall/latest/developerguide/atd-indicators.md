

# Understanding active threat defense managed rule group indicators

A threat indicator is a unique identifier of potentially malicious infrastructure or threat activity. active threat defense managed rule groups match traffic for IP address, domain name, and URL indicators that are associated with known threats.

**Tip**  
If you use Amazon GuardDuty, you can strengthen your security by using active threat defense managed rule group to automatically block the threats that Amazon GuardDuty detects. For information, see [Working with active threat defense indicators in Amazon GuardDuty](nwfw-atd-guardduty-use-case.md).

AWS groups threat indicators into categories based on observed attack patterns. The following table describes each indicator group available in the active threat defense managed rule group:


| Indicator group and description | Traffic direction | Indicator types | 
| --- | --- | --- | 
| **Command and control**<br />Infrastructure that malicious actors use to remotely control compromised systems. | Egress | IPs, domains | 
| **Malware staging**<br />Infrastructure that facilitates the distribution of malware and attack tooling. | Ingress/Egress | URLs | 
| **Sinkholes**<br />Previously abused infrastructure used for malicious purposes. | Egress | Domains | 
| **Out-of-band application security testing**<br />A technique where injected payloads make an outbound connection to external infrastructure that validates the existence of a vulnerability. | Egress | IPs, domains | 
| **Crypto-mining pool**<br />Infrastructure used by crypto-miners. | Egress | IPs, domains | 
| **Agentic offensive framework infrastructure**<br />Infrastructure used by AI agent frameworks that automate reconnaissance, exploitation, and data theft. | Ingress/Egress | IPs, domains, URLs | 

## Protection against agentic offensive frameworks
<a name="atd-agentic-offensive-frameworks"></a>

The AWS Network Firewall active threat defense managed rule group includes indicators of compromise (IoCs) for many agentic offensive frameworks. These include ARTEX, Cairn, CyberStrike, CyberStrike AI, HexStrike, PentAGI, RedAmon, RedCell, ScopeWeaver, Strix, and Xalgorix. These agentic offensive frameworks are automated intrusion tools that use AI agents to run reconnaissance, exploitation, and data theft with little human involvement. They apply known attack techniques, such as port scanning, path fuzzing, and exploitation of known vulnerabilities. They do so at higher speed and across more targets than a human operator. Their operators also frequently rotate infrastructure to evade manually maintained blocklists.

The `AttackInfrastructure` rule group blocks communication with infrastructure tied to these frameworks as part of its threat indicator coverage. To identify this infrastructure, active threat defense uses threat intelligence from MadPot and updates the indicators automatically. This way, your firewalls keep pace with infrastructure that changes faster than you could update a blocklist by hand.

Coverage applies in both directions. The rule group drops inbound probes and exploit attempts from framework infrastructure. It also drops outbound callbacks from a workload in your VPC, such as a reverse shell, a request to fetch additional tooling, or an attempt to send out stolen data.

If you already use the `AttackInfrastructure` rule group, you receive this coverage with no rule changes. AWS adds and updates the indicators for you.