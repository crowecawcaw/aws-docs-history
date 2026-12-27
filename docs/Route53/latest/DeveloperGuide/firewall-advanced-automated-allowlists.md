

# Automated Allowlists

With Automated Allowlists, DNS Firewall helps you build an allowlist of domains from the DNS query traffic of your VPCs. An Automated Allowlist rule is a rule type with the `ALLOW` action. DNS Firewall creates a domain list for the rule and shows you the domains that it observes in your DNS query traffic. You review the observed domains and add the domains that you want to allow.

Use Automated Allowlists when you want to allow only known domains and block all others (a *walled garden*), but you don't know in advance every domain that your workloads need.

The following topics describe how to set up, review, and manage Automated Allowlists.

**Topics**
+ [How it works](firewall-advanced-automated-allowlists-how-it-works.md)
+ [Considerations](firewall-advanced-automated-allowlists-considerations.md)
+ [Creating a rule](firewall-advanced-automated-allowlists-create.md)
+ [Reviewing domains](firewall-advanced-automated-allowlists-review.md)
+ [Updating domains](firewall-advanced-automated-allowlists-update.md)
+ [Pricing](#firewall-advanced-automated-allowlists-pricing)

## Pricing
<a name="firewall-advanced-automated-allowlists-pricing"></a>

Automated Allowlist rules are billed as DNS Firewall Advanced rules. For more information, see [Amazon Route 53 Pricing](https://aws.amazon.com/route53/pricing/).