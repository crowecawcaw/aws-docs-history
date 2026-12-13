

# Troubleshooting and getting support for a backup appliance

You engage AWS Support for all appliance issues. There is no SSH access to the appliance.

## Consent model (connected)
<a name="appliance-troubleshoot-consent"></a>

When the appliance is connected, open an AWS Support case. Some troubleshooting requires AWS to run diagnostic tools on your appliance, or to share appliance logs with the appliance technology provider (Cohesity). AWS does either only with your written consent, which AWS Support requests on your case. Each request covers only the appliances that it lists.
+ **Running diagnostic tools** – These can include generating logs and performance traces, script-based diagnostics, viewing status pages, and configuration changes needed to resolve the issue. AWS scans the output and redacts sensitive data, and only authorized AWS operators review it.
+ **Sharing data with Cohesity** – AWS asks for this consent separately. AWS shares only the logs and diagnostic data relevant to the case, after it redacts sensitive data and personal information. AWS doesn't transfer your data to Cohesity.

  Instead, AWS walks Cohesity through the data in a screen-sharing session, or gives temporary access to the relevant logs and metrics. Cohesity has no standing access to your data or environment. Access expires when the case closes or after 24 hours, whichever comes first.

Consent lasts only while the case is open. If the case is reopened, AWS asks for consent again. You can withdraw consent at any time, in writing on the case or by telling AWS Support. Declining might limit how well AWS can resolve the issue.

## Local console (disconnected)
<a name="appliance-troubleshoot-local-console"></a>

If the appliance is disconnected, use the text-based local console to diagnose the problem, restore connectivity, and capture logs for AWS Support. When connectivity resumes, the appliance returns to normal operation automatically and queued jobs start. For the full procedure, see [Backup appliance local console and offline troubleshooting](appliance-local-console.md).