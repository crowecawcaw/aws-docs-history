

# Query frequency shows no recent queries

**Symptom**  
The **Query frequency** column shows no queries for the most recent hours, but **Last seen** is recent and your service is still calling the dependency.

**Cause**  
Query data appears within 8 hours of the query. While the discovery status is `INITIALIZING`, historical data is still being analyzed. If your service stopped calling the dependency, the column correctly shows no queries.

**Solution**  
To resolve the issue, use the following steps:

1. Check the discovery status for the service. For the status fields, see [Monitoring discovery status](next-gen-discovery-status.md).

1. If the status is `INITIALIZING`, wait for it to become `ENABLED`.

1. If the status is `ENABLED`, wait up to 8 hours after the query and check again.

1. If query data is still missing after 8 hours, contact AWS Support.

Query data for the dependency appears in the **Query frequency** column.