

# Document history for the AWS Payment Cryptography User Guide

The following table describes the documentation releases for AWS Payment Cryptography.

| Change | Description | Date | 
| --- |--- |--- |
| [New Feature - ZKA](doc-history.md) | Support for DK (ZKA) keys and ZKA session key derivation for data encryption, MAC, and PIN translation operations.  | December 17, 2026 | 
| [New Feature - Stored PIN block verification](doc-history.md) | You can now use `VerifyPinData` to validate a cardholder-provided PIN against a previously stored encrypted PIN block.  | December 17, 2026 | 
| [Asymmetric key support for Multi-Region key replication](doc-history.md) | Multi-Region key replication now supports asymmetric Payment Cryptography keys such as RSA and ECC, in addition to symmetric keys.  | July 27, 2026 | 
| [New Feature - AS2805](doc-history.md) | Support for algorithms and flows to support AS2805 regional support  | December 17, 2025 | 
| [New Feature - Multi-Region key replication](doc-history.md) | With Multi-Region key replication, you can replicate your AWS Payment Cryptography keys to multiple AWS Regions.  | September 10, 2025 | 
| [New Feature - ECDH](doc-history.md) | With this release, ECDH can be used to establish a shared KEK for further key exchange.  | March 30, 2025 | 
| [New Key Exchange Guidance](doc-history.md) | New guidance provided for key exchanges. Information on common JCB commands also added.  | January 31, 2025 | 
| [New region launch](doc-history.md) | Added endpoints for new region launch in Europe (Frankfurt), Europe (Ireland), Asia Pacific (Singapore) and Asia Pacific (Tokyo)  | July 31, 2024 | 
| [CloudTrail for Data Plane and Dynamic Keys](doc-history.md) | Added information about utilizing CloudTrail for data plane (cryptographic) operations including examples. Also added information about utilizing Dynamic Keys for certain functions to better support one-time or limited use keys that should not be imported into AWS Payment Cryptography  | July 10, 2024 | 
| [Updated Examples](doc-history.md) | Added new examples for card issuing | July 1, 2024 | 
| [Feature release](doc-history.md) | Adding information on VPC endpoints(PrivateLink) and iCVV examples. | May 30, 2024 | 
| [Feature release](doc-history.md) | Information added on new features around key import/export using RSA and exporting DUKPT IPEK/IK keys. | January 15, 2024 | 
| [Initial release](doc-history.md) | Initial release of the AWS Payment Cryptography User Guide | June 8, 2023 | 