

# Monitoring events by using Amazon EventBridge

Amazon EventBridge events describe changes in DataSync resources. You can set up rules to match these events and route them to one or more target functions or streams. Events are emitted on a best-effort basis.

## DataSync transfer events
<a name="events-transfer"></a>

The following EventBridge events are available for DataSync transfers.


<table>
<thead>
  <tr><th colspan="2"><b>Agent state changes</b></th></tr>
</thead>
<tbody>
  <tr><td><b>Event</b></td><td><b>Description</b></td></tr>
  <tr><td>Online</td><td>The agent is configured properly and ready to use. This is the normal running status for an agent.</td></tr>
  <tr><td>Offline</td><td>The agent has been out of contact with the DataSync service for five minutes or longer. This can happen for a few reasons. For more information, see <a href="troubleshooting-datasync-agents.md#troubleshoot-agent-offline">What do I do if my agent is offline?</a></td></tr>
  <tr><th colspan="2"><b>Location state changes</b></th></tr>
  <tr><td><b>Event</b></td><td><b>Description</b></td></tr>
  <tr><td>Adding</td><td>DataSync is adding a location.</td></tr>
  <tr><td>Available</td><td>The location is created and is available to use.</td></tr>
  <tr><th colspan="2"><b>Task state changes</b></th></tr>
  <tr><td><b>Event</b></td><td><b>Description</b></td></tr>
  <tr><td>Available</td><td>The task was created and is ready to start.</td></tr>
  <tr><td>Running</td><td>The task is in progress and functioning properly. </td></tr>
  <tr><td>Unavailable</td><td>The task isn't configured properly and can't be used. You might see this event when an agent associated with the task goes offline. </td></tr>
  <tr><td>Queued</td><td>Another task is running and using the same agent. DataSync runs tasks in series (first in, first out). </td></tr>
  <tr><th colspan="2"><b>Task execution state changes</b></th></tr>
  <tr><td><b>Event</b></td><td><b>Description</b></td></tr>
  <tr><td>Queueing</td><td>Another task execution is running and using the same DataSync agent. For more information, see <a href="run-task.md#queue-task-execution">Knowing when your task is queued</a>.</td></tr>
  <tr><td>Launching</td><td>DataSync is initializing the task execution. This status usually goes quickly but can take up to a few minutes.</td></tr>
  <tr><td>Preparing</td><td>DataSync is determining what data to transfer.<br />This step can take just minutes or a few hours depending on the number of files, objects, or directories in both locations and on how you configure your task. Preparation also might not be applicable to your task. For more information, see <a href="how-datasync-transfer-works.md#how-datasync-prepares">How DataSync prepares your data transfer</a>.</td></tr>
  <tr><td>Transferring</td><td> DataSync is performing the actual data transfer.</td></tr>
  <tr><td>Verifying</td><td>DataSync is performing a data-integrity check at the end of the transfer.</td></tr>
  <tr><td>Success</td><td>The task execution succeeded.</td></tr>
  <tr><td>Cancelling</td><td>The task execution is in the process of being cancelled.</td></tr>
  <tr><td>Error</td><td>The task execution failed.</td></tr>
</tbody>
</table>
