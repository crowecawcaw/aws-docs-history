

# Filter AWS Network Firewall rule groups by URL and domain category

You can apply URL and domain category filters to filter network traffic on predefined content categories. You can use this feature with Suricata compatible rule strings and standard AWS Network Firewall stateful rule groups.

You can use two types of filtering keywords. 
+ `aws_url_category` – Evaluates complete URLs and domains in HTTP/HTTPS traffic
+ `aws_domain_category` – Evaluates only domain information from TLS SNI or HTTP host headers

To use the filters, provide either the `aws_url_category` or `aws_domain_category` keyword followed by the [supported categories](#supported-categories) you want to filter for. For example, `aws_url_category:Malicious;` You can specify multiple categories per rule. For more information, see [Stateful rules examples: URL/domain category filter](suricata-examples.md#suricata-example-rule-with-url-filter). 

## Comparing URL and domain category filtering
<a name="rule-groups-url-filtering-how-it-works"></a>

The following table compares how the `aws_url_category` and `aws_domain_category` keywords evaluate traffic.


| Attribute | `aws_url_category` keyword | `aws_domain_category` keyword | 
| --- | --- | --- | 
| Supported protocols in rules | HTTP | TLS, HTTP | 
| Traffic handling | **For HTTP traffic**: Evaluates the complete URL, including the domain and path<br />**For HTTPS traffic**: Requires TLS inspection to evaluate URLs. Without TLS inspection, the firewall treats HTTPS traffic as encrypted TLS traffic and cannot evaluate it | **For HTTP traffic**: Evaluates the domain<br />**For TLS traffic**: Evaluates domain from SNI field. No TLS inspection required | 
| Evaluation order | Complete URL path evaluation (up to 30 recursive path lookups). If no match is found, falls back to domain-level evaluation (up to 10 recursive subdomain lookups) | Evaluates only domain-level information (up to 10 recursive subdomain lookups) | 
| Matches against |  +  URI field from HTTP request headers (requires TLS inspection for HTTPS traffic) <br />+  Domain from HTTP request headers   |  +  Server Name Indication (SNI) field from TLS handshake <br />+  Domain from HTTP request headers   | 

## Supported categories
<a name="supported-categories"></a>

The following list shows the categories that you can specify with the `aws_url_category` and `aws_domain_category` keywords:

```
"Abortion",
"Adult and Mature Content",
"Artificial Intelligence and Machine Learning",
"Arts and Culture",
"Business and Economy",
"Career and Job Search",
"Child Abuse",
"Command and Control",
"Criminal and Illegal Activities",
"Cryptocurrency",
"Dating",
"Education",
"Email",
"Entertainment",
"Family and Parenting",
"Fashion",
"Financial Services",
"Food and Dining",
"For Kids",
"Gambling",
"Government and Legal",
"Hacking",
"Health",
"Hobbies and Interest",
"Home and Garden",
"Lifestyle",
"Malicious",
"Malware",
"Marijuana",
"Military",
"News",
"Online Ads",
"Parked Domains",
"Pets",
"Phishing",
"Private IP Address",
"Proxy Avoidance",
"Real Estate",
"Redirect",
"Religion",
"Search Engines and Portals",
"Science",
"Shopping",
"Social Networking",
"Spam",
"Sports and Recreation",
"Technology and Internet",
"Translation",
"Travel",
"Vehicles",
"Violence and Hate Speech"
```

## Limitations of using URL and domain category filtering
<a name="rule-groups-url-filtering-limitations"></a>

Consider the following limitations and behaviors when you use URL and domain category filtering.
+ You must enable TLS inspection on your firewall to perform URL category filtering on HTTPS traffic. For more information, see [Inspecting SSL/TLS traffic with TLS inspection configurations in AWS Network Firewall](tls-inspection-configurations.md).
+ Without TLS inspection, only domain-level filtering is possible for encrypted traffic.
+ To strengthen domain-based filtering for encrypted traffic, and to prevent a client from asserting an allowed domain while connecting to an unrelated IP address, consider enabling resolved IP validation. It verifies that the connection's destination IP address was resolved from the matched domain by your VPC's Amazon Route 53 Resolver, and extends domain-based filtering to traffic that carries no domain name. For more information, see [Resolved IP validation in AWS Network Firewall](route53-resolved-ip-validation.md).
+ A single URL can map to multiple categories.
+ Network Firewall automatically maintains and updates the category database.
+ You can specify multiple categories in a single rule.
+ You cannot combine `aws_url_category` and `aws_domain_category` with geographic IP filtering (`geoip`) in the same rule. You must create separate rules if you want to filter traffic using both geographic IP filter and URL/domain category filter.
+ URL/domain category filtering might increase traffic latency, due to the additional category lookups performed for each connection matching the rule protocol and IP specifications.