

# Keeping opportunities in sync

A scheduled sync job sends changes to **auto-synced** deal fields to the **same** AWS opportunity. (In this example, the job runs every 2 minutes.)

## While under review
<a name="connector-hubspot-while-under-review"></a>

While **ACE Submission Status** on the deal shows *Submitted*, AWS review rules prevent automatic edits. If you change an auto-synced field (for example, **Next step**), the Activity Log records **auto sync skipped**. Choose **\+** on the entry to see the reason: `locked: Submitted`.

## Approve the opportunity
<a name="connector-hubspot-approve-opportunity"></a>
+ **Production:** AWS reviews the submitted opportunity. When it's accepted, **ACE Submission Status** on the deal changes to *Synced* (and **ACE Review Status**, if you mapped it, shows *Approved*).
+ **Sandbox:** approve the opportunity with the documented **AWS Partner Central sandbox control**. This is a sandbox approval, not a live AWS review. **ACE Submission Status** on the deal changes to *Synced*.

## Edit after approval
<a name="connector-hubspot-edit-after-approval"></a>

On the deal record, use the property search box to change auto-synced fields. For example, set **Amount** to a new value, for example *3500*, move the **Close date** (for example, to *12/22/2026*), and update **Next step**.

The scheduled sync updates the existing opportunity. In **Co-Selling**, search for the opportunity ID: the row shows Status *Approved* and the new amount (*USD $3,500*). In the Activity Log, choose **\+** on the **auto synced** entry to see the fields it sent (for example, Next Steps, Target Close Date, and Expected Spend Amount).

## Move through the sales stages
<a name="connector-hubspot-move-through-sales-stages"></a>

Change the stage from the **Deal Stage** list in the deal's summary. Each change is sent by the scheduled sync and maps to its AWS Partner Customer Engagement (ACE) stage (see *Stage values mapping* in [Fields by section](connector-hubspot-map-fields-complete-reference.md#connector-hubspot-fields-section-by-section)). Confirm each stage in **Co-Selling** by searching for the opportunity ID: for example, *Decision Maker Bought-In* → **Business Validation**. Before moving the deal to **Closed Won** (*Launched*), set the **Close date** for the completed sale.