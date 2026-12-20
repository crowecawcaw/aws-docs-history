

# Review voicemail activity

This page describes how supervisors can review voicemail contacts handled by agents. Because voicemail is delivered as a subtype of the Task channel, supervisors can use the same tools they already use for other channels to track voicemail activity. After a voicemail task is handled, supervisors can find it in **Contact search**, where they can listen to the recording, read the transcript, and review sentiment analysis.

This page covers the following:
+ Search and review voicemails using Contact search

## Prerequisites
<a name="voicemail-supervisor-prerequisites"></a>

Before supervisors can monitor and review voicemail activity, confirm their security profile includes access to Contact search, voicemail recordings, and transcripts.


**Security profile permissions for reviewing voicemail activity**  

| Permission | Category | Purpose | 
| --- | --- | --- | 
| **Contact Search** | Analytics and Optimization | Access the Contact search page and view contacts | 
| **Voicemail recordings (unredacted) - Access** or **Voicemail recordings (redacted) - Access** | Recordings and Transcripts | Listen to voicemail recordings | 
| **Voicemail transcripts (unredacted) - Access** or **Voicemail transcripts (redacted) - Access** | Recordings and Transcripts | Read voicemail transcripts | 
| **Conversational analytics - View** | Analytics and Optimization | View transcript and sentiment analytics output | 
| **Delete recorded conversations** (optional) | Recordings and Transcripts | Delete a voicemail from the Contact details page | 

**Note**  
To restrict a supervisor's view to only their team's voicemails, use the **Restrict contact access** permission combined with agent hierarchy groups. See [Apply hierarchy-based access control](https://docs.aws.amazon.com/connect/latest/adminguide/hierarchy-based-access-control.html).
For the full list of security profile permissions, see [List of security profile permissions](https://docs.aws.amazon.com/connect/latest/adminguide/security-profile-list.html).
For permissions specific to conversational analytics, see [Assign permissions to use Contact Lens conversational analytics](https://docs.aws.amazon.com/connect/latest/adminguide/permissions-for-contact-lens.html).

## Search and review voicemails using Contact search
<a name="voicemail-supervisor-contact-search"></a>

Supervisors can use **Contact search** to find and review voicemails handled by agents across their team, including listening to recordings, reading transcripts, and reviewing sentiment analysis. For more information, see [Search for completed and in-progress contacts](https://docs.aws.amazon.com/connect/latest/adminguide/contact-search.html).

### Find voicemail contacts
<a name="voicemail-supervisor-find-contacts"></a>

1. In the Connect Customer admin website, choose **Analytics and optimization**, then **Contact search**.

1. Choose **Add filter**, then select **Channel subtype**.

1. From the dropdown, select **Voicemail**.

1. (Optional) Add additional filters to narrow results:
   + **Queue** — Select your voicemail task queue.
   + **Time range** — Set the date range to search.
   + **Agent** — Filter by a specific agent to see their voicemail history.

1. Choose **Apply**, then choose **Search**.

1. View the voicemail task attributes in the search results, including the customer's phone number, agent, queue, timestamps, and duration.

1. Under **Recording/Transcript**, supervisors can choose **Play**, **Download**, or **Delete**. **Download** and **Delete** apply to both the recording and the transcript.

When you select **Voicemail** in the **Channel subtype** filter, Contact search returns only voicemail task contacts. The following image shows the filter with **Voicemail** selected.

![The Channel subtype filter with Voicemail selected as the active filter.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-contact-search-filter.png)


The following image shows an example of Contact search results filtered to voicemail contacts, with a contact expanded to show the audio player and transcript.

![Contact search results filtered to voicemail, with a contact expanded to show its audio player and transcript.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-contact-search-results.png)


### Review voicemail contact details
<a name="voicemail-supervisor-review-details"></a>

1. From the search results, choose a voicemail contact to open its **Contact details** page.

1. On the Contact details page, you can:
   + **Listen to the recording** — Use the audio player to replay the voicemail.
   + **Check contact information** — See the caller's phone number, agent, queue, timestamps, and duration.
   + **Download the recording** — Save the audio file locally (if your security profile allows downloads). For more information, see [Download recordings and transcripts of past conversations](https://docs.aws.amazon.com/connect/latest/adminguide/download-recordings.html).
   + **Delete the recording and transcript** — Choose the **Trash** icon to delete the voicemail recording and its transcript. The icon appears only if your security profile includes the **Delete recorded conversations** permission.
   + **Read the transcript** — View the full voicemail transcript (if you enabled conversational analytics).
   + **Check sentiment analysis** — See the customer sentiment trend and analysis (if you enabled conversational analytics). For more information, see [Investigate sentiment scores](https://docs.aws.amazon.com/connect/latest/adminguide/sentiment-scores.html).

The following image shows an example of the **Contact details** page for a voicemail contact. The page shows the voicemail duration, a customer sentiment score, audio playback controls, conversation analytics, and customer attributes.

![The Contact details page for a voicemail contact.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-contact-details.png)


## Related topics
<a name="voicemail-supervisor-related-topics"></a>
+ [Real-time metrics reports](https://docs.aws.amazon.com/connect/latest/adminguide/real-time-metrics-reports.html)
+ [Queue and agent performance dashboard](https://docs.aws.amazon.com/connect/latest/adminguide/queue-performance-dashboard.html)
+ [Create a real-time metrics report](https://docs.aws.amazon.com/connect/latest/adminguide/create-real-time-report.html)
+ [Search for contacts](https://docs.aws.amazon.com/connect/latest/adminguide/contact-search.html)