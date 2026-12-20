

# Multiplayer session-based game hosting on AWS

Publication date: **September 1, 2022 ([Diagram history](diagram-history.md))**

This architecture enables you to use [Amazon GameLift Servers](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/) multi-Region fleets and a serverless backend solution to host a session-based multiplayer game.

## Multiplayer session-based game hosting on AWS diagram
<a name="multiplayer-diagram"></a>

![Using Amazon GameLift Servers multi-Region fleets and a serverless backend to host a session-based multiplayer game.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/game-tech/images/multiplayer-session-based-game-hosting-on-aws.png)


The following steps describe the architecture.

1. The game client requests an [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/) identity and temporary AWS credentials.

1. The client signs a matchmaking request to [API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/) with the temporary credentials. The request includes client latency information to supported AWS Regions.

1. API Gateway calls an [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/) function with player identity information.

1. The Lambda function gets the player skill level from a [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/) table.

1. The Lambda function requests matchmaking from Amazon GameLift Servers FlexMatch with player skill and latency data.

1. Amazon GameLift Servers FlexMatch creates a match with multiple players, and an Amazon GameLift Servers queue allocates a session in an Amazon GameLift Servers fleet location based on the latency data.

1. Amazon GameLift Servers FlexMatch publishes an event to [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/) on matchmaking success.

1. Amazon SNS triggers a subscribed Lambda function for ticket processing.

1. The Lambda function stores the ticket result in a DynamoDB table.

1. The game client polls for matchmaking success on a defined interval from API Gateway.

1. The Lambda function checks matchmaking information from the DynamoDB table and informs the client of a successful match by returning server IP, port, and player session ID.

1. The client connects directly to the server and sends the player session ID. The Amazon GameLift Servers Server SDK is used to validate the player session.

1. Game servers send logs and metrics to [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/) with the CloudWatch agent.

## Further reading
<a name="multiplayer-further-reading"></a>

For additional information, see the following resources:
+ [AWS Architecture Icons](https://aws.amazon.com/architecture/icons)
+ [AWS Architecture Center](https://aws.amazon.com/architecture)
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 