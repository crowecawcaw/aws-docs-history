

# Mapping the ServiceNow fields

**Who:** Storefront Admin

The **Field Mapping** step decides where in ServiceNow a request lands. It sets one catalog and one catalog item. It also sets the catalog item variable that each ticket field is written to.

## Choose where requests land
<a name="connector-servicenow-choose-requests-land"></a>

Under **Field Mapping**:

1. **Object Type**, choose *Request (with PO)*.

1. **Catalog**, open the list and choose your catalog (for example, *Service Catalog*). The list shows the catalogs that the connector's ServiceNow user can see. This example shows these catalogs: *Admin Home*, *Technical Catalog*, *Service Catalog*).

1. **Catalog Item**, open the list and choose the catalog item that requests are raised against (for example, *AWS Marketplace Private Offer*). The list is read from your instance's own catalog items.

   The item's **Sys ID** appears under the field. You choose the catalog item by name, so you don't need to find a sys\_id in a ServiceNow URL.

## Map the ticket fields
<a name="connector-servicenow-map-ticket-fields"></a>

The info box reads: *Map each AWS Marketplace Storefront field to its corresponding ServiceNow variable name. All fields must be mapped.*

1. In **Field Mappings (JSON)**, enter the matching variable name on your ServiceNow catalog item for each key. The keys start with empty values (`""`). In this example, every variable has the same name as its key.

1. Choose **Save**. The **Field Mapping** step shows **Status** *Successful*.

Every field listed in the mapping must be mapped. You map them once, and every ticket uses them.

**Note**  
The **Approval callback** field on the ticket isn't part of this mapping. The business rule fills it. For more information about approval in ServiceNow, see [Approving the request in ServiceNow](connector-servicenow-approve-servicenow.md).


| \# | Storefront field (key) | ServiceNow variable (example) | 
| --- | --- | --- | 
| 1 | product\_id | product\_id | 
| 2 | order\_id | order\_id | 
| 3 | aws\_account\_id | aws\_account\_id | 
| 4 | storefront | storefront | 
| 5 | purchase\_price\_tcv | purchase\_price\_tcv | 
| 6 | private\_offer\_id | private\_offer\_id | 
| 7 | short\_description | short\_description | 
| 8 | request\_date | request\_date | 
| 9 | product\_title | product\_title | 
| 10 | requested\_by | requested\_by | 
| 11 | status | status | 
| 12 | special\_instructions | special\_instructions | 
| 13 | long\_description | long\_description | 
| 14 | contract\_start\_date | contract\_start\_date | 
| 15 | contract\_end\_date | contract\_end\_date | 
| 16 | contract\_duration | contract\_duration | 
| 17 | agreement\_id | agreement\_id | 
| 18 | acceptance\_status | acceptance\_status | 
| 19 | acceptance\_timestamp | acceptance\_timestamp | 
| 20 | eula\_reference | eula\_reference | 
| 21 | acceptance\_url | acceptance\_url | 
| 22 | offer\_creation\_date | offer\_creation\_date | 
| 23 | offer\_expiration\_date | offer\_expiration\_date | 