

# Understanding channel contract statuses

A channel contract has one of the following statuses:
+ **Pending (`PENDING`):** The contract was sent to the signatory and is waiting for acceptance
+ **Accepted (`ACCEPTED`):** The signatory accepted the contract, and the channel contract is in effect
+ **Expired (`EXPIRED`):** The signatory didn't accept the contract within 30 days
+ **Canceled (`CANCELED`):** The pending channel contract was canceled before the signatory accepted it
+ **Inactive (`INACTIVE`):** The channel contract was accepted earlier and was replaced when the signatory accepted a newer channel contract that supersedes it