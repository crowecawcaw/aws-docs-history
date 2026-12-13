

# Setting up A/B video watermarking

Before you begin, complete the [A/B watermarking prerequisites](feature-ab-watermark.md#ab-watermark-prerequisites). This section assumes that you are familiar with creating a channel, as described in [Creating a channel from scratch](creating-channel-scratch.md), and that you have already set up the video encodes in a supported output group.

**To set up A/B video watermarking**

1. On the **Create channel** page of the MediaLive console, choose the CMAF Ingest or MediaPackage v2 output group.

1. In the output group settings, expand the **Watermarking** section. For **Watermarker**, choose **Irdeto AB Watermarker**. The watermarking settings apply to all outputs in the output group.

1. Complete the watermarking fields as described in the following table.


**A/B watermarking fields**  

<table>
<thead>
  <tr><th>Area</th><th>Field</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td><b>Watermarking</b></td><td><b>Watermarker</b></td><td>Choose <b>Irdeto AB Watermarker</b> to enable A/B forensic video watermarking for all video encodes in this output group.</td></tr>
  <tr><td><b>Watermarking</b></td><td><b>License</b></td><td>Enter the name of the AWS Secrets Manager secret that contains the Irdeto license file.</td></tr>
  <tr><td><b>Watermarking</b></td><td><b>Operator Id</b></td><td>Enter the vendor-provided operator ID.</td></tr>
  <tr><td><b>Watermarking</b></td><td><b>A/B Watermarking Profile</b></td><td>Choose <b>Default</b>, <b>Mezzanine</b>, <b>HQ</b>, <b>Robust</b>, <b>Camcording</b>, <b>Custom</b>, or <b>Vmask</b>. If you choose <b>Custom</b> or <b>Vmask</b>, complete the profile fields described below. For help choosing between these two profiles, see <a href="ab-watermark-profiles.md">Choosing a custom or Vmask profile</a>.</td></tr>
  <tr><td><b>Watermarking</b></td><td><b>Poly Period</b></td><td>Enter a value from 1 through 1000. This number is the number of segments per watermarking bit. The total duration of the watermarking bit should be the LCM (least common multiple) of all segment sizes emitted by the downstream packager.</td></tr>
  <tr><td><b>Watermarking</b></td><td><b>Watermark ID Length</b></td><td>Choose <b>512</b> (default) or <b>2048</b>. This value is the number of bits that compose the embedded watermark identifier. The value must match the license.</td></tr>
  <tr><td><b>Watermarking</b></td><td><b>Alternate Destination - Pipeline 0</b></td><td>Configure the B-variant alternate destination for pipeline 0. For CMAF Ingest output groups, enter the destination URL. For MediaPackage v2 output groups, select the region, channel group name, channel name, and endpoint ID. The output group's regular A destination carries the A variant; the B alternate destination carries the corresponding B variant.</td></tr>
  <tr><td><b>Watermarking</b></td><td><b>Alternate Destination - Pipeline 1</b></td><td>Configure the B-variant alternate destination for pipeline 1 using the same field type as pipeline 0. This field appears only on standard (two-pipeline) channels.</td></tr>
</tbody>
</table>


   If you chose **Custom** for the profile, complete the following fields. The fields appear in the console in the order shown.


**Custom profile fields**  

<table>
<thead>
  <tr><th>Area</th><th>Field</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td><b>Custom profile</b></td><td><b>Scene Cut</b></td><td>Enter an integer from -1 through 5. This value is the number of frames after a scene cut during which the watermarker embeds a mark. Higher values increase robustness around scene changes at a potential quality cost. Enter -1 to turn off watermarking triggered by scene cuts.</td></tr>
  <tr><td><b>Custom profile</b></td><td><b>Target PSNR</b></td><td>Enter a value from 32 through 46. This value is the target peak signal-to-noise ratio of the watermarked frame. Higher values produce less-visible watermarks but might reduce detection reliability. Lower values increase detection robustness at a potential quality cost.</td></tr>
  <tr><td><b>Custom profile</b></td><td><b>Frequency Mode</b></td><td>Optional. Choose <b>Milliseconds</b> (default), <b>Frames</b>, <b>Periodical</b>, or <b>None</b>. This value determines how MediaLive interprets <b>Embedding Frequency</b> and <b>Initial Offset</b>. For details, see <a href="ab-watermark-profiles.md#ab-watermark-frequency-mode">Frequency mode</a>.</td></tr>
  <tr><td><b>Custom profile</b></td><td><b>Embedding Frequency</b></td><td>Enter an integer. This value controls how often the watermarker embeds a mark. The unit depends on <b>Frequency Mode</b>. We recommend a value that produces at least one watermarked frame in each GOP.</td></tr>
  <tr><td><b>Custom profile</b></td><td><b>Initial Offset</b></td><td>Optional. Specify this field only when <b>Frequency Mode</b> is <b>Periodical</b> or <b>Frames</b>. Enter the number of frames before the first embedded watermark, from 0 up to the value of <b>Embedding Frequency</b>. Enter -1 if you have no preference.</td></tr>
</tbody>
</table>


   If you chose **Vmask** for the profile, complete the following fields. The fields appear in the console in the order shown.


**Vmask profile fields**  

<table>
<thead>
  <tr><th>Area</th><th>Field</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td><b>Vmask profile</b></td><td><b>Frequency Mode</b></td><td>Optional. Choose <b>Milliseconds</b> (default), <b>Frames</b>, <b>Periodical</b>, or <b>None</b>. This value determines how MediaLive interprets <b>Embedding Frequency</b> and <b>Initial Offset</b>. For details, see <a href="ab-watermark-profiles.md#ab-watermark-frequency-mode">Frequency mode</a>.</td></tr>
  <tr><td><b>Vmask profile</b></td><td><b>Embedding Frequency</b></td><td>Enter an integer. This value controls how often the watermarker embeds a mark. The unit depends on <b>Frequency Mode</b>. We recommend a value that produces at least one watermarked frame in each GOP.</td></tr>
  <tr><td><b>Vmask profile</b></td><td><b>Scene Cut</b></td><td>Enter an integer from -1 through 5. This value is the number of frames after a scene cut during which the watermarker embeds a mark. Enter -1 to turn off watermarking triggered by scene cuts.</td></tr>
  <tr><td><b>Vmask profile</b></td><td><b>Initial Offset</b></td><td>Optional. Specify this field only when <b>Frequency Mode</b> is <b>Periodical</b> or <b>Frames</b>. Enter the number of frames before the first embedded watermark, from 0 up to the value of <b>Embedding Frequency</b>. Enter -1 if you have no preference.</td></tr>
  <tr><td><b>Vmask profile</b></td><td><b>Vmask Preset</b></td><td>Choose the visibility mask preset: <ul><li> <b>Light</b> — The least visible watermark. </li><li> <b>Medium</b> — A balance between visibility and robustness. </li><li> <b>Strong</b> — The most robust watermark. </li><li> <b>Custom</b> — You specify <b>PSNR Low Frequency</b>, <b>PSNR High Frequency</b>, and <b>Vmask Strength</b>. </li></ul>The <b>Light</b>, <b>Medium</b>, and <b>Strong</b> presets use predefined PSNR and strength values.</td></tr>
  <tr><td><b>Vmask profile</b></td><td><b>PSNR Low Frequency</b></td><td>Appears only when <b>Vmask Preset</b> is <b>Custom</b>, and is required for that preset. Enter a value from 40 through 48. This value is the base peak signal-to-noise ratio for low-frequency embedding, which controls watermark strength in smooth or flat areas of the frame.</td></tr>
  <tr><td><b>Vmask profile</b></td><td><b>PSNR High Frequency</b></td><td>Appears only when <b>Vmask Preset</b> is <b>Custom</b>, and is required for that preset. Enter a value from 34 through 40. This value is the base peak signal-to-noise ratio for high-frequency embedding, which controls watermark strength in textured or detailed areas of the frame.</td></tr>
  <tr><td><b>Vmask profile</b></td><td><b>Vmask Strength</b></td><td>Appears only when <b>Vmask Preset</b> is <b>Custom</b>, and is required for that preset. Enter a value from 1 through 10. Higher values mask the watermark more strongly in visually sensitive areas of the frame.</td></tr>
</tbody>
</table>


   If the output group has an additional destination, it also gets a paired B alternate destination. MediaLive currently supports at most one additional A/B destination pair. Complete the following fields for the additional destination.
   + **Additional Destinations Alternate Destinations - Pipeline 0** — Configure the B-variant alternate for pipeline 0 of the additional destination. For CMAF Ingest, enter a URL. For MediaPackage v2, select the structured destination fields.
   + **Additional Destinations Alternate Destinations - Pipeline 1** — Configure the B-variant alternate for pipeline 1 of the additional destination. This field appears only on standard (two-pipeline) channels.
**Note**  
**Destination model:** The output group's regular A destinations carry the A watermark variant. Each corresponding paired B alternate destination carries the B variant. Standard channels have two pipelines, so each destination role has a Pipeline 0 and a Pipeline 1 field. Single-pipeline channels have only Pipeline 0. Configure each B alternate destination as a distinct endpoint. The B alternate destinations for the regular and additional destinations must be different from each other.

1. Set the channel to use epoch locking. In the navigation pane, choose **General settings**, then choose **Global configuration**. Choose **Enable global configuration**, and for **Output locking mode**, choose **EPOCH\_LOCKING**. For more information, see [Configuring output locking and setting the mode](pipeline-locking-set-up.md#pipeline-locking-mode).