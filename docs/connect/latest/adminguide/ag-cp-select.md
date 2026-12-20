

# Use Customer Profiles on a contact

When a call or chat connects to your agent workspace, Customer Profiles automatically populates the customer profile that matches the contact. For a voice contact, Customer Profiles matches the phone number. For a chat, it matches the customer's name.

Your administrator turns on Customer Profiles and sets how autopopulation works. For more information, see [Enable Customer Profiles for your Connect Customer instance](enable-customer-profiles.md) and [Automatically populate customer profiles](auto-pop-customer-profile.md).

**Topics**
+ [Example 1: Auto-populate the customer profile](#example1-select-customer-profile)
+ [Example 2: Accept incoming contact, no customer profile found](#example2-select-customer-profile)
+ [Example 3: Search when not on contact](#example3-select-customer-profile)
+ [Example 4: Autopopulate results in multiple profiles found](#example4-autopop-multiple-customer-profiles)
+ [Create a new customer profile in the Connect Customer agent workspace](ag-cp-create.md)
+ [Search for a customer profile in the agent workspace](ag-cp-search.md)

## Example 1: Auto-populate the customer profile
<a name="example1-select-customer-profile"></a>

Customer Profiles displays the matching profile as soon as it finds one, even before you accept the contact.

------
#### [ Agent workspace: legacy layout ]

**To associate an autopopulated profile**

1. Choose **Accept chat**.  
![An incoming chat from Nikki Wolf in the legacy layout of the agent workspace, with her matching profile already displayed.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-search-incoming-chat-agent-workspace-original.png)

1. Review the profile that Customer Profiles displays. In this example, Customer Profiles matched the chat by the customer's name and associated the profile, so the profile shows **Associated**.  
![A connected chat in the legacy layout of the agent workspace, with the matching Nikki Wolf profile marked Associated.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-choose-match-agent-workspace-original-1.png)

------
#### [ Agent workspace: Classic layout ]

**To associate an autopopulated profile**

1. Choose **Accept chat**.  
![An Incoming chat from Nikki Wolf notification in the Classic layout of the agent workspace, with the Accept chat and Reject chat buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-search-incoming-chat-agent-workspace-classic.png)

1. Review the profile that Customer Profiles displays. In this example, Customer Profiles matched the chat by the customer's name and associated the profile, so the profile shows **Associated**.  
![A connected chat in the Classic layout of the agent workspace, with the matching Nikki Wolf profile marked Associated.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-choose-match-agent-workspace-classic-1.png)

------
#### [ Agent workspace: Modern layout ]

**To associate an autopopulated profile**

1. Choose **Accept chat**.  
![An Incoming chat from Nikki Wolf notification in the Modern layout of the agent workspace, with the Accept chat and Reject chat buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-search-incoming-chat-agent-workspace-modern.png)

1. Review the profile that Customer Profiles displays. In this example, Customer Profiles matched the chat by the customer's name and associated the profile, so the profile shows **Associated**.  
![A connected chat in the Modern layout of the agent workspace, with the matching Nikki Wolf profile marked Associated.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-choose-match-agent-workspace-modern-1.png)

------
+ If you associate the wrong profile, browse to the right profile and associate it instead. If you have [permission to create profiles](assign-security-profile-customer-profile.md), you can create a new one.
+ You can associate a contact with a profile more than once during an interaction, including during after contact work (ACW). Only the last association you make before you close the contact is saved.

## Example 2: Accept incoming contact, no customer profile found
<a name="example2-select-customer-profile"></a>

If Customer Profiles finds no profile when a call or chat comes in, search for one. The **Search by** list includes standard keys, such as Phone and Account ID, and any [custom search keys](create-mapping-console.md#step2-how-to-map-attributes) your administrator adds. For example, if your administrator defines *Social security number* (SSN) as an identifier, SSN appears in the list.

------
#### [ Agent workspace: legacy layout ]

**To search for a profile on a contact**

1. In the **Search by** list, choose a search key, such as **Account ID**.  
![The Search by list open during a call in the legacy layout of the agent workspace, with Account ID marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-search-key-ssn-agent-workspace-original.png)

1. In the search box, enter a value, such as "AC-100422".  
![Search results for an account ID in the legacy layout of the agent workspace, with the matching Sofía Martínez profile.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-search-ssn-result-agent-workspace-original.png)

1. If no profile matches the contact, create one. The only required field is **First name**. For more information, see [Create a new customer profile in the Connect Customer agent workspace](ag-cp-create.md).  
![A search that returns no profiles in the legacy layout of the agent workspace, with the Create profile button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-not-found-agent-workspace-original.png)

------
#### [ Agent workspace: Classic layout ]

**To search for a profile on a contact**

1. In the **Search by** list, choose a search key, such as **Account ID**.  
![The Search by list open during a call in the Classic layout of the agent workspace, with Account ID marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-search-key-ssn-agent-workspace-classic.png)

1. In the search box, enter a value, such as "AC-100422".  
![Search results for an account ID in the Classic layout of the agent workspace, with the matching Sofía Martínez profile.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-search-ssn-result-agent-workspace-classic.png)

1. If no profile matches the contact, create one. The only required field is **First name**. For more information, see [Create a new customer profile in the Connect Customer agent workspace](ag-cp-create.md).  
![A search that returns no profiles in the Classic layout of the agent workspace, with the Create profile button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-not-found-agent-workspace-classic.png)

------
#### [ Agent workspace: Modern layout ]

**To search for a profile on a contact**

1. In the **Search by** list, choose a search key, such as **Account ID**.  
![The Search by list open during a call in the Modern layout of the agent workspace, with Account ID marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-search-key-ssn-agent-workspace-modern.png)

1. In the search box, enter a value, such as "AC-100422".  
![Search results for an account ID in the Modern layout of the agent workspace, with the matching Sofía Martínez profile.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-search-ssn-result-agent-workspace-modern.png)

1. If no profile matches the contact, create one. The only required field is **First name**. For more information, see [Create a new customer profile in the Connect Customer agent workspace](ag-cp-create.md).  
![A search that returns no profiles in the Modern layout of the agent workspace, with the Create profile button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-not-found-agent-workspace-modern.png)

------

## Example 3: Search when not on contact
<a name="example3-select-customer-profile"></a>

When you're not on a contact, you can search customer profiles with any key in the **Search by** list. For example, look up past contacts or finish a profile. The **Customer Profiles** tab lists your **Recently viewed profiles**.

------
#### [ Agent workspace: legacy layout ]

![Recently viewed profiles in the legacy layout of the agent workspace when you're not on a contact.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-recently-viewed-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

![Recently viewed profiles in the Classic layout of the agent workspace when you're not on a contact.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-recently-viewed-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

![Recently viewed profiles in the Modern layout of the agent workspace when you're not on a contact.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-recently-viewed-agent-workspace-modern.png)


------

## Example 4: Autopopulate results in multiple profiles found
<a name="example4-autopop-multiple-customer-profiles"></a>

Sometimes Customer Profiles finds more than one profile for the same call or chat. Ask the customer for a detail, such as an email address or account ID, to find the right profile. Then associate the contact with that profile.

------
#### [ Agent workspace: legacy layout ]

**To choose between matching profiles**

1. Review the search results. In this example, two profiles match the name Sofía Martínez.  
![Search results in the legacy layout of the agent workspace that show two Sofía Martínez profiles for the same chat.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-1-agent-workspace-original.png)

1. Ask the customer for an identifier, such as their account ID.  
![A chat in the legacy layout of the agent workspace where the agent asks the customer for her account ID.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-2-agent-workspace-original.png)

1. Search for the value the customer gives, such as "AC-100471".  
![The profile that matches account ID AC-100471 in the legacy layout of the agent workspace, with the Associate button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-3-agent-workspace-original.png)

1. Choose **Associate**.  
![The matching profile in the legacy layout of the agent workspace, now marked Associated.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-4-agent-workspace-original.png)

------
#### [ Agent workspace: Classic layout ]

**To choose between matching profiles**

1. Review the search results. In this example, two profiles match the name Sofía Martínez.  
![Search results in the Classic layout of the agent workspace that show two Sofía Martínez profiles for the same chat.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-1-agent-workspace-classic.png)

1. Ask the customer for an identifier, such as their account ID.  
![A chat in the Classic layout of the agent workspace where the agent asks the customer for her account ID.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-2-agent-workspace-classic.png)

1. Search for the value the customer gives, such as "AC-100471".  
![The profile that matches account ID AC-100471 in the Classic layout of the agent workspace, with the Associate button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-3-agent-workspace-classic.png)

1. Choose **Associate**.  
![The matching profile in the Classic layout of the agent workspace, now marked Associated.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-4-agent-workspace-classic.png)

------
#### [ Agent workspace: Modern layout ]

**To choose between matching profiles**

1. Review the search results. In this example, two profiles match the name Sofía Martínez.  
![Search results in the Modern layout of the agent workspace that show two Sofía Martínez profiles for the same chat.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-1-agent-workspace-modern.png)

1. Ask the customer for an identifier, such as their account ID.  
![A chat in the Modern layout of the agent workspace where the agent asks the customer for her account ID.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-2-agent-workspace-modern.png)

1. Search for the value the customer gives, such as "AC-100471".  
![The profile that matches account ID AC-100471 in the Modern layout of the agent workspace, with the Associate button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-3-agent-workspace-modern.png)

1. Choose **Associate**.  
![The matching profile in the Modern layout of the agent workspace, now marked Associated.](https://docs.aws.amazon.com/connect/latest/adminguide/images/profile-multiple-matches-4-agent-workspace-modern.png)

------