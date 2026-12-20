

# Credit details fields and statuses

To open the credit details page, see [View your credit balance and credit details](credits-view-balance.md).


| Field | Description | 
| --- | --- | 
| Credit ID | The unique identifier for the credit. | 
| Credit type | The type of credit, for example Promotion. | 
| Status | The current status of the credit. For the possible values, see the following table. | 
| Amount remaining | The remaining balance of the credit as of the last billing cycle. | 
| Estimated amount remaining | The estimated remaining balance of the credit for the current month, updated daily. | 
| Duration | The period when the credit can be applied, from the date it takes effect to the date it expires. | 
| Applicable products | The AWS services that the credit can be applied to. | 
| Account ID | The AWS account that owns the credit. | 


| Status | Meaning | Can AWS apply the credit? | 
| --- | --- | --- | 
| Active | The credit is set to be consumed and will be applied to eligible charges. | Yes | 
| Paused | The credit is turned off but can be turned back on to be consumed. To switch a credit between Active and Paused, use the status toggle on the credit details page. | No, until you resume it | 
| Exhausted | The credit has a zero balance remaining and has been fully consumed. | No | 
| Expired | The credit has passed its expiration date, or it was split into new credits and its remaining balance is $0. For more information about splitting credits, see [Splitting and transferring AWS credits](credits-split-transfer.md). | No | 