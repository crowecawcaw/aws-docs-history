

# Omni-channel customer engagement for airlines

Publication date: **August 15, 2022 ([Diagram history](diagram-history.md))**

With this architecture, you can provide a unified interface for customer service teams, both centralized and on location, at travel and hospitality companies. Deliver personalized customer service across all channels at every stage of the customer journey. Amazon S3 stores website and configuration files, and Amazon CloudFront serves the user interface. AWS Lambda provides personalized recommendations through Amazon API Gateway, Amazon Cognito controls API access, and Amazon DynamoDB stores Traveler 360 data. A Amazon Lex chatbot collects traveler input, Amazon OpenSearch Service searches available products, and Amazon Pinpoint sends recommendations by email or mobile push notification.

## Omni-channel customer engagement for airlines diagram
<a name="omniair-diagram"></a>

![How to provide a personalized omni-channel customer experience for airlines by using AWS services.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/hospitality/images/omni-channel-customer-engagement-for-airlines.png)


The following steps describe the architecture:

1. Use [Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) (Amazon S3) to store website and configuration files. Serve a unified user interface through [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/).

1. Invoke [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/) to provide personalized recommendations for travelers through [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/). Control API access through [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/).

1. Run a serverless database architecture on [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/). Collect key Traveler 360 data from several sources, including personalization workload outputs and systems of record.

1. Use a chatbot powered by [Amazon Lex](https://docs.aws.amazon.com/lexv2/latest/dg/) to collect traveler input data. Automate the delivery of personalized user interactions and recommendations.

1. Use a search service powered by [Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/) to recommend available products in the data bank index.

1. Use [Amazon Pinpoint](https://docs.aws.amazon.com/pinpoint/latest/userguide/) to send recommendations to travelers through email or mobile push notifications.

## Further reading
<a name="omniair-further-reading"></a>

For additional information, see the following resources:
+  [AWS Architecture Icons](https://aws.amazon.com/architecture/icons) 
+  [AWS Architecture Center](https://aws.amazon.com/architecture/) 
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 