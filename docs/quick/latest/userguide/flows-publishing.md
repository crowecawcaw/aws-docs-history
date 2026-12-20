

# Publishing a flow

A flow has a draft version and a published version. The version list next to the flow's name shows both.
+ **Draft** is what you edit and test. It shows the last-saved time, and your changes don't affect the published version until you publish.
+ **Published** is what users install and run, and what routines run. The flow page marks the published version as live, along with the name of the person who published it.

On the Flows tab, a flow you own shows a Draft label until you first publish it. Afterward, an indicator next to the flow's name shows when it has unpublished changes. Only an owner can publish a flow, and every dependency it uses, including skills, agents, and flows, must be published too. When a flow has several owners, each has their own draft. Publishing updates the published version for everyone and doesn't change other owners' drafts.

**Note**  
You must publish a flow before you can share it or run it on a routine.

**Publishing clears your draft**  
Before you publish, test the flow and choose **Export** to keep a copy of the flow's definition. Publishing clears your draft and its version history, and you can't restore an earlier published version.

<a name="flows-publish"></a>

**To publish a flow**

1. Open the flow that you want to publish.

1. Choose **Publish**.

1. (Optional) Enter a release note that describes what changed. The note appears on the flow's Overview tab.

1. Choose **Confirm**.

Publishing replaces what's live. Everyone who installed the flow moves to the update automatically, and so do routines. To discard unpublished changes, choose **Delete draft** on the flow's menu. After publishing, you see only the published version. To start a new draft from it, choose **Copy to draft**. An exported flow is a reference copy that you can't re-import in the console.

**Note**  
If the flow is already shared and your administrator requires approval, choosing **Publish** sends a request to publish instead of publishing. The first time you publish a flow that has never been shared doesn't need approval. For more information, see [Approval requirements](flows-sharing.md#flows-sharing-approval).

You can also create and publish flows with the API, which publishes without approval. For more information, see [Managing flows with the API](flows-api.md).