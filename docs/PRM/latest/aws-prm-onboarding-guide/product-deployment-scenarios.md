

# Product and deployment type-specific scenarios

Use the following table to identify the implementation recommendations for your SaaS or AMI product architecture.


<table>
<thead>
  <tr><th>#</th><th>Deployment type</th><th>Where workloads run</th><th>Recommended approach</th></tr>
</thead>
<tbody>
  <tr><td>1</td><td>Multi-tenant SaaS — standard contract (for example, annual subscription)</td><td>Fully in partner account; shared across deals</td><td rowspan="5">Product-level implementation; and<br />Monthly Marketplace Revenue Share %<br /><b>Note:</b> If applicable, specify the dedicated AWS accounts as the product's AWS deployed accounts in its Marketplace Revenue Share. AWS applies the Marketplace Revenue Share % to those accounts' revenue and splits it across a product's active offers.<br />Optional: create a <a href="revenue-attribution-id.md">Revenue Attribution ID</a> and cost allocation % to override the automatic split for AWS Marketplace offers, or for co-sell (ACE) opportunities.</td></tr>
  <tr><td>2</td><td>Multi-tenant SaaS — standard contract + pay-as-you-go (PAYG)</td><td>Fully in partner account; PAYG only as overage</td></tr>
  <tr><td>3</td><td>Multi-tenant SaaS — PAYG</td><td>Fully in partner account; PAYG bills when the customer uses the product</td></tr>
  <tr><td>4</td><td>SaaS with a dedicated AWS account per deal (single-tenant/silo)</td><td>Dedicated partner account per deal</td></tr>
  <tr><td>5</td><td>Multi-tenant SaaS — all customers share the same infrastructure in one AWS account, with each customer's data and workloads kept separate inside it (bridge/pool)</td><td>Fully in partner account; customers share the same resources but are kept separate inside them (for example, one Kubernetes namespace per customer on a shared Amazon EKS cluster, or one database schema per customer)</td></tr>
  <tr><td>6</td><td>Hybrid SaaS — shared control plane, customer data plane</td><td>Control plane in partner account; data plane in customer accounts</td><td>Product-level implementation in partner and customer accounts; and<br />Monthly Marketplace Revenue Share %<br />Optional: create a <a href="revenue-attribution-id.md">Revenue Attribution ID</a> and cost allocation % to override the automatic split for AWS Marketplace offers, or for co-sell (ACE) opportunities.</td></tr>
  <tr><td>7</td><td>BYOL (AMI listing on AWS Marketplace with Bring Your Own License pricing)</td><td>Customer environment; minor usage in partner account (for example, a licensing service)</td><td>Product-level implementation<br /><b>Note:</b> Partner account: <a href="resource-tagging.md">Resource Tagging</a> or <a href="user-agent-string.md">User Agent string</a><br />Customer account: <a href="marketplace-metering.md">AWS Marketplace Metering</a> covers EC2 instances launched from your AMI listing automatically. For other AWS services your product uses, add <a href="resource-tagging.md">Resource Tagging</a> (via IaC)</td></tr>
</tbody>
</table>
