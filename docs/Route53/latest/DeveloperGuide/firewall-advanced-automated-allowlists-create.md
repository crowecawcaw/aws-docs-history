

# Creating an Automated Allowlist rule

When you create the Automated Allowlist rule, you choose the look-back period for the DNS query traffic that DNS Firewall uses to build the first set of observed domains, from 1 hour to 1 week. You can't change this setting after you create the rule.

If you already use a walled-garden setup with your own allowlist, you can optionally start the Automated Allowlist rule with the domains from that domain list. This is a one-time copy, and afterward the two lists are independent. The source must be a completed, Regional domain list that you own, not an AWS managed domain list or another Automated Allowlist domain list. Imported domains are added to the rule's domain list. While the import runs, the status of the rule's domain list is `IMPORTING`, and then it changes to `COMPLETE`, or to `COMPLETE_IMPORT_FAILED` if the import fails. You can't add, remove, or reject domains until the import finishes.

DNS Firewall creates a domain list for the rule, named `AutoAllowlist - {{rule-name}}`. The rule status is `CREATING` while DNS Firewall builds the first set of observed domains, and changes to `COMPLETE` (**Created** in the console) when they're ready.

For general information about rules, see [Creating a rule group and rules](resolver-dns-firewall-rule-group-adding.md) and [Rule settings in DNS Firewall](resolver-dns-firewall-rule-settings.md).

------
#### [ Console ]

Before you start, you need a rule group that's associated with one or more VPCs. The rule group can be empty or can already contain rules. For more information, see [Creating a rule group and rules](resolver-dns-firewall-rule-group-adding.md) and [Managing associations between your VPC and Resolver DNS Firewall rule group](resolver-dns-firewall-vpc-associating-rule-group.md).

**To add an Automated Allowlist rule**

1. Open the Amazon Virtual Private Cloud console at [https://console.aws.amazon.com/vpc/](https://console.aws.amazon.com/vpc/).

1. In the navigation pane, under **DNS Firewall**, choose **Rule groups**.

1. Choose the name of your rule group, and then on the **Rules** tab, choose **Add rule**.

1. Under **Rule details**, enter a **Name** for the rule. For **Tier option**, choose **Advanced**.

1. Under **Rule configurations**, for **Rule type**, choose **Automated allow list**.

1. For **Analysis timeframe**, choose the look-back period for the DNS query traffic that DNS Firewall analyzes to find observed domains, from 1 hour to 1 week. You can't change the timeframe after you create the rule.

1. (Optional) For **Import a domain list**, choose an existing domain list to copy into the allowlist. This is a one-time copy. Afterward, the two lists are independent.

1. For **Action**, the action is set to **ALLOW** and can't be changed. Choose **Add rule**.

1. (Optional) After you review the observed domains and add the ones that your workloads need to the allowlist, add a rule that blocks all other domains. Before you add it, compare the **Analysis** tab with **Allowed domains** to find domains that your workloads need that aren't in the allowlist yet. Also add the redirection targets from the Resolver query logs for the VPCs that use the rule group. The **Analysis** tab might not show every domain if a status is full, so also check the query names in those query logs for domains that the allowlist and its wildcard domains don't cover yet. Use a domain list that contains the wildcard `*`, set the action to **BLOCK**, and give the rule a higher priority number than the Automated Allowlist rule. For an example, see [Resolver DNS Firewall walled garden example](resolver-dns-firewall-getting-started.md#dns-firewall-walled-garden-example).

The rule appears on the **Rules** tab with the rule type **Automated allow list** and the status **Creating**. The console gives the rule the next available priority, after any existing rules in the rule group. If the rule group already has a rule that blocks all other domains, change the priority of that rule to a higher number than the Automated Allowlist rule's priority, so that the Automated Allowlist rule runs first. You can't change the Automated Allowlist rule until its status is **Created**.

To review the observed domains, choose **View domain list** in the success message, or choose the rule's **Resource value**.

------
#### [ CLI ]

You can create an Automated Allowlist rule by running a AWS CLI command like the following and using your own values. Use `--priority` to set the rule's priority. To start the allowlist with the domains from an existing domain list, add `"ImportFromFirewallDomainListId":"{{domain-list-id}}"` to `AutoAllowlist`.

```bash
aws route53resolver create-firewall-rule \
    --creator-request-id my-request-id \
    --firewall-rule-group-id rslvr-frg-0123456789example \
    --name my-automated-allowlist \
    --priority 100 \
    --action ALLOW \
    --firewall-rule-type '{"AutoAllowlist":{"InitialDataTimeframeHours":24}}'
```

The response includes the rule's `FirewallThreatProtectionId` and, in `FirewallRuleType`, the `AutoAllowlistFirewallDomainListId` of the rule's domain list. You use these IDs to review and update domains. For more information, see [create-firewall-rule](https://docs.aws.amazon.com/cli/latest/reference/route53resolver/create-firewall-rule.html) in the *AWS CLI Command Reference*.

------