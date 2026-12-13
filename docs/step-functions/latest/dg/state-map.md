

# Map workflow state

Use the `Map` state to run a set of workflow steps for each item in a dataset. The `Map` state's iterations run in parallel, which makes it possible to process a dataset quickly. `Map` states can use a variety of input types, including a JSON array, a list of Amazon S3 objects, or a CSV file.

Step Functions provides two types of processing modes for using the `Map` state in your workflows: *Inline* mode and *Distributed* mode.

**Tip**  
To deploy an example of a workflow that uses a `Map` state, see [Processing arrays of data with Choice and Map](https://catalog.workshops.aws/stepfunctions/choice-and-map) in *The AWS Step Functions Workshop*.

## Map state processing modes
<a name="concepts-map-process-modes"></a>

Step Functions provides the following processing modes for the `Map` state depending on how you want to process the items in a dataset. 
+ **Inline** – Limited-concurrency mode. In this mode, each iteration of the `Map` state runs in the context of the workflow that contains the `Map` state. Step Functions adds the execution history of these iterations to the parent workflow's execution history. By default, `Map` states run in Inline mode.

  In this mode, the `Map` state accepts only a JSON array as input. Also, this mode supports up to 40 concurrent iterations.

  For more information, see [Using Map state in Inline mode in Step Functions workflows](state-map-inline.md).
+ **Distributed** – High-concurrency mode. In this mode, the `Map` state runs each iteration as a child workflow execution, which enables high concurrency of up to 10,000 parallel child workflow executions. Each child workflow execution has its own, separate execution history from that of the parent workflow.

  In this mode, the `Map` state can accept either a JSON array or an Amazon S3 data source, such as a CSV file, as its input.

  For more information, see [Distributed mode](state-map-distributed.md).

The mode you should use depends on how you want to process the items in a dataset. Use the `Map` state in Inline mode if your workflow's execution history won't exceed 25,000 entries, or if you don't require more than 40 concurrent iterations.

Use the `Map` state in Distributed mode when you need to orchestrate large-scale parallel workloads that meet any combination of the following conditions:
+ The size of your dataset exceeds 256 KiB.
+ The workflow's execution event history would exceed 25,000 entries.
+ You need a concurrency of more than 40 concurrent iterations.

### Inline mode and Distributed mode differences
<a name="concepts-inline-vs-distributed-map"></a>

The following table highlights the differences between the Inline and Distributed modes.


<table>
<thead>
  <tr><th>Inline mode</th><th>Distributed mode</th></tr>
</thead>
<tbody>
  <tr><th colspan="2"><b>Supported data sources</b></th></tr>
  <tr><td>Accepts a JSON array passed from a previous step in the workflow as input.</td><td>Accepts the following data sources as input:<ul><li> JSON array passed from a previous step in the workflow </li><li> JSON file in an Amazon S3 bucket that contains an array </li><li> CSV file in an Amazon S3 bucket </li><li> Amazon S3 object list </li><li> Amazon S3 inventory </li></ul></td></tr>
  <tr><th colspan="2"><b>Map iterations</b></th></tr>
  <tr><td>In this mode, each iteration of the <code>Map</code> state runs in the context of the workflow that contains the <code>Map</code> state. Step Functions adds the execution history of these iterations to the parent workflow's execution history.</td><td>In this mode, the <code>Map</code> state runs each iteration as a child workflow execution, which enables high concurrency of up to 10,000 parallel child workflow executions. Each child workflow execution has its own, separate execution history from that of the parent workflow.</td></tr>
  <tr><th colspan="2"><b>Maximum concurrency for parallel iterations</b></th></tr>
  <tr><td>Lets you run up to 40 iterations as concurrently as possible.</td><td>Lets you run up to 10,000 parallel child workflow executions to process millions of data items at one time.</td></tr>
  <tr><th colspan="2"><b>Input payload and event history sizes</b></th></tr>
  <tr><td>Enforces a limit of 256 KiB on the input payload size and 25,000 entries in the execution event history.</td><td>Lets you overcome the payload size limitation because the <code>Map</code> state can read input directly from Amazon S3 data sources.<br />In this mode, you can also overcome execution history limitations because the child workflow executions started by the <code>Map</code> state maintain their own, separate execution histories from the parent workflow's execution history. </td></tr>
  <tr><th colspan="2"><b>Monitoring and observability</b></th></tr>
  <tr><td>You can review the workflow's execution history from the console or by invoking the <code>GetExecutionHistory</code> API action.<br />You can also view the execution history through CloudWatch and X-Ray.</td><td>When you run a <code>Map</code> state in Distributed mode, Step Functions creates a Map Run resource. A Map Run refers to a set of child workflow executions that a <i>Distributed Map state</i> starts. You can view a Map Run in the Step Functions console. You can also invoke the <code>DescribeMapRun</code> API action. A Map Run also emits metrics to CloudWatch.<br />For more information, see <a href="concepts-examine-map-run.md">Viewing a Distributed Map Run execution in Step Functions</a>.</td></tr>
</tbody>
</table>
