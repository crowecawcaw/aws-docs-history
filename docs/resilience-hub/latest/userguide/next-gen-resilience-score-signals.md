

# Signals

The resilience score has the following signals.


| Signal | Name in the API | Sub-score | 
| --- | --- | --- | 
| Failure mode findings severity | FAILURE\_MODE\_FINDING\_SEVERITY | Starts at 100 and decreases for each open failure mode finding, by more for higher severities. | 
| Failure mode finding resolution rate | FAILURE\_MODE\_FINDING\_RESOLUTION\_RATE | 100 if the average number of days that failure mode findings take to resolve is within resolutionTargetDays, otherwise 0. An open finding counts the days since it was first detected, so open findings older than the target can push the average past it. | 
| Policy achievability | POLICY\_ACHIEVABILITY | The percentage of the evaluated policy components that are achievable. | 
| Assessment recency | FAILURE\_MODE\_ASSESSMENT\_RECENCY | 100 if the last failure mode assessment completed within stalenessThresholdDays days, otherwise 0. | 
| Test run success rate | TEST\_RUN\_SUCCESS\_RATE | The percentage of the AWS recommended resilience tests whose latest run passed. Only runs that passed or failed count. | 

A signal has no data for a service until the service has what the signal measures, for example a completed failure mode assessment or a resolved failure mode finding.