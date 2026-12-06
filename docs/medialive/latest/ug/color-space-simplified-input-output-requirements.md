

# Output requirements

**Supported output types**

The output group type can limit the color space through the codecs that it supports. For example, RTMP outputs support only AVC, so they can't carry HDR10 or HLG.

Dolby Vision 8.1 and Dolby Vision 8.4 can be set up only in the following output group types:
+ Archive
+ CMAF Ingest
+ HLS
+ UDP

**Supported output codecs**

The following table specifies the supported video codecs for the output color spaces. A value of Yes means that when the video output uses this codec, you can convert to the specified color space.


|  Output color space   | AV1 | AVC (H.264) | HEVC (H.265) | 
| --- | --- | --- | --- | 
| Rec. 601 | Yes | Yes | Yes | 
| Rec. 709 | Yes | Yes | Yes | 
| HDR10  | Yes | Not supported | Yes | 
| HLG | Yes | Not supported | Yes | 
| Dolby Vision 8.1 | Not supported | Not supported | Yes | 
| Dolby Vision 8.4 | Not supported | Not supported | Yes | 

**Supported video profile for HDR10, Dolby Vision 8.1, or Dolby Vision 8.4 outputs**

For HDR10, Dolby Vision 8.1, or Dolby Vision 8.4 outputs, the video profile must include the term *10BIT*.