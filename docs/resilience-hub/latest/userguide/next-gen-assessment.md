

# Assessment

Next generation Resilience Hub assesses a service in two complementary ways: dependency discovery, which maps what your service calls, and failure mode assessments, which look for weaknesses in how your service is built. Both apply to a service that you have created (see [Create a service](next-gen-create-service.md)), and you can use both from the console or the AWS CLI. The following table describes each capability and where to start.


| Capability | What it tells you | Where to start | 
| --- | --- | --- | 
| Dependency discovery | Finds and classifies the AWS services, internal endpoints, and third-party endpoints that your service calls. It can show you dependencies that you don't know about, such as a call to another AWS Region or a third-party endpoint that your service calls only occasionally.<br />Dependency discovery is an optional add-on that you enable for each service. | [Prerequisites for dependency discovery](next-gen-discovery-prerequisites.md)<br />[Enabling dependency discovery for a service](next-gen-enabling-discovery.md) | 
| Failure mode assessments | Uses generative AI-powered analysis to find potential failure modes in your service, such as a single point of failure or resources in one Availability Zone, and recommends improvements. An assessment evaluates your service against its resilience policy and AWS Well-Architected best practices. | [Running a failure mode assessment at the service level](next-gen-running-service-assessment.md) | 

For pricing, see [Pricing for dependency discovery](next-gen-dependency-discovery-pricing.md) and [Pricing for failure mode assessments](next-gen-assessment-pricing.md).

**Topics**
+ [Dependency discovery](next-gen-dependency-discovery.md)
+ [Failure mode assessments](next-gen-failure-mode-assessments.md)