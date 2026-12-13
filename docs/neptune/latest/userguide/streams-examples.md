

# Neptune Streams Examples

The following examples show how to access change-log stream data in Amazon Neptune.

Enable Neptune Streams on your DB cluster before you run these examples. If you haven't enabled Streams, the stream endpoint returns an `UnsupportedOperationException` error with the message `Neptune Stream is not enabled.` For instructions on enabling Streams, see [Enabling Neptune Streams](streams-using-enabling.md).

**Topics**
+ [`AT_SEQUENCE_NUMBER` Change Log](#streams-examples-at_seq)
+ [`AFTER_SEQUENCE_NUMBER` Change Log](#streams-examples-after_seq)
+ [`TRIM_HORIZON` Change Log](#streams-examples-trim)
+ [`LATEST` Change Log](#streams-examples-latest)
+ [Compression Change Log](#streams-examples-compress)

## `AT_SEQUENCE_NUMBER` Change Log
<a name="streams-examples-at_seq"></a>

Before you run these examples, enable Neptune Streams on your DB cluster. For more information, see [Enabling Streams](streams-using-enabling.md). If your cluster uses IAM database authentication, sign each request with Signature Version 4. For more information, see [Connecting with IAM authentication](iam-auth-connecting.md).

The following example shows a Gremlin or openCypher `AT_SEQUENCE_NUMBER` change log.

```json
curl -s "https://{{Neptune-DNS}}:8182/propertygraph/stream?limit=1&commitNum=1&opNum=1&iteratorType=AT_SEQUENCE_NUMBER" |jq
{
  "lastEventId": {
    "commitNum": 1,
    "opNum": 1
  },
  "lastTrxTimestamp": 1560011610678,
  "format": "PG_JSON",
  "records": [
    {
      "eventId": {
        "commitNum": 1,
        "opNum": 1
      },
      "commitTimestamp": 1560011610678,
      "data": {
        "id": "d2b59bf8-0d0f-218b-f68b-2aa7b0b1904a",
        "type": "vl",
        "key": "label",
        "value": {
          "value": "vertex",
          "dataType": "String"
        }
      },
      "op": "ADD",
      "isLastOp": true
    }
  ],
  "totalRecords": 1
}
```

This one shows a SPARQL example of an `AT_SEQUENCE_NUMBER` change log.

------
#### [ AWS CLI ]

```
aws neptunedata get-sparql-stream \
  --endpoint-url https://{{your-neptune-endpoint}}:{{port}} \
  --limit 1 \
  --commit-num 1 \
  --op-num 1 \
  --iterator-type AT_SEQUENCE_NUMBER
```

For more information, see [get-sparql-stream](https://docs.aws.amazon.com/cli/latest/reference/neptunedata/get-sparql-stream.html) in the AWS CLI Command Reference.

------
#### [ SDK ]

```python
import boto3
import json
from botocore.config import Config

client = boto3.client(
    'neptunedata',
    endpoint_url='https://{{your-neptune-endpoint}}:{{port}}',
    config=Config(read_timeout=None, retries={'total_max_attempts': 1})
)

response = client.get_sparql_stream(
    limit=1,
    commitNum=1,
    opNum=1,
    iteratorType='AT_SEQUENCE_NUMBER'
)

print(json.dumps(response, indent=2, default=str))
```

For more information about using the AWS SDK with Neptune, see [AWS SDK](get-started-cli-tools.md#get-started-cli-tools-sdk).

------
#### [ awscurl ]

```
awscurl "https://{{your-neptune-endpoint}}:{{port}}/sparql/stream?limit=1&commitNum=1&opNum=1&iteratorType=AT_SEQUENCE_NUMBER" \
  --region {{us-east-1}} \
  --service neptune-db | jq
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------
#### [ curl ]

```
curl -s "https://{{your-neptune-endpoint}}:{{port}}/sparql/stream?limit=1&commitNum=1&opNum=1&iteratorType=AT_SEQUENCE_NUMBER" | jq
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------

The **awscurl** and **curl** examples return a response similar to the following. The AWS CLI and AWS SDK return the same fields, but they name the timestamp fields `lastTrxTimestampInMillis` and `commitTimestampInMillis` instead of `lastTrxTimestamp` and `commitTimestamp`.

```json
{
  "lastEventId": {
    "commitNum": 1,
    "opNum": 1
  },
  "lastTrxTimestamp": 1571252030566,
  "format": "NQUADS",
  "records": [
    {
      "eventId": {
        "commitNum": 1,
        "opNum": 1
      },
      "commitTimestamp": 1571252030566,
      "data": {
        "stmt": "<https://test.com/s> <https://test.com/p> <https://test.com/o> .\n"
      },
      "op": "ADD",
      "isLastOp": true
    }
  ],
  "totalRecords": 1
}
```

## `AFTER_SEQUENCE_NUMBER` Change Log
<a name="streams-examples-after_seq"></a>

The following example shows a Gremlin or openCypher `AFTER_SEQUENCE_NUMBER` change log.

```json
curl -s "https://{{Neptune-DNS}}:8182/propertygraph/stream?limit=1&commitNum=1&opNum=1&iteratorType=AFTER_SEQUENCE_NUMBER" |jq
{
  "lastEventId": {
    "commitNum": 2,
    "opNum": 1
  },
  "lastTrxTimestamp": 1560011633768,
  "format": "PG_JSON",
  "records": [
    {
      "commitTimestamp": 1560011633768,
      "eventId": {
        "commitNum": 2,
        "opNum": 1
      },
      "data": {
        "id": "d2b59bf8-0d0f-218b-f68b-2aa7b0b1904a",
        "type": "vl",
        "key": "label",
        "value": {
          "value": "vertex",
          "dataType": "String"
        }
      },
      "op": "REMOVE",
      "isLastOp": true
    }
  ],
  "totalRecords": 1
}
```

## `TRIM_HORIZON` Change Log
<a name="streams-examples-trim"></a>

The following example shows a Gremlin or openCypher `TRIM_HORIZON` change log.

```json
curl -s "https://{{Neptune-DNS}}:8182/propertygraph/stream?limit=1&iteratorType=TRIM_HORIZON" |jq
{
  "lastEventId": {
    "commitNum": 1,
    "opNum": 1
  },
  "lastTrxTimestamp": 1560011610678,
  "format": "PG_JSON",
  "records": [
    {
      "commitTimestamp": 1560011610678,
      "eventId": {
        "commitNum": 1,
        "opNum": 1
      },
      "data": {
        "id": "d2b59bf8-0d0f-218b-f68b-2aa7b0b1904a",
        "type": "vl",
        "key": "label",
        "value": {
          "value": "vertex",
          "dataType": "String"
        }
      },
      "op": "ADD",
      "isLastOp": true
    }
  ],
  "totalRecords": 1
}
```

## `LATEST` Change Log
<a name="streams-examples-latest"></a>

The following example shows a Gremlin or openCypher `LATEST` change log. Note that the API parameters `limit`, `commitNum`, and `opNum` are completely optional.

```json
curl -s "https://{{Neptune-DNS}}:8182/propertygraph/stream?iteratorType=LATEST" | jq
{
  "lastEventId": {
    "commitNum": 21,
    "opNum": 4
  },
  "lastTrxTimestamp": 1634710497743,
  "format": "PG_JSON",
  "records": [
    {
      "commitTimestamp": 1634710497743,
      "eventId": {
        "commitNum": 21,
        "opNum": 4
      },
      "data": {
        "id": "24be4e2b-53b9-b195-56ba-3f48fa2b60ac",
        "type": "e",
        "key": "label",
        "value": {
          "value": "created",
          "dataType": "String"
        },
        "from": "4",
        "to": "5"
      },
      "op": "REMOVE",
      "isLastOp": true
    }
  ],
  "totalRecords": 1
}
```

## Compression Change Log
<a name="streams-examples-compress"></a>

The following example shows a Gremlin or openCypher compression change log.

```json
curl -sH \
  "Accept-Encoding: gzip" \
  "https://{{Neptune-DNS}}:8182/propertygraph/stream?limit=1&commitNum=1" \
  -H "Accept-Encoding: gzip" \
  -v |gunzip -|jq
> GET /propertygraph/stream?limit=1 HTTP/1.1
> Host: localhost:8182
> User-Agent: curl/7.64.0
> Accept: /
> Accept-Encoding: gzip
*> Accept-Encoding: gzip*
>
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Connection: keep-alive
*< content-encoding: gzip*
< content-length: 191
<
{ [191 bytes data]
Connection #0 to host localhost left intact
{
  "lastEventId": {
    "commitNum": 1,
    "opNum": 1
  },
  "lastTrxTimestamp": 1558942160603,
  "format": "PG_JSON",
  "records": [
    {
      "commitTimestamp": 1558942160603,
      "eventId": {
        "commitNum": 1,
        "opNum": 1
      },
      "data": {
        "id": "v1",
        "type": "vl",
        "key": "label",
        "value": {
          "value": "person",
          "dataType": "String"
        }
      },
      "op": "ADD",
      "isLastOp": true
    }
  ],
  "totalRecords": 1
}
```