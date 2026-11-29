

# Lifecycle events

AWS IoT can publish lifecycle events on the MQTT topics. These events are available by default and they can't be disabled.

**Note**  
Lifecycle messages might be sent out of order. You might receive duplicate messages.  
`thingName` will only be included if the client is connecting using the [exclusive thing](exclusive-thing.md) feature.

**Topics**
+ [Connect/Disconnect events](#connect-disconnect)
+ [Connect attempt failure event](#connect-authfailure-event)
+ [Subscribe/Unsubscribe events](#subscribe-unsubscribe-events)

## Connect/Disconnect events
<a name="connect-disconnect"></a>

**Note**  
With AWS IoT Device Management fleet indexing, you can search for things, run aggregate queries, and create dynamic groups based on thing Connect/Disconnect events. For more information, see [ Fleet indexing](https://docs.aws.amazon.com/iot/latest/developerguide/iot-indexing.html).

AWS IoT publishes a message to the following MQTT topics when a client connects or disconnects:
+ `$aws/events/presence/connected/{{clientId}}` – A client connected to the message broker.
+ `$aws/events/presence/disconnected/{{clientId}}` – A client disconnected from the message broker.

The following is a list of JSON elements that are contained in the connection/disconnection messages published to the `$aws/events/presence/connected/{{clientId}}` topic.

**clientId**  
The client ID of the connecting or disconnecting client.  
Client IDs that contain \# or \+ do not receive lifecycle events.

**thingName**  
The name of your IoT thing. `thingName` will only be included if the client is connecting using the [exclusive thing](exclusive-thing.md) feature.

**clientInitiatedDisconnect**  
True if the client initiated the disconnect. Otherwise, false. Found in disconnect messages only.

**disconnectReason**  
The reason why the client is disconnecting. Found in disconnect messages only. The following table contains valid values and whether the broker will send [Last Will and Testament (LWT) messages](mqtt.md#mqtt-lwt) when the disconnection occurs.  


<table>
<thead>
  <tr><th>Disconnect reason</th><th>Description</th><th>The broker will send the LWT messages</th></tr>
</thead>
<tbody>
  <tr><td><code>AUTH_ERROR</code></td><td>The client failed to authenticate or authorization failed.</td><td>Yes<sup>1</sup></td></tr>
  <tr><td><code>CLIENT_INITIATED_DISCONNECT</code></td><td>The client indicates that it will disconnect. The client can do this by sending either a MQTT <code>DISCONNECT</code> control packet or a <code>Close frame</code> if the client is using a WebSocket connection.</td><td>No</td></tr>
  <tr><td><code>CLIENT_ERROR</code></td><td>The client did something wrong that causes it to disconnect. For example, a client will be disconnected for sending more than 1 MQTT <code>CONNECT</code> packet on the same connection or if the client attempts to publish with a payload that exceeds the payload limit.</td><td>Yes</td></tr>
  <tr><td><code>CONNECTION_LOST</code></td><td>The client-server connection is cut off. This can happen during a period of high network latency or when the internet connection is lost.</td><td>Yes</td></tr>
  <tr><td><code>DUPLICATE_CLIENTID</code></td><td>The client is using a client ID that is already in use. In this case, the client that is already connected will be disconnected with this disconnect reason.</td><td>Yes</td></tr>
  <tr><td><code>FORBIDDEN_ACCESS</code></td><td>The client is not allowed to be connected. For example, a client with a denied IP address will fail to connect.</td><td>Yes<sup>1</sup></td></tr>
  <tr><td><code>MQTT_KEEP_ALIVE_TIMEOUT</code></td><td>If there is no client-server communication for 1.5x of the client's keep-alive time, the client is disconnected.</td><td>Yes</td></tr>
  <tr><td><code>SERVER_ERROR</code></td><td>Disconnected due to unexpected server issues.</td><td>Yes</td></tr>
  <tr><td><code>SERVER_INITIATED_DISCONNECT</code></td><td>Server intentionally disconnects a client for operational reasons.</td><td>Yes</td></tr>
  <tr><td><code>API_INITIATED_DISCONNECT</code></td><td>The client was disconnected using the <code>DeleteConnection</code> API. </td><td>Yes<sup>2</sup></td></tr>
  <tr><td><code>THROTTLED</code></td><td>The client is disconnected for exceeding a throttling limit.</td><td>Yes</td></tr>
  <tr><td><code>WEBSOCKET_TTL_EXPIRATION</code></td><td>The client is disconnected because a WebSocket has been connected longer than its time-to-live value.</td><td>Yes</td></tr>
  <tr><td><code>CUSTOMAUTH_TTL_EXPIRATION</code></td><td>The client is disconnected because it has been connected longer than the time-to-live value of its custom authorizer.</td><td>Yes</td></tr>
</tbody>
</table>

<sup>1</sup>If the device has an active connection before receiving this error.  
<sup>2</sup>To prevent Last Will and Testament (LWT) messages, set `preventWillMessage=true` to override the `DeleteConnection` API's default LWT sending behavior.

**eventType**  
The type of event. Valid values are `connected` or `disconnected`. 

**ipAddress**  
The IP address of the connecting client. This can be in IPv4 or IPv6 format. Found in connection messages only. 

**principalIdentifier**  
The credential used to authenticate. For TLS mutual authentication certificates, this is the certificate ID. For other connections, this is IAM credentials.

**sessionIdentifier**  
A globally unique identifier in AWS IoT that exists for the life of the session.

**timestamp**  
An approximation of when the event occurred.

**versionNumber**  
The version number for the lifecycle event. This is a monotonically increasing long integer value for each client ID connection. The version number can be used by a subscriber to infer the order of lifecycle events.  
The connect and disconnect messages for a client connection have the same version number.  
The version number might skip values and is not guaranteed to be consistently increasing by 1 for each event.  
If a client is not connected for approximately one hour, the version number is reset to 0. For persistent sessions, the version number is reset to 0 after a client has been disconnected longer than the configured time-to-live (TTL) for the persistent session.

A connect message has the following structure.

```json
{
    "clientId": "186b5",
    "thingName": "exampleThing",
    "timestamp": 1573002230757,
    "eventType": "connected",
    "sessionIdentifier": "00000000-0000-0000-0000-000000000000",
    "principalIdentifier": "12345678901234567890123456789012",
    "ipAddress": "192.0.2.0",
    "versionNumber": 0
}
```

A disconnect message has the following structure.

```json
{
    "clientId": "186b5",
    "thingName": "exampleThing",
    "timestamp": 1573002340451,
    "eventType": "disconnected",
    "sessionIdentifier": "00000000-0000-0000-0000-000000000000",
    "principalIdentifier": "12345678901234567890123456789012",
    "clientInitiatedDisconnect": true,
    "disconnectReason": "CLIENT_INITIATED_DISCONNECT",
    "versionNumber": 0
}
```

### Handling client disconnections
<a name="reconnect"></a>

The best practice is to always have a wait state implemented for lifecycle events, including [Last Will and Testament (LWT) messages](mqtt.md). When a disconnect message is received, your code should wait a period of time and verify a device is still offline before taking action. One way to do this is by using [SQS Delay Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-delay-queues.html). When a client receives a LWT or a lifecycle event, you can enqueue a message (for example, for 5 seconds). When that message becomes available and is processed (by Lambda or another service), you can first check if the device is still offline before taking further action.

## Connect attempt failure event
<a name="connect-authfailure-event"></a>

AWS IoT publishes a message to the following MQTT topic when a client is not authorized to connect or when a last will and testament is configured and the client is not authorized to publish to that last will topic.

```text
$aws/events/presence/connect_failed/{{clientId}}
```

The following is a list of JSON elements that are contained in the connect authorization messages published to the `$aws/events/presence/connect_failed/{{clientId}}` topic.

**clientId**  
The client ID of the client that attempted and failed to connect.  
Client IDs that contain \# or \+ do not receive lifecycle events.

**thingName**  
The name of your IoT thing. `thingName` will only be included if the client is connecting using the [exclusive thing](exclusive-thing.md) feature.

**timestamp**  
An approximation of when the event occurred.

**eventType**  
The type of event. Valid value is `connect_failed`.

**connectFailureReason**  
The reason why the connection fails. Valid value is `AUTHORIZATION_FAILED`.

**principalIdentifier**  
The credential used to authenticate. For TLS mutual authentication certificates, this is the certificate ID. For other connections, this is IAM credentials.

**sessionIdentifier**  
A globally unique identifier in AWS IoT that exists for the life of the session.

**ipAddress**  
The IP address of the connecting client. This can be in IPv4 or IPv6 format. Found in connection messages only.

A connection failure message has the following structure.

```JSON
{
    "clientId": "186b5",
    "thingName": "exampleThing",
    "timestamp": 1460065214626,
    "eventType": "connect_failed",
    "connectFailureReason": "AUTHORIZATION_FAILED",
    "principalIdentifier": "12345678901234567890123456789012",
    "sessionIdentifier": "00000000-0000-0000-0000-000000000000",
    "ipAddress" : "192.0.2.0"
}
```

## Subscribe/Unsubscribe events
<a name="subscribe-unsubscribe-events"></a>

AWS IoT publishes a message to the following MQTT topic when a client subscribes or unsubscribes to an MQTT topic:

```text
$aws/events/subscriptions/subscribed/{{clientId}}
```

 or 

```text
$aws/events/subscriptions/unsubscribed/{{clientId}}
```

Where `clientId` is the MQTT client ID that connects to the AWS IoT message broker.

The message published to this topic has the following structure:

```JSON
{
    "clientId": "186b5",
    "thingName": "exampleThing",
    "timestamp": 1460065214626,
    "eventType": "subscribed" | "unsubscribed",
    "sessionIdentifier": "00000000-0000-0000-0000-000000000000",
    "principalIdentifier": "12345678901234567890123456789012",
    "topics" : ["foo/bar","device/data","dog/cat"]
}
```

The following is a list of JSON elements that are contained in the subscribed and unsubscribed messages published to the `$aws/events/subscriptions/subscribed/{{clientId}}` and `$aws/events/subscriptions/unsubscribed/{{clientId}}` topics.

clientId  
The client ID of the subscribing or unsubscribing client.  
Client IDs that contain \# or \+ do not receive lifecycle events.

thingName  
The name of your IoT thing. `thingName` will only be included if the client is connecting using the [exclusive thing](exclusive-thing.md) feature.

eventType  
The type of event. Valid values are `subscribed` or `unsubscribed`. 

principalIdentifier  
The credential used to authenticate. For TLS mutual authentication certificates, this is the certificate ID. For other connections, this is IAM credentials.

sessionIdentifier  
A globally unique identifier in AWS IoT that exists for the life of the session.

timestamp  
An approximation of when the event occurred.

topics  
An array of the MQTT topics to which the client has subscribed.

**Note**  
Lifecycle messages might be sent out of order. You might receive duplicate messages.