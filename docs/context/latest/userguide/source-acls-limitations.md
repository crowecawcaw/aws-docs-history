

# Limitations by source and release stage


| Source | Limitations | 
| --- | --- | 
|  `BEDROCK_KNOWLEDGE_BASE`  | The recorded ACL updates only when the knowledge base sends the document again; the check with the knowledge base covers the gap. | 
|  `GLUE_DATA_CATALOG`, including Aurora, Redshift, and RDS through it |  AWS Context doesn’t filter metadata for each end user. Data access follows the identity that reads the connection: its data access role, or the caller if it has none. Use the connection’s `scope` to limit which catalog assets AWS Context describes. | 
|  `DATABRICKS`, `SNOWFLAKE`  | Metadata is not filtered per end user. Data access requires a Credential Broker provider and a one-time end-user sign-in; a request with no trusted end-user identity receives no data from the vendor. | 
|  `CreateChangeSet`, `PutTrace`  | Up to 100 entries per `accessControlConfig`, or per session across all of its traces. Principal ids are not checked against a directory. | 

An Agent Context that mixes connection types applies each row of this table to the nodes from that connection. Catalog nodes stay visible to every end user while knowledge base nodes are filtered per end user.