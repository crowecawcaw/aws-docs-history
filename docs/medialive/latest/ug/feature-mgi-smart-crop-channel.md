

# Step 1: Add the overlay to the channel

You add the overlay to the motion graphics configuration of the channel. You can add it when you create the channel or when you edit an existing channel.

**To add the overlay on the console**

1. Set up smart crop in the channel. See [Setting up with the MediaLive console](smart-crop-console-create.md). Make a note of the name of the video description that uses **SMART\_CROP**.

1. Enable motion graphics in the channel. See [Step 2: Enable the feature](mgi-prepare-channel.md). The **Overlays for smart-crop outputs** section appears in the **Motion graphics configuration** pane.

1. Choose **Add overlay**.

1. For **Name**, enter a name for the overlay. For example, **portrait**. You use this name in the schedule action that activates the overlay.

1. For **Video description**, choose the video description that uses smart crop. The list shows only video descriptions that use **SMART\_CROP**.

1. Create or save the channel.

**To add the overlay using the AWS CLI**

In the `create-channel` or `update-channel` request, add `MotionGraphicsOverlays` to `MotionGraphicsConfiguration` in `EncoderSettings`. Each overlay has these fields:
+ `Name`: A name for the overlay, 1 to 64 characters, unique in the channel. You use this name in the schedule action that activates the overlay.
+ `VideoDescriptionNames`: A list that contains the name of one video description. The video description must have `ScalingBehavior` set to `SMART_CROP`.

The following example shows the relevant sections of the channel JSON. The video description named `portrait` uses smart crop.

```json
{
  "EncoderSettings": {
    "MotionGraphicsConfiguration": {
      "MotionGraphicsInsertion": "ENABLED",
      "MotionGraphicsSettings": {
        "HtmlMotionGraphicsSettings": {}
      },
      "MotionGraphicsOverlays": [
        {
          "Name": "portrait",
          "VideoDescriptionNames": ["portrait"]
        }
      ]
    },
    "VideoDescriptions": [
      {
        "Name": "landscape",
        "Width": 1920,
        "Height": 1080
      },
      {
        "Name": "portrait",
        "Width": 1080,
        "Height": 1920,
        "ScalingBehavior": "SMART_CROP"
      }
    ]
  },
  "InferenceSettings": {
    "FeedArn": "arn:aws:elemental-inference:us-west-2:111122223333:feed/vbphju6m7nohlpcs3sd"
  }
}
```