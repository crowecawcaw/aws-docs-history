

# Disabling Neptune Streams

You can turn Neptune Streams off any time that it is running.

**Important**  
As soon as Streams turns off, you can't access the change-log data any more. Be sure to read what you are interested in *before* you reboot the DB instances.

**To turn off Neptune Streams**

1. Set the `neptune_streams` parameter to `0` in the DB cluster parameter group that your cluster uses.

1. Reboot all DB instances in the cluster.

`neptune_streams` is a static parameter, so the change doesn't take effect until the reboot. Until you reboot, Streams keeps recording changes, and you can still read the change-log data. After the reboot, stream requests return an `UnsupportedOperationException` error with the message `Neptune Stream is not enabled.`