

# Activate motion graphic overlay – payload

For information about the meaning and values for the fields in the following JSON, see [Fields for activating a motion graphics overlay](schedule-fields-for-mg.md).

```
{
 "ChannelId": "string",
 "Creates": {
 "ScheduleActions": [
  {
   "ScheduleActionStartSettings": {
    "FixedModeScheduleActionStartSettings": {
     "Time": "string"
    },
    "ImmediateModeScheduleActionStartSettings": {
    }
   },
   "ActionName": "string",
   "ScheduleActionSettings": {
    "MotionGraphicsImageActivateSettings": {
     "Duration": integer
     "Url": "string"
     "Username": "string",
     "PasswordParam": "string",
     "Overlays": [
      {
       "Name": "string",
       "Url": "string",
       "Username": "string",
       "PasswordParam": "string"
      }
     ]
    }
   }
  ]
 }
}
```

## Example
<a name="json-activate-mgi-example"></a>

This example of a request creates a motion graphics overlay action called mg\_ticker\_tape. The motion graphic asset is stored at http://example.com/ticker\_tape.html. This server requires user credentials. The request doesn't include a duration. Instead, the intention is to send a separate deactivate request at the appropriate time. 

```
{
"ChannelId": "999999",
"Creates": {
 "ScheduleActions": [
  {
   "ScheduleActionStartSettings": {
    "FixedModeScheduleActionStartSettings": {
     "Time": "2018-05-21T20:42:04.000Z"
    }
   },
   "ActionName": "mg_ticker_tape",
   "ScheduleActionSettings": {
    "MotionGraphicsImageActivateSettings": {
     "Url": "https://example.com/ticker_tape.html"
     "Username": "medialiveoperator",
     "PasswordParam": "/medialive/12345"
    }
   }
  ]
 }
}
```

## Example of an activation with an overlay on a smart crop output
<a name="json-activate-mgi-overlay-example"></a>

Include `Overlays` only if the channel has a motion graphics overlay on a smart crop output. `Overlays` can contain one entry. `Name` and `Url` are required. `Duration` applies only to the full-frame graphic. For `PasswordParam` in `Overlays`, enter the name of the AWS Systems Manager Parameter Store parameter with the prefix `ssm://`. For more information, see [Adding a motion graphics overlay to a smart crop output](feature-mgi-smart-crop.md).

This example of a request creates an action called mg\_scores that activates the full-frame graphic and the overlay graphic at the same time. The overlay in the channel is called portrait. The server for the overlay page requires user credentials.

```json
{
"ChannelId": "999999",
"Creates": {
 "ScheduleActions": [
  {
   "ScheduleActionStartSettings": {
    "FixedModeScheduleActionStartSettings": {
     "Time": "2026-12-01T20:00:00.000Z"
    }
   },
   "ActionName": "mg_scores",
   "ScheduleActionSettings": {
    "MotionGraphicsImageActivateSettings": {
     "Url": "https://example.com/scores-landscape.html",
     "Overlays": [
      {
       "Name": "portrait",
       "Url": "https://example.com/scores-portrait.html",
       "Username": "medialiveoperator",
       "PasswordParam": "ssm:///medialive/overlay-password"
      }
     ]
    }
   }
  }
 ]
}
}
```