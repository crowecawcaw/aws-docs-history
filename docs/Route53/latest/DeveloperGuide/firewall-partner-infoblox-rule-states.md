

# Rule states for Infoblox rules

The following table describes the sync states of Infoblox rules and the recommended action for each.


| Sync state | Description | Recommended action | 
| --- | --- | --- | 
| CREATED | The rule has been successfully created and is being enforced normally. | No action needed. | 
| CREATING | The rule is being created while a subscription check completes. If you're subscribed to the Infoblox product, the rule transitions to CREATED. | No action needed. | 
| CREATION\_FAILED | The rule failed to create because you are not subscribed to the Infoblox product. | To retry rule creation after subscribing, you must delete the rule from the rule group and create the rule again. | 

To check rule status in the console, navigate to the DNS Firewall rule group and check the **Status** column in the rules table.