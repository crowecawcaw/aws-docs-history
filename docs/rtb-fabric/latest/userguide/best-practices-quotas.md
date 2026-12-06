

# Quotas and capacity planning best practices

RTB Fabric quotas protect the service and your partners. Default quotas are sized for evaluation, not production. RTB Fabric doesn't admit requests above a link's approved rate, so plan quotas before traffic arrives, not when errors appear.

## Request quotas before you start onboarding
<a name="best-practices-quotas-before-onboarding"></a>

Requesting quotas too late is one of the most common causes of a delayed or failed onboarding. The default of 1,000 transactions per second (TPS) per link is far less than typical production bid traffic. The defaults of 2 gateways and 2 links per gateway also block most multi-partner deployments. Use the following guidelines:
+ **Request quota increases first** – Request increases before you create gateways or schedule a ramp. AWS reviews each increase, and reviews can take several business days. Treat approved quotas as a prerequisite for your onboarding plan, not a step within it.
+ **Request every quota at once** – Request each quota that your deployment needs, for each AWS Region, in the same submission. For the list of quotas, see [Quotas for AWS RTB Fabric](rtb-fabric-quotas.md).
+ **Include sizing details in the request** – Provide the Region, the number of gateways and links, the expected peak TPS for each link (including daily and seasonal peaks), and your planned ramp dates. AWS can then review capacity alongside the quota.
+ **Submit requests through Service Quotas or AWS Support** – For quotas that aren't listed in the Service Quotas console, open an AWS Support case or contact your account team.
+ **Wait for confirmation before you ramp** – Don't send traffic above the default limits until AWS confirms that the increase is in effect for your account and Region.

If traffic arrives before AWS raises the quota, RTB Fabric drops requests above the approved rate. Link creation also fails when you reach the link limits.

## Size quotas for peak
<a name="best-practices-quotas-peak"></a>
+ Request TPS quotas for each link's daily peak, plus headroom for seasonal peaks such as the fourth quarter, not for average traffic.
+ Convert your traffic units carefully. 800,000 requests per minute is about 13,300 TPS.
+ After AWS approves an increase, make sure that it's in effect before you ramp. Ask AWS to confirm on the case, or watch for RTB Fabric rejecting traffic at the previous limit during the first ramp step.
+ Build alarms that compare each link's traffic with its approved TPS. Service Quotas doesn't publish a utilization metric for these quotas. For more information about quota alarms, see [Recommended alarms](best-practices-monitoring.md#best-practices-monitoring-alarms).

## Scale out across gateways
<a name="best-practices-quotas-scale-out"></a>
+ Distribute high volume across multiple gateways instead of concentrating it on one gateway with a very large number of links or very high TPS.
+ Multiple gateways also give you room for maintenance, capacity changes, and failures.
+ Plan subnet IP space for every gateway that you add. For more information about subnet sizing, see [Size and dedicate gateway subnets](best-practices-gateway-network.md#best-practices-gateway-network-subnets).

## Consolidating traffic onto fewer endpoints
<a name="best-practices-quotas-consolidate"></a>

Each link has its own endpoint. If you spread identical traffic across several links to stay under a per-link quota, your clients must load balance across several URLs. Instead, follow these guidelines:
+ For inbound traffic that partners must send to a single endpoint, use a custom domain on one inbound external link. Request a TPS quota for that link that covers your peak.
+ Contact your account team for a capacity review when one link needs to carry very high TPS.
+ Avoid putting your own load balancer or proxy in front of RTB Fabric just to combine links. It adds latency and becomes another component to scale.