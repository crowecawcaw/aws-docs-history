

# Reviewing and approving domains

You can view the domains for a rule by status. You can filter them by part of a domain name, and sort them by the time the domain was added, by requests in the last 24 hours, or by total requests.

DNS Firewall keeps up to 10,000 domains in each status for a rule. When a status is full, DNS Firewall doesn't add new domains to it until existing domains stop receiving queries, so the list and the **Analysis** tab might not include every domain that your VPCs query. For more information, see [Considerations for Automated Allowlists](firewall-advanced-automated-allowlists-considerations.md).

------
#### [ Console ]

**To review and approve domains**

1. On the rule group's **Rules** tab, find the Automated Allowlist rule. When its **Status** is **Created**, choose the domain list ID in the **Resource value** column.

1. On the domain list page, on the **Domain list** tab, choose **Observed domains**.

1. Review the observed domains. For each domain, the table shows **Total requests**, **Daily frequency**, and **Date first observed**. To find specific domains, use **Filter resources** or sort by a column.

1. To allow domains, select them, and then choose **Add to allow list**. Allowing a domain can take up to 1 hour to take effect. While DNS Firewall applies the change, the **Domain list status** is **Updating**.

1. To reject domains, select them, and then choose **Reject**. Rejected domains appear under **Rejected domains**. To allow a rejected domain later, select it there, and then choose **Add to allow list**.

1. To see the domains that DNS Firewall allowed queries for, choose the **Analysis** tab. For each allowed domain, the table shows **Total requests**, **Daily frequency**, and **Date first observed**.

------
#### [ CLI ]

You can list the observed domains for a rule, with the most requested domains first, by running a AWS CLI command like the following and using your own values. To list allowed or denied domains, set `DomainStatus` to `ALLOWED` or `DENIED`. `ALLOWED` lists the domains that DNS Firewall allowed queries for, whether or not they're in the rule's domain list.

```bash
aws route53resolver list-firewall-rule-domains \
    --firewall-rule-group-id rslvr-frg-0123456789example \
    --firewall-threat-protection-id 0123456789example \
    --query-options DomainStatus=OBSERVED,SortBy=TOTAL_REQUESTS,SortOrder=DESC
```

The following is an example output after you run the command:

```json
{
    "Domains": [
        {
            "DomainName": "example.com",
            "DomainStatus": "OBSERVED",
            "Last24HourRequests": 2000,
            "TotalRequests": 15000,
            "AddedTime": "2026-11-16T10:00:00Z"
        }
    ]
}
```

For more information, see [list-firewall-rule-domains](https://docs.aws.amazon.com/cli/latest/reference/route53resolver/list-firewall-rule-domains.html) in the *AWS CLI Command Reference*.

To list the domains in the allowlist itself, specify the rule's domain list instead:

```bash
aws route53resolver list-firewall-rule-domains \
    --firewall-rule-group-id rslvr-frg-0123456789example \
    --firewall-domain-list-id rslvr-fdl-0123456789example
```

------