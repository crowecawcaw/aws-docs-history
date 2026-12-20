

# Move from the CTI Adapter for Salesforce

This topic lists where each feature of the CTI Adapter for Salesforce is in the agent workspace. Accounts, cases, and Salesforce automation stay in Salesforce.

Move agents queue by queue, as in [Roll out in waves](real-time-data-integration-test.md#real-time-data-integration-waves).

## CTI Adapter features in the agent workspace
<a name="real-time-data-integration-feature-map"></a>

The following table shows where each feature of the [Connect Customer CTI Adapter for Salesforce](salesforce-integration.md) is available in the agent workspace.


**Where each CTI Adapter feature is in the agent workspace**  

| CTI Adapter feature | In the agent workspace | 
| --- | --- | 
| Softphone and call controls | Built into the agent workspace. | 
| Click to dial | Agents dial from the agent workspace. | 
| Screen pop | A step-by-step guide that shows the customer's Salesforce account and recent cases. The guide's Find the record module finds the record from contact attributes your inbound flow sets: `accountId` (an Account ID or account number), then `caseId` (a Case ID or case number), then `contactEmail`, then `customerPhone`, which your inbound flow can set to the caller's number. On a call, the agent can choose **Search for the caller's number**, and the `FindRecordModuleArn` parameter can name your own module that finds the record another way. | 
| CTI Flows | Connect Customer flows, triggered by contact events, that call Salesforce with the External Tool block. | 
| CTI Actions | Buttons and forms in step-by-step guides during a contact. | 
| Wrap-up notes | A guide during after contact work. The Connect Customer default guide for after contact work saves the disposition and notes as contact attributes; see [Enable smart default guides for after contact work](enable-smart-default-guides-acw.md). With **Wrap-up flow and form** set to `Enabled`, the stack's wrap-up flow saves the disposition code and notes as the `wrapUpReason` and `wrapUpNotes` contact attributes. The account and case guide's **Update case** form, in the case view, writes a case comment through the case's Comments field with `updateCase`. To post to Chatter, call `runStandardAction` with `chatterPost`. To log a Task, call `createRecord` with `objectName` set to `Task`, or run an autolaunched flow with `runFlow`. | 
| Salesforce automation that the CTI Adapter starts | CTI Flows and CTI Actions run in the agent's Salesforce console, so they don't run for agents in the agent workspace. Start that automation from a Connect Customer flow or a step-by-step guide that calls Salesforce with the External Tool block, as the CTI Flows and CTI Actions rows describe. For automation Salesforce runs when the guide writes a record, see Automation on the guide's writes in [Update records and run automation in your system](real-time-data-integration-automation.md). | 
| AWS Lambda functions that act on Salesforce objects | They are part of your own integration layer, and keep working. | 
| Syncing contact records, analytics, and transcripts into Salesforce | The guide reads and writes Salesforce records during the contact. To add contact details to Salesforce, such as a Task or a case comment, add a call to the guide or the wrap-up; see [Update records and run automation in your system](real-time-data-integration-automation.md). | 