

# Elemental Inference playground pricing

Previews incur both AWS Elemental Inference and AWS Elemental MediaConvert charges. For more information about pricing, see [AWS Elemental Inference pricing](https://aws.amazon.com/elemental-inference/pricing/) and [AWS Elemental MediaConvert pricing](https://aws.amazon.com/mediaconvert/pricing/).

A preview is charged per minute of the clip. The charge includes MediaConvert transcoding once and Elemental Inference processing at the rate for the number of features that you chose, so a preview of fewer features costs less.

Before you start, the **Create preview** page shows the estimated cost below the features. After you set a clip of 5 seconds–5 minutes, it shows the estimate for that clip. Until then, it shows the cost per minute of the clip. Choose **Pricing details** for the per-minute rates. The page shows figures only when pricing is available for your Region. Otherwise, it describes what's charged.

Each run of a preview, including **Run again**, is charged for Elemental Inference again. If the earlier run was stopped or failed before its clip was prepared, running again also charges MediaConvert transcoding again. Reopening a saved preview isn't charged.