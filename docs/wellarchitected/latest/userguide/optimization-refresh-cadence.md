

# Recommendation refresh and data freshness

There are two ways to keep WA optimization recommendations current: scheduled refresh and manual refresh.

 **Scheduled refresh:** Resource and application recommendations are refreshed automatically 2 weeks after the last successful generation, regardless of whether the last generation was scheduled or triggered manually. Architecture recommendations are not a part of the scheduled refresh cycle. 

 **Manual refresh:** Resource and application recommendations can be refreshed manually 7 days after the last successful manual refresh. Additionally, you can manually generate architecture recommendations on demand without the 7 day cooldown (subject to the [5 review per day limit](optimization-quotas.md#optimization-quotas-limits)). For more information, see [Conducting architecture reviews](optimization-architecture-reviews.md). 

**Important**  
 You cannot initiate a manual refresh while another generation is in progress. The 7 day manual refresh cooldown period is separate from the 2 week scheduled refresh cooldown. 

**Basic profile refresh:** [Basic profiles](optimization-basic-profile.md) are subject to their own refresh cooldown of 24 hours after the last successful scan.

**Staleness detection:** Recommendation timestamps are updated during each refresh cycle, even when the recommendation content does not change. A recommendation without a recent timestamp update may no longer be relevant to your current environment.

**Infrastructure changes:** Changes to your environment (new resources, modified configurations) are picked up during the next scheduled refresh cycle. Recommendations are re-evaluated against the current state of your infrastructure at each refresh.