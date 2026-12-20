

# Serverless in-game screenshot processor pipeline for game studios

Publication date: **December 23, 2021 ([Diagram history](diagram-history.md))**

This architecture helps you build a serverless image processing pipeline for your games that receives players' in-game screenshots, checks them for profanity, performs transformation, and stores them in the cloud. The processed images can be retrieved for the players' gallery by the game client and the community site.

## Serverless in-game screenshot processor pipeline for game studios diagram
<a name="screenshot-diagram"></a>

![Serverless image processing pipeline that receives, moderates, transforms, and stores in-game screenshots on AWS.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/game-tech/images/serverless-in-game-studios.png)


The following steps describe the architecture.

1. Players take screenshots in-game, which invokes an API to upload those screenshots. The game client needs to send player metadata to the API.

1. An [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/) instance hosts the REST API for the image uploader and processor function.

1. We recommend that you use an authentication method such as [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/) to authenticate all requests processed by API Gateway.

   API Gateway also supports custom authorization using an [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/) function to perform the authentication with an external identity provider.

1. An Lambda function is invoked by API Gateway to receive the image and preprocess it.

1. As part of preprocessing, the image is sent to the [Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/) `DetectModerationLabels` API.

1. You can send a notification for the result of the filtering process to your user through [Amazon Simple Notification Service](https://docs.aws.amazon.com/sns/latest/dg/) (Amazon SNS).

1. (Optional) The raw image can be stored in an [Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) (Amazon S3) bucket.

1. The image processor Lambda function can perform transformations and resizing of the image and add watermarks. The processed image is uploaded to an S3 bucket meant for processed screenshots.

1. The image processor Lambda function extracts the associated in-game metadata (such as player ID, timestamp, and in-game location) in the request object. The metadata is then stored in [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/). The image's associated S3 key is also included in the same DynamoDB item. This step completes the image processing portion of this pipeline.

1. The community site and game client might want to retrieve the stored screenshots to present the gallery of images to players by retrieving the URLs stored in DynamoDB. To retrieve the image, the client or community site initiates a request using API Gateway.

1. The retrieval request invokes the image retrieval Lambda function, which gets the associated item from DynamoDB, which contains the S3 key for the image. Optionally, you can use DynamoDB Accelerator to cache your read requests.

1. The game client and community site request the image from [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/) content delivery network (CDN) fronting the S3 bucket to serve the screenshots.

## Further reading
<a name="screenshot-further-reading"></a>

For additional information, see the following resources:
+ [AWS Architecture Icons](https://aws.amazon.com/architecture/icons)
+ [AWS Architecture Center](https://aws.amazon.com/architecture)
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 
+  [Games Industry Lens – AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/games-industry-lens/games-industry-lens.html) 