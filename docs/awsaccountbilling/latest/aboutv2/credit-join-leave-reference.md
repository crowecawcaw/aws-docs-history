

# Credit application when accounts join or leave an organization

These rules apply when credit sharing is turned on. The billing cycle begins on the first day of each month. The start of the month begins one second after 00:00 UTC\+0.


| Situation | Where AWS applies the credits | 
| --- | --- | 
| An individual account joins an organization during the month. | AWS applies the individual's credits to their individual bill for usage up to the day that the account joined. The credits don't cover usage from the join day to the end of that month. Starting the next month, AWS applies them to the organization. | 
| An account is owned by an organization at the start of the month and leaves in the same month. | AWS applies credits redeemed by the payer account or by any linked account to the organization's bill for that whole month. For example, if an account leaves an organization on August 1, AWS still applies the August credits that the account redeemed to the organization's bill, because the account belonged to the organization during that calendar month. | 
| An individual leaves an organization during the month. | AWS begins applying credits to the individual's account on the first day of the following month. | 
| An account joins an organization at any point in the month. | Credits are shared with the account. However, the organization's shared credit pool consists of only credits from accounts that have been part of the organization since the first day of the month. | 

**Example**  
Susan owns a single account on January 1 and joins an organization on January 11. She redeems 100 dollars of credits on January 18.


| Period | Where AWS applies Susan's credits | 
| --- | --- | 
| January | Susan's account, for the usage that she incurred in January. | 
| From February 1 | The organization's consolidated bill. | 
| April, if she leaves on April 16 | The organization's consolidated bill. | 
| From May, if she leaves on April 16 | Susan's account. | 