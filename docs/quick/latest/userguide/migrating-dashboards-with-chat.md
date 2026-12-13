

# Migrating Tableau and Power BI dashboards with chat

You can use Quick Chat to rebuild a Tableau or Power BI dashboard as an AWS Quick Sight analysis. You can then publish the analysis as a dashboard your teams review on a regular schedule. Chat reads the dashboard's source file, or gets it from your Tableau account through the Tableau MCP connector. Chat maps the dashboard's fields to a dataset you already have in AWS Quick Sight. Before it builds anything, chat shows a migration plan for your approval. When it finishes, chat tells you what it migrated, what it approximated, and what it couldn't migrate.

## When to migrate a dashboard
<a name="when-to-migrate-a-dashboard"></a>

Migrate dashboards that people review on a regular schedule, such as operations, sales, or finance dashboards. These dashboards need the same views and calculations in place every time. For one-off questions about your data, ask chat directly instead.

## Prerequisites
<a name="migrating-dashboards-prerequisites"></a>

To migrate a dashboard with chat, you need the following:
+ AWS Quick Enterprise Edition with Author Pro access
+ A dataset in AWS Quick Sight that contains the dashboard's data. Chat doesn't migrate data sources or create datasets. For more information, see [Creating datasets](creating-data-sets.md).
+ The dashboard's source file, in one of the supported formats. For Tableau, you can instead use a Tableau account connected to AWS Quick through the Tableau MCP connector.

## Supported source files
<a name="migrating-dashboards-supported-files"></a>

The following table lists the source files that chat accepts. Each source file can be up to 50 MB.


**Supported source files**  

| Source tool | File types | 
| --- | --- | 
| Tableau | .twb, .twbx | 
| Power BI | .pbix, .pbit, or a .zip of a Power BI project (PBIP) | 

## Migrating a dashboard from a source file
<a name="migrating-dashboards-from-a-file"></a>

Use the following procedure to migrate a dashboard from its source file.

**To migrate a dashboard**

1. Open Quick Chat on the web or in the AWS Quick desktop app.

1. Enter a request such as "Help me migrate a Tableau dashboard to Quick," and attach the source file.

1. Confirm the analysis name. By default, chat names the analysis after the source file.

1. When prompted, choose the dataset that contains the dashboard's data.

1. Review the migration plan. The plan lists each sheet, visual, filter, parameter, and calculated field, and shows how each one maps to AWS Quick Sight. Ask chat to change anything in the plan before you approve it.

1. Approve the plan. Chat builds the analysis and checks it against the approved plan.

1. Review the summary of migrated, approximated, and not migrated items, then open the analysis.

## Migrating a dashboard from a connected Tableau account
<a name="migrating-dashboards-from-tableau-account"></a>

If your Tableau account is connected to AWS Quick, you can migrate a dashboard without downloading its source file first. Use the following procedure.

**To migrate a dashboard from a connected Tableau account**

1. Connect your Tableau account to AWS Quick with the Tableau MCP connector.

1. In Quick Chat, enter a request such as "Help me migrate a Tableau dashboard to Quick," and name the Tableau connector.

1. Choose the dashboard you want from the list that chat shows. Chat downloads its workbook.

1. Continue from step 3 of the previous procedure to confirm the name, choose the dataset, and review the plan.

## After you migrate
<a name="migrating-dashboards-after-you-migrate"></a>

Compare the analysis with the original dashboard, then publish it so your teams have one place to review the data:
+ Refine the analysis in chat or in the analysis editor. For more information, see [Editing an analysis with chat](editing-analysis-with-chat.md).
+ Publish the analysis as a dashboard and share it with the people who used the original. For more information, see [Publishing dashboards](creating-a-dashboard.md).
+ Schedule email reports so readers receive the dashboard on the cadence they reviewed it before.
+ Set a refresh schedule on the dataset so the dashboard shows current data at each review.

## Tips for better results
<a name="migrating-dashboards-tips"></a>

To improve your migration results, follow these tips:
+ Attach a screenshot of the original dashboard with the source file. Chat uses it as a reference for layout and colors.
+ Check calculated fields against the original dashboard's numbers before you publish.

## Considerations and limitations
<a name="migrating-dashboards-considerations"></a>

Keep the following considerations and limitations in mind:
+ Chat doesn't migrate data sources or datasets yet (in progress). Create the dataset in AWS Quick Sight first.
+ Each conversation migrates one dashboard. Chat doesn't support batch migration yet (in progress).
+ Chat doesn't migrate tooltips, dashboard actions, URL actions, or Tableau stories.
+ Chat approximates visuals with no close AWS Quick Sight equivalent, or lists them as not migrated, with a reason.
+ Layout, sizing, and colors can differ from the original. Adjust them in the analysis editor or in chat.