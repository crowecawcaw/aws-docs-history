

# Handling errors and lost deals

To show how the HubSpot connector handles errors and lost deals, this example uses a second deal that shares the same company and contacts.

## Fix a validation error
<a name="connector-hubspot-fix-validation-error"></a>

1. On the deal record, use the property search box to clear a required field. For example, empty the **Deal Description** (the customer business problem).

1. With **ACE Solutions** selected, set **ACE Submission Status = Submit**.

1. The connector writes the validation error onto the deal: **ACE Error** shows the error, for example a message that starts with *400: REQUIRED\_FIELD\_MISSING*, and **ACE Submission Status** shows *Error*.

1. Restore the field, then set **ACE Submission Status = Submit** again on the same deal. (If it was a draft that failed, choose **Create draft** instead.)

1. The submission succeeds: **ACE Referral ID** shows the new opportunity ID, **ACE Submission Status** shows *Submitted*, and **ACE Error** is cleared.

## Close a deal as lost
<a name="connector-hubspot-close-deal-as-lost"></a>

1. Approve the opportunity (in a sandbox, with the sandbox control). **ACE Submission Status** shows *Synced*.

1. Using the property search box, set **ACE Closed Lost Reason** first (for example, *Price*).

1. Change the **Deal Stage** list in the deal's summary to **Closed Lost**. The next scheduled sync sends the stage and its reason together. In **Co-Selling**, the opportunity shows Stage *Closed Lost*.

1. Edits after closing are **not** sent. For example, if you change **Next step**, Co-Selling keeps the earlier value, and the Activity Log records **auto sync skipped**. Choose **\+** to see the reason (for example, `locked: Approved`).