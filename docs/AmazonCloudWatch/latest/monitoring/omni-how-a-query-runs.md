

# How a query runs: sessions, queries, and results

Running a CloudWatch Omni query takes more than one API call. You start a query session with `StartTelemetryQuerySession`, start one or more queries in that session with `StartTelemetryQuery`, and then call `GetTelemetryQueryResults` to check each query's status and read its rows. `StartTelemetryQuery` returns a query ID as soon as the query starts, and the query runs in the background. Because results can be large, you read them in pages. For query syntax, see [CloudWatch Omni SQL query syntax](omni-sql-query-syntax.md).

The following diagram shows how a query runs in a session. You start a session, and then start one or more queries in it. For each query, you call `GetTelemetryQueryResults` until the status is no longer `Running`, and then read the result pages, passing each `nextToken` to get the next page. When you have no more queries to run, you stop the session.

![Diagram of a CloudWatch Omni session that holds several queries: start a session, start a query, get its results until the status is no longer Running, read the result pages, start the next query in the same session, and stop the session when no more queries remain.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/omni-query-flow.png)


## How CloudWatch Omni checks access
<a name="omni-how-a-query-runs-how-access-is-checked"></a>

CloudWatch Omni authorizes each call as one or more AWS Identity and Access Management (IAM) actions in the `cloudwatch` namespace.
+ When you call the API with your own IAM credentials, for example from the AWS CLI or an AWS SDK, your IAM policies must allow the actions.
+ When you work as a member of a space, your grants must also allow the actions. See [Control access to your space](omni-control-access-to-your-space.md) and [Custom grant actions](omni-custom-grant-actions.md).

A call that is not allowed fails with `AccessDeniedException`.

## Step 1: Start a session
<a name="omni-how-a-query-runs-step-1-start-a-session"></a>

Call `StartTelemetryQuerySession`. The response contains a `sessionId`. Pass it to every query that you start in the session.

You can name the session with `sessionName`. Session names are unique in your account and Region. If your account already has an active session with the name, the call fails with `ConflictException`. Names that begin with `/aws/` are reserved for AWS service integrations, and the call fails with `ValidationException` if you use one. If your account has reached its limit of active sessions, the call fails with `ServiceQuotaExceededException`. For the limit, see [CloudWatch service quotas](cloudwatch_limits.md).

Permission: `cloudwatch:StartTelemetryQuerySession`.

### Example – Start a session
<a name="omni-how-a-query-runs-example-start-a-session"></a>

The examples call CloudWatch Omni from the AWS CLI with the credentials of an IAM role named `LogAnalyst` in account `111122223333`. Replace the example session ID and query ID with the IDs that your calls return.

Start a session. This call needs `cloudwatch:StartTelemetryQuerySession`.

```bash
aws cloudwatchomni start-telemetry-query-session --session-name checkout-errors
```

```json
{
    "sessionId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111"
}
```

## Step 2: Start a query
<a name="omni-how-a-query-runs-step-2-start-a-query"></a>

Call `StartTelemetryQuery` with the `sessionId` and your SQL statement in `queryString`. CloudWatch Omni checks the statement and your access to the data it reads, and then returns a `queryId`. The response does not contain rows. The query keeps running after the call returns.

Permissions and checks:
+ `cloudwatch:GetRecords` on each dataset that the query reads. A query that reads a view is checked on the datasets that the view reads.
+ If your grant has a data scope, the query returns only the rows that the scope allows. See [Limit what members can see](omni-limit-what-members-can-see.md).
+ If the dataset is encrypted with a customer managed key, you also need `kms:Decrypt` on the key. See [Data encryption in CloudWatch Omni](omni-data-encryption-in-cloudwatch-omni.md).

The call fails with `ValidationException` when the SQL is not valid, and when the session does not exist in your account or was stopped. If the session was stopped, start a new one. If your account already has the maximum number of running queries, the call fails with `ThrottlingException`. Try again later. For the maximum number of running queries, see [CloudWatch service quotas](cloudwatch_limits.md). For other query limits, see [Explore and query your telemetry](omni-explore-and-query-your-telemetry.md).

### Example – Start a query
<a name="omni-how-a-query-runs-example-start-a-query"></a>

1. Save the query in a file named `query.sql`:

   ```sql
   SELECT `@timestamp`, `@message`
   FROM "logs.default"
   WHERE `@timestamp` BETWEEN NOW() - INTERVAL '1' HOUR AND NOW()
     AND `@message` LIKE '%checkout%'
   ORDER BY `@timestamp` DESC
   LIMIT 100
   ```

1. Start the query in the session. This call needs `cloudwatch:GetRecords` on the `default` dataset.

   ```bash
   aws cloudwatchomni start-telemetry-query \
       --session-id a1b2c3d4-5678-90ab-cdef-EXAMPLE11111 \
       --query-string file://query.sql
   ```

   ```json
   {
       "queryId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
       "sessionId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111"
   }
   ```

## Step 3: Get the results
<a name="omni-how-a-query-runs-step-3-get-the-results"></a>

Call `GetTelemetryQueryResults` with the `queryId`. While the status is `Running`, the response contains no rows. Call it again until the status changes. For the meaning of each status, see [Query status and billing](omni-query-status-and-billing.md).

When the status is `Complete`, the response contains the first page of rows. Set `maxResults` to choose the page size, up to 1,000 rows, which is also the default. A page can contain fewer rows than `maxResults`, even when more rows remain. If the response contains a `nextToken`, pass it in your next call to get the next page. The last page has no `nextToken`.

Permissions and checks:
+ `cloudwatch:GetTelemetryQueryResults`.
+ Only the caller who started the query can read its results. See [Who can use CloudWatch Omni sessions and results](#omni-how-a-query-runs-who-can-use-sessions-and-results).
+ If the results are encrypted with a customer managed key, you also need `kms:Decrypt` on the key. If the dataset's key changed after the query started, the call fails with `ValidationException`.

### Example – Get the results
<a name="omni-how-a-query-runs-example-get-the-results"></a>

1. Check the status. This call needs `cloudwatch:GetTelemetryQueryResults`. The `--no-paginate` option returns one page per call.

   ```bash
   aws cloudwatchomni get-telemetry-query-results \
       --query-id a1b2c3d4-5678-90ab-cdef-EXAMPLE22222 \
       --no-paginate
   ```

   While the query runs, the response has no rows:

   ```json
   {
       "status": "Running",
       "rows": []
   }
   ```

   Run the command again until the status is no longer `Running`. If more rows remain after the page, the response contains a `nextToken`.

1. Read all the rows. Without `--no-paginate`, the AWS CLI passes each `nextToken` for you and returns every row of the completed query. In an AWS SDK, pass `nextToken` yourself until a response has no `nextToken`.

   ```bash
   aws cloudwatchomni get-telemetry-query-results \
       --query-id a1b2c3d4-5678-90ab-cdef-EXAMPLE22222
   ```

## Step 4: Stop the session
<a name="omni-how-a-query-runs-step-4-stop-the-session"></a>

A session is meant to run many queries. Start one session, run your queries in it, and keep using it while you work. You do not need a new session for each query. Explore in the Omni web UI also runs many queries in one session. When you have no more queries to run, call `StopTelemetryQuerySession`. Any caller in your account that has `cloudwatch:StopTelemetryQuerySession` can stop the session, including a caller that did not start it. You cannot start new queries in a stopped session. Queries that are already running in the session keep running, and you can still read the results of your queries that ran in it. Stopping a session that is already stopped succeeds. If the session does not exist in your account, the call fails with `ResourceNotFoundException`.

CloudWatch Omni also stops a session after a period with no activity. Starting a query in a session counts as activity.

Permission: `cloudwatch:StopTelemetryQuerySession`.

### Example – Stop the session
<a name="omni-how-a-query-runs-example-stop-the-session"></a>

Stop the session when you are done. This call needs `cloudwatch:StopTelemetryQuerySession`.

```bash
aws cloudwatchomni stop-telemetry-query-session \
    --session-id a1b2c3d4-5678-90ab-cdef-EXAMPLE11111
```

## Other CloudWatch Omni query operations
<a name="omni-how-a-query-runs-other-operations"></a>
+ `ListTelemetryQuerySessions` returns the active sessions in your account, including sessions that other principals started. It does not return sessions reserved for AWS service integrations. Permission: `cloudwatch:ListTelemetryQuerySessions`.
+ `StopTelemetryQuery` cancels a running query, and its status becomes `Cancelled`. Only the caller who started the query can stop it. Stopping a query that has already finished succeeds and changes nothing while its results are kept. Permission: `cloudwatch:StopTelemetryQuery`.
+ `ListTelemetryFields` returns the fields in a dataset. It does not use a session. Permission: `cloudwatch:GetRecords` on the dataset.

### Example – List sessions
<a name="omni-how-a-query-runs-example-list-sessions"></a>

List the sessions in your account. This call needs `cloudwatch:ListTelemetryQuerySessions`.

```bash
aws cloudwatchomni list-telemetry-query-sessions
```

```json
{
    "sessions": [
        {
            "sessionId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
            "sessionName": "checkout-errors",
            "createdAt": "2026-09-16T00:00:00Z",
            "lastActivityAt": "2026-09-16T00:05:00Z"
        }
    ]
}
```

### Example – Stop a query
<a name="omni-how-a-query-runs-example-stop-a-query"></a>

Stop the query from the Step 2 example. This call needs `cloudwatch:StopTelemetryQuery`.

```bash
aws cloudwatchomni stop-telemetry-query \
    --query-id a1b2c3d4-5678-90ab-cdef-EXAMPLE22222
```

The command returns no output.

### Example – List the fields of a dataset
<a name="omni-how-a-query-runs-example-list-the-fields-of-a-dataset"></a>

List the log fields of the `default` dataset. This call needs `cloudwatch:GetRecords` on the `default` dataset.

```bash
aws cloudwatchomni list-telemetry-fields \
    --data-set-name default \
    --telemetry-type LOGS
```

```json
{
    "fields": [
        {
            "name": "@timestamp"
        },
        {
            "name": "@message"
        }
    ]
}
```

## Who can use CloudWatch Omni sessions and results
<a name="omni-how-a-query-runs-who-can-use-sessions-and-results"></a>

A session belongs to your AWS account, not to the principal that started it. Query results belong to the caller who started the query.


| Action | Who can do it | 
| --- | --- | 
| Start a query in a session | Any principal in the account that has the session ID and cloudwatch:GetRecords on each dataset that the query reads | 
| Stop a session | Any principal in the account that has the session ID and cloudwatch:StopTelemetryQuerySession | 
| List a session | Any principal in the account that has cloudwatch:ListTelemetryQuerySessions | 
| Read a query's results | Only the caller who started the query | 
| Stop a query | Only the caller who started the query | 

Explore in the Omni web UI also runs its queries in sessions. It uses an active session in your account when one exists, and starts one when none does. A session that you start with the API can therefore also carry queries from Explore.

When another caller calls `GetTelemetryQueryResults` or `StopTelemetryQuery` for your query, the call fails with `ResourceNotFoundException`, even when that caller is in your account and its IAM policies allow the action. You get the same error for a query ID that does not exist and for a query whose results are no longer kept.

### Who counts as the same caller
<a name="omni-how-a-query-runs-who-counts-as-the-same-caller"></a>

CloudWatch Omni compares the identity that starts a query with the identity that reads or stops it.


| How you call CloudWatch Omni | The query belongs to | 
| --- | --- | 
| With your own IAM credentials, for example from the AWS CLI or an AWS SDK | The IAM role or IAM user. Every caller that assumes the role counts as the same caller, whatever the role session name. | 
| With the credentials that CloudWatch Omni issues when you open a space with an IAM role or IAM user | The IAM role or IAM user that you signed in with | 
| When you sign in to CloudWatch Omni as an IAM Identity Center user | Your IAM Identity Center user | 
| As an access profile | The access profile. Every caller that acts as the profile counts as the same caller. See [Access profiles](omni-access-profiles.md). | 

When you use IAM Identity Center credentials with the AWS CLI or an AWS SDK, you call with the IAM role of your permission set, so every user of that permission set counts as the same caller.

A query that you start with your own IAM credentials cannot be read with the credentials that CloudWatch Omni issues for a space, even when both use the same IAM role. The reverse is also true.

You cannot start a query with credentials from the AWS Security Token Service (AWS STS) `GetFederationToken` operation.

### Example – Another caller tries to read your results
<a name="omni-how-a-query-runs-example-another-caller-tries-to-read-your-results"></a>

A second IAM role in the same account, `OnCallEngineer`, has `cloudwatch:GetTelemetryQueryResults` and runs the command that reads all the rows in the Step 3 example. The call fails with `ResourceNotFoundException`, because `LogAnalyst` started the query.

A teammate who assumes `LogAnalyst` with a different role session name runs the same command and gets the rows. Both callers use the `LogAnalyst` role, so CloudWatch Omni treats them as the same caller.

### Example – Two callers share a session
<a name="omni-how-a-query-runs-example-two-callers-share-a-session"></a>

1. `OnCallEngineer` calls `ListTelemetryQuerySessions` and finds the `checkout-errors` session that `LogAnalyst` started.

1. `OnCallEngineer` starts a query in that session with `StartTelemetryQuery` and the session's `sessionId`. The call succeeds, because a session belongs to the account.

1. Each role reads its own query's results with `GetTelemetryQueryResults`. Neither role can read the other role's results.

1. Either role can stop the session with `StopTelemetryQuerySession`. A query that is still running keeps running, and its owner can still read its results.

## How long results are kept
<a name="omni-how-a-query-runs-how-long-results-are-kept"></a>

CloudWatch Omni keeps query results for 7 days after the query finishes with the status `Complete`, `Failed`, or `Cancelled`. After that, `GetTelemetryQueryResults` and `StopTelemetryQuery` fail with `ResourceNotFoundException` for that query, including when you are the caller who started it. To keep results longer, save them before then.

## Permissions summary
<a name="omni-how-a-query-runs-permissions-summary"></a>

In an IAM policy, allow the session and result actions on `"Resource": "*"`. Allow `cloudwatch:GetRecords` on the dataset ARN, `arn:aws:cloudwatch:region:account-id:dataset/dataset-name`. The `logs.default`, `traces.default`, and `default` tables all read the dataset named `default`. For the managed policies that include these actions, see [IAM policies to use CloudWatch Omni](omni-iam-policies-to-use-cloudwatch-omni.md).


| Operation | IAM action | Also checked | Notes | 
| --- | --- | --- | --- | 
| StartTelemetryQuerySession | cloudwatch:StartTelemetryQuerySession | None | Names that begin with /aws/ are reserved. | 
| StartTelemetryQuery | cloudwatch:GetRecords on each dataset that the query reads | Your grant's data scope. kms:Decrypt when the dataset uses a customer managed key. | The session must be active and in your account. Any principal in the account can use it. | 
| GetTelemetryQueryResults | cloudwatch:GetTelemetryQueryResults | You must be the caller who started the query. kms:Decrypt when the results use a customer managed key. | Other callers get ResourceNotFoundException. Results are kept for 7 days after the query finishes, and then every caller gets the same error. | 
| StopTelemetryQuery | cloudwatch:StopTelemetryQuery | You must be the caller who started the query. | Other callers get ResourceNotFoundException. Results are kept for 7 days after the query finishes, and then every caller gets the same error. | 
| StopTelemetryQuerySession | cloudwatch:StopTelemetryQuerySession | None | Works on any session in your account. Running queries are not cancelled. | 
| ListTelemetryQuerySessions | cloudwatch:ListTelemetryQuerySessions | None | Returns the active sessions in your account, from every principal. | 
| ListTelemetryFields | cloudwatch:GetRecords on the dataset | None | Does not use a session. | 

When you work as a member of a space, your grants must also allow each action. See [Custom grant actions](omni-custom-grant-actions.md).

To send the data that you query, see [Send telemetry to CloudWatch Omni](omni-send-telemetry.md). Sending needs `cloudwatch:PutRecords`.