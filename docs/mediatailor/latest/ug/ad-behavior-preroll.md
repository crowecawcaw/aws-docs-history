

# MediaTailor pre-roll ad insertion

**Note**  
Configurable pre-roll ads are only available for live workflows. For details about how ad insertion (including pre roll) works for VOD, see [Ad stitching behavior for VOD](ad-behavior.md#ad-behavior-vod).

AWS Elemental MediaTailor can insert ads at the beginning of a playback session, before the main content begins. These are *pre-roll* ads.

To insert pre-roll ads, complete the **Live pre-roll ad decision server** and **Live pre-roll maximum allowed duration** fields in the **Additional** settings on your configuration, as described in [Optional configuration settings](configurations-create.md#configurations-create-addl). 

1. When MediaTailor receives a playback request, it sends a request to the ADS for pre-roll ads based on the following fields in the MediaTailor playback configuration:
   + **Live pre-roll ad decision server** is the ad decision server (ADS) URL where MediaTailor sends the request for pre-roll ads. 
   + **Live pre-roll maximum allowed duration** is the total maximum length of time for the pre-roll ads. MediaTailor takes the following action based on the maximum allowed duration:
     + If the total duration of the ads in the ADS response is *less* than the value you gave in **Live pre-roll maximum allowed duration**, MediaTailor inserts all of the ads. When the last ad is complete, MediaTailor immediately returns to the underlying content.
     + If the total duration of the ads in the ADS response is *more* than the value you gave in **Live pre-roll maximum allowed duration**, MediaTailor selects a set of ads that fit into the duration without going over. MediaTailor inserts these ads without clipping or truncation. MediaTailor returns to the underlying content when the last selected ad completes.

1. When MediaTailor receives the pre-roll response from the ADS, it manipulates the manifest to add links to the pre-roll ads. MediaTailor calculates the start time of the pre-roll ad break as follows:
   + For DASH, the formula is `(publishTime - availabilityStartTime) - max(suggestedPresentationDelay, minBufferTime)`.
   + For HLS, the formula is `max(2*EXT-X-TARGETDURATION, EXT-X-START:TIMEOFFSET)`.

1. MediaTailor determines what action to take on any ad breaks that aren't pre-rolls. If the pre-roll overlaps another ad break, MediaTailor doesn't personalize the overlapped portion of the ad break. 

## Inserting the pre-roll at the window start
<a name="ad-behavior-preroll-insert"></a>

For HLS live with server-side ad insertion, you can play the pre-roll before the start of the DVR window, instead of replacing content. Set `aws.prerollMode=INSERT_AT_WINDOW_START` at session initialization. For the request format, see [aws.prerollMode](variables-service.md#variables-service-prerollmode).

The source must have a fixed window (`EXT-X-PLAYLIST-TYPE:EVENT`), for example a MediaPackage endpoint with a `start` parameter. MediaTailor doesn't check this.

**Example Manifest output with the pre-roll inserted**  
The source starts at `content_311855523`. The pre-roll has three 10-second ads. MediaTailor returns:  

```
#EXT-X-PLAYLIST-TYPE:EVENT
#EXT-X-MEDIA-SEQUENCE:311855523
#EXT-X-START:TIME-OFFSET=0,PRECISE=YES
#EXT-X-DISCONTINUITY
#EXT-X-PROGRAM-DATE-TIME:2026-12-03T08:49:25.200Z
#EXTINF:10.0,
ad1.ts
#EXTINF:10.0,
ad2.ts
#EXTINF:10.0,
ad3.ts
#EXT-X-DISCONTINUITY
#EXT-X-PROGRAM-DATE-TIME:2026-12-03T08:49:55.200Z
#EXTINF:5.76,
content_311855523.ts
...
```