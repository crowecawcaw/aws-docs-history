

# Open a profile

A profile panel always covers one service and one profile type over the time range you have selected. Where you open it from decides what it is scoped to, so you rarely have to name the service yourself.


**Ways to open a profile in Omni**  

| **Start from** | **What to do** | **What you get** | 
| --- | --- | --- | 
| The Omni agent chat | Enter the `/explore profiles` command. | The agent opens the **Explore profiles** experience. | 
| A RED metrics chart | Zoom in on the chart or choose a point on it, and then choose **Search for profiles**. | The service's profiles for the time on the chart. Use this to go from a latency spike to the code that ran during it. | 
| A service's details | Choose **Analyze**, and then choose **Explore profiles**. | The service's profiles over the time range that you selected. | 
| The home page | Choose **Explore**, and then choose **Profiles**. | An empty profile query that you scope yourself, by choosing a service and a profile type. | 
| A dashboard | Choose **Add to page**, and then choose **Explore profiles**. | A profile panel on the dashboard. | 
| A trace | Choose **Analyze**, and then choose **Analyze profiles**. | The profiles linked to that trace, or an analysis by the Omni agent. See [Go from a trace to a profile](omni-profiles-traces.md). | 

Omni matches profiles to a service by the service name and the related resource attributes that the profiler sends. If those values differ from the service's traces and metrics, for example `checkout` on one and `checkout-service` on the other, the profiles appear as a separate service and the real service shows none. Set the same values on all of the service's telemetry. See [Recommended resource attributes for correlation](omni-profiles-get-started.md#omni-profiles-get-started-attributes). Omni shows profiles only for a service that sends them. Elsewhere, the profile action is unavailable and says that the service isn't publishing profiles.