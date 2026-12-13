

# Adding a motion graphics overlay to a smart crop output

A channel can produce a full-frame output and a [smart crop](elemental-inference-smart-crop.md) output of the same event. For example, a 16:9 landscape output and a 9:16 portrait output. A motion graphic that is laid out for the full frame doesn't suit the portrait output. You can add a *motion graphics overlay* to the smart crop output. The overlay renders a separate HTML motion graphic on that output, in sync with the cropped video.

The channel then has two motion graphics:
+ The *full-frame graphic*. This is the motion graphic described in [Working with motion graphics overlays](feature-mgi.md). It appears on the full-frame outputs.
+ The *overlay graphic*. It appears on the smart crop output that the overlay names.

MediaLive renders each graphic in its own browser, sized to the resolution of its output. You activate both graphics with one schedule action, and you deactivate both with one schedule action.

**Topics**
+ [Requirements and limits](feature-mgi-smart-crop-requirements.md)
+ [Step 1: Add the overlay to the channel](feature-mgi-smart-crop-channel.md)
+ [Step 2: Activate the graphics](feature-mgi-smart-crop-activate.md)
+ [How the full-frame graphic and the overlay graphic interact](feature-mgi-smart-crop-behavior.md)
+ [Preparing the HTML page for the overlay](feature-mgi-smart-crop-html.md)
+ [Changing or removing the overlay](feature-mgi-smart-crop-modify.md)