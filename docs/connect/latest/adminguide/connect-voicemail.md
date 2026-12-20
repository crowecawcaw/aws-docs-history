

# Set up voicemail in Connect Customer

Amazon Connect Customer is a cloud contact center that helps businesses improve customer service. The platform offers voice, chat, and email channels. When a caller dials your contact center, an agent is not always available to answer. Voicemail lets callers leave a recorded message when your contact center cannot connect them to an agent. This can happen after hours, when no agent is available, or when a caller chooses voicemail from an interactive voice response (IVR) menu.

Connect Customer delivers each voicemail to an agent as a voicemail task. Agents handle voicemails the way they handle their other work.

You control both the caller experience and the agent experience for voicemail. For the caller, you choose the greeting that plays before recording begins. For the agent, you decide how each voicemail arrives and what it contains.

You can also send alerts by email, SMS, or WhatsApp when a voicemail arrives. With conversational analytics enabled, each voicemail carries a transcript, with optional personally identifiable information (PII) redaction, and sentiment analysis.

Supervisors can open a voicemail's contact details, including the recording, transcript, and analysis, from Contact Search.

The following topics describe how to set up and use voicemail in your Connect Customer instance.

**Voicemail and IVR recording**  <a name="voicemail-ivr-recording"></a>
When IVR recording is enabled for a contact flow that includes voicemail, the IVR recording captures the caller's voicemail audio by default. This voicemail may contain sensitive or personally identifiable information. To exclude voicemail audio from the IVR recording, do one of the following:  
Add a [Set recording, analytics, and processing behavior](set-recording-analytics-processing-behavior.md) block that turns off recording immediately before the [Transfer to voicemail](transfer-to-voicemail.md) block, and another that turns it back on immediately after it.
Call the [SuspendContactRecording](https://docs.aws.amazon.com/connect/latest/APIReference/API_SuspendContactRecording.html) API before the voicemail step and the [ResumeContactRecording](https://docs.aws.amazon.com/connect/latest/APIReference/API_ResumeContactRecording.html) API after it.
To further protect sensitive information, align user permissions for IVR recordings and voicemail so that agents restricted to redacted data aren't exposed to PII.

**Topics**
+ [Set up voicemail for your Connect Customer instance](voicemail-set-up.md)
+ [Handle voicemail tasks](voicemail-agent.md)
+ [Review voicemail activity](voicemail-supervisor.md)