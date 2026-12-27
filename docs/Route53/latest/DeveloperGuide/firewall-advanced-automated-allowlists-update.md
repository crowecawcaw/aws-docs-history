

# Updating domains in an allowlist

You can make the following updates to the rule's domain list:

`ADD`  
Approves a domain. You can also add domains that DNS Firewall hasn't observed, including wildcard domains.

`REMOVE`  
Removes a domain from the allowlist.

`DENY`  
Rejects an observed domain. If the domain is in the allowlist, DNS Firewall also removes it. `DENY` accepts exact domain names only, not wildcards.

------
#### [ Console ]

**To add domains to an allowlist**

1. On the domain list page, on the **Domain list** tab, choose **Allowed domains**, and then choose **Add domains**.

1. Under **Enter one domain per line**, enter up to 1,000 domains. You can add domains that DNS Firewall hasn't observed. To allow all subdomains of a domain, start the name with an asterisk, for example `*.example.com`.

1. Choose **Add**. The domains appear under **Allowed domains**. Allowing a domain can take up to 1 hour to take effect.

1. (Optional) After you add the domains that your workloads need, add a rule that blocks all other domains, if the rule group doesn't already have one. For the full steps, see [Creating an Automated Allowlist rule](firewall-advanced-automated-allowlists-create.md) and the walled garden example in [Resolver DNS Firewall walled garden example](resolver-dns-firewall-getting-started.md#dns-firewall-walled-garden-example).

To change or remove a domain, select it under **Allowed domains**, and then choose **Edit** or **Delete**.

------
#### [ CLI ]

You can approve observed domains by running a AWS CLI command like the following and using your own values. To remove or reject domains, set `--operation` to `REMOVE` or `DENY`.

```bash
aws route53resolver update-firewall-domains \
    --firewall-domain-list-id rslvr-fdl-0123456789example \
    --operation ADD \
    --domains example.com "*.example.org"
```

For more information, see [update-firewall-domains](https://docs.aws.amazon.com/cli/latest/reference/route53resolver/update-firewall-domains.html) in the *AWS CLI Command Reference*.

------