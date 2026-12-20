

# Document history for user guide

The following table describes the documentation for this release of AWS Elemental Inference
+ **API version: latest** 

| Change | Description | Date | 
| --- |--- |--- |
| [Soccer and new clip events](doc-history.md) | Added soccer (Premier League and Serie C) to the sports that Sports Data supports, and added basketball, American football, and soccer events that event clipping aligns clips to. | December 18, 2026 | 
| [Choosing features in the Elemental Inference playground](what-is.md) | The AWS Elemental Inference playground now runs only previews, and you choose which features each preview runs. A preview of fewer features costs less. The playground no longer creates Smart Cropping jobs that write a cropped video file. | December 15, 2026 | 
| [Custom decisions](doc-history.md) | Added a chapter that describes how to use question sets to get custom decisions about each shot and scene that contextual metadata analyzes. | November 27, 2026 | 
| [Functions](what-is.md) | You can now use functions to add your own analysis to a feed. A function runs a prompt that you write against an Amazon Bedrock model in your account, or reshapes the metadata that Elemental Inference already produces. Elemental Inference publishes the result to the feed's metadata timeline. | November 17, 2026 | 
| [Elemental Inference playground preview of all features](what-is.md) | You can now use the AWS Elemental Inference playground to preview smart cropping, event clipping, smart subtitles, and contextual metadata together on a clip of a recorded video, so you can see what each feature returns for your content before you build a live workflow. The playground's service role update now keeps access to the buckets that the role already covers. | November 12, 2026 | 
| [Elemental Inference playground for smart crop, and console procedure updates](what-is.md) | You can now use the AWS Elemental Inference playground to preview smart cropping on a recorded video, without setting up a live feed. This guide also has updated console procedures for feeds, feed resource policies, feed monitoring, and dictionaries. | September 28, 2026 | 
| [Contextual metadata and feed policies](what-is.md) | Added support for contextual metadata, which uses AI to generate shot-level and scene-level content classifications (IAB Content Taxonomy v3.1 categories and GARM brand safety ratings) and descriptive labels for contextual ad targeting. Added feed policies for granting cross-account access to feeds. | July 21, 2026 | 
| [New information](what-is.md) | New information has been added to all sections of this guide. | April 8, 2026 | 
| [New service and guide](what-is.md) | This is the initial release of the AWS Elemental Inference service and the AWS Elemental Inference User Guide. | February 24, 2026 | 
| [Infrastructure security](infrastructure-security.md) | The information in this section has been revised. Specifically, we now require TLS 1.2 and we recommend TLS 1.3. | June 24, 2023 | 
| [Data protection](data-retention.md) | The information in this section has been revised. Specifically, we now require TLS 1.2 and we recommend TLS 1.3. | June 24, 2023 | 
| [AWS Identity and Access Management](security-iam.md) | Updated guide to align with the IAM best practices. For more information, see [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html). | February 14, 2023 | 