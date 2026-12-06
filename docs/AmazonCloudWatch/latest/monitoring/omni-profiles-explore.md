

# Query profiles in Explore

In Explore, profiles are a query source, like logs and traces. Choose it to build a profile query from fields instead of writing the API request yourself: pick the service, the profile type, and the labels to filter or group by, then run it. For the rest of Explore, see [Explore and query your telemetry](omni-explore-and-query-your-telemetry.md).

You can't query profile data with Omni SQL. Profiles have their own query interface, which you open by choosing **Explore profiles**.

A profile query behaves like the other sources in the ways that matter for sharing work:
+ **Save it.** A saved profile query keeps every input you set, so you can reopen the same view rather than rebuild it.
+ **Put it on a dashboard.** A profile panel on a dashboard reads the dashboard's variable values, so one dashboard can serve whichever service or environment the viewer selects. See [Dashboards](omni-dashboards.md).
+ **Keep it with an investigation.** Add the view to a thread so the next person sees what you looked at. See [Threads](omni-threads.md).

The limits of the underlying query operations still apply, including the maximum query window. For those limits, see [Limits and behavior](CloudWatch-Profiles-query.md#CloudWatch-Profiles-query-limits).