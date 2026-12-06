

# Troubleshooting the HubSpot connector

The following table lists common problems with the HubSpot connector and how to fix them.


| Issue | Fix | 
| --- | --- | 
| Properties not appearing in HubSpot | Confirm you chose Save and apply (not only Save draft) and that the row's source is New field (badge Will be created). In HubSpot, search ACE in Settings → Properties. | 
| Deal not appearing after submission | Set ACE Submission Status = Submit (or Create draft to save a draft first). | 
| Sync stuck | Check the connection/API key; re-sync. | 
| ACE Error populated | Read the message (usually a missing or invalid field), correct it, and set ACE Submission Status = Submit again. | 
| Edits not syncing | The opportunity might be review-locked (Submitted) or in a terminal state (Closed Lost/Launched). Confirm the field has Auto-sync on. | 
| Duplicate deals | Pre-populate ace\_referral\_id on existing deals. | 
| State or region rejected | US states only today; Canadian provinces aren't supported yet. | 
| Solutions list empty | Register a solution in AWS Partner Central, or map Other solution description instead. | 