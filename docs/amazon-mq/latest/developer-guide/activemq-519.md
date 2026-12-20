

# ActiveMQ 5.19

 Amazon MQ supports ActiveMQ 5.19, a release that focuses on correctness, bug fixes, and tightened user permissions. For more information about this release, see the [ActiveMQ 5.19 release notes](https://github.com/apache/activemq/releases) on the GitHub website. 

## Breaking changes in ActiveMQ 5.19 on Amazon MQ
<a name="activemq-519-breaking-changes"></a>

The following open-source changes might impact your applications when upgrading to ActiveMQ 5.19. Review these changes before upgrading your broker:
+ **Stricter STOMP protocol adherence:** ActiveMQ 5.19 requires stricter adherence to the Streaming Text Oriented Messaging Protocol (STOMP). If your STOMP client sends a message before connecting, connects twice, or sends a negative message length, the broker closes the client's connection. This change was introduced in ActiveMQ 5.19.8. For more information, see the [ActiveMQ 5.19.8 release notes](https://activemq.apache.org/components/classic/download/classic-05-19-08) on the Apache ActiveMQ website.
+ **Durable topic subscription management:** You can no longer manage durable topic subscriptions of one client from another. To remove a durable topic subscription, use the subscription's original client ID or the ActiveMQ Web Console. This change was introduced in ActiveMQ 5.19.11. For more information, see the [ActiveMQ 5.19.11 release notes](https://activemq.apache.org/components/classic/download/classic-05-19-11) on the Apache ActiveMQ website.