

AWS Migration Hub and AWS Application Discovery Service retire on March 31, 2027. To keep your migrations moving forward, move to AWS Transform. With AWS Transform, you can accelerate and simplify transforming infrastructure, applications, and code by using AI agents. For more information about AWS Transform, see [AWS Transform](https://aws.amazon.com/transform) on the AWS website.

# Tracking migration updates in AWS Migration Hub

To better understand how Migration Hub helps you monitor the progress of a migration, there are three concepts to understand in Migration Hub:
+ Applications
+ Resources (for example, servers)
+ Updates

Migration tools like AWS Application Migration Service (Application Migration Service), AWS Database Migration Service (AWS DMS), and integrated partners' tools send updates to AWS Migration Hub. These updates include information about how a particular resource migration (for example, server or database) is progressing. One or more resources are grouped together to make an application. Each application has a dedicated page in Migration Hub where you can see the updates for all the resources in the application.

When Migration Hub receives an update, it is displayed on the updates page. There can be a delay of up to five minutes for the initial update to appear in the updates page.

**Topics**
+ [Tracking when you use AWS Application Migration Service to perform discovery first and then migrate](updates-tracking-wt-disco-first.md)
+ [Tracking when you use AWS Application Migration Service to migrate without performing discovery](updates-tracking-wt-no-disco.md)
+ [Troubleshooting and manually mapping migration updates in AWS Migration Hub](updates-tracking-wt-troubleshooting.md)