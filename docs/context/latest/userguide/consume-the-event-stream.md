

# Consume the event stream

## To consume the stream (JavaScript, SDK v3)
<a name="to-consume-the-stream-javascript-sdk-v3"></a>

```javascript
import { ContextClient, AgenticRetrieveStreamCommand } from "@aws-sdk/client-context";

const client = new ContextClient({ region: "us-east-1" });
const response = await client.send(new AgenticRetrieveStreamCommand({
  agentContextId: "ac-1234567890abcdef",
  messages: [{ role: "USER", content: "What was net revenue by Region last quarter?" }],
}));

for await (const event of response.stream ?? []) {
  if (event.responseEvent) process.stdout.write(event.responseEvent.text ?? "");
  else if (event.result) console.log("\nCitations:", event.result.citations?.length ?? 0);
}
```

## To consume the stream (Java, SDK 2.x)
<a name="to-consume-the-stream-java-sdk-2x"></a>

Event streams need the asynchronous client and a compile-time dependency on `software.amazon.awssdk:netty-nio-client`. The following example prints the answer and the number of citations:

```java
try (ContextAsyncClient client = ContextAsyncClient.builder()
        .region(Region.US_EAST_1)
        .httpClientBuilder(NettyNioAsyncHttpClient.builder().readTimeout(Duration.ofSeconds(120)))
        .build()) {

    AgenticRetrieveStreamRequest request = AgenticRetrieveStreamRequest.builder()
            .agentContextId("ac-1234567890abcdef")
            .messages(Message.builder().role(MessageRole.USER)
                    .content("What was net revenue by Region last quarter?").build())
            .build();

    AgenticRetrieveStreamResponseHandler handler = AgenticRetrieveStreamResponseHandler.builder()
            .subscriber(AgenticRetrieveStreamResponseHandler.Visitor.builder()
                    .onResponseEvent(e -> System.out.print(e.text()))
                    .onResult(e -> System.out.printf("%nCitations: %d%n", e.citations().size()))
                    .build())
            .build();

    client.agenticRetrieveStream(request, handler).join();
}
```