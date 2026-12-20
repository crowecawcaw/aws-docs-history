

# Managing durable executions

After a durable execution starts, you can change what happens to it without changing your function code. Each of the following operations acts on one execution, identified by its execution ARN. New invocations of your function and other executions aren't affected.
+ **Stop** – End an execution permanently. Stopping an execution doesn't undo work that completed steps already did. For more information, see [Stopping an execution](#durable-managing-executions-stop).
+ **Pause and resume** – Temporarily prevent an execution from continuing, then continue it later from its last checkpoint. For more information, see [Pausing and resuming durable executions](durable-pause-resume.md).
+ **Delete** – Permanently remove a finished execution and its data. For more information, see [Deleting durable executions](durable-delete.md).

To act on many executions of a durable function with one request, start a durable execution job. For example, to stop running or paused executions in bulk, use [StopDurableExecutionsByFunction](https://docs.aws.amazon.com/lambda/latest/api/API_StopDurableExecutionsByFunction.html). For more information, see [Durable execution jobs](durable-execution-jobs.md).

To find the executions to act on, use [ListDurableExecutionsByFunction](https://docs.aws.amazon.com/lambda/latest/api/API_ListDurableExecutionsByFunction.html). You can filter the list by status and by start time.

## Stopping an execution
<a name="durable-managing-executions-stop"></a>

To end a running or paused execution permanently, call [StopDurableExecution](https://docs.aws.amazon.com/lambda/latest/api/API_StopDurableExecution.html). The execution status changes to `STOPPED`, and Lambda doesn't invoke your function for that execution again. You can't resume a stopped execution.

```bash
aws lambda stop-durable-execution \
  --durable-execution-arn {{arn:aws:lambda:us-east-1:123456789012:function:myDurableFunction:my-function-version/durable-execution/my-execution-name/my-execution-id}}
```