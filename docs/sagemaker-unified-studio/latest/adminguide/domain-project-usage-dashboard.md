

# Viewing the domain and project usage dashboard

The Domain and project usage dashboard in Amazon SageMaker Unified Studio tracks growth in projects, blueprints, environments, user profiles, assets, and subscriptions across a domain. Set it up when you want to see how a domain is adopted over time without writing queries. The dashboard reads the usage system tables, with one snapshot for each day. It's available to domain administrators in the Domain Management portal and in the domain's admin project, not in other projects.

## Prerequisites
<a name="domain-project-usage-dashboard-prereqs"></a>
+ You are a domain administrator, and you are working in the domain's AWS account. You can set up this dashboard only from the domain's account.

## To set up the Domain and project usage dashboard
<a name="domain-project-usage-dashboard-setup"></a>

1. Sign in to Amazon SageMaker Unified Studio as a domain administrator.

1. Open the **Domain Management** portal or the domain's admin project, and in the left navigation, choose **Monitoring**.

1. On the **Domain and project usage** card, choose **Set up**.

1. If you see **Enable system table integration to set up this dashboard**, choose **Enable**.

## Expected results
<a name="domain-project-usage-dashboard-results"></a>

Amazon SageMaker Unified Studio creates the dashboard, runs its first update, and schedules a daily update. If you just turned on system table integration, the dashboard shows **No data yet** until the first daily snapshot of the usage system tables is written, within about 24 hours. For more information, see [Use Amazon SageMaker Unified Studio system tables](usage-system-tables.md).

## What the dashboard shows
<a name="domain-project-usage-dashboard-shows"></a>

The dashboard organizes its widgets into the following tabs.


| Tab | Widgets | 
| --- | --- | 
| Overview | Platform growth by category: the daily count of each entity category | 
| Domains and projects | Projects created per week; projects by domain unit; project footprint (environments, blueprints, connections, and notebooks owned by each project); projects with no change in a period | 
| Blueprints and features | Blueprint adoption (projects using each blueprint, and the share of all projects); environments by type; projects using each blueprint, by week; blueprints per project | 
| Users and activity | User profiles over time; weekly active builders and projects; active builders per project | 
| Assets and subscriptions | Assets registered per week, by resource type; catalog size and description coverage; assets by owning project; subscriptions per week by status | 

*Active builders* are people who created or updated something in the period. The dashboard doesn't count read-only users or automation identities. If a domain has no environments, user profiles, or subscriptions yet, the tab that depends on them says so instead of showing empty widgets.

To query the same data yourself, see [Querying the usage system tables](usage-system-tables-query.md).