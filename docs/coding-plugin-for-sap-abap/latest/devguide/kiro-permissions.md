

# Kiro Permissions

 *Kiro Permissions* is Kiro’s core safety mechanism, and AWS Coding Plugin for SAP ABAP surfaces it in the Eclipse UI. Your permission rules decide many actions on their own. An allow rule lets an action run, and a deny rule blocks it. For each action that no rule covers, each chat tab uses one of two options. You choose the option in the permissions list in the selector bar (see [The selector bar](using-chat.md#using-chat-selector)):
+  **Ask for approval**, the default: Kiro shows you a permission prompt and waits for your answer. See [Ask for approval](#kiro-permissions-ask).
+  **Approve for me**: Kiro approves the actions it judges routine and blocks the ones it judges unsafe. It asks you when it isn’t sure. See [Approve for me](#kiro-permissions-approve-for-me).

A new chat starts from your Kiro permission files. Coding Plugin shares these files with Kiro IDE and Kiro CLI. Choosing an entry in the list changes only that chat. If Approve for me isn’t available to you, the list doesn’t appear and Kiro asks you as usual.

The permission model itself, including its rules, scopes, and matching, is built into Kiro. For more information, see [Permissions](https://kiro.dev/docs/permissions/) in the Kiro documentation.

## Ask for approval
<a name="kiro-permissions-ask"></a>

With **Ask for approval**, Kiro shows a permission prompt in the conversation for each action that your rules don’t cover, and waits until you answer. **Allow** and **Deny** answer for that one action. **Always Allow** and **Always Deny** also save a rule, so matching actions are then decided without a prompt. For those two, you choose the pattern that the rule matches and where to save it: every workspace, this workspace, or this session only. **Cancel** denies the action and stops Kiro’s current response. Nothing is saved.

When a prompt is waiting in one chat tab, you can’t send a new prompt in another tab. For more information about the choices and how saved rules are matched, see [Interactive approval flow](https://kiro.dev/docs/permissions/#interactive-approval-flow) in the Kiro documentation.

### Ask Less
<a name="kiro-permissions-ask-less"></a>

When a chat is set to **Ask for approval**, a permission prompt can also offer **Ask Less** as its last button. Choose **Ask Less** to approve the current action and switch the chat to **Approve for me**. The rest of that chat then uses Approve for me, as described in [Approve for me](#kiro-permissions-approve-for-me). To go back to approving each action yourself, choose **Ask for approval** in the selector bar.

## Approve for me
<a name="kiro-permissions-approve-for-me"></a>

With **Approve for me**, Kiro decides on your behalf whether to run the actions that your rules don’t cover. Your deny and ask rules, and the rules you wrote yourself, still take priority, so Approve for me only judges what no rule covers. When Kiro can’t make that judgment, it shows you a permission prompt. For more information about how Kiro makes the decision, see [Approve for me](https://kiro.dev/docs/permissions/#approve-for-me) in the Kiro documentation.

 **Subagents.** Kiro judges a subagent’s action with less visibility into the conversation, so it blocks more of the actions that subagents try. Coding Plugin makes heavy use of subagents, and it works around these blocks by retrying the blocked actions in the main agent.

### Making Approve for me the default
<a name="kiro-permissions-approve-for-me-default"></a>

To start every new chat with Approve for me, add the `approve-for-me` preset to your user permissions file, `permissions.yaml`. Coding Plugin has no setting of its own for this. Kiro IDE and Kiro CLI also read this file, so the default applies there too.

**To make Approve for me the default**

1. Open your user permissions file, `permissions.yaml`, in a text editor. Create the file if it doesn’t exist. If you keep your rules in `permissions.json` instead, add `approve-for-me` to the `policies` list in that file, and don’t create a `permissions.yaml` next to it. The file’s location depends on your operating system:
   + In macOS and Linux: `~/.kiro/settings/permissions.yaml` 
   + In Windows: `%USERPROFILE%\.kiro\settings\permissions.yaml` 

1. Add `approve-for-me` to the `policies` list, as in the following example, and save the file. If the file already has a `policies` list, add `- approve-for-me` to it rather than a second `policies` key. Leave any `rules` in the file as they are.

   ```yaml
   policies:
     - approve-for-me
   ```

The change applies to new chats and to open chats in which you haven’t chosen an entry in the list. A chat in which you chose an entry keeps that choice. To stop making Approve for me the default, remove `approve-for-me` from the file.