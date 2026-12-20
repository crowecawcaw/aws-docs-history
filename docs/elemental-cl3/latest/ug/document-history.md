

# Document History for AWS Elemental Conductor Live

The following table describes important changes to this documentation. 
+ **API version:** 3.22.0 and later
+ **Release notes: **[ current Release Notes](https://docs.aws.amazon.com/elemental-live/)

The following table describes the documentation for this release of AWS Elemental Conductor Live. For notification about updates to this documentation, you can subscribe to an RSS feed.

| Change | Description | Date | 
| --- |--- |--- |
| [Noise reducer filters](creating-a-profile-from-scratch.md#crud-profile-create-design) | In Conductor Live version 3.28.3 and later, you can use the **Perceptual** filter or the **Auto** filter for the noise reducer in a profile, to improve video quality. | December 17, 2026 | 
| [Section on planning resiliency](cl3-resiliency.md) | The guide now includes information about planning for resiliency in a cluster. The information node redundancy for AWS Elemental Conductor Live, AWS Elemental Liveand AWS Elemental Statmux nodes, and resiliency features available in AWS Elemental Statmux. | April 12, 2022 | 
| [Section on designing a cluster](container-cluster-design.md) | The guide now includes information about designing a AWS Elemental Conductor Live cluster so that it contains sufficient nodes to handle your encoding and statmuxing requirements.  | April 12, 2022 | 
| [Passing through programs](mpts-passthrough-program.md) | The guide now includes information about including third-party programs in an Elemental Statmux MPTS. This program passthrough feature was introduced in version AWS Elemental Statmux 2.23.4 (Conductor Live version 3.23.4). | April 12, 2022 | 
| [Passing through custom streams](mpts-passthrough-high-pids.md) | The guide now includes information about including custom streams in an Elemental Statmux MPTS. This stream passthrough feature was introduced in version AWS Elemental Statmux 2.22.1 (Conductor Live version 3.22.1). | April 12, 2022 | 
| [Passing through custom SI/PSI tables](mpts-passthrough-PSI-pids.md) | The guide now includes information about passing through SI/PSI tables for inclusion in an Elemental Statmux MPTS. These tables are tables that have been created outside of AWS Elemental Statmux. | April 12, 2022 | 
| [Designing an MPTS workflow](container-design-mpts-workflow.md) | This section has been revised to better describe the features available in the relaunch of AWS Elemental Statmux.  | April 12, 2022 | 
| [Major revision to the guide](what-is.md) | We have made a major revision to the guide to bring it up to date with the latest features, particularly with the new launch of AWS Elemental Statmux. | April 11, 2022 | 
| [Cross-version release of the guide](what-is.md) | This guide has been modified so that it isn't for a specific version of Elemental Live. The configuration procedure doesn't change from version to version.  | November 11, 2021 | 
| [Cross-version release of the guide](about-cl3.md) | This guide has been modified so that it isn't for a specific version of Elemental Live. The configuration procedure doesn't change from version to version.  | November 11, 2021 | 
| [New section on rules and limits](cl3-rules-limits.md) | The guide now includes a section that summarizes the rules and limits that apply to AWS Elemental Conductor Live. More information will be added to this section in the future. | September 28, 2021 | 
| [Version 3.22 release](what-is.md) | First release of the 3.22 software version. | February 6, 2021 | 
| [Version 3.22 release](about-cl3.md) | First release of the 3.22 software version. | February 6, 2021 | 



**Note**  
AWS Elemental Conductor Live is not designed or intended for use with applications or in situations requiring fail-safe performance, such as life safety operations, navigation or communication systems, air traffic control, or life support machines in which the unavailability, interruption or failure of the services could lead to death, personal injury, property damage or environmental damage. 
A component of Conductor Live is licensed under the AVC patent portfolio license for the personal and non-commercial use of a consumer to (i) encode video in compliance with the AVC standard ("AVC video") and/or (ii) decode AVC video that was encoded by a consumer engaged in a personal and non-commercial activity and/or was obtained from a video provider licensed to provide AVC video. No license is granted or shall be implied for any other use. A component of Conductor Live is licensed under the mpeg-4 patent portfolio license for the personal and non-commercial use of a consumer for (i) encoding video in compliance with the mpeg-4 visual standard (“mpeg-4 video”) and/or (ii) decoding mpeg-4 video that was encoded by a consumer engaged in a personal and non-commercial activity and/or was obtained from a video provider licensed to provide AVC video. No license is granted or shall be implied for any other use. Additional information may be obtained from MPEG-LA, LLC. See [http://www.mpegla.com](http://www.mpegla.com).
Conductor Live may contain Dolby Digital and Dolby Digital Plus, which are protected under international and U.S. copyright laws as unpublished works. Dolby Digital and Dolby Digital Plus are confidential and proprietary to Dolby Laboratories. Their reproduction or disclosure, in whole or in part, or the production of derivative works therefrom without the express permission of Dolby Laboratories is prohibited. © Copyright 2003-2015 Dolby Laboratories. All rights reserved.