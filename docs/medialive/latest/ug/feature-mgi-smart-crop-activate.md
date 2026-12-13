

# Step 2: Activate the graphics

You activate the full-frame graphic and the overlay graphic with one motion graphics activate action in the channel schedule. MediaLive rejects two motion graphics actions that are less than 5 seconds apart, so don't send a separate action for each graphic.

On the console, create a **Motion Graphics Activate** action as described in [Fields for activating a motion graphics overlay](schedule-fields-for-mg.md). In the **Overlay** section, set these fields:
+ **Overlay name**: Choose the overlay that you added to the channel.
+ **URL**: The URL of the HTML page for the smart crop output.
+ **Username (optional)** and **Password parameter (optional)**: Complete these fields only if the server for this page requires user authentication. These credentials apply only to the overlay graphic.

With the AWS CLI, add `Overlays` to `MotionGraphicsImageActivateSettings`. Each entry has these fields:
+ `Name`: Required. The name of the overlay in the channel.
+ `Url`: Required. The URL of the HTML page for the smart crop output.
+ `Username`: Optional. The username for the server where the page is stored.
+ `PasswordParam`: Optional. The name of the AWS Systems Manager Parameter Store parameter that holds the password, with the prefix `ssm://`. For example, for the parameter `/medialive/overlay-password`, enter **ssm:///medialive/overlay-password**. Don't enter the password itself.

The top-level `Url`, `Username`, and `PasswordParam` apply to the full-frame graphic. For details, see [Activate motion graphic overlay – payload](cli-schedule-fields-activate-mgi.md).

The following example activates both graphics immediately.

```json
{
  "ChannelId": "999999",
  "Creates": {
    "ScheduleActions": [
      {
        "ActionName": "mg-activate-scores",
        "ScheduleActionStartSettings": {
          "ImmediateModeScheduleActionStartSettings": {}
        },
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