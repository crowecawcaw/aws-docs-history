

# Weighted routing

With weighted routing, you can link multiple resources to a single domain name (example.com) or subdomain name (acme.example.com) and choose how much traffic goes to each resource. This can be useful for load balancing and testing new versions of software.

To set up weighted routing, you create records with the same name and type for each of your resources. You give each record a relative weight that matches how much traffic you want to send to each resource. Amazon Route 53 sends traffic to a resource based on the weight you assign to the record as a share of the total weight for all records in the group: 

![Formula for how much traffic is routed to a given resource: weight for a specified record / sum of the weights for all records.](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/images/WRR_calculation.png)


For example, if you want to send a tiny part of your traffic to one resource and the rest to another resource, you might set weights of 1 and 255. The resource with a weight of 1 gets 1/256th of the traffic (1/(1\+255)), and the other resource gets 255/256ths (255/(1\+255)). You can slowly change the balance by changing the weights. If you want to stop sending traffic to a resource, change the weight for that record to 0.

A record that has a weight of 0 might still receive traffic. If all the records that have a weight greater than 0 are unhealthy, Route 53 responds to queries with the zero-weighted records. If you no longer want Route 53 to route any traffic to a resource, delete the record. For more information, see [Health checks and weighted routing](#routing-policy-weighted-healthchecks).

For information about values that you specify when you use the weighted routing policy to create records, see the following topics:
+ [Values specific for weighted records](resource-record-sets-values-weighted.md)
+ [Values specific for weighted alias records](resource-record-sets-values-weighted-alias.md)
+ [Values that are common for all routing policies](resource-record-sets-values-shared.md)
+ [Values that are common for alias records for all routing policies](resource-record-sets-values-alias-common.md)

You can use weighted routing policy for records in a private hosted zone.

## Health checks and weighted routing
<a name="routing-policy-weighted-healthchecks"></a>

If you give nonzero weights to some records in a group of weighted records and zero weights to others, health checks work the same as when all records have nonzero weights, except for the following:
+ Route 53 initially considers only the nonzero weighted records, if any.
+ If all the records that have a weight greater than 0 are unhealthy, then Route 53 considers the zero-weighted records.

A zero-weighted record that doesn't have a health check is always considered healthy. This includes an alias record that has **Evaluate Target Health** set to **No**. When all the records that have a weight greater than 0 are unhealthy, Route 53 responds with that record even if its resource is unavailable. Make sure that the zero-weight target also has a viable answer to a DNS query.

The following table details the behavior when the 0-weight record includes a health check:


**Zero-weight record with health check**  

<table>
<thead>
  <tr><th> </th><th>Record 1</th><th>Record 2</th><th>Record 3</th></tr>
</thead>
<tbody>
  <tr><td>Weight</td><td>1</td><td>1</td><td>0</td></tr>
  <tr><td>Includes health check?</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><th colspan="4"></th></tr>
  <tr><td>Health check status</td><td>Unhealthy</td><td>Unhealthy</td><td>Healthy</td></tr>
  <tr><td>DNS query answered?</td><td>No</td><td>No</td><td>Yes</td></tr>
  <tr><th colspan="4"></th></tr>
  <tr><td>Health check status</td><td>Unhealthy</td><td>Unhealthy</td><td>Unhealthy</td></tr>
  <tr><td>DNS query answered?</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><th colspan="4"></th></tr>
  <tr><td>Health check status</td><td>Unhealthy</td><td>Healthy</td><td>Unhealthy</td></tr>
  <tr><td>DNS query answered?</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><th colspan="4"></th></tr>
  <tr><td>Health check status</td><td>Healthy</td><td>Healthy</td><td>Unhealthy</td></tr>
  <tr><td>DNS query answered?</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><th colspan="4"></th></tr>
  <tr><td>Health check status</td><td>Healthy</td><td>Healthy</td><td>Healthy</td></tr>
  <tr><td>DNS query answered?</td><td>Yes</td><td>Yes</td><td>No</td></tr>
</tbody>
</table>


The following table details the behavior when the 0-weight record doesn't include a health check:


**Zero-weight record without health check**  

<table>
<thead>
  <tr><th> </th><th>Record 1</th><th>Record 2</th><th>Record 3</th></tr>
</thead>
<tbody>
  <tr><td>Weight</td><td>1</td><td>1</td><td>0</td></tr>
  <tr><td>Includes health check?</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><th colspan="4"></th></tr>
  <tr><td>Health check status</td><td>Healthy</td><td>Healthy</td><td>N/A</td></tr>
  <tr><td>DNS query answered?</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><th colspan="4"></th></tr>
  <tr><td>Health check status</td><td>Unhealthy</td><td>Unhealthy</td><td>N/A</td></tr>
  <tr><td>DNS query answered?</td><td>No</td><td>No</td><td>Yes</td></tr>
  <tr><th colspan="4"></th></tr>
  <tr><td>Health check status</td><td>Unhealthy</td><td>Healthy</td><td>N/A</td></tr>
  <tr><td>DNS query answered?</td><td>No</td><td>Yes</td><td>No</td></tr>
</tbody>
</table>
