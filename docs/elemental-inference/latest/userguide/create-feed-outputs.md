

# Configuring each feature

Following are details about how to configure each feature (output) that you include in a Elemental Inference feed. 

## Configuring contextual metadata
<a name="create-feed-console-contextual-metadata"></a>

Contextual metadata uses AI to classify video content at the shot level and at the scene level. It produces IAB Content Taxonomy v3.1 category tags and GARM (Global Alliance for Responsible Media) brand safety ratings. It also produces descriptive labels for the content, such as domains, objects, actions, people, environments, brands, and on-screen text, and a mood profile. For more information about these fields, see [Using the metadata](query-metadata-query.md#query-metadata-contextual-usage). The classifications and labels enable contextual ad targeting when used with AWS Elemental MediaLive and AWS Elemental MediaTailor ad insertion workflows. You can also add custom decisions about each shot or scene. For more information, see [Custom decisions for contextual metadata in Elemental Inference](custom-questions.md).

### Console
<a name="create-feed-console-contextual-metadata-console"></a>

On the **Create feed** page, in the **AI features** section, select the **Contextual Metadata** check box. Configure the following settings:
+ **Summary generation** (optional) – Controls whether Elemental Inference generates a descriptive summary and the `objects` and `actions` labels. Supported values:
  + `ENABLED` – Generates a descriptive summary and the `objects` and `actions` labels (default).
  + `DISABLED` – Doesn't generate a descriptive summary or the `objects` and `actions` labels.

  If you omit `summaryGeneration`, Elemental Inference treats it as `ENABLED`. Set it to `DISABLED` if you don't want the `summary`, `objects`, and `actions` fields in the `GetMetadata` response.
+ **Extended analysis** (optional) – Controls whether Elemental Inference generates the `people`, `environments`, `brands`, and `onScreenTexts` labels. Supported values:
  + `ENABLED` – Generates the `people`, `environments`, `brands`, and `onScreenTexts` labels (default).
  + `DISABLED` – Doesn't generate the `people`, `environments`, `brands`, or `onScreenTexts` labels.

  If you omit `extendedAnalysis`, Elemental Inference treats it as `ENABLED`. You can set `summaryGeneration` and `extendedAnalysis` independently. For example, you can disable summaries and keep the extended analysis labels.

### CLI example
<a name="create-feed-console-contextual-metadata-cli"></a>

The following example shows how to include a contextual metadata output when creating a feed using the CLI:

```
aws elementalinference create-feed \
  --name "my-feed" \
  --outputs '[{
    "name": "contextual-metadata",
    "status": "ENABLED",
    "outputConfig": {
      "contextualMetadata": {
        "summaryGeneration": "ENABLED",
        "extendedAnalysis": "ENABLED"
      }
    }
  }]'
```

**Integration with AWS Elemental MediaTailor**  
Contextual metadata is typically used with the AWS Elemental MediaLive to AWS Elemental MediaTailor ad insertion workflow. To enable MediaTailor to query the metadata, attach a resource-based policy to the feed and configure a MediaTailor Function. For more information, see [Managing feed policies](feed-policies.md) and [Integration with AWS Elemental MediaTailor](query-metadata-query.md#query-metadata-contextual-emt-integration).

## Configuring event clipping
<a name="create-feed-console-event-clip"></a>

In **Callback config** (`callbackMetadata` in the clipping configuration of the AWS CLI and API), you can enter a string, such as one that identifies the sports event in the feed. Elemental Inference includes this string in the `callbackMetadata` field of the `detail` of each `Clip Metadata Generated` event that it sends to Amazon EventBridge for this output. A clip item that `GetMetadata` returns doesn't include a `callbackMetadata` field (see [Metadata for event clipping](query-metadata-query.md#query-metadata-event-clip)).

You can filter events on this string. For example, the following event pattern matches the events whose callback metadata is `game-1234`. For the other fields of these events, see [Clip Metadata Generated event](monitoring-events.md#eventName).

```
{
    "source": ["aws.elemental-inference"],
    "detail-type": ["Clip Metadata Generated"],
    "detail": {
        "callbackMetadata": ["{{game-1234}}"]
    }
}
```

### Aligning clips to plays with Sports Data
<a name="event-clip-sports-data"></a>

To use Sports Data, you find the game in the sports data feed and attach it to an event clipping output. Elemental Inference then aligns the clips for that output to the plays in the game.

**Note**  
You must have a feed on a running MediaLive channel that carries the game. You must search for the game and attach it from the same AWS account. A feed can have one event clipping output, and you can attach one game to it.

#### Supported sports and leagues
<a name="event-clip-sports-leagues"></a>

Sports Data supports the following sports and leagues.


| Sport | Leagues | 
| --- | --- | 
| Basketball | National Basketball Association (NBA), Women's National Basketball Association (WNBA), National Collegiate Athletic Association (NCAA) Men's Basketball, NCAA Women's Basketball | 
| American football | National Football League (NFL), NCAA Men's Football | 
| Soccer | Premier League, Serie C | 

For each sport, Elemental Inference aligns clips to the following events. The tag is the value that identifies the event in the game data.

##### Basketball events
<a name="event-clip-sports-leagues-basketball"></a>


| Event | Tag | 
| --- | --- | 
| Dunk | dunk | 
| Three-pointer | threepointer | 
| Two-pointer | twopointer | 
| Block | block | 
| Steal | steal | 
| Coach's challenge timeout | challengetimeout | 
| Challenge review | challengereview | 

##### American football events
<a name="event-clip-sports-leagues-football"></a>


| Event | Tag | 
| --- | --- | 
| Touchdown | touchdown | 
| Punt return touchdown | puntreturntouchdown | 
| Kickoff return touchdown | kickoffreturntouchdown | 
| Field goal | fieldgoal | 
| Extra point | extrapoint | 
| Two-point conversion | twopointconversion | 
| Interception | interception | 
| Fumble | fumble | 
| Pick six | picksix | 
| Sack | sack | 
| Strip sack | stripsack | 
| Turnover on downs | turnoverondowns | 

##### Soccer events
<a name="event-clip-sports-leagues-soccer"></a>


| Event | Tag | 
| --- | --- | 
| Goal, including an own goal or a penalty goal | goal | 
| Shot that misses, hits the post, or is blocked | shot | 
| Save, including a saved penalty | save | 

#### Step 1: Find your game
<a name="event-clip-find-game"></a>

Use the `SearchFixtures` operation to find the game that you want to align clips to. You provide a sport and a date range, and optionally filter by team. Each game in the response includes a `fixtureId` that you attach to your event clipping output in the next step.

The following example searches for basketball games on `2026-03-03` and `2026-03-04` that involve the Comets.

```
$ awscurl --service "elemental-inference" --region <{{region}}> \
  -X POST "https://elemental-inference.<{{region}}>.amazonaws.com/v1/fixtures" \
  -H "Content-Type: application/json" \
  -d '{
    "sport": "basketball",
    "startDate": "2026-03-03",
    "endDate": "2026-03-04",
    "filters": [{ "name": "COMPETITOR", "values": ["Comets"] }]
  }'
```

The response returns the matching games. Note the `fixtureId` of the game that you want to clip.

```
{
  "fixtures": [
    {
      "fixtureId": "NwrW5B17Rw9W25g1jPlobSGdQfBOKyD3227bcsRK0w3Bq7aG2xRrO8qx2XEjl6R1sOH2kwyjbojN4Rk7qHiF2w",
      "name": "Northport Comets vs. Southport Meteors",
      "fixtureGroup": "Regular Season",
      "scheduledStart": "2026-03-04T03:00:00Z",
      "status": "Scheduled",
      "competitors": [
        { "name": "Meteors", "isHome": true },
        { "name": "Comets", "isHome": false }
      ]
    }
  ]
}
```

**CLI example**

The following example makes the same request using the AWS CLI:

```
aws elementalinference search-fixtures \
  --sport "basketball" \
  --start-date "2026-03-03" \
  --end-date "2026-03-04" \
  --filters '[{"name": "COMPETITOR", "values": ["Comets"]}]'
```

##### Request parameters
<a name="event-clip-request-params"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
| sport | Yes | One of basketball, american-football, or soccer. | 
| startDate | Yes | The first day to search, in YYYY-MM-DD format (UTC). | 
| endDate | No | The last day to search, in YYYY-MM-DD format (UTC). Defaults to startDate. The window must be 7 days or fewer, inclusive. | 
| filters | No | Up to 10 filters, with up to 10 values each. See [Filtering by team](#event-clip-filter-team). | 
| maxResults | No | The maximum number of games to return, from 1 to 100. Defaults to 100. If the response includes a nextToken value, pass it in a subsequent request to retrieve the remaining games. | 

##### Game status
<a name="event-clip-game-status"></a>

The `status` of a game tells you whether it is safe to attach.

`Scheduled`  
The game has not started yet. You can attach it now, and clips begin when play starts.

`InProgress`  
The game is underway. Clips align to plays as they happen.

`Completed`  
The game has finished. Attach it to clip an already-aired game.

`Canceled`  
The game was canceled.

The sports data source supplies these statuses, and this list isn't complete. For example, a search can also return a game whose status is `Proposed`.

**Note**  
Dates are UTC days. An evening game in the United States can fall on the next UTC day. For example, a game that starts at 03:00 UTC on March 4 appears on the March 4 search date, not March 3. If you don't see your game, set `endDate` to a day later.  
A search also includes the games that start at exactly 00:00 UTC on the day after the last date that you search. So a game that starts at midnight UTC appears in the searches for two consecutive dates.

You can search for past games the same way. Set `startDate` and `endDate` to dates in the past, and attach a `Completed` game to clip a game that has already aired.

##### Filtering by team
<a name="event-clip-filter-team"></a>

When you filter by team, every word that you send must appear in the game's team names. Matching is case-insensitive and matches partial words, but does not do fuzzy matching. You can search by city name even though the response returns only the team name.

For the game *Northport Comets vs. Southport Meteors*, the values `comets`, `Comet`, and `Northport` all match, but `Cometz` does not.
+ **Either team** – use one filter with two values, such as `["Comets", "Meteors"]`.
+ **An exact matchup** – use two filters, with one team in each.

Words match independently, so `Northport Meteors` also matches the game in the previous example.

#### Step 2: Attach the game to your output
<a name="event-clip-attach-game"></a>

Attach the game to an event clipping output by including the `fixtureId` in the output's `dataSourceConfiguration`. You can do this when you create the feed, or on an existing feed by using `UpdateFeed`. The `fixtureId` is the only value you provide. A feed can have one event clipping output, so you can attach one game to a feed.

The following example attaches a game to an event clipping output when creating a feed.

```
aws elementalinference create-feed \
  --name "my-feed" \
  --outputs '[{
    "name": "clipping",
    "status": "ENABLED",
    "outputConfig": {
      "clipping": {
        "dataSourceConfiguration": {
          "fixtureId": "NwrW5B17Rw9W25g1jPlobSGdQfBOKyD3227bcsRK0w3..."
        }
      }
    }
  }]'
```

#### Checking that it works
<a name="event-clip-verify"></a>

Clips appear only after both of the following are true: the game has started, and your channel is sending media. You can confirm the results as follows:
+ Call `GetFeed` to confirm that the `fixtureId` stored on the output is the game that you picked.
+ As clips are produced, they appear in the metadata that Elemental Inference emits for the output. This is the primary confirmation that Sports Data is working. For information about querying this metadata, see [Metadata for event clipping](query-metadata-query.md#query-metadata-event-clip).

If you don't see clips yet, check the following.

Feed isn't receiving media  
The feed isn't associated with a running channel yet, so no media is arriving. Start the channel, and confirm that it is sending to this feed.

Game hasn't started  
A `Scheduled` game produces no clips until play starts. This is expected, not a fault.

Wrong game attached  
Call `GetFeed` and compare the `fixtureId` against your search result.

## Configuring smart crop
<a name="create-feed-console-smart-crop"></a>

Smart crop has no required configuration. Optionally, you can add **graphic composition** to a smart crop output to detect known graphics, such as scoreboards and advertisements, in your source media. You provide one or more reference images, called **templates**, and Elemental Inference reports, for each analyzed frame, whether each graphic is present and where it appears as a bounding box. Elemental Inference returns graphic composition results as part of the smart crop metadata. For more information, see [Metadata for graphic composition](query-metadata-query.md#query-metadata-smart-crop-graphics).

You can configure one to four template groups of reference images, where each group represents a single graphic to detect. Configuring at least one group enables graphic composition in the output. Each group has the following settings:
+ **Group name** (required) – A name for the graphic. The name can be 1–128 characters, must start and end with an alphanumeric character, and can contain letters, numbers, hyphens (-), and underscores (\_). Each template group in an output must have a different name. Elemental Inference returns this same name in the metadata so that you can identify which graphic was detected.
+ **Template image URIs** (required) – Up to two Amazon S3 URIs of reference images for the graphic. Provide more than one image when the same graphic can appear in more than one variation. Each URI can appear in only one template group of an output.

Store the reference images in an Amazon S3 bucket in the same account as the feed. Attach a permissions policy to the feed's access role (`accessRoleArn`) that allows `s3:GetObject` on each template image. The following policy grants access to the three images in the CLI example. Replace the example object ARNs with the ARNs of your template images:

```JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": [
        "arn:aws:s3:::{{amzn-s3-demo-bucket/scoreboard-v1.png}}",
        "arn:aws:s3:::{{amzn-s3-demo-bucket/scoreboard-v2.png}}",
        "arn:aws:s3:::{{amzn-s3-demo-bucket/ads.png}}"
      ]
    }
  ]
}
```

For an example trust policy for the access role, see [Trust policy](functions-prerequisites-access-role.md#functions-prerequisites-trust-policy).

**Template image recommendations**

For the best detection performance, follow these recommendations when you prepare your template images:
+ Provide each template as a PNG image with an alpha channel. Set the alpha value to 0 for any regions that Elemental Inference should ignore when matching. Elemental Inference uses only the non-transparent regions for detection. Make transparent the parts of the graphic that change from frame to frame. Leave the parts that stay the same fully opaque. For example, in a scoreboard template, set the alpha to 0 over the score and clock digits and over any animated or moving elements. Leave the parts that don't change, such as the scoreboard outline and the team labels, fully opaque.
+ Graphic detection runs at a resolution of 2560 x 1440. For the best results, size each template to match how large the graphic appears in a 2560 x 1440 frame.

**CLI example**

The following example shows how to include a smart crop output that detects two graphics, a scoreboard and ads, when creating a feed using the CLI:

```
aws elementalinference create-feed \
  --name "my-feed" \
  --access-role-arn "arn:aws:iam::111122223333:role/my-ei-access-role" \
  --outputs '[{
    "name": "crop",
    "status": "ENABLED",
    "outputConfig": {
      "cropping": {
        "templateGroups": [
          {
            "name": "scoreboard",
            "templateUris": [
              "s3://amzn-s3-demo-bucket/scoreboard-v1.png",
              "s3://amzn-s3-demo-bucket/scoreboard-v2.png"
            ]
          },
          {
            "name": "ads",
            "templateUris": [
              "s3://amzn-s3-demo-bucket/ads.png"
            ]
          }
        ]
      }
    }
  }]'
```

## Configuring smart subtitles
<a name="create-feed-console-smart-subtitles"></a>

Smart subtitles uses automatic speech recognition (ASR) to generate TTML subtitles from the audio in your source media. Configure the following settings for the smart subtitles output:
+ **Language** (required) – The language of the audio in the source media. Elemental Inference uses this setting to optimize transcription accuracy. Supported values:
  + `ara` – Arabic
  + `deu` – German
  + `eng` – English
  + `eng-au` – English (Australia)
  + `eng-gb` – English (Great Britain)
  + `eng-us` – English (United States)
  + `fra` – French
  + `ita` – Italian
  + `por` – Portuguese
  + `spa` – Spanish
+ **Aspect ratio** (optional) – The width and height of the output video, specified as integer values. The supported aspect ratios are 16:9 (`{"width": 16, "height": 9}`) and 9:16 (`{"width": 9, "height": 16}`). Elemental Inference uses the aspect ratio to determine subtitle layout and line lengths.
+ **Custom dictionary** (optional) – The ID of a custom dictionary to improve transcription accuracy for domain-specific terminology. The language of the dictionary must be the base language of the output. For example, you can use an `eng` dictionary with an `eng`, `eng-au`, `eng-gb`, or `eng-us` output, but not with a `fra` output. For information about creating and managing dictionaries, see [Managing dictionaries](#create-feed-console-dictionaries).
+ **Profanity filter** (optional) – Controls how profanity is handled in the generated subtitles. Supported values:
  + `DISABLED` – No filtering (default). All words appear as transcribed.
  + `CENSOR` – Replace profanity with asterisks.
  + `DROP` – Remove profanity from the transcript entirely.

  The profanity filter is available only for English, Spanish, and Italian.

**CLI example**

The following example shows how to include a smart subtitles output when creating a feed using the CLI:

```
aws elementalinference create-feed \
  --name "my-feed" \
  --outputs '[{
    "name": "subtitles",
    "status": "ENABLED",
    "outputConfig": {
      "subtitling": {
        "language": "eng",
        "aspectRatio": {"width": 16, "height": 9},
        "profanityFilter": "DISABLED"
      }
    }
  }]'
```

## Managing dictionaries
<a name="create-feed-console-dictionaries"></a>

A dictionary contains custom words and phrases that the ASR engine might not recognize, such as brand names, technical terms, or proper nouns. You can reference a dictionary when configuring a smart subtitles output to improve transcription accuracy for domain-specific terminology.

Use the Elemental Inference dictionary API operations to manage dictionaries:
+ `CreateDictionary` – Create a new dictionary. Specify a name, language, and optionally provide entries.
+ `GetDictionary` – Retrieve details about a dictionary.
+ `UpdateDictionary` – Update the name, language, or entries of a dictionary.
+ `ExportDictionaryEntries` – Export the entries from a dictionary.
+ `ListDictionaries` – List all dictionaries in your account.
+ `DeleteDictionary` – Deletes a dictionary. You cannot delete a dictionary that is referenced by a feed. To delete a dictionary, first update or delete any feeds that reference it.

**Dictionary validation rules**

When creating or updating a dictionary, the following validation rules apply:
+ **Name**
  + 1–128 characters
  + Must start and end with an alphanumeric character
  + Allowed characters: letters, digits, hyphen (-), underscore (\_)
+ **Language**

  One of: `ara`, `deu`, `eng`, `fra`, `ita`, `por`, `spa`

  Regional language variants (such as `eng-au`, `eng-gb`, `eng-us`) are not supported for dictionaries. Use the base language code (for example, `eng`) instead.
+ **Entries** (JSON payload)
  + Must be a valid JSON array. A top-level object or scalar is rejected.
  + The entries string can be at most 40,960 characters long. The limit counts every character of the string that you send, including spaces and line breaks.
  + Each entry must include a `content` field that is not blank.
  + Each entry can optionally include a `sounds_like` field. If you include it, specify an array of non-blank strings.
  + Each `sounds_like` hint must contain only characters from the primary script of the dictionary language: the Arabic script for `ara`, and the Latin script for the other languages. For the Latin script, the Latin alphabet, accented letters, and script-neutral punctuation are accepted, and other scripts are rejected.

### Managing dictionaries using the console
<a name="create-feed-console-dictionaries-console"></a>

You can create and manage dictionaries using the Elemental Inference console.

#### Creating a dictionary
<a name="create-feed-console-dictionaries-create"></a>

1. In the navigation pane, choose **Dictionaries** to open the **Dictionaries** list.

1. Choose **Create dictionary**.

1. On the **Create dictionary** page, under **Dictionary settings**, enter a **Name** and choose a **Language**.

1. Under **Entries**, add entries in one of the following ways:
   + Choose **Add entry** to add an entry.
   + Paste a JSON array of entries.
   + Choose **Choose file** to upload a JSON file.

   For example, the following entry defines the term `Kubernetes` and how it sounds:

   ```
   [{"content": "Kubernetes", "sounds_like": ["koo-ber-net-eez"]}]
   ```

   In the console, the entries can be at most 40,000 characters long. Spaces and line breaks inside the JSON count toward this limit.

1. Optionally, add tags. Then choose **Create dictionary**.

#### Viewing dictionary details
<a name="create-feed-console-dictionaries-view"></a>

To view a dictionary, choose it from the **Dictionaries** list. The **Dictionary details** page shows the following information:
+ **General details** shows the **Dictionary ID** and the **Language**.
+ The **Entries** tab lists the entries, with a **Content** column and a **Sounds like** column.
+ The **References** tab lists the feeds that reference the dictionary, in a **Feed ID** column. You can't delete a dictionary that a feed references.
+ To delete a dictionary, choose **Delete** on the **Dictionaries** list or the dictionary details page, and then confirm.

#### Editing dictionary entries
<a name="create-feed-console-dictionaries-edit"></a>

To edit the entries in a dictionary, on the **Entries** tab, choose **Edit** to open the **Edit entries** page. When you save, Elemental Inference replaces all of the dictionary's entries. The console's 40,000-character limit also applies when you save. The **Edit entries** page shows the entries with indentation, which counts toward the limit.

## Configuring functions
<a name="create-feed-console-functions"></a>

With a function, you can run your own prompt against the feed by using an Amazon Bedrock model that Elemental Inference invokes in your account. You can also use a function to reshape the metadata that Elemental Inference has already produced. Elemental Inference publishes the result to the feed's metadata timeline under the name of the function output, and you read it with `GetMetadata` like any other output.

Unlike the other features, a function is a separate resource that you create once and attach to any number of feeds, and it needs an IAM access role on the feed when it invokes a model. A feed with an enabled function output must also have at least one enabled smart crop, event clipping, smart subtitles, or contextual metadata output. For more information about creating and attaching functions, see [Using functions in Elemental Inference](functions.md).