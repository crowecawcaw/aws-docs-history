

This guide provides documentation for Wickr Enterprise. If you're using AWS Wickr, see [AWS Wickr Administration Guide](https://docs.aws.amazon.com/wickr/latest/adminguide/what-is-wickr.html).

# Bots 6.76 release

The following release notes include information for bots release 6.76. For information on the release timeline, see [Change log for Bots 6.76](#bots-release-notes-6.76-change-log).

**Platform versions**


| Component | Version | 
| --- | --- | 
| Bots | 6.76.0 | 

Bots 6.76 includes the following changes, enhancements, and resolved issues:
+ Underlying client SDK update (v6.66 to v6.76)
+ Runtime update to Qt 6.11.1
+ New message status APIs for tracking delivery and recalling sent messages
+ Password change support in the console
+ Optional bot metrics export to Amazon CloudWatch or Amazon Simple Notification Service
+ Faster user directory loading on large networks
+ Compliance bot: durable file download queue that retries failed downloads and keeps pending ones across a shutdown
+ Security updates and vulnerability fixes
+ Bug fixes for file downloads, crashes after sending, and bot device limits

## Change log for Bots 6.76
<a name="bots-release-notes-6.76-change-log"></a>


| Change | Description | Date | 
| --- | --- | --- | 
| Initial release | Initial release of November update | November 24, 2026 | 