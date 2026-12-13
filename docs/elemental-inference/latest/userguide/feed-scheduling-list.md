

# Viewing schedule actions

To view the schedule actions on a feed, use the `list-schedule-actions` command. The response includes the status of each action. If an action failed, the response also includes an `error` that describes the failure. In the following command, replace `{{<feed-id>}}`, including its angle brackets, with the ID of your feed.

```
aws elementalinference list-schedule-actions \
  --id {{<feed-id>}}
```

The following example shows a response.

```json
{
  "scheduleActions": [
    {
      "actionName": "enable-smartcrop-game-1",
      "startConfiguration": {
        "fixedModeScheduleActionStartSettings": { "scheduledAt": "2026-07-25T19:00:00Z" }
      },
      "operations": [
        { "updateOutputStatus": { "outputName": "{{<crop-output-name>}}", "status": "ENABLED" } }
      ],
      "status": "COMPLETED"
    },
    {
      "actionName": "game-2-handoff",
      "startConfiguration": {
        "fixedModeScheduleActionStartSettings": { "scheduledAt": "2026-07-25T20:45:00Z" }
      },
      "operations": [
        { "updateOutputStatus": { "outputName": "{{<crop-output-name>}}", "status": "ENABLED" } },
        {
          "updateClippingDataSourceConfiguration": {
            "outputName": "{{<clipping-output-name>}}",
            "dataSourceConfiguration": { "fixtureId": "{{<fixture-id>}}" }
          }
        }
      ],
      "status": "FAILED",
      "error": {
        "errorCode": "INVALID_ACTION_TARGET",
        "errorMessage": "Can't find output {{<clipping-output-name>}} referenced by the scheduled action operation."
      }
    }
  ]
}
```

To control the number of results for each page, use the `--max-results` option (1–100). To get the next page, use the `--next-token` option.