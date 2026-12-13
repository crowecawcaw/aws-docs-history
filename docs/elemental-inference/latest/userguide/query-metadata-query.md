

# Step D: Query the metadata

Use the Elemental Inference `GetMetadata` operation to obtain the metadata that Elemental Inference generates. To call `GetMetadata`, send a POST request to the data endpoint of the feed. Sign the request with AWS Signature Version 4 for the service `elemental-inference`. The examples in this section use `awscurl`, which signs the request for you. In the examples, replace `<{{data-endpoint-host}}>` with the host name in the data endpoint URL of the feed, which is the part of the URL between `https://` and the next `/`.

Specify the time range on the timeline of the media that the feed received. The examples in this section query ranges that start at 0, which fits media whose timestamps start at 0, such as the media that the commands in [Step B: Format the source media](source-format.md) produce. Media from other sources can use a different timeline. For example, if the feed receives media from a MediaLive channel whose timecode source is the system clock, the timestamps are times since the Unix epoch (00:00:00 UTC on January 1, 1970). In that case, specify the range in epoch time, for example in milliseconds with a timescale of 1000. If the range is earlier than the media that the feed received, or if the feed hasn't received media, the request returns an HTTP 404 error (`ResourceNotFoundException`). A range that is entirely after the media that the feed received can also return an HTTP 404 error.

Keep each requested range to at most 30 seconds, measured from `startPts` to `endPts` in the timescale of the request. The limit applies to the length of the range, not to the amount of media in it. A request for a longer range can return an HTTP 413 error (`RequestEntityTooLargeException`).

If the last segment that the feed received isn't marked as the end of the stream, a request for a range at or near the end of the media that the feed received can return an HTTP 409 error (`ConflictException`). The whole request fails, even if the rest of the range has metadata. To avoid this error, mark the last segment of each stream as the end of the stream, as described in [Streaming requirements](deliver-source.md#deliver-source-requirements).

For example, the following `awscurl` command queries the metadata for the output named `testOutput`. The query is for the first second of metadata. This one second span is identified by the start PTS of 0 and the end PTS of 1001.

```
# Query the first second of metadata
$ awscurl --service "elemental-inference" --region <{{region}}> \
  -X POST 'https://<{{data-endpoint-host}}>/v1/feed/<{{feed-id}}>/input/0/metadata' \
  -H "Content-Type: application/json" \
  -d '{"outputName": "testOutput", "timeSpecification": { "ptsBased":
{ "startPts":0, "endPts": 1001, "timescale": 1000 } }, "parameters": {"smartCropping":
{"frameRate": { "numerator": 24, "denominator": 1}}}}'
```

A successful response contains an `items` list, and it can also include a top-level `version` string. The example responses in this section omit `version`.

For information about the metadata returned for each feature, see the following topics.

**Topics**
+ [Metadata for smart crop](#query-metadata-smart-crop)
+ [Metadata for smart subtitles](#query-metadata-smart-subtitles)
+ [Querying contextual metadata](#query-metadata-contextual)
+ [Metadata for functions](#query-metadata-function)
+ [Metadata for event clipping](#query-metadata-event-clip)

## Metadata for smart crop
<a name="query-metadata-smart-crop"></a>

The following `awscurl` command queries the first second of metadata for the output `testOutput`, which is a smart crop output:

```
# Query the first second of metadata
$ awscurl --service "elemental-inference" --region <{{region}}> \
  -X POST 'https://<{{data-endpoint-host}}>/v1/feed/<{{feed-id}}>/input/0/metadata' \
  -H "Content-Type: application/json" \
  -d '{
    "outputName": "testOutput",
    "timeSpecification": {
      "ptsBased": {
        "startPts": 0,
        "endPts": 1001,
        "timescale": 1000
      }
    },
    "parameters": {
      "smartCropping": {
        "frameRate": {
          "numerator": 24,
          "denominator": 1
        }
      }
    }
  }'
```

The following example shows the response, with some items omitted:

```
{
    "items": [
        {
            "metadata": {
                "smartCropping": {
                    "crop": {
                        "centerPoint": {
                            "scale": 10000,
                            "xPosition": 2176,
                            "yPosition": 6250
                        }
                    }
                }
            },
            "pts": 0
        },
        {
            "metadata": {
                "smartCropping": {
                    "crop": {
                        "centerPoint": {
                            "scale": 10000,
                            "xPosition": 2176,
                            "yPosition": 6250
                        }
                    }
                }
            },
            "pts": 41
        },
        {
            "metadata": {
                "smartCropping": {
                    "crop": {
                        "centerPoint": {
                            "scale": 10000,
                            "xPosition": 2208,
                            "yPosition": 6238
                        }
                    }
                }
            },
            "pts": 83
        },
.
.
.
        {
            "metadata": {
                "smartCropping": {
                    "crop": {
                        "centerPoint": {
                            "scale": 10000,
                            "xPosition": 2873,
                            "yPosition": 5781
                        }
                    }
                }
            },
            "pts": 1000
        }
    ]
}
```

In the request, `timescale` is the number of ticks per second, and `startPts` and `endPts` are in ticks. The range includes `startPts` but not `endPts`. For smart crop, `frameRate` sets how many samples per second the response contains. The `pts` of each item is the time of the sample in the timescale of the request, rounded down to a whole tick. So the response to this request contains 25 items, at pts 0, 41, 83, and so on, up to 1000.

A timescale of 1000 can't represent the start time of every frame of 30 fps video. For example, a frame starts at 333.3 ms, so a sample at pts 333 returns the crop of the previous frame, which starts at 300 ms. To get one sample for each frame, set `frameRate` to the frame rate of the video, and use a timescale in which each frame starts on a whole tick, such as the timescale of the video stream. For example, the commands in [Step B: Format the source media](source-format.md) produce video with a timescale of 15360 from 30 fps media.

### Using the metadata
<a name="query-metadata-smart-crop-usage"></a>

For smart crop, Elemental Inference identifies a *region of interest* in each frame. Elemental Inference then generates metadata that identifies the centerpoint in that region. You can develop a solution that uses this metadata to crop and scale the video. The centerpoint provides you with a reference point for the cropping and scaling algorithms that you develop. 

The centerpoint is identified using three pieces of data:
+  scale is a reference for calculating the positions as a percentage. 
+  X position is the position of the centerpoint on the X-axis, from the top left corner of the video frame. Always a positive number. 
+ Y position is the position of the centerpoint on the Y-axis, from the top left corner of the video frame. Always a positive number.

You can use this data to calculate the centerpoint pixel position in output video of any resolution. The formulas for finding the centerpoint are:

(*X position*) x width of output video / *scale*

(*Y position*) x height of output video / *scale*

**Example 1**

For example, if the output video is 1920 x 1080, then the following applies to the first piece of data in the metadata example:
+ The X pixel position is 2176 x 1920 / 10000 = pixel 417.792 or 418 rounded up
+ The Y pixel position is 6250 x 1080 / 10000 = pixel 675 

**Example 2**

Or if the output video is 1280 x 720, then the following applies:
+ The X pixel position is 2176 x 1280 / 10000 = pixel 278.528 or 279 rounded up
+ The Y pixel position is 6250 x 720 / 10000= pixel 450

### Metadata for graphic composition
<a name="query-metadata-smart-crop-graphics"></a>

When you configure graphic composition on a smart crop output (see [Configuring smart crop](create-feed-outputs.md#create-feed-console-smart-crop)), the smart crop metadata includes a `graphics` list in addition to the crop `centerPoint`. The list contains one entry for each template group that Elemental Inference evaluated for the frame.

Each graphic reports whether Elemental Inference detected it in the frame. A graphic can be on screen even when Elemental Inference doesn't detect it. When `isPresent` is `true`, the entry also includes the bounding box that locates the graphic within the frame. When `isPresent` is `false`, Elemental Inference omits the position and size fields.

The following table describes the fields in each graphic composition entry.


| Field | Always present | Description | 
| --- | --- | --- | 
| name | Yes | The name of the template group. This matches the name you configured, so that you can identify which graphic was detected. | 
| isPresent | Yes | Whether the graphic was detected in this frame. When this value is false, the position and size fields are omitted. | 
| xPosition | No | The X position of the top-left corner of the bounding box, measured from the top-left corner of the video frame and normalized against scale. Always a positive number. | 
| yPosition | No | The Y position of the top-left corner of the bounding box, measured from the top-left corner of the video frame and normalized against scale. Always a positive number. | 
| width | No | The width of the bounding box, as a fraction of the frame width, normalized against scale. | 
| height | No | The height of the bounding box, as a fraction of the frame height, normalized against scale. | 
| scale | No | The reference value used to normalize the position and size fields, so that you can calculate them as a percentage of the frame dimensions. | 

The following example shows one item of a smart crop response for an output that has one template group, named `scoreboard`. In this item, Elemental Inference detected the scoreboard graphic:

```
{
    "metadata": {
        "smartCropping": {
            "crop": {
                "centerPoint": {
                    "scale": 10000,
                    "xPosition": 2176,
                    "yPosition": 6250
                }
            },
            "graphics": [
                {
                    "name": "scoreboard",
                    "isPresent": true,
                    "xPosition": 1602,
                    "yPosition": 1201,
                    "width": 2250,
                    "height": 1264,
                    "scale": 10000
                }
            ]
        }
    },
    "pts": 0
}
```

Use the returned `name` to identify the graphic and to look up the action that your downstream encoder or application must take for it. Use the bounding box to locate the graphic within the frame.

`xPosition` and `yPosition` give the top-left corner of the bounding box. You calculate pixel values from the normalized values by multiplying by the output video dimension and dividing by `scale`. For an output video that is *W* pixels wide and *H* pixels high:
+ Left edge (pixels) = *xPosition* x *W* / *scale*
+ Top edge (pixels) = *yPosition* x *H* / *scale*
+ Width (pixels) = *width* x *W* / *scale*, and height (pixels) = *height* x *H* / *scale*

## Metadata for smart subtitles
<a name="query-metadata-smart-subtitles"></a>

For smart subtitles, Elemental Inference returns the metadata as a TTML (Timed Text Markup Language) document encapsulated in the JSON response. The TTML contains the transcribed text with timing information that corresponds to the requested time range.

The following `awscurl` command shows how to query for smart subtitles metadata:

```
# Query the first 5 seconds of subtitles metadata
$ awscurl --service "elemental-inference" --region <{{region}}> \
  -X POST 'https://<{{data-endpoint-host}}>/v1/feed/<{{feed-id}}>/input/0/metadata' \
  -H "Content-Type: application/json" \
  -d '{"outputName": "subtitles", "timeSpecification": { "ptsBased": { "startPts": 0, "endPts": 5000, "timescale": 1000 }}, "parameters": { "subtitling": { "format": "TTML" }}}'
```

The response contains one item. The `pts` of the item is the `startPts` of the request, and `metadata.subtitling.ttml` contains the TTML document as a string. The following example shows the structure of the response, with the TTML document shortened:

```
{
    "items": [
        {
            "metadata": {
                "subtitling": {
                    "ttml": "<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n<tt xml:lang=\"en\" ...>...</tt>"
                }
            },
            "pts": 0
        }
    ]
}
```

Each subtitle cue in the TTML document includes a start time, end time, and the transcribed text. The start and end times are relative to the start of the requested range. To find when a cue starts in the media, add `startPts` divided by `timescale` to the start time of the cue. For example, if the request specifies a `startPts` of 5000 and a `timescale` of 1000, a cue that starts at `00:00:00.200` starts 5.2 seconds into the media.

Each cue contains all the text that is on screen at that time, so consecutive cues repeat words. The first cue of a range can contain text that was already on screen before the range starts.

To get the transcript as plain text without timing information, specify `"format": "TEXT"` instead of `"format": "TTML"`. The item then contains the text in `metadata.subtitling.text`.

### Using the metadata
<a name="query-metadata-smart-subtitles-usage"></a>

The TTML subtitles returned by Elemental Inference can be used in the following ways:
+ Embed the subtitles directly into your video player as a subtitle track.
+ Convert the TTML to other subtitle formats such as WebVTT or SRT for compatibility with different players and platforms.
+ Use the timed text for downstream processing such as search indexing or content analysis.

## Querying contextual metadata
<a name="query-metadata-contextual"></a>

For contextual metadata, Elemental Inference returns content classifications that include IAB Content Taxonomy v3.1 category IDs, GARM brand safety ratings, and descriptive labels. Each item in the response describes a shot or a scene, and the items are ordered by presentation timestamp (PTS). The fields that Elemental Inference returns depend on the `summaryGeneration` and `extendedAnalysis` settings of the output. For more information, see [Configuring contextual metadata](create-feed-outputs.md#create-feed-console-contextual-metadata).

The following `awscurl` command shows how to query for contextual metadata. The `parameters` field is required, and must contain a `contextualMetadata` object that matches the type of the output that you name in `outputName`.

```
# Query contextual metadata
$ awscurl --service "elemental-inference" --region <{{region}}> \
  -X POST 'https://<{{data-endpoint-host}}>/v1/feed/<{{feed-id}}>/input/0/metadata' \
  -H "Content-Type: application/json" \
  -d '{"outputName": "contextual-metadata", "timeSpecification": { "ptsBased": { "startPts": 0, "endPts": 5000, "timescale": 1000 }}, "parameters": { "contextualMetadata": {}}}'
```

The response contains contextual classification results. The following example shows one scene-level item and one shot-level item from a tennis broadcast, for a feed that has summary generation and extended analysis enabled, so the items include every contextual metadata field:

```
{
  "items": [
    {
      "pts": 8000,
      "metadata": {
        "contextualMetadata": {
          "type": "SCENE",
          "startPts": 0,
          "iabTaxonomy": {
            "version": "V3_1",
            "categories": [
              {"uniqueId": "539", "path": ["Sports", "Tennis"]}
            ]
          },
          "garm": {
            "suitability": {
              "categories": [
                {"category": "ADULT_EXPLICIT_SEXUAL", "flagged": false},
                {"category": "ARMS_AMMUNITION", "flagged": false},
                {"category": "CRIME_HARMFUL_ACTS", "flagged": false},
                {"category": "DEATH_INJURY_MILITARY_CONFLICT", "flagged": false},
                {"category": "DEBATED_SENSITIVE_SOCIAL_ISSUES", "flagged": false},
                {"category": "ILLEGAL_DRUGS_TOBACCO_ALCOHOL", "flagged": false},
                {"category": "HATE_SPEECH_ACTS_OF_AGGRESSION", "flagged": false},
                {"category": "OBSCENITY_PROFANITY", "flagged": false},
                {"category": "ONLINE_PIRACY", "flagged": false},
                {"category": "SPAM_HARMFUL_CONTENT", "flagged": false},
                {"category": "TERRORISM", "flagged": false}
              ]
            }
          },
          "objects": ["tennis racket", "tennis ball", "net", "scoreboard graphic"],
          "actions": ["serving", "returning serve", "running", "celebrating"],
          "people": ["athlete", "umpire", "spectator"],
          "environments": ["stadium", "tennis court"],
          "mood": {
            "anger": 1.2,
            "anticipation": 7.9,
            "joy": 5.4,
            "trust": 5.7,
            "fear": 2.4,
            "surprise": 4.6,
            "sadness": 1.6,
            "disgust": 1.0
          },
          "domains": ["Sports"],
          "brands": ["AnyCompany", "Example Sports Network"],
          "onScreenTexts": ["EXAMPLE OPEN", "PLAYER A 6 4 30", "PLAYER B 3 4 15", "BREAK POINT"],
          "summary": "Player A wins a long rally to earn a break point, and the crowd applauds."
        }
      }
    },
    {
      "pts": 8000,
      "metadata": {
        "contextualMetadata": {
          "type": "SHOT",
          "startPts": 3000,
          "iabTaxonomy": {
            "version": "V3_1",
            "categories": [
              {"uniqueId": "539", "path": ["Sports", "Tennis"]}
            ]
          },
          "garm": {
            "suitability": {
              "categories": [
                {"category": "ADULT_EXPLICIT_SEXUAL", "flagged": false},
                {"category": "ARMS_AMMUNITION", "flagged": false},
                {"category": "CRIME_HARMFUL_ACTS", "flagged": false},
                {"category": "DEATH_INJURY_MILITARY_CONFLICT", "flagged": false},
                {"category": "DEBATED_SENSITIVE_SOCIAL_ISSUES", "flagged": false},
                {"category": "ILLEGAL_DRUGS_TOBACCO_ALCOHOL", "flagged": false},
                {"category": "HATE_SPEECH_ACTS_OF_AGGRESSION", "flagged": false},
                {"category": "OBSCENITY_PROFANITY", "flagged": false},
                {"category": "ONLINE_PIRACY", "flagged": false},
                {"category": "SPAM_HARMFUL_CONTENT", "flagged": false},
                {"category": "TERRORISM", "flagged": false}
              ]
            }
          },
          "objects": ["tennis racket", "tennis ball", "net", "scoreboard graphic"],
          "actions": ["serving", "returning serve", "running"],
          "people": ["athlete", "umpire"],
          "environments": ["tennis court"],
          "mood": {
            "anger": 1.1,
            "anticipation": 8.2,
            "joy": 4.3,
            "trust": 5.6,
            "fear": 2.3,
            "surprise": 3.3,
            "sadness": 1.5,
            "disgust": 1.0
          },
          "domains": ["Sports"],
          "brands": ["AnyCompany"],
          "onScreenTexts": ["PLAYER A 6 4 30", "PLAYER B 3 4 15"],
          "summary": "Player B serves, and Player A returns the ball down the line."
        }
      }
    }
  ]
}
```

### Using the metadata
<a name="query-metadata-contextual-usage"></a>

Contextual metadata provides content classifications that you can use for contextual ad targeting. The response contains the following structure:
+ **pts** – The end of the time span that the item describes, in the timescale of the request. This value can be later than the end of the requested time range. When a shot or scene continues after the end of the requested range, the item can end before the shot or scene does, and a request for a later range can return the same shot or scene with a later `pts` and a different summary and labels.
+ **timecode** – The timecode of the metadata item, when the source media carries timecode information.
+ **contextualMetadata** – The top-level object containing classification results.
  + **type** – The granularity of the classification. `SHOT` for a shot, which Elemental Inference estimates to be a single continuous camera take, or `SCENE` for a group of related consecutive shots. Shot and scene boundaries are estimates from the analysis of the media, so a shot item can span a cut from one camera take to another. Elemental Inference returns both shot-level and scene-level items for a time range, so a shot item and the scene item that contains it can both appear in the response. The labels of a scene item can differ from the labels of the shot items in the scene: a scene item can have labels that none of its shot items has, and its shot items can have labels that the scene item doesn't.
  + **startPts** – The start of the shot or scene, in the timescale of the request. This value can be earlier than the start of the requested time range.
  + **iabTaxonomy** – IAB Content Taxonomy classifications. This field is omitted when Elemental Inference does not match any category.
    + **version** – The taxonomy version used (currently `V3_1`).
    + **categories** – An array of matched content categories. Each category includes:
      + **path** – The hierarchical category path (for example, `["Sports", "Basketball"]`).
      + **uniqueId** – The IAB taxonomy unique identifier for the category.
  + **garm** – GARM (Global Alliance for Responsible Media) brand safety classifications.

    The 11 GARM brand safety categories are the following: `ADULT_EXPLICIT_SEXUAL`, `ARMS_AMMUNITION`, `CRIME_HARMFUL_ACTS`, `DEATH_INJURY_MILITARY_CONFLICT`, `DEBATED_SENSITIVE_SOCIAL_ISSUES`, `ILLEGAL_DRUGS_TOBACCO_ALCOHOL`, `HATE_SPEECH_ACTS_OF_AGGRESSION`, `OBSCENITY_PROFANITY`, `ONLINE_PIRACY`, `SPAM_HARMFUL_CONTENT`, and `TERRORISM`.
    + **suitability** – Brand suitability assessment.
      + **categories** – An array of GARM brand safety categories. Each category includes:
        + **category** – The GARM category name (for example, `ARMS_AMMUNITION`, `HATE_SPEECH_ACTS_OF_AGGRESSION`, `ADULT_EXPLICIT_SEXUAL`).
        + **flagged** – Whether the content is flagged for this category (`true` or `false`).
        + **risk** – The risk level for the category (`FLOOR`, `HIGH`, `MEDIUM`, or `LOW`). Elemental Inference includes this field only when `flagged` is `true`.
  + **objects** – Labels for the notable objects that Elemental Inference detects in the shot or scene, such as `basketball` or `scoreboard`. Elemental Inference omits this field when it detects no objects. Elemental Inference doesn't return this field when the output is configured with `summaryGeneration` set to `DISABLED`.
  + **actions** – Labels for the notable actions that Elemental Inference detects in the shot or scene, such as `jumping` or `cheering`. Elemental Inference omits this field when it detects no actions. Elemental Inference doesn't return this field when the output is configured with `summaryGeneration` set to `DISABLED`.
  + **people** – Labels for the roles of the people in the shot or scene, such as `athlete`, `anchor`, or `referee`. The labels describe roles, not the names of individuals. Elemental Inference omits this field when it identifies no roles. Elemental Inference doesn't return this field when the output is configured with `extendedAnalysis` set to `DISABLED`.
  + **environments** – Labels for the kinds of settings that Elemental Inference identifies in the shot or scene, such as `stadium`, `newsroom`, or `kitchen`. The labels describe the type of place, not a named venue or geographic location. Elemental Inference omits this field when it identifies no settings. Elemental Inference doesn't return this field when the output is configured with `extendedAnalysis` set to `DISABLED`.
  + **mood** – The emotional tone of the shot or scene, based on the eight primary emotions of Plutchik's wheel of emotions. The field contains the `anger`, `anticipation`, `joy`, `trust`, `fear`, `surprise`, `sadness`, and `disgust` fields. Each field is a number from 1 to 10 that indicates the intensity of that emotion, where 1 is the lowest intensity and 10 is the highest. Elemental Inference always returns this field.
  + **domains** – Labels for the content genres or subject areas of the shot or scene, such as `Sports`, `News`, or `Entertainment`. Elemental Inference omits this field when it identifies no domains.
  + **brands** – The names of brands or logos that Elemental Inference clearly identifies in the shot or scene. Elemental Inference omits this field when it identifies no brands. Elemental Inference doesn't return this field when the output is configured with `extendedAnalysis` set to `DISABLED`.
  + **onScreenTexts** – The lines of text that Elemental Inference reads on screen during the shot or scene, such as scoreboard or caption text. The text is what Elemental Inference recognizes, so it can differ from the displayed text, for example by a missing or misread letter. Elemental Inference omits this field when it detects no legible text. Elemental Inference doesn't return this field when the output is configured with `extendedAnalysis` set to `DISABLED`.
  + **summary** – A short natural-language description of what happens in the shot or scene. Elemental Inference doesn't return this field when the output is configured with `summaryGeneration` set to `DISABLED`. For more information, see [Configuring contextual metadata](create-feed-outputs.md#create-feed-console-contextual-metadata).

#### Integration with AWS Elemental MediaTailor
<a name="query-metadata-contextual-emt-integration"></a>

You can integrate Elemental Inference contextual metadata with AWS Elemental MediaTailor to enrich ad requests with content classifications. Your ad-decision server can then target ads based on what is happening in the content.

This integration uses a MediaTailor Function of type `AWS_SERVICE_REQUEST` to call the Elemental Inference `GetMetadata` API during ad breaks. AWS Elemental MediaLive decorates SCTE-35 markers with Elemental Inference query parameters, and MediaTailor parses these markers to construct authenticated requests to Elemental Inference.

##### How it works
<a name="query-metadata-contextual-emt-flow"></a>

1. Elemental Inference analyzes your content and produces shot-level and scene-level IAB Content Taxonomy and GARM brand safety classifications.

1. AWS Elemental MediaLive decorates SCTE-35 ad break markers with Elemental Inference query parameters (feed endpoint, region, and timing information).

1. At each ad break, MediaTailor triggers the configured Function, which sends an authenticated request to `GetMetadata` to retrieve classifications for the content window.

1. The Function output expressions extract IAB and GARM signals and pass them to the ad-decision server.

##### Prerequisites
<a name="query-metadata-contextual-emt-prerequisites"></a>

Before you configure this integration, you need the following:
+ An Elemental Inference feed with a contextual metadata output enabled.
+ A resource-based policy on the feed that grants MediaTailor permission to call `GetMetadata`. For more information, see [Managing feed policies](feed-policies.md).
+ An AWS Elemental MediaLive channel with contextual metadata enrichment enabled and associated with the feed.

##### Configuring MediaTailor
<a name="query-metadata-contextual-emt-configure"></a>

For complete instructions on creating the `AWS_SERVICE_REQUEST` Function, attaching it to a playback configuration, and configuring output expressions, see [Contextual ad targeting with Elemental Inference](https://docs.aws.amazon.com/mediatailor/latest/ug/monetization-functions-elemental-inference-integration.html) in the *AWS Elemental MediaTailor User Guide*.

If the `GetMetadata` request fails or times out, MediaTailor proceeds with the ad request without contextual metadata. The ad-decision server falls back to its default targeting logic.

## Metadata for functions
<a name="query-metadata-function"></a>

For a function output, Elemental Inference returns the value that your function produced in `metadata.function.value`, serialized as JSON. For a function that invokes a model, `metadata.function.bedrockRequestId` holds the request ID that Amazon Bedrock assigned. The `parameters` field of the request must contain a `function` object, which has no fields. For more information, including an example request and response, see [Reading function results](functions-metadata.md).

## Metadata for event clipping
<a name="query-metadata-event-clip"></a>

For event clipping, each item in the response describes one clip that Elemental Inference detected. In the request, `parameters` contains a `clipping` object with no fields. The following `awscurl` command shows how to query 30 seconds of event clipping metadata for the output named `clipping`:

```
# Query 30 seconds of event clipping metadata
$ awscurl --service "elemental-inference" --region <{{region}}> \
  -X POST 'https://<{{data-endpoint-host}}>/v1/feed/<{{feed-id}}>/input/0/metadata' \
  -H "Content-Type: application/json" \
  -d '{"outputName": "clipping", "timeSpecification": { "ptsBased": { "startPts": 30000, "endPts": 60000, "timescale": 1000 }}, "parameters": { "clipping": {}}}'
```

Each item contains the following fields:
+ `pts` – The end of the clip, in the timescale of the request.
+ `metadata.clipping.startPts` – The start of the clip, in the timescale of the request.
+ `metadata.clipping.clipEventKeywords` – The type of event in the clip, such as `goal` or `twopointer`.