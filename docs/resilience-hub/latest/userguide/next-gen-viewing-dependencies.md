

# Viewing discovered dependencies

After dependency discovery is enabled, you can view a table of discovered dependencies with the following columns:


| Column | Description | 
| --- | --- | 
| Dependency name | Identified name or domain name (for example, "LaunchDarkly" or "api.stripe.com") | 
| Top attributed resources | The compute resources that made the most DNS queries to the dependency in the selected time window (up to three), and the number of resources that queried it. Choose a resource to see how the dependency's queries split across its resources, with the rest grouped as Other resources, and to open the resource in the service topology. | 
| Type | AWS service, third-party, or internal | 
| Location | Where the dependency is hosted (for example, AWS us-east-1, Azure us-central, or RFC1918) | 
| Criticality | Hard or soft – user-assigned classification | 
| Query frequency | Visualization of query volume over time | 
| First seen | When the dependency was first discovered | 
| Last seen | When the next generation of Resilience Hub most recently detected the dependency. Query frequency for the most recent 8 hours may still be updating. | 

**Dependency timeline**

The dependency timeline shows when each dependency was first discovered and its activity over time. Select any dependency to view the underlying domain names and destination IP addresses. Usage frequency is available over the past 35 days, shown at hourly detail for single-day windows or daily detail for weekly windows.

**Compute resource attribution**

Next generation Resilience Hub attributes discovered dependencies to the specific compute resources – such as Amazon EC2 instances, Lambda functions, or containers – that make DNS queries to those dependencies. You can filter the dependency list by service (when viewing at the system level), criticality (hard, soft, or unclassified), type (AWS service, third-party, or internal), or location (AWS, third-party, or internal).

To find the resources that the next generation of Resilience Hub attributes a dependency's calls to, use the following fields that the `ListDependencies` operation returns for each dependency. They show the specific compute resources in your service that take the dependency.
+ `topAttributedResources` lists up to three resources with the most queries over the query range.
+ `attributedResourceCount` gives the number of distinct resources that queried the dependency over the query range.
+ Each data point in the query range has its own `attributedResourceCount` for its hour or day.

For dependencies with many querying resources, a count can be lower than the actual number. For more information about the `ListDependencies` operation, see the [Next generation Resilience Hub API Reference](https://docs.aws.amazon.com/resilience-hub/v2/APIReference/API_ListDependencies.html).