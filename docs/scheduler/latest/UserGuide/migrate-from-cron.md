

# Migrate cron jobs to EventBridge Scheduler and Lambda

 A cron job is tied to the machine it runs on. It stops when that instance stops, it is visible only to someone logged in to the host, and it leaves no record of a run that was skipped. This topic describes how to move a crontab to Amazon EventBridge Scheduler, where each entry becomes a schedule that invokes a Lambda function. 

 A crontab line and an EventBridge Scheduler cron expression are similar enough to look interchangeable, but they are not, so copying an expression between them is the most common source of error in a migration. This topic begins with the conversion, and then covers three areas that a crontab does not address: recording what ran, responding to a run that failed, and replaying a window that did not run at all. 

 Before you start, set up an execution role that allows EventBridge Scheduler to invoke your function. For more information, see [Set up the execution role](setting-up.md#setting-up-execution-role) and [Invoke a Lambda Event Function on a schedule](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html) in the *AWS Lambda Developer Guide*. 

**Topics**
+ [Converting a crontab entry](#migrate-from-cron-convert)
+ [Keeping a record of what ran](#migrate-from-cron-execution-record)
+ [Handling a failed or missed run](#migrate-from-cron-missed)
+ [Migrating one entry at a time, with a rollback](#migrate-from-cron-one-at-a-time)

## Converting a crontab entry
<a name="migrate-from-cron-convert"></a>

 A crontab line has five fields. An EventBridge Scheduler cron expression has six, and four other rules differ. The following table lists each difference with an example. Convert your crontab one entry at a time against this table rather than copying expressions directly. 


| **crontab entry** | **EventBridge Scheduler expression** | **What changed** | 
| --- | --- | --- | 
| `0 2 * * *` | `cron(0 2 * * ? *)` | A sixth field, `year`, is added. Day-of-week becomes `?` because day-of-month is `*`. | 
| `*/15 * * * *` | `cron(0/15 * * * ? *)` | Keeps the run on the quarter hour. `rate(15 minutes)` is shorter, but it counts from the schedule start time rather than from the top of the hour, so the run time moves. | 
| `30 8 * * 1-5` | `cron(30 8 ? * MON-FRI *)` | EventBridge Scheduler numbers day-of-week `1-7` for `SUN-SAT`, while crontab numbers it `0-6`. Copying `1-5` across unchanged moves a weekday job to Sunday through Thursday. Use the three-letter names, or shift each number up by one to `2-6`. | 
| `0 3 1 * *` | `cron(0 3 1 * ? *)` | A day-of-month keeps its number, and day-of-week becomes `?`. | 
| `0 0 1 * 1` | Not expressible as one schedule | crontab runs this entry when *either* day field matches, which is the first of the month or any Monday. EventBridge Scheduler has no equivalent and rejects an expression that restricts both day fields. Create one schedule for each day field. | 
| `@daily` | `cron(0 0 * * ? *)` | Expand crontab shorthand to its five-field form before converting. EventBridge Scheduler does not accept `@` macros. | 
| `@reboot` | No equivalent | There is no instance to boot. Run this work from your deployment, or from the catch-up function in [Replaying a window that never ran](#migrate-from-cron-missed-window). | 

 Exactly one of day-of-month and day-of-week must be `?`. If you set both to `*`, or restrict both, EventBridge Scheduler returns `ValidationException` with the message `Invalid Schedule Expression`. For the full field reference and the `L`, `W` and `#` wildcards that EventBridge Scheduler adds, see [Cron-based schedules](schedule-types.md#cron-based). 

**Note**  
 cron on a host evaluates a line in the local time zone of that host. EventBridge Scheduler evaluates a cron expression in UTC unless you set `--schedule-expression-timezone`. If the crontab you are migrating ran in local time, name that time zone explicitly, or every entry silently moves by the host offset. For more information, see [Time zones on EventBridge Scheduler](schedule-types.md#time-zones). 

 The following AWS CLI command creates one schedule for a nightly cleanup job that ran as `0 2 * * *` in `America/New_York`. Replace `{{nightly-cleanup}}` with a name for the schedule, `{{FUNCTION_ARN}}` with the ARN of the function to invoke, and `{{ROLE_ARN}}` with the ARN of the schedule execution role. The command creates the schedule in the `DISABLED` state, which is where [Migrating one entry at a time, with a rollback](#migrate-from-cron-one-at-a-time) picks up. 

```bash
$ aws scheduler create-schedule --name {{nightly-cleanup}} \
    --schedule-expression 'cron(0 2 * * ? *)' \
    --schedule-expression-timezone 'America/New_York' \
    --flexible-time-window '{ "Mode": "OFF" }' \
    --target '{
        "Arn": "{{FUNCTION_ARN}}",
        "RoleArn": "{{ROLE_ARN}}",
        "Input": "{\"job\":\"nightly-cleanup\"}"
    }' \
    --state DISABLED
```

## Keeping a record of what ran
<a name="migrate-from-cron-execution-record"></a>

 EventBridge Scheduler does not retain a per-schedule execution history that you can query, so no single API operation reports the outcome of a given run. Assemble that information from the following three sources. 
+  **CloudWatch metrics** – EventBridge Scheduler publishes `InvocationAttemptCount`, `TargetErrorCount`, `InvocationThrottleCount`, and `InvocationDroppedCount` in the `AWS/Scheduler` namespace. EventBridge Scheduler groups these by schedule group rather than by individual schedule, and delivers them on a best-effort basis. Treat them as a signal that a group of schedules is or is not firing, rather than as a record of an individual run. For the metric list and the dimension, see [Monitoring Amazon EventBridge Scheduler with Amazon CloudWatch](monitoring-cloudwatch.md). 
+  **The function's logs** – because the target of these schedules is a Lambda function, each invocation writes to the function's CloudWatch Logs log group at `/aws/lambda/{{function-name}}`. This is the only record of what the job did. 
+  **The dead-letter queue** – a schedule with a DLQ delivers a dead-letter event when it cannot invoke its target. See [Handling a failed or missed run](#migrate-from-cron-missed). 

 Pass the schedule's context attributes into the payload so that every log line can be tied back to the window it belongs to. EventBridge Scheduler replaces each keyword with its value at invocation time. For the full list, see [Adding context attributes in EventBridge Scheduler](managing-schedule-context-attributes.md). 

```bash
$ aws scheduler update-schedule --name {{nightly-cleanup}} \
    --schedule-expression 'cron(0 2 * * ? *)' \
    --schedule-expression-timezone 'America/New_York' \
    --flexible-time-window '{ "Mode": "OFF" }' \
    --target '{
        "Arn": "{{FUNCTION_ARN}}",
        "RoleArn": "{{ROLE_ARN}}",
        "Input": "{\"job\":\"nightly-cleanup\",\"scheduledTime\":\"<aws.scheduler.scheduled-time>\",\"executionId\":\"<aws.scheduler.execution-id>\",\"attempt\":\"<aws.scheduler.attempt-number>\"}"
    }' \
    --state DISABLED
```

 If you need a durable record of each run, write one from the function. Key the record on `<aws.scheduler.scheduled-time>` rather than on the current clock time. A record keyed this way serves two purposes: the catch-up function described in the next section reads it to determine which windows completed, and it acts as an idempotency key, so that replaying a window that already completed performs no work. 

```python
import os

import boto3
from botocore.exceptions import ClientError

table = boto3.resource("dynamodb").Table(os.environ["RUN_HISTORY_TABLE"])


def lambda_handler(event, context):
    job = event["job"]
    window = event["scheduledTime"]      # for example, 2026-12-15T07:00:00Z
    key = {"pk": f"job#{job}", "sk": f"run#{window}"}

    # Claim the window. The condition fails if this window already ran, which
    # is what makes a replay safe. A run left FAILED can be claimed again.
    try:
        table.put_item(
            Item={**key,
                  "executionId": event.get("executionId", ""),
                  "attempt": event.get("attempt", "1"),
                  "status": "STARTED"},
            ConditionExpression=(
                "attribute_not_exists(sk) OR #status = :failed"),
            ExpressionAttributeNames={"#status": "status"},
            ExpressionAttributeValues={":failed": "FAILED"},
        )
    except ClientError as error:
        if error.response["Error"]["Code"] != "ConditionalCheckFailedException":
            raise
        print(f"window {window} for {job} already ran; skipping")
        return {"status": "SKIPPED", "scheduledTime": window}

    try:
        do_the_work(job, window)
    except Exception:
        # Record the failure so that catch-up can replay this window later.
        _set_status(key, "FAILED")
        raise

    _set_status(key, "COMPLETED")
    return {"status": "COMPLETED", "scheduledTime": window}


def _set_status(key, status):
    table.update_item(
        Key=key,
        UpdateExpression="SET #status = :status",
        ExpressionAttributeNames={"#status": "status"},
        ExpressionAttributeValues={":status": status},
    )
```

 Record a failed run as `FAILED` rather than leaving it as `STARTED`. A window that remains claimed by a run that never finished cannot be replayed, because the conditional write that prevents duplicate runs also blocks the retry. 

## Handling a failed or missed run
<a name="migrate-from-cron-missed"></a>

 Three distinct conditions are commonly described as a failed run, and each requires a different mechanism. Identify which condition applies before you configure a response. 

### Handling a failed invocation
<a name="migrate-from-cron-missed-invocation"></a>

 In this condition, EventBridge Scheduler attempts to invoke the target and the call does not succeed, because the function does not exist, the execution role does not permit the call, or Lambda throttles the request. 

 A schedule's retry policy and DLQ address this condition. Set `MaximumRetryAttempts` and `MaximumEventAgeInSeconds` on the target, and specify the queue that receives the event after those limits are reached. 

**Important**  
 `UpdateSchedule` replaces the whole schedule rather than patching it, so every call has to carry the complete target object. If you omit `Input` from the following command, the schedule continues to run but stops sending the context attributes added in [Keeping a record of what ran](#migrate-from-cron-execution-record), which disables both the run-history record and the catch-up function. For this reason, `Input` appears in every example in this topic. 

```bash
$ aws scheduler update-schedule --name {{nightly-cleanup}} \
    --schedule-expression 'cron(0 2 * * ? *)' \
    --schedule-expression-timezone 'America/New_York' \
    --flexible-time-window '{ "Mode": "OFF" }' \
    --target '{
        "Arn": "{{FUNCTION_ARN}}",
        "RoleArn": "{{ROLE_ARN}}",
        "Input": "{\"job\":\"nightly-cleanup\",\"scheduledTime\":\"<aws.scheduler.scheduled-time>\",\"executionId\":\"<aws.scheduler.execution-id>\",\"attempt\":\"<aws.scheduler.attempt-number>\"}",
        "RetryPolicy": {
            "MaximumRetryAttempts": 3,
            "MaximumEventAgeInSeconds": 3600
        },
        "DeadLetterConfig": { "Arn": "{{QUEUE_ARN}}" }
    }' \
    --state DISABLED
```

 `MaximumRetryAttempts` accepts `0` to `185`, and `MaximumEventAgeInSeconds` accepts `60` to `86400`. Retries stop at whichever limit is reached first. The dead-letter event names the schedule, the target, the error the target returned, and the `SCHEDULED_TIME` of the window that failed, which is the value you need to replay it. For the message attributes and the queue permissions, see [Configuring a schedule's dead-letter queue in EventBridge Scheduler](configuring-schedule-dlq.md). 

### Handling an error raised by the function
<a name="migrate-from-cron-missed-function"></a>

**Important**  
 A schedule's retry policy and DLQ do not cover errors raised inside your function. EventBridge Scheduler invokes a Lambda target asynchronously, so Lambda accepts the invocation and returns before your code runs. From the schedule's point of view the invocation succeeded: `TargetErrorCount` is not incremented, the retry policy does not apply, and nothing is delivered to the schedule's DLQ. 

 Errors raised by the function are handled by Lambda, which retries an asynchronous invocation twice by default and then discards the event. Configure that behavior and capture the discarded event on the function rather than on the schedule. 

```bash
$ aws lambda put-function-event-invoke-config \
    --function-name {{nightly-cleanup}} \
    --maximum-retry-attempts 2 \
    --maximum-event-age-in-seconds 3600 \
    --destination-config '{
        "OnFailure": { "Destination": "{{QUEUE_ARN}}" }
    }'
```

 Lambda writes to an on-failure destination using the *function's* execution role, not the schedule's. If that role does not allow `sqs:SendMessage` on the queue, `PutFunctionEventInvokeConfig` fails with `InvalidParameterValueException` and the message `The function execution role does not have permissions to call SendMessage`. You can use the same queue as the schedule's DLQ, provided that both roles can write to it. 

 For more information, see [Invoking a Lambda Event Function asynchronously](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html) in the *AWS Lambda Developer Guide*. 

### Replaying a window that never ran
<a name="migrate-from-cron-missed-window"></a>

 In this condition, the schedule was disabled during a rollback, or it did not yet exist because a deployment was in progress. EventBridge Scheduler attempted no invocation, so there is no metric, no log entry, and no dead-letter event. EventBridge Scheduler neither records nor replays the resulting gap. 

**Note**  
 A flexible time window is not catch-up. It disperses an invocation within a window that starts at the scheduled time, which improves reliability for jobs that do not need to run at an exact minute. It does not recover a window that was missed. Enabling a schedule again does not replay the windows that elapsed while it was disabled. For more information, see [Configuring flexible time windows in EventBridge Scheduler](managing-schedule-flexible-time-windows.md). 

 To close that gap, run a catch-up function after a deployment. For each schedule in the group it works out which windows should have fired over a bounded lookback, reads the run history from [Keeping a record of what ran](#migrate-from-cron-execution-record) to see which of them completed, and invokes the job once per window that did not, passing that window's scheduled time. The run-history check prevents unnecessary invocations, and the conditional write in the job function guarantees that a window cannot run twice. 

```python
import datetime as dt
import json
import os
from zoneinfo import ZoneInfo

import boto3
from boto3.dynamodb.conditions import Attr, Key

# The spelling EventBridge Scheduler uses for <aws.scheduler.scheduled-time>.
# A replay has to use the same format to address the same run-history item.
TIME_FORMAT = "%Y-%m-%dT%H:%M:%SZ"
# A deployment gap is hours, not months. Capping the lookback stops a first run
# against an empty table from replaying a year of windows.
LOOKBACK_HOURS = 24
# A second guard, for a schedule that fires often enough that even the lookback
# is a lot of windows. Reaching this cap means something larger is wrong.
MAX_REPLAYS_PER_JOB = 50

scheduler = boto3.client("scheduler")
lambda_client = boto3.client("lambda")
table = boto3.resource("dynamodb").Table(os.environ["RUN_HISTORY_TABLE"])


def lambda_handler(event, context):
    group = os.environ["SCHEDULE_GROUP_NAME"]
    # Clamp the lookback so a bad payload cannot widen the replay window.
    hours = min(max(int((event or {}).get("lookbackHours") or LOOKBACK_HOURS), 1),
                LOOKBACK_HOURS)
    now = dt.datetime.now(dt.timezone.utc)
    replayed = []

    # Paginate. A group with more schedules than fit in one page would
    # otherwise be silently truncated.
    pages = scheduler.get_paginator("list_schedules").paginate(GroupName=group)
    for summary in (s for page in pages for s in page["Schedules"]):
        schedule = scheduler.get_schedule(Name=summary["Name"], GroupName=group)
        job = json.loads(schedule["Target"].get("Input") or "{}").get("job")
        if not job:
            continue

        # Never replay a window from before the job's first recorded run. Without
        # this, the first catch-up after you create a schedule replays the whole
        # lookback, because no window in it has a run-history record yet.
        start = now - dt.timedelta(hours=hours)
        first = table.query(
            KeyConditionExpression=Key("pk").eq(f"job#{job}")
            & Key("sk").begins_with("run#"),
            Limit=1, ScanIndexForward=True,
        )["Items"]
        if not first:
            continue
        earliest = dt.datetime.strptime(
            first[0]["sk"].removeprefix("run#"), TIME_FORMAT
        ).replace(tzinfo=dt.timezone.utc)
        start = max(start, earliest)

        # Evaluate the expression in the schedule's own time zone, the same way
        # EventBridge Scheduler evaluates it.
        zone = ZoneInfo(schedule.get("ScheduleExpressionTimezone") or "UTC")
        try:
            expected = [window.strftime(TIME_FORMAT) for window in
                        windows_between(schedule["ScheduleExpression"],
                                        start, now, zone)]
        except ValueError as error:
            # One schedule the matcher will not evaluate must not stop the rest.
            print(f"skipping {summary['Name']}: {error}")
            continue
        if not expected:
            continue

        done = {item["sk"].removeprefix("run#") for item in table.query(
            KeyConditionExpression=Key("pk").eq(f"job#{job}")
            & Key("sk").between(f"run#{expected[0]}", f"run#{expected[-1]}"),
            FilterExpression=Attr("status").eq("COMPLETED"),
        )["Items"]}

        missed = [window for window in expected if window not in done]
        if len(missed) > MAX_REPLAYS_PER_JOB:
            print(f"{job} has {len(missed)} missed windows, which is more than "
                  f"MAX_REPLAYS_PER_JOB; replaying the most recent only")
            missed = missed[-MAX_REPLAYS_PER_JOB:]

        for window in missed:
            lambda_client.invoke(
                FunctionName=schedule["Target"]["Arn"],
                InvocationType="Event",
                Payload=json.dumps({
                    "job": job,
                    "scheduledTime": window,
                    "executionId": f"catchup-{window}",
                    "attempt": "1",
                }).encode(),
            )
            replayed.append({"job": job, "scheduledTime": window})

    return {"ranAt": now.strftime(TIME_FORMAT), "replayed": replayed}
```

 `windows_between` walks the minutes from `start` to `end` inclusive and returns the ones the expression matches. Both ends are inclusive by design, because the earliest recorded run is itself a window that might require replaying, and excluding it would make a run that failed on a job's first window unrecoverable. The helper evaluates day-of-week using the EventBridge Scheduler convention, in which `1` is Sunday, applying the same shift as the conversion table. Only `cron` schedules have fixed windows to replay, so `rate` and `at` schedules return no results, and the helper reports an expression that uses the `L`, `W`, or `#` wildcards instead of evaluating it. 

```python
import datetime as dt
import re

MONTHS = {name: number for number, name in enumerate(
    ("JAN", "FEB", "MAR", "APR", "MAY", "JUN",
     "JUL", "AUG", "SEP", "OCT", "NOV", "DEC"), start=1)}
# EventBridge Scheduler numbers day-of-week 1 to 7 for SUN to SAT.
DAYS = {name: number for number, name in enumerate(
    ("SUN", "MON", "TUE", "WED", "THU", "FRI", "SAT"), start=1)}


def windows_between(expression, start, end, zone):
    """Return the UTC windows the expression matches, start and end included.

    start and end are UTC; zone is the schedule's time zone. The walk happens in
    UTC and each candidate is converted to the schedule's zone for comparison,
    which reproduces how EventBridge Scheduler handles daylight saving time. A
    wall-clock time that a spring-forward day skips has no UTC instant, so it is
    never returned, and a wall-clock time that a fall-back day repeats resolves
    to the later of its two instants.
    """
    match = re.fullmatch(r"cron\((.+)\)", expression.strip(), re.IGNORECASE)
    if not match:
        return []                   # rate() and at() have no fixed windows.
    fields = match.group(1).upper().split()
    if len(fields) != 6:
        raise ValueError(f"expected six fields in {expression}")
    minute, hour, day, month, weekday, year = fields
    # L, W and # appear only in the two day fields, and never inside a name,
    # so strip the names before looking for them. Without this, the L in JUL
    # and the W in WED both read as wildcards.
    if re.search(r"[LW#]", re.sub(r"[A-Z]{3}", "", f"{day} {weekday}")):
        raise ValueError(f"cannot replay windows for {expression}")

    found = {}
    moment = start.replace(second=0, microsecond=0)
    while moment <= end:
        local = moment.astimezone(zone)
        if (_matches(minute, local.minute, 0, 59)
                and _matches(hour, local.hour, 0, 23)
                and _matches(day, local.day, 1, 31)
                and _matches(month, local.month, 1, 12, MONTHS)
                and _matches(weekday, local.isoweekday() % 7 + 1, 1, 7, DAYS)
                and _matches(year, local.year, 1970, 2199)):
            # Keyed on the wall-clock minute, so a fall-back day that repeats an
            # hour keeps the second instant, which is the one that runs.
            found[local.strftime("%Y-%m-%d %H:%M")] = moment
        moment += dt.timedelta(minutes=1)
    return list(found.values())


def _matches(field, value, low, high, names=None):
    """Test one cron field, handling *, ?, lists, ranges and steps."""
    if field in ("*", "?"):
        return True
    for token in field.split(","):
        base, _, step_text = token.partition("/")
        step = int(step_text) if step_text else 1
        if base in ("*", "?", ""):
            first, last = low, high
        elif "-" in base:
            start_text, _, end_text = base.partition("-")
            first = _number(start_text, names)
            last = _number(end_text, names)
        else:
            first = _number(base, names)
            last = first if step == 1 else high
        if first <= value <= last and (value - first) % step == 0:
            return True
    return False


def _number(token, names):
    token = token.strip().upper()
    return names[token] if names and token in names else int(token)
```

 The two functions need different permissions on their own execution roles. The job function needs `dynamodb:PutItem` to claim a window and `dynamodb:UpdateItem` to record the outcome. The catch-up function needs `dynamodb:Query` on the table, `scheduler:GetSchedule` on the schedules in the group, `scheduler:ListSchedules`, and `lambda:InvokeFunction` on the job functions it replays. 

**Note**  
 `scheduler:ListSchedules` is authorized against `schedule/*/*` even when the call names a single `GroupName`, so it cannot be scoped to one schedule group. Scope `scheduler:GetSchedule` to `schedule/{{group-name}}/*` instead. 

 Invoke the catch-up function at the end of a deployment, or create a one-time schedule that runs it once after the deployment finishes. 

```bash
$ aws scheduler create-schedule --name {{catchup-after-deploy}} \
    --schedule-expression 'at({{2026-12-15T07:30:00}})' \
    --flexible-time-window '{ "Mode": "OFF" }' \
    --target '{
        "Arn": "{{CATCHUP_FUNCTION_ARN}}",
        "RoleArn": "{{ROLE_ARN}}",
        "Input": "{}"
    }' \
    --action-after-completion DELETE
```

## Migrating one entry at a time, with a rollback
<a name="migrate-from-cron-one-at-a-time"></a>

 Migrate a crontab one entry at a time, and keep the original entry recoverable until the new schedule has completed a full cycle. The following order ensures that the job runs from either the cron entry or the schedule at any given time, and never from both or neither. 

**Note**  
 When you use `UpdateSchedule`, you must provide all required parameters. EventBridge Scheduler replaces your schedule with the information you provide. If you do not specify a parameter that you've previously set, it defaults to `null`. 

1.  Comment out the cron entry on the host rather than deleting it. The commented line is the rollback. The following example shows the commented entry in a crontab. 

   ```bash
   # Migrated to EventBridge Scheduler schedule nightly-cleanup on 2026-12-15.
   # Delete this line after one full cycle has run on the schedule.
   # 0 2 * * * /usr/local/bin/nightly-cleanup.sh
   ```

1.  Create the schedule with `--state DISABLED`, as shown in [Converting a crontab entry](#migrate-from-cron-convert). A disabled schedule does not invoke its target, so you can verify the expression, the time zone, and the target before any run occurs. 

1.  Enable the schedule with the following AWS CLI command. For `{{TARGET_JSON}}`, supply the same target object you created the schedule with. 

   ```bash
   $ aws scheduler update-schedule --name {{nightly-cleanup}} \
       --schedule-expression 'cron(0 2 * * ? *)' \
       --schedule-expression-timezone 'America/New_York' \
       --flexible-time-window '{ "Mode": "OFF" }' \
       --target '{{TARGET_JSON}}' \
       --state ENABLED
   ```

1.  Watch one run. Confirm that the function logged the scheduled time you expected. Confirm that the run-history record was written, and that the DLQ is empty. A schedule invokes its target with 60-second precision, so allow for a run that starts up to a minute after the scheduled time. 

1.  After a full cycle has run on the schedule, delete the commented cron entry and move on to the next one. 

 To roll an entry back, set the schedule to `DISABLED` and uncomment the cron entry. Use the following AWS CLI command for the first of those two steps. Setting the state rather than deleting the schedule preserves the retry policy and the DLQ configuration, so that you can re-enable the schedule with a single call. 

```bash
$ aws scheduler update-schedule --name {{nightly-cleanup}} \
    --schedule-expression 'cron(0 2 * * ? *)' \
    --schedule-expression-timezone 'America/New_York' \
    --flexible-time-window '{ "Mode": "OFF" }' \
    --target '{{TARGET_JSON}}' \
    --state DISABLED
```

 Both the schedule and the cron entry skip any window that falls between those two steps, and nothing replays it. Keep that gap shorter than the interval of the job. If you cannot, restore the cron entry first, then run the catch-up function. For instructions, see [Replaying a window that never ran](#migrate-from-cron-missed-window). For more information about the schedule state, see [Changing the schedule state in EventBridge Scheduler](managing-schedule-state.md). 