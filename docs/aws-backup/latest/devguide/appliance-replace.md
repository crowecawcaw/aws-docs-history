

# Replace or recover an appliance

If an appliance or a node fails, you repair capacity by replacing nodes or, if necessary, re-creating the appliance.

## Replace an unhealthy node
<a name="appliance-replace-failed-node"></a>

Where possible, add the replacement node first with the add-node workflow, and then remove the unhealthy node with the remove-node workflow. The replacement node must run the same software version as the appliance. Because the appliance runs as a cluster with node fault tolerance, replacing a single unhealthy node does not require re-registering resources.

## Impact on the local vault and recovery points
<a name="appliance-replace-vault-impact"></a>

Local recovery points are stored on the appliance. While the appliance is offline or node fault tolerance is exceeded, the local vault reports an offline status and local restores are blocked. Local recovery points are at risk while the vault is offline. Keep cloud copies of any backups you cannot lose. Backups that were copied to a cloud vault remain available and are not affected by appliance or node failure.

## Re-registration
<a name="appliance-replace-reregistration"></a>

If an appliance stops working, contact AWS Support before you replace it. AWS Support might be able to help bring the appliance back online, but recovery isn't guaranteed. Keep cloud copies of any backups that you can't lose.

If you replace the entire appliance, deploy and activate a new appliance, and create a local vault for it. Then register your resources with the new appliance and add them to your backup plans. Recovery points that exist only in the old appliance's local vault can't be recovered. To restore a cloud copy to an on-premises destination, first copy it into the new appliance's local vault. A resource can back up only to the local vault of the appliance it is registered to.

For agent-based resources, replace the agent certificate on each host with the new appliance's certificate before you register the resources. An agent works only with the appliance whose certificate it holds. You don't need to reinstall the agent. For more information, see [Move a host to a different appliance](backup-agents-install.md#backup-agents-certificate-move).