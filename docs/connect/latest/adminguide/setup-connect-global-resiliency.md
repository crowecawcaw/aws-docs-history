

# Set up Connect Customer Global Resiliency

**Note**  
**New user?** Check out the [Connect Customer Global Resiliency Workshop](https://catalog.workshops.aws/amazon-connect-global-resiliency/en-US). This online course guides you through the process of onboarding and testing phone number and agent failover using new APIs through the AWS CLI.  
Global Resiliency is available only for Connect Customer instances created in the following AWS Regions: US East (N. Virginia), US West (Oregon), Asia Pacific (Osaka), Asia Pacific (Tokyo), Europe (Frankfurt), and Europe (London).  
You can only create a replica in the US East (N. Virginia) Region if your source is US West (Oregon), or the other way around. 
You can only create a replica in the Europe (Frankfurt) Region if your source is Europe (London), or the other way around.
You can only create a replica in Asia Pacific (Osaka) Region if your source is Asia Pacific (Tokyo).
To obtain access to this feature, contact your Connect Customer Solutions Architect or Technical Account Manager.

**Important**  
Connect Customer Global Resiliency (ACGR) is the only AWS-supported solution for multi-region resiliency in Connect Customer. AWS does not support third-party or custom-built alternatives for achieving global resiliency. Deploying unsupported solutions might result in denied or reduced service limits on the secondary instance and could impact SLA coverage if downtime is attributed to the unsupported deployment.

With Connect Customer Global Resiliency, you can provide customer service anywhere in the world with the highest reliability, performance, and efficiency. With its distributed telephony features, your contact center can meet international regulatory requirements. 

Connect Customer Global Resiliency provides a set of APIs that you use to:
+ Provision a linked Connect Customer instance in another AWS Region.
+ Provision and manage phone numbers that are global and accessible in both Regions.
+ Distribute telephony traffic and agents across Connect Customer instances and Regions in 10% increments, or shift them all at once. With traffic distribution, you can slowly shift inbound voice contacts and agents across Regions or shift them all at the same time.

  For example, you can distribute inbound voice contacts and agents 100% in US East (N. Virginia) and 0% in US West (Oregon), or 50% in each Region.
+ Access reserved capacity across Regions.
+ Enable or disable global routing across the two linked ACGR instances.
**Note**  
Global routing, analytics, and contact search are enabled by default for all new ACGR instances created on or after September 1, 2026. Existing ACGR instances can migrate to this feature set on request.

**Topics**
+ [Connect Customer Global Resiliency requirements](connect-global-resiliency-requirements.md)
+ [Get started with Connect Customer Global Resiliency](get-started-connect-global-resiliency.md)
+ [Manage traffic distribution groups using Connect Customer APIs](manage-traffic-distribution-groups.md)
+ [Manage phone numbers across Regions using Connect Customer APIs](manage-phone-numbers-across-regions.md)
+ [Global Resiliency for chat](global-resiliency-for-chat.md)
+ [Global Resiliency for queued callbacks](global-resiliency-for-queued-callbacks.md)
+ [Global Resiliency for quick responses](global-resiliency-quick-responses.md)
+ [Global routing across ACGR Regions](global-routing-across-acgr-regions.md)
+ [View your resiliency readiness in Connect Customer Global Resiliency](global-resiliency-readiness-overview.md)
+ [Metrics, Reports and Search across ACGR Regions](metrics-reports-and-search-across-acgr-regions.md)