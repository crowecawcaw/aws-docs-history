

# Dashboards

A dashboard is a saved arrangement of panels (charts, tables, maps, and text) that shows your team one agreed view of a system. Most panels are backed by a query against your space's telemetry. Build one per audience: a service's health for its on-call, an agent fleet's quality trends for its owners, a cross-signal view for an operations review.

**Note**  
Omni dashboards are separate from the dashboards in the CloudWatch console. Your existing CloudWatch dashboards keep working unchanged (see [CloudWatch Omni](cloudwatch-omni.md)).

## Every dashboard is shared
<a name="omni-dashboards-every-dashboard-is-shared"></a>

Every dashboard belongs to your space, and every member of the space can see it. Name dashboards so others can find them.

## Pages and dashboards
<a name="omni-dashboards-pages-and-dashboards"></a>

You build and edit on a **page**, the live working surface on a canvas with a shared time range where you arrange related panels. Saving a page makes it a dashboard. Opening a saved dashboard gives you a working copy on a fresh page: you can rearrange and experiment without changing what the rest of the team sees. When you save, you choose whether to update the original — this is how you edit a shared dashboard — or keep your version as a new dashboard. Omni saves your editing progress as you work, so if you are signed out you can resume in your most recent thread.

## What goes on a dashboard
<a name="omni-dashboards-what-goes-on-a-dashboard"></a>

Any view you work with in the Omni web UI is a panel, and application and agent telemetry mix on the same dashboard: a service's request charts next to its agent's quality trends. Panels include query visualizations from Explore, the application map and service views, trace and session views, alert status, agent fleet and evaluation views, and text panels for notes. For the query languages behind query-backed panels, see [Explore and query your telemetry](omni-explore-and-query-your-telemetry.md).

## Create a dashboard
<a name="omni-dashboards-create-a-dashboard"></a>

You can create a dashboard in three ways, depending on where you start:
+ **Save the view you are in.** From any page, choose **Save** in the toolbar. An Explore query or an investigation's working view becomes a shared dashboard.
+ **Start on the Dashboards page.** Choose **Create dashboard**, then choose **Open** on **Empty page** to start from a blank page, or on a template such as **Amazon EC2 instances** or **AWS Lambda functions**. To find a template, use **Find a template** or the **All categories** filter. The option you choose opens on a new page. Save the page to keep it as a dashboard. A dashboard you create from a template is an ordinary dashboard: you can edit, rename, or delete it like any other.
+ **Describe it.** Ask the Omni agent to build a dashboard from a plain-language description, or to turn a finished investigation into one, then refine and save the result. See [Ask the Omni agent](omni-ask-the-omni-agent.md).

## Use variables to change what a dashboard shows
<a name="omni-dashboards-variables"></a>

A variable is a value on the dashboard that its panels' queries and settings read, such as a service name, an environment, a Region, or a threshold. Change the variable and every panel that uses it updates, so one dashboard can serve every service, environment, or Region without a copy for each.

Applying a variable changes the page; saving makes it part of the shared dashboard.

**To create a variable**

1. On the dashboard, choose **More actions** (⋯) on the toolbar, **Create variable**.

1. Omni suggests variables from the queries already on the page, such as a filter on a service name, and shows how many panels each one targets. To preview a suggestion on your charts, choose a value in its **Try** box. To keep it, choose **Apply**.

   To define your own variable instead, choose **Configure manually**. Give the variable a name, its values (a fixed list, or a query that finds them), its default value, and the panels and query values that it replaces.

1. Save the dashboard.

After you apply a variable, its control appears on the page toolbar, next to the time range. To change its value, choose a value from the control. Panels that use the variable run their queries again; other panels don't change.

With a list or query variable, viewers can enter a custom value that isn't in the list. A variable that accepts several values can be set to **All**. A panel can hold its own value of a variable; choose **Apply to all panels** to set every panel back to the page's value.

To edit or remove variables, choose **More actions** (⋯), and then **Manage variables**. Saving a dashboard saves its variables and their default values. The values that a viewer picks don't change the shared dashboard.

## Compare queries in one panel
<a name="omni-dashboards-multi-query"></a>

A panel can hold several queries and show their results together, so you can compare them on one chart: error rates for two services, latency on two axes, or percentiles side by side.

**To add a query to a panel**

1. Choose **Edit** on the panel. The editor opens with one block for each query, labeled A, B, and so on.

1. Choose **Add query**, write the query, and then choose **Run all**.

1. (Optional) From a query's **Actions for query** menu, choose **Left Y-axis** or **Right Y-axis** to plot it on its own axis, or **Hide** to keep it off the chart. You can also reorder, duplicate, or remove a query from this menu.

1. Save the dashboard.

You can use PromQL to read the results of another query in the same panel. For example, one query finds the busiest operations of a service. A second query then charts request, error, and duration (RED) metrics for only those operations. The query that it reads must be hidden, and a query can't read its own results.

**Note**  
An alert needs a single query, so you can't create an alert from a panel with several queries. A Profiles query runs on its own and can't be combined with other queries in a panel.

## Manage your dashboards
<a name="omni-dashboards-manage-your-dashboards"></a>

The **Dashboards** page lists every dashboard in the space. From it you can open or delete a dashboard, and search the list.

**Deletion is permanent**  
Deleting a dashboard is permanent and removes it for everyone in the space.