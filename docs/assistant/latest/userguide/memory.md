

# Personalizing responses with preferences in the AWS assistant

The AWS assistant remembers your preferences for how it responds, such as how long or detailed answers should be. It applies your saved preferences to your current and new conversations, so you don't have to repeat them.

Preferences are available in the AWS Management Console only.

**Topics**
+ [What preferences store](#memory-what-is-stored)
+ [Setting your preferences](#memory-set-preferences)
+ [Viewing, changing, and deleting your preferences](#memory-manage)
+ [Permissions for preferences](#memory-permissions)
+ [How preferences are stored](#memory-data)
+ [Preference limits](#memory-limits)

## What preferences store
<a name="memory-what-is-stored"></a>

Preferences store values for a fixed set of response settings. Preferences don't store your conversations. For information about how conversations are stored, see [Manage console conversations](using-assistant.md#manage-conversations).

You can set preferences for the following:
+ **AWS experience** – Beginner or expert
+ **Response length** – Concise or verbose
+ **Infrastructure as code tool** – AWS CDK, Terraform, or CloudFormation
+ **Preferred interface** – AWS CLI, console, or SDK
+ **Cost-conscious** – Whether cost is a priority for you
+ **Security-focused** – Whether security is a priority for you

Don't include confidential or sensitive information in your preferences.

## Setting your preferences
<a name="memory-set-preferences"></a>

You can set a preference in either of the following ways:
+ State the preference in a conversation. For example, enter **Keep your answers short**. The AWS assistant confirms in its response that it saved the preference.
+ Edit your preferences on the **Memory** tab in **Settings**. For more information, see [Viewing, changing, and deleting your preferences](#memory-manage).

The AWS assistant saves a preference only when you state it in your message or set it on the **Memory** tab. It doesn't infer preferences from your conversations on its own.

A preference that you state in a conversation applies to the rest of that conversation and to your new conversations in the AWS Management Console.

## Viewing, changing, and deleting your preferences
<a name="memory-manage"></a>

**To view or change a preference**

1. In the AWS assistant chat panel, open **Settings**.

1. Choose the **Memory** tab. The tab lists your preferences.

1. Find the preference in the **Preferences** table, and then choose **Edit**.

1. Change the value.

1. Save your change.

**To delete a preference**

1. In the AWS assistant chat panel, open **Settings**.

1. Choose the **Memory** tab. The tab lists your preferences.

1. Find the preference in the **Preferences** table, and then choose **Delete**. The AWS assistant returns to its default behavior for that preference.

To stop a preference from applying to your responses, change it or delete it.

## Permissions for preferences
<a name="memory-permissions"></a>

Your IAM permissions determine whether you can view and update your preferences.

Preferences don't have IAM actions of their own. An identity that is allowed `q:SendMessage` can view and update its preferences. If a policy denies `q:SendMessage`, the identity can't chat with the AWS assistant or use preferences. For all AWS assistant permissions, see [Permissions reference for the AWS assistant](permissions-reference.md).

## How preferences are stored
<a name="memory-data"></a>

The AWS assistant stores your preferences for your identity. If you sign in with AWS IAM Identity Center, your preferences apply in every AWS account that uses the same IAM Identity Center instance.

The AWS assistant encrypts your preferences at rest. If your administrator configured a customer managed AWS Key Management Service (AWS KMS) key, the AWS assistant uses that key. Otherwise, it uses an AWS owned key. If the key changes, your saved preferences are reset and you need to set them again. For more information, see [Key management](data-protection.md#key-management).

The AWS assistant stores your preferences in the AWS Region that **Settings** shows. When you delete a preference, the AWS assistant deletes it in that Region.

For information about where the AWS assistant stores content, see [Data storage in the AWS assistant](data-storage.md).

Your preferences remain until you change or delete them.

Preferences follow the same service improvement opt-out as your conversations. For more information, see [Service improvement for the AWS assistant](service-improvement.md).

## Preference limits
<a name="memory-limits"></a>
+ Preferences are available in the AWS Management Console only.
+ The AWS assistant doesn't record changes to your preferences as AWS CloudTrail events.