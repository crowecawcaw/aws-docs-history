

# Resilience score

The resilience score is a number from 0 to 100 that summarizes how resilient a service is. Next generation Resilience Hub calculates it from signals: the open failure mode findings of the service, how quickly you resolve failure mode findings, whether the policy of the service is achievable, how recently you assessed the service, and how many of its recommended resilience tests passed. You choose which signals count and how much each one weighs, and you set the score thresholds that place a score in the `GOOD`, `FAIR`, or `NEEDS_ATTENTION` band.

**Topics**
+ [How the resilience score works](next-gen-how-resilience-score-works.md)
+ [Configuring the resilience score](next-gen-configuring-resilience-score.md)
+ [Using the organization standard](next-gen-resilience-score-org-standard.md)
+ [Viewing the resilience score of a service](next-gen-viewing-resilience-score.md)
+ [Tracking changes to a resilience score](next-gen-resilience-score-events.md)