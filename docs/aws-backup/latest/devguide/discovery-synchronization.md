

# Resource discovery and synchronization

After you register a resource provider, AWS Backup automatically discovers the resources beneath it and keeps that list current through periodic synchronization. You do not register individual resource targets. You register the resource provider, and AWS Backup finds the rest.

## Automatic discovery
<a name="discovery-automatic"></a>

When registration completes, AWS Backup discovers every protectable resource beneath the resource provider. Examples include the virtual machines under a vCenter Server or the databases under a SQL Server host. Each discovered resource receives its own ARN and system tags, whether or not it is assigned to a backup plan. AWS Backup automatically discovers new resources that you add to the resource provider later, and tag-based backup plans include matching resources without any re-registration.

## Synchronization schedule
<a name="discovery-sync-schedule"></a>

AWS Backup refreshes the discovered resources for each registered resource provider on a periodic schedule. AWS Backup chooses the start time.

Synchronization refreshes the resource provider and its resource targets. It cannot discover a new, unregistered resource provider. When a successful synchronization no longer finds a resource target, AWS Backup marks it `Not found`.

What happens next depends on the resource provider's auto-delete setting. With **Never** (the default), the target stays listed. With **At next resource sync** or **After a set number of days**, AWS Backup deletes the target automatically. The deletion happens at the end of the first successful resource sync after the target has been missing for the set number of days.

Until it's deleted, the target keeps its ARN and backup plan assignments, and becomes available again if it reappears. A deleted target that reappears gets a new ARN. If log backups are on for the target, they stop at the next backup plan run. Existing recovery points stay restorable in every case.

For the setting, see [Deleting `Not found` resource targets automatically](register-resources.md#register-auto-delete-not-found).

## Availability states
<a name="discovery-availability-states"></a>

If your appliance can no longer reach a previously discovered resource, AWS Backup marks that resource as unavailable (`UNAVAILABLE`). When connectivity returns and a synchronization succeeds, the resource becomes available again (`AVAILABLE`). A failed synchronization does not block backups. A resource target can also be `NOT_FOUND`, `DELETING`, or `MIGRATING`.

## Starting a manual synchronization
<a name="discovery-manual-sync"></a>

You can trigger a synchronization of an already-registered resource's resource targets without re-entering credentials, unless the resource is being deleted or migrated. Provide the registered resource's ARN to `StartResourceProviderSync`, and the sync uses the stored secret configuration.