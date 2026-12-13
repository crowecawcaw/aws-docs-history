

# Results for different color space handling

This section describes how MediaLive handles the color space and color space metadata that it encounters in the source input, depending on how you set up the color space in the output.

**Topics**
+ [General process for handling color space conversion](#color-space-simplified-results-general)
+ [Result when passing through color space](#colorspace-simplified-output-passthrough)
+ [Result when converting color space to SDR](#color-space-simplified-output-sdr)
+ [Result when converting color space to HDR10](#colorspace-simplified-output-hdr10)
+ [Result when converting color space to Dolby Vision 8.1](#color-space-simplified-output-dolby81)
+ [Result when converting color space to Dolby Vision 8.4](#color-space-simplified-output-dolby84)

## General process for handling color space conversion
<a name="color-space-simplified-results-general"></a>

In an output that specifies to convert the color space, MediaLive performs the following steps on each video frame in the output.

**Initial verifications**
+ MediaLive verifies that the source video meets the [input requirements](color-space-simplified-supported-inputs.md) and that it is in a supported color space. If it fails this verification, MediaLive always passes through the color space. 
+ If the source video does meet the requirements, MediaLive verifies that you have [correctly configured](color-space-simplified-output-handling.md) the output video and codec. If it fails this verification, MediaLive uses the specified codec, but it passes through the color space. 
+ MediaLive determines if the channel has been configured to [use 3D LUTs files](color-space-simplified-output-handling.md#color-space-simplified-output-configure-lut). 

**Handling with 3D LUTs files configured**

MediaLive looks at the source and output color space for each frame.
+ If the source and color space are identical, MediaLive doesn't change the color space and therefore doesn't look for a 3D LUTs file. For example, if the source is HDR10 and you set up an output for HDR10, MediaLive leaves the color space as it is in the source.
+ If the source and color space are different, MediaLive looks for a file that corresponds to the source/output color space combination:
  + If it finds a file, it uses that file for conversion.
  + If it doesn't find a file, it converts the color space using the standard mechanism.

**Handling without 3D LUTs files configured**

If the channel hasn't been configured to use 3D LUTs files, then MediaLive converts the color space using the standard mechanism.

For detailed information about the results of each kind of source/output conversion, see the sections that follow.

## Result when passing through color space
<a name="colorspace-simplified-output-passthrough"></a>

Read this section if you set up one or more outputs to [pass through the color space](color-space-simplified-output-handling.md#colorspace-simplified-output-setup-passthrough). The following table shows how MediaLive handles each type of color space that it encounters in the source.


|  Color space that MediaLive encounters  |  How MediaLive handles the color space  | 
| --- | --- | 
| Content in any color space that MediaLive supports | Doesn't touch the color space or brightness in the output.<br />Passes through any of the three color format metadata fields that are present. | 

## Result when converting color space to SDR
<a name="color-space-simplified-output-sdr"></a>

Read this section if you set up one or more outputs to [convert the color space](color-space-simplified-output-handling.md#colorspace-simplified-output-setup-convert) to Rec. 601 or Rec. 709. The following table shows how MediaLive handles each type of color space that it encounters in the source.



- ** Content in the same SDR color space **
  -  +  Doesn't touch the color space in the output. <br />+  Passes through the color space metadata. <br />+  Passes through the brightness metadata.   

- ** Content in the other SDR color space **
  -  +  Converts the content to the chosen SDR color space and brightness function. The conversion maps the pixels to code values that represent the same color as the original code values.  <br />+  Changes the color space metadata to specify the new color space. <br />+  Passes through the brightness metadata. This is appropriate because the two SDR color spaces use the same brightness function.  

- **Content in HDR10**
  - When the output codec is H.264 and if you have enabled enhanced VQ, MediaLive does the following:<br />+  Converts the content to the chosen SDR color space and brightness function. The conversion fits the colors into the smaller color space. <br />+  Changes the color space metadata to specify the new color space. <br />+  Changes any brightness metadata to specify the new standard.  <br />+  Removes any display metadata. <br />After the conversion, the content complies completely with the new color space. The color will be less rich. The color will match the new brightness function.<br />If you haven't enabled enhanced VQ, MediaLive doesn't convert anything. It passes through the color space metadata, any brightness metadata, and any display metadata.
  - When the output codec is AV1 or H.265, MediaLive does the following:<br />+  Converts the content to the chosen SDR color space and brightness function. The conversion fits the colors into the smaller color space. <br />+  Changes the color space metadata to specify the new color space. <br />+  Changes any brightness metadata to specify the new standard.  <br />+  Removes any display metadata. <br />After the conversion, the content complies completely with the new color space. The color will be less rich. The color will match the new brightness function.

- **Content in HLG**
  - When the output codec is H.264 and if you have enabled enhanced VQ, MediaLive does the following:<br />+  Converts the content to the chosen SDR color space and brightness function. The conversion fits the colors into the smaller color space. <br />+  Changes the color space metadata to specify the new color space. <br />+  Changes any brightness metadata to specify the new standard.  <br />After the conversion, the content complies completely with the new color space. The color will be less rich. The color will match the new brightness function.<br />If you haven't enabled enhanced VQ, MediaLive doesn't convert anything. It passes through the color space metadata, and any brightness metadata.
  - When the output codec is AV1 or H.265, MediaLive does the following:<br />+  Converts the content to the chosen SDR color space and brightness function. The conversion fits the colors into the smaller color space. <br />+  Changes the color space metadata to specify the new color space. <br />+  Changes any brightness metadata to specify the new standard.  <br />After the conversion, the content complies completely with the new color space. The color will be less rich. The color will match the new brightness function.



## Result when converting color space to HDR10
<a name="colorspace-simplified-output-hdr10"></a>

Read this section if you set up one or more outputs to [convert the color space](color-space-simplified-output-handling.md#colorspace-simplified-output-setup-convert) to HDR10. The following table shows how MediaLive handles each type of color space that it encounters in the source.


|  Color space that MediaLive encounters  |  How MediaLive handles the color space  | 
| --- | --- | 
| Content in an SDR color space | +  Converts the content to the new color space and brightness function. The conversion maps the pixels to code values that represent the same color as the original code values. <br />+  Changes the color space metadata to specify the new color space. <br />+  Changes the brightness metadata to specify the new standard. <br />+  If you completed **Max CLL** and **Max FALL**, the values in those fields are inserted in the display metadata. <br />There is no change to the pixel values of the content. In effect, this conversion fits the smaller SDR color space into the larger HDR color space and maps the pixels to new code values that represent the same color. <br />The conversion doesn't actually make the existing color richer. However, the bright parts of the content are brighter, and the dark parts are darker. | 
| Content in HDR10 |  +  Doesn't touch the color space in the output. <br />+  Passes through the color space metadata. <br />+  Passes through the brightness metadata and the display metadata.    | 
| Content in HLG |  +  There is no color space conversion—there is no change to the pixel values of the content. This is appropriate because HDR10 and HLG use the same color space (they are different only in brightness function and display metadata).  <br />+  Converts the content to the new brightness function.  <br />+  Changes the color space metadata to the new color space. <br />+  Change the brightness metadata to specify the new standard. <br />+  If you completed **Max CLL** and **Max FALL**, MediaLive inserts the values from those fields into the display metadata.    | 

## Result when converting color space to Dolby Vision 8.1
<a name="color-space-simplified-output-dolby81"></a>

Read this section if you set up one or more outputs to [convert the color space](color-space-simplified-output-handling.md#colorspace-simplified-output-setup-convert) to Dolby Vision 8.1. The following table shows how MediaLive handles each type of color space that it encounters in the source.


|  Color space that MediaLive encounters  |  How MediaLive handles the color space  | 
| --- | --- | 
| Content in an SDR color space | +  Converts the content to the new color space and brightness function. The conversion maps the pixels to code values that represent the same color as the original code values. <br />+  Changes the color space metadata to specify the new color space. <br />+  Changes the brightness metadata to specify the new standard. <br />+  If you completed **Max CLL** and **Max FALL**, the values in those fields are inserted in the display metadata. <br />+  It calculates the Dolby Vision 8.1 display metadata for the content.  <br />There is no change to the pixel values of the content. In effect, this conversion fits the smaller SDR color space into the larger HDR color space and maps the pixels to new code values that represent the same color. <br />The conversion doesn't actually make the existing color richer. However, the bright parts of the content are brighter, and the dark parts are darker. | 
| Content in HDR10 | MediaLive makes the following changes:<br />+  It doesn't change the pixel values, because HDR10 and Dolby Vision 8.1 both use the same color space. <br />+  It changes the color space metadata to identify the new color space.  <br />+  It applies the new brightness function to the content. <br />After the conversion, the color space hasn't changed. However, the bright parts of the content are brighter, and the dark parts are darker. | 
| Content in HLG |  +  There is no color space conversion—there is no change to the pixel values of the content. This is appropriate because HDR10 and HLG use the same color space (they are different only in brightness function and display metadata).  <br />+  Converts the content to the new brightness function.  <br />+  Changes the color space metadata to the new color space. <br />+  Change the brightness metadata to specify the new standard. <br />+  If you completed **Max CLL** and **Max FALL**, MediaLive inserts the values from those fields into the display metadata.  <br />+  It calculates the Dolby Vision 8.1 display metadata for the content.    | 

## Result when converting color space to Dolby Vision 8.4
<a name="color-space-simplified-output-dolby84"></a>

Read this section if you set up one or more outputs to [convert the color space](color-space-simplified-output-handling.md#colorspace-simplified-output-setup-convert) to Dolby Vision 8.4. The base layer of Dolby Vision 8.4 is HLG, so you can produce Dolby Vision from HLG content without first converting it to HDR10. Displays that support Dolby Vision show the output as Dolby Vision. Other displays show the HLG base layer, which MediaLive signals in one of two forms. You choose the form in the **Alternative transfer function** field:
+ **Omit** (the default) – MediaLive marks the brightness function as HLG, so HLG-capable displays show the video as HLG. Dolby recommends this form for ARIB, ATSC, mobile, OTT, and Apple HLS delivery.
+ **Insert** – MediaLive marks the brightness function as SDR (Rec. 2020) and adds an Alternative Transfer Characteristics SEI message that carries HLG as the preferred brightness function. Decoders that support that message show the video as HLG. Other decoders show it as SDR, so this form works with SDR decoders and displays that support Rec. 2020. Dolby recommends this form for DVB broadcast and DVB-DASH delivery.

The following table shows how MediaLive handles each type of color space that it encounters in the source.


|  Color space that MediaLive encounters  |  How MediaLive handles the color space  | 
| --- | --- | 
| Content in an SDR color space | +  Converts the content to the Rec. 2020 color space and the HLG brightness function. <br />+  Changes the color space metadata to specify Rec. 2020. <br />+  Sets the brightness metadata to HLG, in the form that you chose in **Alternative transfer function**. <br />+  Calculates the Dolby Vision 8.4 display metadata for the content. <br />This conversion fits the smaller SDR color space into the larger HDR color space. The conversion doesn't actually make the existing color richer. | 
| Content in HDR10 |  +  Converts the content from the HDR10 brightness function (PQ) to HLG. The color space doesn't change, because HDR10 and Dolby Vision 8.4 both use Rec. 2020. <br />+  Sets the brightness metadata to HLG, in the form that you chose in **Alternative transfer function**. <br />+  Doesn't pass through the HDR10 display metadata (SMPTE ST 2086, MaxCLL, and MaxFALL). <br />+  Calculates the Dolby Vision 8.4 display metadata for the content.   | 
| Content in HLG |  +  Doesn't convert the color space or the brightness function, because the base layer of Dolby Vision 8.4 is HLG. <br />+  Sets the brightness metadata to HLG, in the form that you chose in **Alternative transfer function**. <br />+  Calculates the Dolby Vision 8.4 display metadata for the content.   | 