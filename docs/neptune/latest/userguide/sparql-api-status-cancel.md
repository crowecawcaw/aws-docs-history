

# SPARQL query cancellation

You can cancel a running SPARQL query in Neptune by specifying its query ID.

To find the ID of the query to cancel, use the [SPARQL query status API](sparql-api-status.md). Its response lists each running query with its `queryId`.

## SPARQL query cancellation request parameters
<a name="sparql-api-status-cancel-request"></a>

To cancel a query, send the following parameters in the body of a `POST` request to the `https://{{your-neptune-endpoint}}:{{port}}/sparql/status` endpoint.

**cancelQuery**  
(Required) Tells the status command to cancel a query. This parameter does not take a value.

**queryId**  
(Required) The ID of the running SPARQL query to cancel.

**silent**  
(Optional) Controls how the cancelled query reports the cancellation to its client. If `silent=true`, the cancelled query returns a successful response with an empty or truncated result. If `silent` is not present or `silent=false`, the cancelled query returns a `CancelledByUserException` error. In both cases, the cancel request itself succeeds. The following examples show each response.

## SPARQL query cancellation examples
<a name="sparql-api-status-cancel-example"></a>

**Example 1: Cancellation with `silent=false`**  
The following examples use the status command to cancel a query with the `silent` parameter set to `false`:

------
#### [ awscurl ]

```
awscurl https://{{your-neptune-endpoint}}:{{port}}/sparql/status \
  --region {{us-east-1}} \
  --service neptune-db \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "cancelQuery&queryId=4d5c4fae-aa30-41cf-9e1f-91e6b7dd6f47&silent=false"
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------
#### [ curl ]

```
curl https://{{your-neptune-endpoint}}:{{port}}/sparql/status \
  -d "cancelQuery" \
  -d "queryId=4d5c4fae-aa30-41cf-9e1f-91e6b7dd6f47" \
  -d "silent=false"
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------

The cancel request itself returns HTTP 200 with a status response like this:

```
{"acceptedQueryCount":3,"runningQueryCount":1,"queries":[]}
```

Unless the query has already started streaming results, the cancelled query returns an HTTP 500 code with a response like this:

```
{
  "code": "CancelledByUserException",
  "requestId": "4d5c4fae-aa30-41cf-9e1f-91e6b7dd6f47",
  "detailedMessage": "Operation terminated (cancelled by user)"
}
```

If the query already returned an HTTP 200 code (OK) and has started streaming results before you cancel it, Neptune appends the `CancelledByUserException` error to the regular output stream. The client then receives truncated results that aren't valid JSON.

**Example 2: Cancellation with `silent=true`**  
The following is an example of the same status command as above except with the `silent` parameter now set to `true`:

------
#### [ awscurl ]

```
awscurl https://{{your-neptune-endpoint}}:{{port}}/sparql/status \
  --region {{us-east-1}} \
  --service neptune-db \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "cancelQuery&queryId=4d5c4fae-aa30-41cf-9e1f-91e6b7dd6f47&silent=true"
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------
#### [ curl ]

```
curl https://{{your-neptune-endpoint}}:{{port}}/sparql/status \
  -d "cancelQuery" \
  -d "queryId=4d5c4fae-aa30-41cf-9e1f-91e6b7dd6f47" \
  -d "silent=true"
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------

The cancel request returns the same HTTP 200 status response as in Example 1. The cancelled query now returns an HTTP 200 code with a response like this:

```
{
  "head" : {
    "vars" : [ "s", "p", "o" ]
  },
  "results" : {
    "bindings" : [ ]
  }
}
```

If the query already started streaming results before you cancel it, the stream ends early without an error, and the client receives only the results streamed so far.