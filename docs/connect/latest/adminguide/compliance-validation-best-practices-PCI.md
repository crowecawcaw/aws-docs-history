

# Best practices for PCI compliance in Connect Customer

Following this list of best practices can help you ensure your Connect Customer contact center is PCI-compliant. 
+ Conduct compliance eligibility audits for all services used in your contact center, as well as any third party integration points.
+ Payment card information (PCI) should be collected using encrypted DTMF. You can also use Amazon Lex V2 to gather PCI information using speech input. Amazon Lex is [PCI compliant](https://docs.aws.amazon.com/lexv2/latest/dg/compliance.html).
+ If PCI is captured in call recordings, the PCI data must be scrubbed from the recording and obfuscated from any logs or transcriptions. We recommend working with an Amazon Solution Architect if you need help doing this. 
+ Use encryption in transit and at rest for any downstream integration points.
+ Enable multi-factor authentication (MFA) for any access to PCI as Connect Customer is a public endpoint.
+ AWS Key Management Service (KMS) encrypts Amazon S3 contents at the object level, which covers recordings, logs, and saved reports by default for Amazon S3. Make sure encryption in transit and at rest rules apply downstream or to third party apps. 
+ Use encryption in the **Store customer input** block for sensitive DTMF information.
+ Use your own KMS key when ingesting data in Connect Customer Customer Profile domains.
+ For more information, see [ https://www.pcisecuritystandards.org](https://www.pcisecuritystandards.org). 

## Use a layered approach to protect payment card data
<a name="pci-layered-approach"></a>

No single setting removes payment card data from every place it can be stored in your contact center. Consider combining the following layers. Each layer reduces the impact if another layer misses something.

**Prevent card data from being recorded**
+ Collect card data with encrypted DTMF input in the [Store customer input](store-customer-input.md) block, or with an Amazon Lex V2 bot, instead of having customers read card numbers to an agent.
+ If an agent needs to be on the call while the customer provides card data, consider suspending recording for that portion of the contact. For more information about recordings, see [When, what, and where for contact recordings](about-recording-behavior.md). You can do this in your flow with the [Flow block in Connect Customer: Set recording and analytics behavior](set-recording-behavior.md) block, or programmatically with the [SuspendContactRecording](https://docs.aws.amazon.com/connect/latest/APIReference/API_SuspendContactRecording.html) and [ResumeContactRecording](https://docs.aws.amazon.com/connect/latest/APIReference/API_ResumeContactRecording.html) APIs. Automating suspension reduces reliance on agents remembering to pause recording manually.
+ If you use agent screen recording, consider how payment card data appears on the agent screen during payment collection. When you suspend and resume recording, screen recording is also paused if it's enabled in your flow configuration.

**Detect and redact card data that is captured**
+ Enable [sensitive data redaction](sensitive-data-redaction.md) in conversational analytics so card data spoken during a recorded portion of the contact is redacted from transcripts and redacted audio. Redaction is based on machine learning and might not catch every instance.
+ Redaction applies to the analyzed files stored under `Analysis/Voice/`. It does not change the original call recording stored under `CallRecordings/`.
+ To apply recording and redaction settings consistently across many flows, consider configuring them in a flow module that each flow invokes, rather than configuring each flow separately.

**Restrict access to unredacted data**
+ Use security profiles to limit which users can listen to or download recordings, and to grant access to redacted recordings only where possible. For more information, see [Best practices for Connect Customer and Contact Control Panel (CCP) security profiles](security-profile-best-practices.md) and [Assign permissions](assign-permissions-to-review-recordings.md).
+ Use Amazon S3 bucket policies, AWS Key Management Service key policies, and IAM policies to limit access to the `CallRecordings/` prefix and to original (unredacted) analysis files.
+ Use Amazon S3 Lifecycle rules to set retention for original recordings and analysis files that aligns with your data retention requirements.
+ Use AWS CloudTrail and Amazon S3 server access logging to monitor access to recording storage.

Work with your Qualified Security Assessor (QSA) to determine which controls apply to your environment.