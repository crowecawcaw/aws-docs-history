

# Using the HTTP REST endpoint to connect to a Neptune DB instance

**Note**  
Neptune does not currently support HTTP/2 for REST API requests. Clients must use HTTP/1.1 when connecting to endpoints.

The following instructions walk you through connecting to the SPARQL endpoint with the **awscurl** or **curl** command, connecting through HTTPS, and using HTTP syntax. Follow these instructions from an Amazon EC2 instance in the same virtual private cloud (VPC) as your Neptune DB instance.

The HTTP endpoint for SPARQL queries to a Neptune DB instance is:  `https://{{your-neptune-endpoint}}:{{port}}/sparql`.

**Note**  
For information about finding the hostname of your Neptune DB instance, see the [Connecting to Amazon Neptune Endpoints](feature-overview-endpoints.md) section.

Amazon Neptune provides an HTTP endpoint for SPARQL queries. The REST interface is compatible with SPARQL version 1.1.

**QUERY Using HTTP POST**  
The following examples submit a SPARQL **`QUERY`** through HTTP **POST**.

------
#### [ awscurl ]

```
awscurl https://{{your-neptune-endpoint}}:{{port}}/sparql \
  --region {{us-east-1}} \
  --service neptune-db \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "query=select ?s ?p ?o where {?s ?p ?o} limit 10"
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------
#### [ curl ]

```
curl -X POST --data-binary 'query=select ?s ?p ?o where {?s ?p ?o} limit 10' https://{{your-neptune-endpoint}}:{{port}}/sparql
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------

The preceding example returns up to 10 of the triples (subject-predicate-object) in the graph by using the `?s ?p ?o` query with a limit of 10. To query for something else, replace it with another SPARQL query.

**Note**  
The default MIME media type of a response is `application/sparql-results+json` for `SELECT` and `ASK` queries.  
The default MIME type of a response is `application/n-quads` for `CONSTRUCT` and `DESCRIBE` queries.  
For a list of the media types used by Neptune for serialization, see [RDF serialization formats used by Neptune SPARQL](sparql-media-type-support.md#sparql-serialization-formats).

**UPDATE Using HTTP POST**  
The following examples submit a SPARQL **`UPDATE`** through HTTP **POST**.

------
#### [ awscurl ]

```
awscurl https://{{your-neptune-endpoint}}:{{port}}/sparql \
  --region {{us-east-1}} \
  --service neptune-db \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "update=INSERT DATA { <https://test.com/s> <https://test.com/p> <https://test.com/o> . }"
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------
#### [ curl ]

```
curl -X POST --data-binary 'update=INSERT DATA { <https://test.com/s> <https://test.com/p> <https://test.com/o> . }' https://{{your-neptune-endpoint}}:{{port}}/sparql
```

To connect to a cluster that has IAM authentication enabled, each request must be signed. See [Connecting from the command line](iam-auth-connect-command-line.md).

------

The preceding example inserts the following triple into the SPARQL default graph: `<https://test.com/s> <https://test.com/p> <https://test.com/o>`