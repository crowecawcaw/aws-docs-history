

# Adding custom decisions to a feed

To add custom decisions, add a `customQuestions` object to the `contextualMetadata` configuration of an output. You can do this in a `CreateFeed`, `UpdateFeed`, or `AssociateFeed` request. For information about the other contextual metadata settings, see [Configuring contextual metadata](create-feed-outputs.md#create-feed-console-contextual-metadata).

The `customQuestions` object contains the following optional members. You must include at least one of them.
+ `shot` – The question set and version to ask about each shot.
+ `scene` – The question set and version to ask about each scene.

Each member contains a `questionSetId` and a `version`. Set `version` to `DRAFT`, or to a published version number as a string, such as `"1"`.

The following AWS CLI command creates a feed with a contextual metadata output. The output asks Elemental Inference version 1 of the question set about each shot and each scene. Replace {{question-set-id}} with the ID of your question set.

```
aws elementalinference create-feed \
  --name "my-feed" \
  --outputs '[{
    "name": "contextual-metadata",
    "status": "ENABLED",
    "outputConfig": {
      "contextualMetadata": {
        "extendedAnalysis": "DISABLED",
        "customQuestions": {
          "shot": { "questionSetId": "<{{question-set-id}}>", "version": "1" },
          "scene": { "questionSetId": "<{{question-set-id}}>", "version": "1" }
        }
      }
    }
  }]'
```

While you test new questions, you can use `DRAFT` instead, as in the following fragment.

```json
"customQuestions": {
  "scene": { "questionSetId": "<{{question-set-id}}>", "version": "DRAFT" }
}
```

To change the version that a feed is configured to use, use the `update-feed` command. A running feed can keep answering with the earlier version after the change, as described in [How a feed uses a question set version](custom-questions-versions-in-feeds.md). `UpdateFeed` is a PUT operation, so include every output that you want the feed to keep. The request also sets the name of the feed, so pass the current name to keep it. For more information, see [Revising using the CLI](modify-delete-feed-cli.md). In the following command, replace {{feed-id}} with the ID of your feed, {{feed-name}} with the `name` value from the `get-feed` response for your feed, {{question-set-id}} with the ID of your question set, and {{version}} with the version that you want the feed to use: `DRAFT`, or the number of a version that you published.

```
aws elementalinference update-feed \
  --id <{{feed-id}}> \
  --name "<{{feed-name}}>" \
  --outputs '[{
    "name": "contextual-metadata",
    "status": "ENABLED",
    "outputConfig": {
      "contextualMetadata": {
        "extendedAnalysis": "DISABLED",
        "customQuestions": {
          "shot": { "questionSetId": "<{{question-set-id}}>", "version": "<{{version}}>" },
          "scene": { "questionSetId": "<{{question-set-id}}>", "version": "<{{version}}>" }
        }
      }
    }
  }]'
```

If you remove `customQuestions` from the output in an `UpdateFeed` request, the configuration of the feed no longer names the question set, and the `references` of the question set no longer list the feed.