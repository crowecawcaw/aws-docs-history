

# Common error scenarios


| Scenario | Error | Resolution | 
| --- | --- | --- | 
| Starting assessment without topology | ConflictException | Run StartServiceTopologyDiscovery first. | 
| Starting assessment while one is running | ConflictException | Wait for the current assessment to complete. | 
| Deleting system with services | ConflictException | Remove all service associations first. | 
| Cross-account access without role | AccessDeniedException | Configure cross-account roles or enable Organizations. | 
| You specify more than 10 cross-account roles for a service. | ServiceQuotaExceededException | You can configure at most 10 cross-account roles for a service. Remove roles until the service has 10 or fewer. | 