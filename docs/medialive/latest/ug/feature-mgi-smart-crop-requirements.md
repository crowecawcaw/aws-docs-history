

# Requirements and limits

Before you add a motion graphics overlay to a smart crop output, make sure that your channel meets these requirements:
+ Motion graphics is enabled in the channel, with HTML motion graphics settings. See [Step 2: Enable the feature](mgi-prepare-channel.md).
+ The channel has an AWS Elemental Inference feed. In the channel JSON, this is the `FeedArn` in `InferenceSettings`. See [Smart cropping video using Elemental Inference](elemental-inference-smart-crop.md).
+ The channel has a video description that has `ScalingBehavior` set to `SMART_CROP`.
+ The trusted entity (role) for the channel has these permissions:
  + `elemental-inference:PutMedia` and `elemental-inference:GetMetadata`, for smart crop.
  + If the server for a graphic requires a password, `ssm:GetParameter` on the password parameter. If the parameter is encrypted with a customer managed KMS key, also `kms:Decrypt` on that key.

  For more information, see [Access requirements for the trusted entity](trusted-entity-requirements.md).

These limits apply:
+ A channel can have one motion graphics overlay.
+ The overlay applies to exactly one video description. That video description must have `ScalingBehavior` set to `SMART_CROP`.
+ The overlay name must be 1 to 64 characters, and unique in the channel.
+ An activate action can include one entry in `Overlays`.

MediaLive rejects a request that doesn't follow these rules:
+ A channel with more than one overlay, or with an overlay on a video description that doesn't use `SMART_CROP`, returns `422 Unprocessable Entity`.
+ An overlay with an empty `Name` or `Url` returns `400 Bad Request`.
+ A channel update that removes or renames an overlay that a scheduled activate action uses returns `409 Conflict`. See [Changing or removing the overlay](feature-mgi-smart-crop-modify.md).