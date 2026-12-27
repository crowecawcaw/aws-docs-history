

# How Automated Allowlists work

DNS Firewall observes DNS queries from every VPC that the rule group is associated with. This includes VPCs that use the rule group through Route 53 Profiles and VPCs in other accounts that you share the rule group with through AWS Firewall Manager or AWS Resource Access Manager (AWS RAM).

When you create the Automated Allowlist rule, DNS Firewall lists the domains that your VPC clients queried during the look-back period that you choose, including queries that were allowed. DNS Firewall then adds a domain to the list of observed domains when any DNS Firewall rule blocks a query for it from an associated VPC. This includes rules in other rule groups, such as rules that block known threats. Review these domains before you allow them. You can then add an observed domain to the rule's domain list so that DNS Firewall allows queries for it. If the answer for a domain includes a redirection chain, such as a CNAME record, you also need to allow the redirection targets. For more information, see [Considerations for Automated Allowlists](firewall-advanced-automated-allowlists-considerations.md).

A typical walled-garden rule group contains the following rules:

1. (Optional) Rules that block known threats, with the highest priority (the lowest numeric priority settings), so that adding an observed domain to the allowlist can't override a threat block.

1. An Automated Allowlist rule with a higher priority (a lower numeric priority setting) than the rule that blocks all other domains.

1. A rule with a lower priority that blocks all other domains, using a domain list that contains the wildcard `*`.

Each domain that DNS Firewall tracks for an Automated Allowlist rule has one of the following statuses:

`OBSERVED`  
Domains that DNS Firewall observed in your DNS query traffic. When you create the Automated Allowlist rule, DNS Firewall adds the domains that your VPCs queried during the look-back period that you specify, including queries that were allowed. DNS Firewall then adds domains when a rule blocks a query for them. Review these domains to decide which ones to allow. Domains from the look-back period that your VPCs keep querying, and that no rule blocks, move to `ALLOWED` within about a day after you create the rule, so review the observed domains soon after the rule is created.

`ALLOWED`  
Domains that DNS Firewall allowed queries for, whether or not they're in the rule's domain list.

`DENIED` (**Rejected** in the console)  
Domains that you chose not to add to the allowlist. If your VPCs still query a rejected domain and no rule blocks it, the domain can move to `ALLOWED`. If a rule later blocks it, it can appear in the observed domains again.

The `ALLOWED` status isn't the allowlist itself. In the console, the **Analysis** tab shows the domains that DNS Firewall allowed queries for, with their request counts, and DNS Firewall updates this information every hour. The **Allowed domains** view on the **Domain list** tab shows the rule's domain list, which is the allowlist that DNS Firewall enforces.