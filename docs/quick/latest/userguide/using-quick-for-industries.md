

# Using and managing what you installed

After you install a template, you can use its skills and agents, share the plugin that the setup built, and reinstall, update, or remove what you installed.

## Using what you installed
<a name="quick-for-industries-use"></a>

The parts that a template installs work like the capabilities you create yourself.
+ Skills – Use them like any skill. Name the skill in a message, or let Quick load it when your request matches. For more information, see [Teach agents with skills](working-with-skills.md).
+ Agents – Open the agent and chat with it, like any agent. For more information, see [Agents in AWS Quick](working-with-agents.md).
+ The configuration skill – The installed skills and agents read your settings from the configuration skill when they run.

## Sharing the plugin
<a name="quick-for-industries-share"></a>

You own the plugin that the setup built, and you can share it like any plugin you own.

**To share the plugin**

1. On the **Plugins** page, open the plugin.

1. Choose **Share**.

1. Add people and choose a role: **Viewer** or **Owner**.

The following table describes each plugin role and what it allows.


**Plugin roles**  

| Role | What they can do | 
| --- | --- | 
| Owner | Edit, publish, share, duplicate, and delete the plugin. | 
| Viewer | Install and uninstall the plugin. It stays in sync with your published version. | 

Keep the following points in mind when you share the plugin.
+ Sharing the plugin also shares its skills and agents.
+ Your saved setup answers ship with the plugin, so everyone you share it with can read them.
+ Each person signs in to the plugin's connectors with their own account.
+ If your administrator requires approval to share, you see a message that sharing needs approval.

For more information about sharing plugins, see [Plugins](working-with-plugins.md).

## Reinstalling, updating, and removing
<a name="quick-for-industries-manage"></a>

The following table describes what happens when you reinstall a template or when a new template version is released.


**Reinstalling and updating**  

| If you | What happens | 
| --- | --- | 
| Choose Customize again | Starts a new setup, in a new chat, with a new plugin. Nothing is resumed. | 
| Have an unfinished earlier setup | It's kept. Its chat and the skills, agent drafts, and plugin draft it made stay until you remove them. Choosing Customize again starts a new setup alongside it. | 
| Have a finished earlier setup | It's kept as is. You can have two plugins with the same display name. | 
| A newer template version is released | It isn't pushed to you, and your plugin keeps what it has. The next time you choose Customize, you get the newest version. | 
| Want updated parts | Skills are your own copies, so they don't change when the template is updated. | 

There's no one-step way to uninstall an installed template. To remove it, delete the plugin and its parts from the **Plugins** page. Updating an installed template in place isn't supported yet.

For the capabilities that a template installs and how to install one, see [Installing a template with Customize](installing-quick-for-industries.md).