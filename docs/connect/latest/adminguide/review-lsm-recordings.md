

# Review live screen monitoring recordings in Amazon Connect Customer

After a monitored contact ends, you can play the screen recording of the contact on the **Contact details** page. The recording timeline shows when each supervisor monitored the agent's screen.

**Topics**
+ [Prerequisites](#lsm-review-prerequisites)
+ [Open the recording](#lsm-review-open)
+ [Observer row in the recording timeline](#lsm-observer-row)

## Prerequisites
<a name="lsm-review-prerequisites"></a>

Before you open a recording, check the following requirements:
+ Amazon Connect Customer saved a recording for the contact. This occurs when the flow turns on screen recording, or when the instance saves recordings of monitoring sessions. For more information, see [Step 2: (Optional) Save recordings of monitoring sessions to Amazon S3](set-up-live-screen-monitoring.md#lsm-setup-step2).
+ You have the **Contact search - View** security profile permission, and a permission to review screen recordings. To play a recording that Amazon Connect Customer saved only because a supervisor monitored the contact, you need the **Screen recording - Access** permission. For more information, see [Step 1: Assign permissions to review screen recordings in the Amazon Connect Customer Client Application](review-screen-recordings.md#assign-permissions-sr).

## Open the recording
<a name="lsm-review-open"></a>

To find and play the recording, see [Step 2: Review screen recordings](review-screen-recordings.md#review-sr-2).

If the flow does not turn on screen recording, the recording shows the agent's screen only while a supervisor monitored the agent. The rest of the recording is black.

## Observer row in the recording timeline
<a name="lsm-observer-row"></a>

The recording timeline shows an **Observer** row for a monitored contact. The row appears when the contact has a screen recording that you can play.

The following image shows the recording of a contact that two supervisors monitored.

![The recording of a monitored contact on the Contact details page, with the Observer row in the timeline.](https://docs.aws.amazon.com/connect/latest/adminguide/images/live-screen-monitoring-review.png)


1. **Screen recording** – The recording shows the agent's desktop during the contact.

1. **Observer** row – The row shows when supervisors monitored the agent's screen.

1. **Marker** – A marker shows a time range in which one supervisor monitored the screen.

1. **Shared marker** – If two supervisors monitored the screen at the same time, their time ranges share one marker.

1. **Details** – The details show the name of each supervisor and the time range. To see the details, point to a marker or move the keyboard focus to it.

If the page cannot get a supervisor's name, the details show **Supervisor**.