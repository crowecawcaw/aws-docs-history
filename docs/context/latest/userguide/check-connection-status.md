

# Check connection status

A `Connection` reports a status that reflects where it is in its lifecycle: `CREATING`, `ACTIVE`, `UPDATING`, `DELETING`, or `FAILED`. A connection must be `ACTIVE` before you can bind it into an Agent Context.

During creation of a managed AWS Glue Data Catalog connection, the connection moves through sub-statuses as the underlying AWS Glue Data Catalog connection is created and validated and the sync job is set up.

You can also check ingestion status to see pending and failed counts and the backfill status of each connection mapped into an Agent Context.