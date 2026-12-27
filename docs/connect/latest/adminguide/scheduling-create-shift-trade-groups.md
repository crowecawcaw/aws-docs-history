

# Create shift trade groups

You create shift trade groups so that agents within the same forecast group can trade shifts with each other. For information about the shift exchange capability, see [Set up shift exchange in Connect Customer](shift-exchange.md).

You can create up to 500 trade groups per Connect Customer instance. You can create up to 100 custom trade groups.

1. Log in to the Connect Customer admin website with an account that has security profile permissions for **Scheduling**, **Schedule manager - Edit**. 

   For more information, see [Assign permissions](required-optimization-permissions.md). 

1. On the Connect Customer navigation menu, select **Analytics and optimization**, **Scheduling**.

1. On the **Scheduling** page, choose the **Trade Groups** tab, and then choose **Create**, as shown in the following image.  
![The Scheduling page, the Trade Groups tab, the Create button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/shiftexchange-landingpage.png)

1. On the **Add shift trade group** page, complete the following boxes. The following image shows an example **Add shift trade group** page.  
![The Add shift trade group page, with both Sales staffing groups in Custom trade group 1.](https://docs.aws.amazon.com/connect/latest/adminguide/images/shiftexchange-add-trade-group.png)

   1. **Trade group name**: Name of the trade group.

   1. **Description (Optional)**: Additional information on the trade group.

   1. **Forecast group**: Choose the forecast group to associate to this trade group. Each forecast group can be associated to only one trade group. The forecast group must have at least one staffing group associated with it.

   1. **Status**: Enable or disable this trade group. 

   1. **Notice period (hours)**: The number of hours before a trade can be active.

   1. **Approval type**: 
      + **Auto-approved by staff**: Choose this option to automatically approve shift exchange requests between agents when all the specified criteria are met. 
      + **Supervisor approval required**: Choose this option to mandate that a supervisor must manually approve trade requests.

   1. **Trade duration variance (minutes)**: The maximum number of minutes between two shifts to allow the trade.

   1. **Paid hours variance (minutes)**: The maximum number of paid minutes that can be different between two shifts to allow the trade. 

      For example, say you set this to 30 minutes. One agent has a paid break that's 90 minutes, and another agent has a paid break that's 30 minutes. They wouldn't be able to trade shifts because the difference is 60 minutes.

      This option is useful if you have agents with contracts that guarantee them a certain number of paid hours, for example.

   1. **Override labor laws**: Do you want to allow agents to make trades that override the labor laws specified in staff rules? These rules are specified on the **Staff rules** page. 

      For example, say an agent cannot work more than 40 hours a week. But that agent wants to make a trade to work more than 40 hours, and the **Paid variance** setting allows it. If **Override labor laws** is set to **Yes**, then the agent is allowed to make the trade that overrides the 40 hour per week rule. 

   1. **Enable cross demand group trade**: Select this check box to allow trades between agents in different demand groups. For more information, see [Shift exchange for multi-skill forecast groups](multiskill-shiftexchange.md).

   1. **Staffing groups**: Agents can trade shifts only with agents whose staffing groups are in the same custom trade group. To get you started, when you choose a forecast group, Connect Customer creates **Custom trade group 1** and adds every staffing group in that forecast group to it. If you keep this default, all agents in the forecast group can trade shifts with each other.
      + To limit who can trade with whom, split your staffing groups into separate custom trade groups. Remove staffing groups from **Custom trade group 1**, choose **Add custom group**, and then add those staffing groups to the new group.
      + You can create a maximum of 100 custom trade groups.

1. On the **Add shift trade group** page, choose **Create**.