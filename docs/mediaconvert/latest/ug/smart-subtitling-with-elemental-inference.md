

# Configuring Smart subtitling with AWS Elemental Inference

 The Smart subtitling feature uses AI to generate captions from audio. Smart subtitling reduces manual captioning effort and increases delivery speed of your video content. 

 This guide shows you how to enable the Smart subtitling feature in a MediaConvert job. For more information about using MediaConvert Smart features, see [Elemental Inference](elemental-inference.md). 

## Configuring a Smart subtitling job
<a name="smart-subtitling-setting-up-job"></a>

**To enable Smart subtitling in a MediaConvert job**

1. Open the MediaConvert console at [https://console.aws.amazon.com/mediaconvert](https://console.aws.amazon.com/mediaconvert).

1. In the navigation pane, choose **Jobs**.

1. Choose **Create job**.

1. Add an output group. Then, add an output to the output group.

1. In the output encoding settings, choose **Add captions**.

1.  In the caption output encoding settings, for **Captions source**, select **Smart subtitle**. 

1.  Select a **Destination type** that is compatible with your output video codec. For supported combinations, see [Captions support tables](captions-support-tables.md). 

1. Select an **Audio source name**.

1. Select a **Language** matching the language of your audio source.

For instructions on setting up a MediaConvert job, see [Tutorial: Configuring job settings](setting-up-a-job.md). 

## Supported Elemental Inference Smart subtitling parameters
<a name="smart-subtitling-supported-parameters"></a>

When you configure a source feed, you can include the following optional Elemental Inference Smart subtitling parameters:
+ **Aspect ratio**
+ **Dictionary**
+ **Profanity filter**

 For more information, see the [SubtitlingConfig](https://docs.aws.amazon.com/elemental-inference/latest/APIReference/API_SubtitlingConfig.html) documentation in the *Elemental Inference API reference*. 