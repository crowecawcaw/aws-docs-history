

# Document history for AWS Elemental MediaTailor

The following table describes important changes to this documentation. 

| Change | Description | Date | 
| --- |--- |--- |
| [Skipped ad reason metrics](monitoring-cloudwatch-metrics.md) | Added the `SkippedReason.StandaloneAdNotNeeded` and `SkippedReason.YieldOptimizationDuplicateCreative` metrics. | November 24, 2026 | 
| [Reorganized ad skipping troubleshooting](troubleshooting-ad-skipping-overview.md) | Reorganized the ad skipping troubleshooting topics into sub-pages for finding the skip reason, the skip reasons reference, transcoding, variant matching, ad break fit, prevention, and support cases. Corrected the skip reasons reference, the CloudWatch Logs Insights queries, and the list of skipped ad reason metrics. | November 24, 2026 | 
| [Dynamic avail sizing metrics](monitoring-cloudwatch-metrics.md) | Added CloudWatch metrics for dynamic avail sizing. | November 19, 2026 | 
| [Dynamic avail sizing documentation](dynamic-avail-sizing.md) | Added a topic that describes dynamic avail sizing for live HLS workflows. | November 19, 2026 | 
| [New `BEACON_RECEIVED` event](ads-log-format.md) | Added the `BEACON_RECEIVED` event, which MediaTailor emits when the playback device reports an ad tracking event back to the service. | October 23, 2026 | 
| [Client-side ad tracking event metrics](monitoring-cloudwatch-metrics.md) | Added the `Avail.Mute`, `Avail.Unmute`, `Avail.Pause`, and `Avail.Skip` metrics. The `Avail.Impression`, `Avail.Start`, `Avail.FirstQuartile`, `Avail.Midpoint`, `Avail.ThirdQuartile`, and `Avail.Complete` metrics now also count the beacons that MediaTailor receives from the playback device during client-side reporting, in addition to the beacons that MediaTailor fires during server-side reporting. | October 23, 2026 | 
| [Ad delivery breakdown section](analytics-dashboard.md) | Added documentation for the Ad delivery breakdown section of the MediaTailor analytics dashboard. This section shows the ad delivery funnel (L1 through L4) and a per-reason breakdown of ad insertions that were skipped. | October 21, 2026 | 
| [AWS Elemental Inference support](monitor-with-workflow-monitor.md#monitor-with-workflow-monitor-supported-services) | With workflow monitor, you can now discover AWS Elemental Inference (Elemental Inference) feeds and add them to signal maps. You can also create Amazon CloudWatch alarm templates that monitor Elemental Inference feed metrics. | October 8, 2026 | 
| [New avail progression metrics](monitoring-cloudwatch-metrics.md) | Added the `Avail.Start`, `Avail.FirstQuartile`, `Avail.Midpoint`, and `Avail.ThirdQuartile` metrics, with `ConfigurationName` and account-level (no dimensions) emissions. | September 17, 2026 | 
| [New session stream metrics](monitoring-cloudwatch-metrics.md) | Added the `Session.ConcurrentStreams`, `Session.StreamDuration`, and `Session.StreamStarts` metrics, and the `StreamingMode` dimension. | September 11, 2026 | 
| [New analytics dashboard page](analytics-dashboard.md) | Added documentation for the MediaTailor analytics dashboard, a MediaTailor console page that visualizes monetization performance and beacon firing performance across the AWS regions where you run playback configurations. | August 29, 2026 | 
| [New per-domain beacon metrics](monitoring-cloudwatch-metrics.md) | Added the `Avail.Impression.Fired`, `Avail.Impression.Retried`, `Avail.Impression.Recovered`, `Avail.Complete.Fired`, `Avail.Complete.Retried`, and `Avail.Complete.Recovered` metrics, and the `AdTrackingDomain` dimension. | August 11, 2026 | 
| [Added ADS timeout, personalization time budget, and concurrency settings](configurations-create.md#configurations-advanced-settings) | Added documentation for configurable ad decision server (ADS) request timeouts, personalization time budgets, and concurrency on playback configurations, including new prefetch timeout settings. | July 23, 2026 | 
| [Account-level dimensions for skipped ad reasons](monitoring-cloudwatch-metrics.md) | Added account-level (no dimensions) emissions for the `SkippedReason` metrics. | July 21, 2026 | 
| [New metric and account-level dimensions](monitoring-cloudwatch-metrics.md) | Added the `Avail.Complete` metric. Added account-level (no dimensions) emissions for the `Requests`, `AdsBilled`, `Avail.Impression`, `Avail.Complete`, `Avail.FilledDuration`, `Avail.Duration`, and `AdDecisionServer.Ads` metrics. | June 30, 2026 | 
| [Automatic server-side authentication with Google's ad platforms](gam-integration.md) | Updated the chapter to reflect that MediaTailor now automatically authenticates server-to-server connections with Google Ad Manager (GAM), Google Campaign Manager (GCM), and Google Display & Video 360 (DV360). No customer action or support ticket is required. Updated the server-side section to describe the URI-based rules MediaTailor applies and removed the manual support ticket procedure. | April 15, 2026 | 
| [Added TPS traffic shaping](tps-traffic-shaping.md) | Updated sections to include information about limiting requests to the ADS based on TPS. | October 2, 2025 | 
| [Added `prefetchScheduleName`](ads-log-format.md) | Added information about `prefetchScheduleName` in the ADS logs. | September 24, 2025 | 
| [Added query parameter handling documentation](manifest-query-parameters.md) | Added section explaining how MediaTailor handles query parameters for origin-specific functionality like time-shifted viewing with MediaPackage. | August 26, 2025 | 
| [SGAI VOD configuration guide](sgai-vod-configuration.md) | Added configuration guidance for server-guided ad insertion with video-on-demand content. | August 7, 2025 | 
| [Integrated parameter troubleshooting guidance](variables.md) | Added comprehensive troubleshooting section covering character restriction errors, length limitation issues, configuration alias problems, parameter processing flow debugging, and security best practices. | August 4, 2025 | 
| [Enhanced parameter formatting documentation](passing-paramters-to-the-ads.md) | Added comprehensive character restrictions, URL-encoding support, and length limitations for manifest query parameters and ADS parameters. | August 1, 2025 | 
| [Enhanced parameter documentation with comprehensive reference](variables.md) | Added comprehensive parameter character restrictions, length limitations, URL-encoding support, configuration aliases documentation, and session initialization methods based on AWS Guide analysis. | August 1, 2025 | 
| [Enhanced manifest query parameters documentation](manifest-query-parameters.md) | Added comprehensive parameter placement behavior, character restrictions, URL-encoding support, and protocol-specific differences based on AWS Guide analysis. | August 1, 2025 | 
| [Enhanced domain variables documentation](variables-domains.md) | Added comprehensive configuration aliases documentation, supported fields, and domain-level parameter rules based on AWS Guide analysis. | August 1, 2025 | 
| [Added event flow troubleshooting guidance](troubleshooting-event-flow.md) | New section providing practical guidance for using MediaTailor event flow analysis to diagnose and resolve ad insertion issues. | July 31, 2025 | 
| [Added ad insertion event flow documentation](mediatailor-event-flow.md) | New section explaining the chronological flow of MediaTailor events during manifest personalization to help users understand the workflow. | July 23, 2025 | 
| [Enhanced client-side tracking workflow documentation](ad-reporting-client-side.md) | Added comprehensive client-side reporting workflow documentation with detailed sequence diagram and step-by-step process explanation. | July 16, 2025 | 
| [CDN integration documentation](integrating-cdn.md) | Added more comprehensive information about setting up a CDN with MediaTailor. | June 30, 2025 | 
| [Added CDN integration for Channel Assembly](channel-assembly.md) | Added documentation for integrating a CDN with Channel Assembly to optimize content delivery. | May 16, 2025 | 
| [HLS playlist types](what-is-terms.md) | Added definitions for HLS multivariant and media playlists. | May 9, 2025 | 
| [DASH manifest types](what-is-terms.md) | Added definitions for DASH manifest components. | May 9, 2025 | 
| [Added HLS playlist type information](manifest-hls-example.md) | Added explanations about multivariant and variant playlists to provide context for the examples. | May 9, 2025 | 
| [Added DASH manifest type information](manifest-dash-example.md) | Added explanations about MPD structure and components to provide context for the examples. | May 9, 2025 | 
| [Added recurring prefetch](prefetching-ads.md) | Updated sections to include information about recurring prefetch schedules. | April 28, 2025 | 
| [Added per-configuration log filtering information](logs-filter.md) | Added information about filtering logs that MediaTailor emits for a configuration. | March 31, 2025 | 
| [Added vended logs information](vended-logs.md) | Added new section about using vended logs for publishing logs that MediaTailor emits.. | February 4, 2025 | 
| [Added preconditioned ads overview](precondition-ads.md) | Added new section that describes how MediaTailor manages ad insertion when you're using preconditioned ads. | January 30, 2025 | 
| [Added ad conditioning](configurations-create.md#configurations-ad-conditioning) | Added the **Streaming media file conditioning** setting. | January 30, 2025 | 
| [SGAI live configuration guide](sgai-live-configuration.md) | Added configuration guidance for server-guided ad insertion with live content. | January 15, 2025 | 
| [Added log types](log-types.md) | Added new section that lists the log types that MediaTailor emits. | January 15, 2025 | 
| [Added log filtering information](logs-filter.md) | Added new section about filtering logs that MediaTailor emits. | January 15, 2025 | 
| [Added supported query parameter formatting](passing-paramters-to-the-ads.md) | Added sections for manifest query parameter and ADS query parameter formatting. | January 2, 2025 | 
| [Integration information for Google Ad Manager](gam-integration.md) | Added a section about integrating MediaTailor with Google Ad Manager from server side and client side. | November 25, 2024 | 
| [Updated variable](ad-behavior-preroll.md) | Changed `breakabilityStartTime` to `availabilityStartTime`. | May 6, 2024 | 
| [Added personalization detail](configurations-create.md#configurations-personalization-details) | Added the `Insertion Mode` personalization detail. | May 6, 2024 | 
| [Program Rules](channel-assembly-programs.md) | Added new content on program rules. | April 25, 2024 | 
| [Updated content on creating channels](channel-assembly-creating-channels.md) | Added information about program rules when creating channels. | April 20, 2024 | 
| [Updated content on adding programs](channel-assembly-programs.md) | Added information about program rules when adding programs. | April 20, 2024 | 
| [Workflow monitor](monitor-with-workflow-monitor.md) | Analyze AWS media services and create signal maps, visualizations of the media workflow, between those services. Use the signal maps to generate monitoring alarms and notifications using CloudWatch, EventBridge, and CloudFormation. | April 11, 2024 | 
| [AlternateMedia and the As Run Log](as-run-log.md) |  Added a note on how AlternateMedia affects the As Run Log. | February 28, 2024 | 
| [Updated manifest settings](channel-assembly-creating-channels.md) | Added information about passthrough tags, depending on the chosen Ad markup type. | November 28, 2023 | 
| [SCTE-35 messages for ad breaks](ca-scte-35-messages.md) | Added information about inserted SCTE-35 tags for `Daterange` versus `Scte35 Enhanced` Ad markup types. | November 28, 2023 | 
| [Key-value pairs for the `Enhanced Scte35` Ad markup type](channel-assembly-adding-programs.md) | Added information about how MediaTailor handles submitted key-value pairs for the `Enhanced Scte35` Ad markup type. | November 28, 2023 | 
| [VOD source ad opportunities](channel-assembly-working-vod-sources.md) | MediaTailor can now automatically detect ad opportunities on VOD sources. | October 6, 2023 | 
| [New Autodetect SigV4 authentication type](channel-assembly-source-locations-access-configuration.md) | MediaTailor now supports the `AUTODETECT_SIGV4` access type. | August 18, 2023 | 
| [Updated client-side tracking content](ad-reporting-client-side.md) | Updated the client-side tracking content to include additional information. | August 12, 2023 | 
| [Setting up MediaTailor and MediaPackage workflows to use live sources](channel-assembly-working-live-sources.md) | Added information on setup, general requirements, and behavior when MediaTailor and AWS Elemental MediaPackage workflows use live sources. | May 24, 2023 | 
| [Manifest query parameters documentation](manifest-query-parameters.md) | Added a section that describes manifest query parameters. | April 26, 2023 | 
| [Overlay ads documentation](overlay-ads.md) | Added a section that describes overlay ads. | April 24, 2023 | 
| [Ad ID decoration in manifests documentation](ad-id-decoration.md) | Added a section that describes ad ID decoration in manifests. | April 24, 2023 | 
| [Added AFTER\_LIVE\_EDGE suppression mode](ad-rules.md#working-with-ad-suppression) | `AFTER_LIVE_EDGE` ad suppression mode is now available in addition to `BEFORE_LIVE_EDGE` mode. | February 21, 2023 | 
| [New As Run log](as-run-log.md) | New topic on the As Run log. | January 19, 2023 | 
| [IAM best-practices updates](setting-up.md) | Updated guide to align with the IAM best practices. For more information, see [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html). | December 27, 2022 | 
| [IAM best-practices updates](security.md) | Updated guide to align with the IAM best practices. For more information, see [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html). | December 27, 2022 | 
| [New segmentation UPID private data variables](variables-session.md) | MediaTailor now supports additional session variables `scte.segmentation_upid.private_data.{index}` that split colon-delimited private data from segmentation UPID type 12 (MPU). | December 22, 2022 | 
| [Updated quotas content](quotas.md) | Updated and reorganized quotas information. | September 13, 2022 | 
| [Added and corrected channel assembly quotas](quotas.md#channel-assembly-quotas) | Added quotas for live sources, segment delivery configurations, manifest requests, and channel transactions in the MediaTailor channel assembly service. | September 13, 2022 | 
| [Added and corrected channel assembly quotas](quotas.md#channel-assembly-quotas) | Added quotas for logging, channel, live sources, programs, source locations, and channel policies in the MediaTailor channel assembly service. | September 11, 2022 | 
| [New channel assembly alerts table](channel-assembly-alerts.md) | You can now see a table that explains channel assembly alerts. | September 1, 2022 | 
| [New Amazon CloudWatch metrics](monitoring-cloudwatch-metrics.md) | Added new CloudWatch metrics. | June 26, 2022 | 
| [Ad calls topic](vast.md#ad-calls) | Added link to prefetch support for VAST responses. | May 25, 2022 | 
| [New ADS request variables](variables-session.md) | MediaTailor now supports these additional SCTE-35 variables in ADS requests: `scte.segmentation_type_id`, `scte.avails_expected`, `scte.delivery_not_restricted_flag`, `scte.segment_num`, `scte.sub_segment_num`, `scte.segments_expected`, `scte.sub_segments_expected`, `scte.device_restrictions`, `scte.no_regional_blackout_flag`, `scte.archive_allowed_flag` and `scte.segmentation_event_id`. | April 27, 2022 | 
| [New IAM managed policy policy topic](security-iam-awsmanpol.md) | Added two new managed policies for MediaTailor. | November 24, 2021 | 
| [New `AWSElementalMediaTailorReadOnly` managed policy](security-iam-awsmanpol.md#security-iam-awsmanpol-updates) | Added a new AWS managed policy that grants permissions that allows read-only access to MediaTailor resources. | November 10, 2021 | 
| [New `AWSElementalMediaTailorFullAccess` managed policy](security-iam-awsmanpol.md#security-iam-awsmanpol-updates) | Added a new AWS managed policy that allows full access to MediaTailor resources. | November 10, 2021 | 
| [New confused deputy topic](cross-service-confused-deputy-prevention.md) | Added a topic that explains how to prevent the confused deputy problem. | November 4, 2021 | 
| [Prefetching ads topic](prefetching-ads.md) | MediaTailor can now prefetch ads for ad breaks before they occur. | October 12, 2021 | 
| [Added logging configuration settings for playback configurations](configurations-create.md#configurations-create-addl) | Use logging configuration settings to control settings related to playback configuration logs. | September 28, 2021 | 
| [SCTE-35 messages for ad breaks](ca-scte-35-messages.md) | Added information about using `segmentation_descriptor` messages together with `time_signal` messages. | September 1, 2021 | 
| [New linear playback mode](channel-assembly-creating-channels.md) | Added a new linear playback mode. | September 1, 2021 | 
| [New absolute transition type](channel-assembly-adding-programs.md) | Added support for absolute transition types, which you can use to set a wall clock start time for your program on linear channels. | September 1, 2021 | 
| [New channel assembly alerts topic](channel-assembly-alerts.md) | You can now monitor your channel assembly resources using MediaTailor alerts. When an issue or a potential issue occurs with your channel assembly resources, MediaTailor generates alerts. | July 14, 2021 | 
| [Corrected channel assembly quotas for channels egress requests](quotas.md#channel-assembly-quotas) | Corrected quotas for channels egress requests in the MediaTailor channel assembly service. | June 29, 2021 | 
| [New source location authentication type](channel-assembly-source-locations-access-configuration.md) | MediaTailor now supports Secrets Manager access token authentication. | June 16, 2021 | 
| [New Tier information](channel-assembly-creating-channels.md) | Added information about the modes and source types that each Tier supports. | June 13, 2021 | 
| [New Source type information](channel-assembly-adding-programs.md) | For Standard channels, added information about the type of source that the program plays. | June 13, 2021 | 
| [New MediaTailor live sources documentation](channel-assembly-working-live-sources.md) | A live source represents a single live stream that you add to your source location. After you create your channel, you can add live sources to your source location and associate each live source with a program. | June 13, 2021 | 
| [Support for additional UPID types](variables-session.md) | MediaTailor now supports ADS Information (0xE) and User Defined (0x1) segmentation UPID types. | April 15, 2021 | 
| [New segmentation UPID dynamic variables](variables-session.md) | There are three new dynamic variables: `scte.segmentation_upid.assetId`, `scte.segmentation_upid.cueData.key`, and `scte.segmentation_upid.cueData.value`. These variables are used in conjunction with the MPU segmentation UPID type (0xC) for podbuster workflows. | April 15, 2021 | 
| [New channel assembly service description](what-is.md) | Added information about the new channel assembly service. | March 11, 2021 | 
| [New MediaTailor channel assembly service documentation](channel-assembly.md) | Channel assembly is a new manifest-only service that allows you to create linear streaming channels using your existing video on demand (VOD) content. | March 11, 2021 | 
| [Added channel assembly quotas](quotas.md) | Added quotas for the new MediaTailor channel assembly service. | March 11, 2021 | 
| [New channel assembly terms](what-is-terms.md) | Added terms that correspond to the new channel assembly service. | March 10, 2021 | 
| [Channel assembly tagging support](tagging.md) | Added support for tagging of channel assembly resources in AWS Elemental MediaTailor. Channels, SourceLocations, and VodSources support tagging. | March 9, 2021 | 
| [New dynamic variables topic](variables-domains.md) | MediaTailor now supports dynamic domain variables. | February 25, 2021 | 
| [Added optional configuration alias settings](configurations-create.md#configurations-create-addl) | Use configuration aliases alongside domain variables to dynamically configure domains during session initialization. | February 25, 2021 | 
| [New `scte.segmentation_upid` dynamic ad variable](variables-session.md) | Added support for the `scte.segmentation_upid` session data dynamic ad variable. | December 5, 2020 | 
| [New ad marker passthrough topic](ad-marker-passthrough.md) | Ad marker passthrough is now available for HLS manifests. | October 29, 2020 | 
| [Updated configuration advanced settings](configurations-create.md#configurations-create-addl) | Ad marker passthrough is a new playback configuration advanced setting. | October 14, 2020 | 
| [New debug log mode](debug-log-mode.md) | New topic on the DEBUG log mode. | August 14, 2020 | 
| [Clarification around EXT-X-CUE-OUT duration attribute for bumpers](bumpers.md) | Updated the bumpers requirements so that for HLS the `duration` attribute is required for each `EXT-X-CUE-OUT` tag. | August 5, 2020 | 
| [Session initialization reporting mode parameter](ad-reporting-client-side.md#session-initialization-reporting-mode) | Added support for the `reportingMode` parameter in session initialization requests. You can now specify whether MediaTailor performs client-side or server-side ad tracking when initializing a session. | July 30, 2020 | 
| [New bumpers topic](bumpers.md) | Added a new bumpers topic | July 27, 2020 | 
| [Ad Suppression is available for DASH](ad-rules.md#ad-suppression) | Ad suppression is now available for DASH. Removed the "HLS-only" restriction from the ad suppression topic. | June 3, 2020 | 
| [Update console-specific names](configurations-create.md#configurations-create-addl) | Updated console-specific names to reflect a newer version of the console UI. | May 1, 2020 | 
| [New `avail.index` dynamic ad variable](variables-session.md) | Added support for the new `avail.index` session data dynamic ad variable. | March 13, 2020 | 
| [New `AdVerifications` and `Extensions` elements](ad-reporting-client-side.md) | For client-side reporting, the `AdVerifications` and `Extensions` elements are supported. | March 10, 2020 | 
| [Personalization threshold configuration](configurations-create.md#configurations-create-addl) | Added support for the personalization threshold optional configuration. | February 14, 2020 | 
| [DASH VOD manifests](manifest-dash.md) | Added support for video on demand (VOD) DASH manifests from the origin server, with multi-period manifest output. | December 23, 2019 | 
| [Console support for transcode profile name](configurations-create.md) | Added description for transcode profile name in the configuration. | December 23, 2019 | 
| [Updated limits tables](quotas.md) | Updated limits for ADS redirects and ADS timeouts. | December 18, 2019 | 
| [Document live pre-roll behaviors](ad-behavior-preroll.md) | Added *Pre-Roll Ad Insertion* section to describe how live pre-roll ads work with AWS Elemental MediaTailor. | November 26, 2019 | 
| [Support for live pre-roll ads](configurations-create.md) | Added support for inserting pre-roll ads at the beginning of a live stream. | September 11, 2019 | 
| [Analyzing ADS logs in Amazon CloudWatch Logs insights](monitor-cloudwatch-ads-logs.md) | Added information for using the AWS Elemental MediaTailor ADS logs and CloudWatch Logs Insights to analyze your MediaTailor sessions. | August 13, 2019 | 
| [New security chapter](security.md) | Added a security chapter to enhance and standardize coverage. | May 23, 2019 | 
| [DASH single-period manifests](manifest-dash.md) | Added support for single-period DASH manifests from the origin server, with multi-period manifest output. | April 4, 2019 | 
| [Support for SCTE-35 UPIDs in the ADS URL](variables-session.md) | Added support for including a unique program ID (UPID) in the ad decision server (ADS) URL. This allows the ADS to provide program-level ad targeting within a live linear stream.  | March 28, 2019 | 
| [Client-side reporting supports companion ads](ad-reporting-client-side.md) | For client-side reporting, the AWS Elemental MediaTailor tracking URL response now includes companion ad metadata.  | March 28, 2019 | 
| [HLS ad marker documentation](hls-ad-markers.md) | Added a section that describes supported HLS ad markers. | March 1, 2019 | 
| [Tagging support](tagging.md) | Added support for tagging of configuration resources in AWS Elemental MediaTailor. Tagging allows you to identify and organize your AWS resources and control access to them and to track your AWS costs. | February 14, 2019 | 
| [Added AWS CloudTrail logging information](logging-using-cloudtrail.md) | Added topic about using CloudTrail to log actions in the AWS Elemental MediaTailor API. | February 11, 2019 | 
| [Added section on playback errors](playback-errors.md) | Added information about the errors that might be returned by MediaTailor during playback, in response to requests from a player or a content delivery network (CDN). | February 4, 2019 | 
| [DASH base64-encoded binary](manifest-dash.md) | Added support for providing splicing information in manifests in base64-encoded binary, inside `<scte35:Signal>` `<scte35:Binary>` markers. | January 4, 2019 | 
| [DASH time signal](manifest-dash.md) | Added support for providing splicing information in manifests inside `<scte35:TimeSignal>` markers. | December 5, 2018 | 
| [DASH location support](dash-location-feature.md) | Added support for the MPEG-DASH `<Location>` tag. | December 4, 2018 | 
| [DASH support](manifest-dash.md) | Added support for MPEG-DASH manifests. | November 14, 2018 | 
| [Updated limits tables](quotas.md) | Updated limits for configurations and manifest size. | October 13, 2018 | 
| [New and updated metrics](monitoring-cloudwatch-metrics.md) | Added metrics for ad decision server (ADS) and origin timeouts, and updated the ADS and origin error definitions to include timed-out responses.  | October 13, 2018 | 
| [Better documentation coverage for server-side and client-side ad insertion use cases](variables.md) | Expanded description and examples to cover the use of dynamic ad variables for server-side ad insertion and for client-side ad insertion.  | October 1, 2018 | 
| [New regions](what-is.md#regions-endpoints) | Added support for the PDX and FRA Regions. | July 18, 2018 | 
| [VAST/VPAID](vast.md) | Added information about VAST and VPAID. | March 16, 2018 | 
| [CloudWatch](monitoring.md) | Added information about available CloudWatch metrics, namespaces, and dimensions.  | March 16, 2018 | 
| [New regions](what-is.md#regions-endpoints) | Added support for the Asia Pacific (Singapore), Asia Pacific (Sydney), and Asia Pacific (Tokyo) Regions. | February 8, 2018 | 
| [IAM policy information](setting-up.md) | Added IAM policy information specific to AWS Elemental MediaTailor. Added instructions for creating non-admin roles with limited permissions.  | January 3, 2018 | 
| [First release](what-is.md) | First release of this documentation. | November 27, 2017 | 

**Note**  
The AWS Media Services are not designed or intended for use with applications or in situations requiring fail‐safe performance, such as life safety operations, navigation or communication systems, air traffic control, or life support machines in which the unavailability, interruption or failure of the services could lead to death, personal injury, property damage or environmental damage.