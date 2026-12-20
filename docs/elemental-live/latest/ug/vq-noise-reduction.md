

# Noise reduction

## Description
<a name="description-vq-noise"></a>

You can apply the noise reducer preprocessor to improve output video quality. 
+ The **Filter **parameter has the following options:
  +  **Mean / Gaussian / Lanczos**: All of these algorithms allow for varying blur strengths. **Mean** is the strongest filter; it operates on a smaller group of pixels. **Lanczos** is the mildest filter; it operates on a larger group of pixels. 
  + **Sharpen**: This algorithm sharpens the edges instead of softening them. 
  + **Conserve**: This algorithm limits the pixel values to within the minimum and maximum values of the neighboring pixel values. It is designed to reduce speckle noise. This filter does not seem to be very valuable with video. 
  + **Bilateral**: This algorithm tends to preserve strong edges; it's the best compromise between noise reduction and visual quality. 
  + **Perceptual**: This algorithm removes picture detail that viewers don't perceive, so that the encoder can produce better video quality at the same bitrate. This filter is available in version 2.28.3 and later. It applies only to AVC (H.264) and HEVC (H.265) outputs that are progressive. Elemental Live doesn't filter interlaced outputs.
  + **Auto**: Elemental Live decides whether to apply the Perceptual filter. This filter is available in version 2.28.3 and later. For HEVC outputs, Elemental Live applies the Perceptual filter at a strength of **1**. For AVC outputs, Elemental Live applies the Perceptual filter only when the output uses the enhanced quality setting. Otherwise, Elemental Live doesn't apply a filter.
+  **Strength**: The strength parameter of the filtering has its greatest effect at **3**. For the Perceptual filter, choose **1** (the default) for lighter filtering or **2** for stronger filtering. A strength of **2** saves more bitrate, but it might soften fine detail. The Auto filter always uses a strength of **1**.

## Recommendations
<a name="vq-noise-reduction-recommendations"></a>

In most cases, the noise reducer is not required. The reducer can help output quality if the content is being heavily compressed. However, it changes the visual quality of the video.

The recommended algorithm is bilateral, but the other algorithms might produce better results in certain use cases. We recommend that you run tests on a video sample, to determine the best option for your application. 

To improve video quality without visibly changing the picture, try the Perceptual filter. This filter uses more processing power than the other filters. Before you use it in production, test your events to make sure that the node can still run all of them. For more information, see [Noise reducer filters](performance-features.md#performance-features-noise-reducer).

## Location of parameters
<a name="vq-noise-reduction-api"></a>

This table shows where the parameters mentioned in this section are located. The first column shows the location on the web interface. The second column shows the location in the event XML.


| Location of parameter on web interface | Location of tag in XML | 
| --- | --- | 
| Streams > Advanced >Preprocessors > Noise Reducer > Filter | stream\_assembly/video\_description/video\_preprocessors/<br /> noise\_reducer/filter | 
| Streams > Advanced >Preprocessors > Noise Reducer > Strength | stream\_assembly/video\_description/video\_preprocessors/<br /> noise\_reducer/strength | 