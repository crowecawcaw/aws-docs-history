

**Introducing a new console experience for AWS WAF**

You can now use the updated experience to access AWS WAF functionality anywhere in the console. For more details, see [Working with the console](https://docs.aws.amazon.com/waf/latest/developerguide/working-with-console.html). 

# IP category labels in AWS WAF

In supported Regions, AWS WAF automatically adds IP category labels to matching requests in every protection pack (web ACL). A request matches when its client IP address has a known proxy, VPN, or anonymization network classification. You don't configure label generation or add an AWS Managed Rules rule group to receive the labels.

**Note**  
IP category labels are available in all AWS Regions where AWS WAF is available, except the Middle East (Bahrain) Region.

**Note**  
You can't disable automatic IP category label generation, and the labels aren't versioned. AWS WAF updates IP classifications automatically, so the labels for an IP address can change over time. The labels use a dedicated namespace and don't change request handling, so existing rules are unaffected unless you configure them to match this namespace.

Most AWS WAF labels are added by a rule after the rule matches. IP category labels are different. AWS WAF adds them before rule evaluation, independently of any rule. Automatic label generation doesn't use web ACL capacity units (WCUs) and doesn't change how AWS WAF handles a request. A custom rule that you add to match or act on the labels uses the WCUs for that rule statement.

This capability evolves the Anonymous IP list experience by making the network classification signal available without the managed rule group. If you want AWS managed blocking rules, you can continue using the Anonymous IP list. If you want custom handling or want to pass the classification to your application, you can use the automatic labels without the managed rule group.

The automatic labels and the Anonymous IP list are separate classification experiences and don't guarantee matching results for an individual IP address. For example, an IP address that matches an Anonymous IP list rule might not receive an automatic IP category label.

Automatic IP category labels are separate from Bot Control confidence levels. At the targeted protection level, Bot Control can use changes in IP category between token acquisition and use to add `awswaf:managed:aws:bot-control:token_provenance:ip_category_mismatch:{{<level>}}` labels. For more information, see [Bot Control labels](aws-managed-rule-groups-bot.md#aws-managed-rule-groups-bot-labels-rg).

**Important**  
An IP category label classifies the client IP address, not an individual request, session, or user. NAT gateways, carrier-grade NAT, shared networks, and proxy services can mix traffic from many users. For example, a `residential_proxy` label doesn't mean that every request from the IP address was proxied or that the current request is malicious.  
Use the label as one signal. Combine it with context such as authenticated user or session identity, URI path, request rate, and other AWS WAF labels before you block a request. If a request doesn't have an IP category label, treat its category as unknown. The absence of a label doesn't confirm that the client IP address is safe or isn't a proxy.

## Available IP category labels
<a name="waf-ip-category-labels-list"></a>

Category labels use the namespace `awswaf:clientip:network:category:`. The following table lists the category values.


| Value | Description | 
| --- | --- | 
| proxy | A broad proxy classification. A request can also have a more specific proxy category label. | 
| residential\_proxy | A proxy that uses residential ISP address space. | 
| datacenter\_proxy | A proxy that uses data center or cloud hosting address space. | 
| mobile\_proxy | A proxy that uses mobile carrier address space. | 
| vpn | A known VPN exit node. | 
| darknet | A Tor or other anonymization network exit. | 

A request can have more than one category label. For example, AWS WAF can add all of the following labels to a request from a residential proxy that also provides a VPN service:

```
awswaf:clientip:network:category:proxy
awswaf:clientip:network:category:residential_proxy
awswaf:clientip:network:category:vpn
```

When AWS WAF identifies the proxy or VPN service associated with the client IP address, it adds a provider label. Provider labels use the namespace `awswaf:clientip:network:provider:`. For example:

```
awswaf:clientip:network:provider:<provider-name>
```

If AWS WAF doesn't identify a provider, it doesn't add a provider label.

## Using IP category labels
<a name="waf-ip-category-labels-using"></a>

IP category labels are request-time labels. They don't appear as configuration in your protection pack (web ACL), and AWS WAF doesn't provide the underlying list of classified IP addresses. To inspect the labels on requests, enable AWS WAF logging, review sampled requests or label metrics, or add a rule with the Count action that matches the `awswaf:clientip:network:` namespace.

Use IP category labels with request context such as the URI path and request rate. For example, you can do the following:
+ Rate limit requests from residential proxy IP addresses on login, sign-up, or checkout paths.
+ Block requests from anonymization network exits on administrative or API endpoints that shouldn't receive anonymous traffic.
+ Apply the Challenge or CAPTCHA action to requests from VPNs instead of blocking them.
+ Forward category and provider values to your application in a custom request header by using dynamic label interpolation. For information, see [Dynamic label interpolation](waf-dynamic-label-interpolation.md).
+ Count requests from a specific proxy or VPN service by matching its provider label.

Start with the Count action, and review the labels in your AWS WAF logs, sampled requests, and label metrics. Check affected paths and known legitimate traffic, and correlate the labels with authenticated user or session identity, request rate, and other security signals. Residential proxy and VPN address space can include legitimate users, so consider rate limiting, Challenge, or CAPTCHA before you use Block.

**Note**  
AWS WAF records IP category and provider labels in logs for matching requests. The additional labels increase the size of those log records and can increase charges from your logging destination.

To match one category, use a label match statement with `Scope` set to `LABEL` and the fully qualified label key. The following statement matches requests from residential proxy IP addresses:

```
{
  "LabelMatchStatement": {
    "Scope": "LABEL",
    "Key": "awswaf:clientip:network:category:residential_proxy"
  }
}
```

To match every IP category, use `Scope` set to `NAMESPACE` and the key `awswaf:clientip:network:category:`. To match every provider, use the key `awswaf:clientip:network:provider:`. For more information about label match statements, see [Label match rule statement](waf-rule-statement-type-label-match.md).

For a complete rule example, see [Rate limiting requests by IP category](waf-ip-category-labels-example-rate-limit-by-category.md).