

This guide provides documentation for Wickr Enterprise. If you're using AWS Wickr, see [AWS Wickr Administration Guide](https://docs.aws.amazon.com/wickr/latest/adminguide/what-is-wickr.html).

# Infrastructure 6.78 release

The following release notes include information for infrastructure release 6.78. For more information about the release timeline, see [Change log](#infra-release-notes-6.78-change-log).

The following table lists the platform version for this release:


| Platform | Version | 
| --- | --- | 
| Infrastructure | 6.78<br />Replicated KOTS (3031) | 

This release includes the following changes, enhancements, and resolved issues:
+ **Legacy component removal** — Removed the legacy Redis and MinIO components. Release 6.74 replaced them with Valkey and SeaweedFS. Preflight checks now block the upgrade if a deployment that uses internal S3 storage has not yet removed its legacy MinIO storage.
+ **Embedded cluster** — Updated to Kubernetes 1.34.
+ **Security updates** — Updated ingress-nginx to version 1.15.16 to address security vulnerabilities.
+ **Third-party component updates** — Updated RabbitMQ to 4.2.9, Valkey to 8.1.11, OpenSearch to 2.19.7, and SeaweedFS to 4.53.
+ Resolved an issue where file uploads could fail after the internal storage service restarted.
+ General enhancements and bug fixes.

**Required update**: You must upgrade to release 6.74 and complete the automatic storage migration before you upgrade to 6.78. If your deployment uses internal S3 storage, verify that file uploads and downloads work correctly, and then remove the legacy MinIO storage by selecting **Remove Legacy Storage (MinIO)** in the Admin Console before you upgrade. Release 6.78 can't be skipped during upgrades.

## Change log
<a name="infra-release-notes-6.78-change-log"></a>

The following table describes changes to the 6.78 release and its release notes:


| Change | Description | Date | 
| --- | --- | --- | 
| Infrastructure update | Initial release of December release notes | December 1, 2026 | 