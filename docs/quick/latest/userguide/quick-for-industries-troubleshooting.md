

# Troubleshooting Quick for industries

The following sections list messages you might see while you install, set up, or share an industry template. Each table gives the message, what it means, and what to do.

For more information about installing a template, see [Installing a template with Customize](installing-quick-for-industries.md). For general information about Quick for industries, see [Quick for industries (Preview)](quick-for-industries.md).

## Errors when you choose Customize
<a name="quick-for-industries-ts-customize"></a>

When installing can't start, the error appears in a notification titled "Couldn't customize" followed by the template name.


**Customize errors**  

| Message | What it means | What to do | 
| --- | --- | --- | 
| "The solution's setup skill couldn't be added. Check that skills are allowed and try again." | The setup skill couldn't be saved. | Check that skills are allowed for you, and then try again. | 
| "This is not a solution the catalog offers. Refresh the catalog and choose it again."<br />"This solution is no longer in the catalog. Refresh the catalog and choose another." | The template isn't in the catalog. | Refresh the page, and then choose another template. | 
| "This solution's files aren't available on this account right now. Try again later."<br />"This solution's files couldn't be read. Try again later." | The template's files couldn't be fetched or read. | Try again later. Contact AWS Support if it continues. | 
| "Catalog solutions are not available for your account yet. Try again later."<br />"The catalog is busy, so nothing was saved. Try again in a minute."<br />"The catalog didn't respond in time, so nothing was saved. Try again later." | The catalog isn't available to your account, is busy, or didn't respond in time. | Wait a minute, and then try again. Contact AWS Support if it continues. | 
| "The setup didn't answer in time. Choose Customize again to check on it." | The setup didn't reply in time. | Choose Customize again. Contact AWS Support if it continues. | 
| "Quick isn't connected. Try again." | The app isn't connected. | Check your connection and try again. | 
| "The setup chat couldn't be opened. Try again." | The template installed, but the chat didn't open. | Choose Customize again. | 
| "The solution couldn't be installed. Try again." | Another failure occurred. | Try again. | 

## Errors during the setup chat
<a name="quick-for-industries-ts-setup-chat"></a>

The setup chat relays these messages in its own words, so the exact wording can vary.


**Setup chat messages**  

| Message | What it means | What to do | 
| --- | --- | --- | 
| "An answer looks like a password, key, or other secret, so nothing was saved. Don't save secrets as answers or write them into a skill; set up sign-in through the connector." | An answer looked like a secret. | Give a non-secret answer. Use the connector's sign-in for credentials. | 
| "The answers couldn't be saved. Try again." | Your setup answers weren't saved. | Try again in the same chat. Contact AWS Support if it continues. | 
| "Those answers are longer than a setup keeps." | Your answers are over the 20,000-character limit. | Shorten your answers. | 
| "This setup is finished and its plugin is published, so its answers can't change. To set the solution up again, choose Customize in the catalog." | The setup is done. | Choose Customize again for a new setup. | 
| "This setup belongs to another chat. Open that chat from Recents to carry it on, or choose Customize in the catalog to start a new setup." | You're in the wrong chat. | Open the setup's own chat from Recents. | 
| "This chat has no solution setup. Open the solution in the catalog and choose Customize." | This chat has no setup. | Start from the template's Customize button. | 
| A connector that can't sign in. | The chat offers to skip a connector that isn't required; a required connector holds up the setup. | Sign in on the Connectors page, and then return to the chat. For more information, see [Setting up connectors during setup](installing-quick-for-industries.md#quick-for-industries-setup-connectors). | 

## Adding a single component from an industry page
<a name="quick-for-industries-ts-add-connector"></a>

When you add a single component from an industry page, you might see one of the following messages.


**Component messages**  

| Message | What to do | 
| --- | --- | 
| "Your account doesn't have this connector yet. Ask your admin to share it, then try again." | Ask your administrator to share the connector. | 
| "Set up this MCP server on the Connectors page." | Create it on the Connectors page. | 
| "Adding this MCP server needs your approval first." | Approve it when asked. | 
| "Catalog components are not available for your account yet. Try again later." | Try again later. | 

## Sharing errors
<a name="quick-for-industries-ts-sharing"></a>

When you share a plugin that an industry template built, you might see one of the following messages.


**Sharing messages**  

| Message | What to do | 
| --- | --- | 
| "The plugin was shared, but its skills and agents were not. Open Share again to retry." | Open Share again. | 
| "The plugin share is waiting for approval." | Wait for approval. | 

## Known issues
<a name="quick-for-industries-ts-known-issues"></a>

The following known issues affect templates and the connectors that you set up during setup.


**Known issues**  

| Issue | What you see | What to do | 
| --- | --- | --- | 
| The Contract Lifecycle & Creation and Obligations calendar templates run large flows. | While the flow runs, Quick might show "This message is over the 64 KB size limit, so it was not sent. Try again with a smaller message." more than once. Some step icons might not appear on the flow canvas. | Nothing. The flow still runs normally, and its results aren't affected. You can ignore the message. | 
| A connector name contains characters other than letters, digits, spaces, hyphens (-), and underscores (\_), such as an ampersand (&). | After you sign in, the connector card keeps showing "The server's tools aren't ready yet." | Delete the connector, and then create it again with a name that uses only letters, digits, spaces, hyphens, and underscores. | 
| A partner MCP server returns fewer tools for some sign-ins. | The connector has fewer tools than expected, depending on the entitlements of the partner account that you sign in with. | Check your entitlements with the partner. Creating the connector again doesn't change the tools that it returns. | 