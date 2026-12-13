

# Creating a schedule action

To create a schedule action, use the `create-schedule-action` command. Specify the feed ID, a name for the action, the start configuration, and the operations. In the examples that follow, replace each placeholder, including its angle brackets, with your own value:
+ `{{<feed-id>}}` – the ID of your feed.
+ `{{<crop-output-name>}}` – the name of the smart crop output on your feed.
+ `{{<clipping-output-name>}}` – the name of the event clipping output on your feed.
+ `{{<fixture-id>}}` – the ID of the game that you want to clip.

To find the names of your feed's outputs, run the following command. The response lists the name and the type of each output. A smart crop output has the type `cropping`, and an event clipping output has the type `clipping`.

```
aws elementalinference get-feed \
  --id {{<feed-id>}} \
  --query "outputs[].{name: name, type: keys(outputConfig)[0]}"
```

Also replace each example time in `scheduledAt`, such as `2026-07-25T19:00:00Z`, with a future UTC time at which you want the action to run. For information about the times that you can specify, see [How schedule actions work](feed-scheduling-how-it-works.md).

The following AWS CLI command enables a smart crop output at `2026-07-25T19:00:00Z`.

```
aws elementalinference create-schedule-action \
  --id {{<feed-id>}} \
  --action-name "enable-smartcrop-game-1" \
  --start-configuration '{
    "fixedModeScheduleActionStartSettings": { "scheduledAt": "2026-07-25T19:00:00Z" }
  }' \
  --operations '[
    { "updateOutputStatus": { "outputName": "{{<crop-output-name>}}", "status": "ENABLED" } }
  ]'
```

If the request succeeds, the response contains the new action, with a status of `PENDING`. If the feed already has an action with the same name, the request returns a `ValidationException`. Choose a different name, or delete the existing action first.

```json
{
  "actionName": "enable-smartcrop-game-1",
  "startConfiguration": {
    "fixedModeScheduleActionStartSettings": { "scheduledAt": "2026-07-25T19:00:00Z" }
  },
  "operations": [
    { "updateOutputStatus": { "outputName": "{{<crop-output-name>}}", "status": "ENABLED" } }
  ],
  "status": "PENDING"
}
```

The following AWS CLI command enables a smart crop output and attaches a new game to an event clipping output at the same time. Elemental Inference applies both changes together, or neither.

```
aws elementalinference create-schedule-action \
  --id {{<feed-id>}} \
  --action-name "game-2-handoff" \
  --start-configuration '{
    "fixedModeScheduleActionStartSettings": { "scheduledAt": "2026-07-25T20:45:00Z" }
  }' \
  --operations '[
    { "updateOutputStatus": { "outputName": "{{<crop-output-name>}}", "status": "ENABLED" } },
    {
      "updateClippingDataSourceConfiguration": {
        "outputName": "{{<clipping-output-name>}}",
        "dataSourceConfiguration": { "fixtureId": "{{<fixture-id>}}" }
      }
    }
  ]'
```

The following AWS CLI command disables the smart crop output after the game.

```
aws elementalinference create-schedule-action \
  --id {{<feed-id>}} \
  --action-name "disable-smartcrop-game-1" \
  --start-configuration '{
    "fixedModeScheduleActionStartSettings": { "scheduledAt": "2026-07-25T21:00:00Z" }
  }' \
  --operations '[
    { "updateOutputStatus": { "outputName": "{{<crop-output-name>}}", "status": "DISABLED" } }
  ]'
```

**Note**  
The AWS CLI accepts `scheduledAt` as an ISO 8601 date and time in UTC, as these examples show. If you write the JSON request body yourself, for example when you call the API with `awscurl`, specify `scheduledAt` as a JSON number of seconds since the Unix epoch. For example, specify `2026-07-25T19:00:00Z` as `1785006000`. If you specify an ISO 8601 string instead, the request fails with a `SerializationException` error. The API returns `scheduledAt` in the same format.