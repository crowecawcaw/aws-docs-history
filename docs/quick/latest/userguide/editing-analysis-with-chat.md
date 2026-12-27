

# Editing an analysis with chat

With Quick Sight, you can create a new analysis or change an existing one by describing what you want in plain language. Chat applies each change directly to the analysis. You can review it in the analysis editor, keep refining in the same conversation, or switch to point-and-click editing at any time.

## Prerequisites
<a name="editing-analysis-with-chat-prerequisites"></a>

To edit an analysis with chat, you need the following:
+ AWS Quick Enterprise Edition with Author Pro access
+ Author permissions on the analysis you want to change
+ At least one dataset in your account, for new analyses

## Starting a conversation
<a name="editing-analysis-with-chat-start"></a>

You can work with an analysis from two places.

**To edit from inside an analysis**

1. Open the analysis.

1. Choose Quick Chat to open the chat panel.

1. Describe the change you want, for example "Change the sales trend to a line chart and sort by month."

1. Review the change in the analysis. Continue the conversation to refine it.

**To create or edit from Quick Chat**

1. Open Quick Chat from the left navigation pane.

1. Name the analysis you want to change, or ask for a new analysis and name the datasets to use.

1. For a new analysis, review the proposed plan of sheets and visuals and adjust it before Quick Sight builds it.

1. Open the analysis from the link in the response to review the result.

## What you can change
<a name="editing-analysis-with-chat-what-you-can-change"></a>

The following table lists the parts of an analysis you can change with chat, with example requests.


**Parts of an analysis you can change with chat**  

| Area | Example request | 
| --- | --- | 
| Visuals | "Turn the revenue table into a stacked bar chart by region." | 
| Visual settings | "Use the brand colors, rename the title to Weekly Orders, and show data labels." | 
| Sorting | "Sort the product chart by revenue, highest first." | 
| Filters and controls | "Add a dropdown control for Region at the top of the sheet." | 
| Parameters | "Add a date parameter for the reporting month and use it in the filters." | 
| Calculated fields | "Add a calculated field for month-over-month order growth." | 
| Highcharts visuals | "Add a Highcharts bubble chart of profit against sales by category." | 
| Text boxes | "Add a text box under the title that explains the data source." | 
| Sheets | "Add a sheet with customer retention visuals." | 

You can also remove visuals, filters, controls, parameters, calculated fields, and text boxes.

## Tips for better results
<a name="editing-analysis-with-chat-tips"></a>
+ Name the visual or sheet you mean when an analysis has several similar ones.
+ Ask for one or two changes at a time, then check the result before the next request.
+ To reverse a change, choose **Undo**, or edit the change directly in the analysis.

## Considerations and limitations
<a name="editing-analysis-with-chat-considerations"></a>
+ Chat can't delete sheets. Delete a sheet from the sheet tab menu.
+ Editing analyses built on topics isn't supported.
+ Analyses in restricted folders aren't supported.
+ Quick Sight generates plans and responses in English.
+ Avoid editing the analysis by hand while chat is applying a change. Wait for the change to finish, then continue.