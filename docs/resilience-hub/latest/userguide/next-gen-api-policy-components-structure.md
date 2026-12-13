

# Policy components structure

A policy has four optional components. `CreatePolicy` and `UpdatePolicy` accept them, and `GetPolicy` and `ListPolicies` return them in the following structure:

```
{
  "availabilitySlo": {
    "target": "number"
  },
  "multiAz": {
    "rtoInMinutes": "integer (0 or greater)",
    "rpoInMinutes": "integer (0 or greater)",
    "disasterRecoveryApproach": "string"
  },
  "multiRegion": {
    "rtoInMinutes": "integer (0 or greater)",
    "rpoInMinutes": "integer (0 or greater)",
    "disasterRecoveryApproach": "string"
  },
  "dataRecovery": {
    "timeBetweenBackupsInMinutes": "integer (0 or greater)"
  }
}
```

The following table describes each field.


| Field | Description | 
| --- | --- | 
| target | The target availability percentage. Valid values are 99.9 (about 8.8 hours of downtime per year), 99.95 (about 4.4 hours), and 99.99 (about 53 minutes). | 
| rtoInMinutes | The recovery time objective (RTO): the target time to restore service after a disruption, in minutes. | 
| rpoInMinutes | The recovery point objective (RPO): the maximum acceptable data loss, measured in minutes. | 
| disasterRecoveryApproach | The disaster recovery approach. Valid values:<br />**`ACTIVE_ACTIVE`**<br /> The workload runs and serves traffic in more than one location at the same time. <br />**`HOT_STANDBY`**<br /> A fully scaled copy of the workload runs in a second location and takes traffic after failover. <br />**`WARM_STANDBY`**<br /> A scaled-down, fully functional copy runs in a second location and scales up during recovery. <br />**`PILOT_LIGHT`**<br /> Data is replicated and core infrastructure is provisioned in a second location, and the rest is started during recovery. <br />**`BACKUP_AND_RESTORE`**<br /> Data is restored from backups and the infrastructure is redeployed during recovery.  | 
| timeBetweenBackupsInMinutes | The target time between backups, in minutes. | 

For more information about each component, see [Policy components](next-gen-policy-components.md).