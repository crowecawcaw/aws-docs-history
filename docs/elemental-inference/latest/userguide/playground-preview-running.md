

# While a preview runs

Closing or reloading the browser tab ends the preview before its results are saved. While a preview runs or saves, your browser asks you to confirm before you leave. You can go to other pages of the Elemental Inference console in the same tab while the preview runs.

Below the video, the page shows the preview's progress: **Preparing clip**, **Starting feed**, **Analyzing clip**, and **Collecting results**. Under **Preparing clip**, the **MediaConvert job** link opens the job in the MediaConvert console.

The video plays about 30 seconds behind the stream, so that results are ready as the video reaches them. If you chose **Smart Cropping**, you can switch the player between **16:9** and **9:16** views to see the crop. If you chose **Smart Subtitling**, the player can also show the subtitles as captions on the video. If the captions aren't showing, turn on the player's captions. Beside the video, you see a tab of results for each feature that you chose:
+ **Smart Cropping** – Where the 9:16 window sits across the frame over time.
+ **Event Clipping** – Moments worth clipping, tagged with the events detected in them. Event clipping works on sports footage.
+ **Smart Subtitling** – Captions as the service transcribed them, in the language that you chose.
+ **Contextual Metadata** – Each scene and shot as it plays, whether it suits an ad, and its mood.

To play the video from a point, choose a row's time on a tab, or a point on the **Contextual Metadata** timeline. If the video is paused, it moves to that point but stays paused until you play it.

To end a preview early, choose **Stop preview**. The console deletes the feed, and cancels the MediaConvert job if it's still running. The partial results stay on the page, but they aren't saved.

When the preview finishes, the console does the following:
+ It shows a summary with the preview's **Status** (**Completed**, **Stopped**, or **Failed**), **Clip length**, and, if you chose **Smart Subtitling**, **Language**.
+ It saves the results to your output location.
+ If any feature's results couldn't be read, or saving fails, it shows **Results not saved**, and reopening the preview later won't show them. To save results, choose **Run again**.

**Run again** runs the same clip with the same features again and is charged again. To preview other features, start a new preview. If the new run saves its results, they replace the earlier ones. For charges, see [Elemental Inference playground pricing](playground-pricing.md). To reopen a saved preview later, see [Viewing job results](playground-job-details.md).