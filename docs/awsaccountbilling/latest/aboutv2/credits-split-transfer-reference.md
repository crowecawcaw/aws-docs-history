

# Split and transfer permissions and quotas

## Who can split and transfer credits
<a name="credits-split-transfer-who"></a>


| Action | Management (payer) account | Member (linked) account | 
| --- | --- | --- | 
| Split | Any credit in the organization | Only credits it owns | 
| Transfer | Any credit, to any account in the organization | Not available | 

The following IAM actions control access to these actions:
+ `billing:SplitCredit` – Allows splitting a credit.
+ `billing:TransferCredit` – Allows transferring a credit.

For the full list of actions, see [Actions, resources, and condition keys for AWS Billing](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsbilling.html) in the *Service Authorization Reference*.

## Split quotas
<a name="credits-split-quotas"></a>


| Item | Limit | 
| --- | --- | 
| Splits per credit family, including splits of split credits | 100. After 100 splits, no credit in the family can be split again. | 
| Minimum amount of each new credit | $100 | 
| Total of the new credits | Must equal the remaining balance of the credit that you split | 