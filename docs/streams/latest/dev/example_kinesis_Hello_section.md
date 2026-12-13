

# Hello Kinesis

The following code examples show how to get started using Kinesis.

------
#### [ Java ]

**SDK for Java 2.x**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/javav2/example_code/kinesis#code-examples). 

```java
/**
 * Before running this Java V2 code example, set up your development
 * environment, including your credentials.
 * <p>
 * For more information, see the following documentation topic:
 * <p>
 * https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/get-started.html
 */
public class HelloKinesis {

    private static final Logger logger = LoggerFactory.getLogger(HelloKinesis.class);

    public static void main(String[] args) {
        try (KinesisAsyncClient kinesisClient = KinesisAsyncClient.create()) {
            listStreams(kinesisClient);
        }
    }

    /**
     * Lists up to 10 Kinesis data streams in the current account and Region.
     *
     * @param kinesisClient the {@link KinesisAsyncClient} to use
     */
    public static void listStreams(KinesisAsyncClient kinesisClient) {
        logger.info("Hello, Amazon Kinesis! Let's list some of your streams:");
        // The request limit sets the page size. The paginator would still fetch every
        // page, so the publisher limit below stops after the first 10 stream names.
        ListStreamsRequest request = ListStreamsRequest.builder()
            .limit(10)
            .build();

        AtomicInteger count = new AtomicInteger();
        try {
            kinesisClient.listStreamsPaginator(request)
                .streamNames()
                .limit(10)
                .subscribe(name -> {
                    logger.info("  Stream: {}", name);
                    count.incrementAndGet();
                })
                .join();

            if (count.get() == 0) {
                logger.info("No streams found in your account.");
            } else {
                logger.info("Found {} stream(s).", count.get());
            }
        } catch (CompletionException e) {
            if (e.getCause() instanceof LimitExceededException) {
                logger.error("The request rate is too high. Wait briefly and then retry.");
            }
            throw e;
        }
    }
}
```
+  For API details, see [ListStreams](https://docs.aws.amazon.com/goto/SdkForJavaV2/kinesis-2013-12-02/ListStreams) in *AWS SDK for Java 2.x API Reference*. 

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/kinesis#code-examples). 

```python
import logging

import boto3
from botocore.exceptions import ClientError

logger = logging.getLogger(__name__)


def hello_kinesis():
    """
    Lists Kinesis data streams with a limit of 10 and displays the results.
    Use this example to verify that your environment is configured correctly.
    """
    kinesis_client = boto3.client("kinesis")
    print("Hello, Amazon Kinesis! Let's list some of your streams:\n")
    try:
        response = kinesis_client.list_streams(Limit=10)
        stream_summaries = response.get("StreamSummaries", list())
        if stream_summaries:
            for summary in stream_summaries:
                print(f"  Stream: {summary['StreamName']}")
            print(f"\nFound {len(stream_summaries)} stream(s).")
        else:
            print("No streams found in your account.")
    except ClientError as err:
        if err.response["Error"]["Code"] == "LimitExceededException":
            logger.error("Request rate too high. Retry after a brief delay.")
        else:
            logger.error(
                "Error listing streams: %s: %s",
                err.response["Error"]["Code"],
                err.response["Error"]["Message"],
            )
        raise


if __name__ == "__main__":
    hello_kinesis()
```
+  For API details, see [ListStreams](https://docs.aws.amazon.com/goto/boto3/kinesis-2013-12-02/ListStreams) in *AWS SDK for Python (Boto3) API Reference*. 

------

For a complete list of AWS SDK developer guides and code examples, see [Using this service with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.