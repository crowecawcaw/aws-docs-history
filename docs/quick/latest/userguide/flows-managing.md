

# Managing flows

**Customize** > **Flows** lists the flows you own and the flows you installed. You can search by name or description, and choose a flow to open its page. You can own up to 100 flows, and an AWS account can have up to 10,000 flows. Flows that are shared with you but that you haven't installed appear on the Browse all page, not here. For more information, see [Browsing and installing a flow](flows-browsing-installing.md).

## The flow page
<a name="flows-managing-page"></a>

A flow's page shows its name, owners, and when it was last published. It has the following tabs:
+ **Overview** shows what the flow does, the latest release note, and a read-only flowchart of its steps.
+ **Activity** shows the flow's runs, with runs that need your input shown first. For more information, see [Monitoring runs](flows-running-monitoring.md#flows-monitoring-runs).
+ **Routines** shows the routines that run the flow. For more information, see [Running a flow on a routine](flows-running-monitoring.md#flows-run-on-routine).
+ **Capabilities** shows everything the flow uses, such as agents, skills, connectors, flows, spaces, datasets, and dashboards. A count shows how many need action. Turn on **Needs action** to see only those, and then install or connect what's missing.

## Available flow actions
<a name="flows-managing-actions"></a>

To act on a flow, use the buttons on its page or open its menu on the Flows tab. The available actions depend on your role for the flow and whether it has a draft or a published version.

The following table describes the actions you can take on a flow.


| Action | Description | 
| --- | --- | 
| Open | Open the flow's page. | 
| Run | Start a run of the published version, or your draft (owners only). | 
| Edit | Change the flow in chat or on the flowchart. Changes save to the draft. Owner only. | 
| Duplicate | Copy the flow as the start of a new flow you own. Available to viewers and owners. The copy doesn't stay in sync with the original and counts toward your 100-flow limit. A copy of a shared flow runs with your own connectors and access. | 
| Publish | Make the draft the published version. Available when there are unpublished changes. Owner only. If approval is required, choosing Publish sends a request to publish instead. For more information, see [Approval requirements](flows-sharing.md#flows-sharing-approval). | 
| Copy to draft | Replace your draft with a copy of the latest published version. Owner only. Any unpublished changes in your draft are lost. | 
| Delete draft | Discard unpublished changes and keep the published version. Owner only. | 
| Manage routines | Open the flow's routines in Mission Control. The Routines tab on the flow's page reaches the same routines. | 
| Add to favorites | Pin the flow under the Favorites filter. | 
| Copy link | Copy a link to the flow. Available after you publish. | 
| Share | Share the flow with users or groups, or your entire account. Available after you publish. Owner only. Administrators can also share on behalf of owners; see [Administrator controls](flows-admin-controls.md). | 
| Export | Download a copy of the flow's definition as a JSON file for reference. | 
| Uninstall | Remove a flow someone shared with you. The original stays available to others. | 
| Delete | Delete a flow you own. Owner only. | 