

# SPARQL query status API

To get the status of SPARQL queries, use HTTP `GET` or `POST` to make a request to the `https://{{your-neptune-endpoint}}:{{port}}/sparql/status` endpoint. 

## SPARQL query status request parameters
<a name="sparql-api-status-get-request"></a>

**queryId (optional)**  
The ID of a running SPARQL query. Only displays the status of the specified query.

## SPARQL query status response syntax
<a name="sparql-api-status-get-response-syntax"></a>

```
{
    "acceptedQueryCount": {{integer}},
    "runningQueryCount": {{integer}},
    "queries": [
      {
        "queryId":"{{guid}}",
        "queryEvalStats":
          {
            "subqueries": {{integer}},
            "elapsed": {{integer}},
            "cancelled": {{boolean}}
          },
        "queryString": "{{string}}"
      }
    ]
}
```

## SPARQL query status response values
<a name="sparql-api-status-get-response-values"></a>

**acceptedQueryCount**  
The number of queries accepted since the last restart of the Neptune engine.

**runningQueryCount**  
The number of currently running SPARQL queries.

**queries**  
A list of the current SPARQL queries.

**queryId**  
A GUID id for the query. Neptune automatically assigns this ID value to each query, or you can also assign your own ID (see [Inject a Custom ID Into a Neptune Gremlin or SPARQL Query](features-query-id.md)). 

**queryEvalStats**  
Statistics for this query.

**subqueries**  
Number of subqueries in this query.

**elapsed**  
The number of milliseconds the query has been running so far.

**cancelled**  
True indicates that the query was cancelled.

**queryString**  
The submitted query.

## SPARQL query status example
<a name="sparql-api-status-get-example"></a>

The following examples request the status of all running SPARQL queries.

------
#### [ awscurl ]

```
awscurl https://{{your-neptune-endpoint}}:{{port}}/sparql/status \
  --region {{us-east-1}} \
  --service neptune-db
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------
#### [ curl ]

```
curl https://{{your-neptune-endpoint}}:{{port}}/sparql/status
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------

This output shows a single running query.

```
{
    "acceptedQueryCount":9,
    "runningQueryCount":1,
    "queries": [
        {
            "queryId":"fb34cd3e-f37c-4d12-9cf2-03bb741bf54f",
            "queryEvalStats":
                {
                    "subqueries": 0,
                    "elapsed": 29256,
                    "cancelled": false
                },
            "queryString": "SELECT ?s ?p ?o WHERE {?s ?p ?o}"
        }
    ]
}
```

To get the status of one query, provide its `queryId` as a parameter, replacing the example ID with your own. You can pass `queryId` in the URL query string or as a form-encoded value in the request body. The following examples show both, in that order:

------
#### [ awscurl ]

```
awscurl "https://{{your-neptune-endpoint}}:{{port}}/sparql/status?queryId={{fb34cd3e-f37c-4d12-9cf2-03bb741bf54f}}" \
  --region {{us-east-1}} \
  --service neptune-db

awscurl https://{{your-neptune-endpoint}}:{{port}}/sparql/status \
  --region {{us-east-1}} \
  --service neptune-db \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "queryId={{fb34cd3e-f37c-4d12-9cf2-03bb741bf54f}}"
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------
#### [ curl ]

```
curl "https://{{your-neptune-endpoint}}:{{port}}/sparql/status?queryId={{fb34cd3e-f37c-4d12-9cf2-03bb741bf54f}}"

curl https://{{your-neptune-endpoint}}:{{port}}/sparql/status -d "queryId={{fb34cd3e-f37c-4d12-9cf2-03bb741bf54f}}"
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------