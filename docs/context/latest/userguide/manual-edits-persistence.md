

# How manual edits persist across rebuilds

Ingestion and background analysis run continuously, so an Agent Context is rebuilt as sources change. A manual edit is recorded as a published change with the origin **Direct modification**, which leaves an audit trail of what changed.