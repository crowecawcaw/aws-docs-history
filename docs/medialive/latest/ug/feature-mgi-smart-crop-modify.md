

# Changing or removing the overlay

**To change the overlay graphic**

Create a new activate action with `Overlays` that contains the new `Url`. The full-frame graphic isn't affected. Or keep the same URL and change the content that the authoring system publishes to that URL.

**To change or remove the overlay in the channel**

You can't remove or rename an overlay while an activate action in the schedule uses that overlay name. MediaLive rejects the channel update with `409 Conflict`. First delete the activate actions that use the overlay from the schedule. Then update the channel.

**After you stop and start the channel**

When you stop and then start the channel, send the activate action again. Include both the top-level `Url` and `Overlays` so that both graphics appear.