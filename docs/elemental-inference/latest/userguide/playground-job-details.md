

# Viewing job results

Every preview appears in the **Playground Jobs** table. The **Feature** column shows **All features** for a preview of all four features. Otherwise, it names the features that the preview ran. An earlier Smart Cropping job shows **Smart Cropping**. A job's status is one of the following:
+ **Queued** – The job is waiting in the playground queue.
+ **Processing** – MediaConvert is preparing a preview's clip.
+ **In progress** – A preview is running.
+ **Complete** – A preview finished and its results are saved, or an earlier Smart Cropping job wrote its output.
+ **Not finished** – A preview ended without saved results, for example because you stopped it, it failed, or you closed its tab. Open it and choose **Run again**.
+ **Canceled** – The job was canceled, or a preview was stopped before MediaConvert finished preparing its clip. That can happen after **Analyzing clip** has started.
+ **Error** – The MediaConvert job failed. Open the job to see why.

To open a job, choose its job ID. A saved preview opens with its results, without running again. If MediaConvert had to prepare a preview's clip again, for example because you stopped the preview early and ran it again, the table shows one row with the newest attempt's status. To see the earlier attempts, choose the information icon next to the status. Each one opens its own **Job details** page.

An earlier Smart Cropping job also opens on a **Job details** page. A **Job details** page has the following actions:
+ **Duplicate job** opens the **Create preview** page with this job's settings filled in. For an attempt of a preview, these include its features and spoken language. For an earlier Smart Cropping job, only **Smart Cropping** is selected. A preview is at most 5 minutes long, so shorten the times if the earlier job covered more of the video. Nothing runs until you choose **Start preview**.
+ **View in MediaConvert** opens the job in the MediaConvert console.

For an earlier Smart Cropping job, the **Original video** and the **Smart crop output** play side by side. If your browser can't play the video because its format or codec isn't supported, the job still succeeded. View the output in MediaConvert, or download it from Amazon S3.