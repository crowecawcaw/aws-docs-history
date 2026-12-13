

# Import and download available FTEs and shrinkage for Hiring plans in Connect Customer

You can increase the accuracy of a Hiring plan by importing the number of full-time equivalents (FTEs) you expect to have available each day, and your expected shrinkage. Providing this data is optional. Connect Customer can generate a capacity plan without it, but providing it improves the accuracy of your plan. For Scheduling plans, which use headcount for each interval instead, see [Import and download headcount and shrinkage for Scheduling plans](upload-scheduling-headcount-shrinkage.md).

## How to import data for Hiring plans
<a name="how-to-import-shrinkage-data"></a>

Use this procedure to import day-level Available FTE and shrinkage data for Hiring plans. To import interval-level data for Scheduling plans, see [Import and download interval-level headcount and shrinkage for Scheduling plans in Connect Customer](upload-scheduling-headcount-shrinkage.md).

1. Log in to the Connect Customer admin website with an account that has security profile permissions for **Analytics**, **Capacity planning - Edit**. 

   For more information, see [Assign permissions](required-optimization-permissions.md). 

1. On the Connect Customer navigation menu, select **Analytics and optimization**, **Capacity Planning**.

1. On the **Import Data** tab, choose the **Upload data** dropdown menu, and then choose **Hiring shrinkage and FTE**.

   The .csv file you upload must have the following headings: FORECAST\_GROUP, DEMAND\_GROUP, DATE, AVAILABLE\_FTE, IN\_OFFICE\_SHRINKAGE, OUT\_OFFICE\_SHRINKAGE. The next sections describe each heading and show an example.

1. Update values in this template, and then choose `Upload CSV` to upload it. Choose `Upload`.

It usually between 2 - 5 minutes for the .csv file to upload. If the upload fails, check if the `FORECAST_GROUP` name in the .csv file matches the name of the forecast group that you created.

## Important things to know about your Hiring plan .csv file
<a name="important-things-about-import-shrinkage-data"></a>

The following applies to the day-level .csv file for Hiring plans. For the interval-level file used by Scheduling plans, see [Import and download interval-level headcount and shrinkage for Scheduling plans in Connect Customer](upload-scheduling-headcount-shrinkage.md).
+ FORECAST\_GROUP: Enter the EXACT name of the forecast group you created. You can add multiple forecast groups in this `.csv` file. 
+ DEMAND\_GROUP: Enter the EXACT name of a demand group that belongs to the forecast group in the same row. Add one row per demand group for each day. If a forecast group has no demand groups, leave this column empty. For more information about demand groups, see [Multi skill forecasting in Connect Customer](multiskill-forecasting.md).
+ DATE: Each row is one day. Enter the day as year, month, and day. For example: 2024-05-30. Don't add a time or a time zone. Connect Customer saves the date exactly as you enter it. If you later change the time zone of your forecast group, your uploaded days stay on the same dates, and you don't need to upload the file again.
+ AVAILABLE\_FTE: Based on your estimation, how many full-time agents will be available for working that day. For example, your contact center currently has 100 FTEs and you expect this number to be the same next year.
**Tip**  
Required FTE (the output) is how many full-time agents are required to meet the Service Level target. For example, if the Required FTE = 120 and Available FTE = 100 for next year, then that means a deficit = 20.
+ IN\_OFFICE\_SHRINKAGE: Percentage of agents in the office but not in production mode. For example, they might be in training or in meetings. Enter a percentage from 0 to 100, with or without the percent sign. For example: 8%.
+ OUT\_OFFICE\_SHRINKAGE: Percentage of agents absent from work (for example, no show or personal time off). Enter a percentage from 0 to 100, with or without the percent sign. The two shrinkage values of a row can't add up to more than 100.

Here is an example of two rows in the file:


| FORECAST\_GROUP | DEMAND\_GROUP | DATE | AVAILABLE\_FTE | IN\_OFFICE\_SHRINKAGE | OUT\_OFFICE\_SHRINKAGE | 
| --- | --- | --- | --- | --- | --- | 
| CC\_Sales\_US | Cards | 2021-03-31 | 1400 | 8% | 12% | 
| CC\_Sales\_US | Loans | 2021-03-31 | 803 | 8% | 12% | 

Each time you upload a file, Connect Customer changes only the days that the file lists, and only for the forecast group or demand group on each row. Days that the file doesn't list keep the values from your earlier uploads. To remove the values for a day, upload a row for that day with the shrinkage and available FTE values left empty.

If you delete an uploaded file from the list, Connect Customer keeps using the values from that file. To remove them, upload the same rows with the values left empty.

An empty row that also has no demand group clears only the values of the forecast group itself. It doesn't clear the values of the forecast group's demand groups. To clear those, add an empty row for each demand group.

**Include the DEMAND\_GROUP column**  
If your file doesn't have the `DEMAND_GROUP` column, Connect Customer rejects the upload. Download the latest template from the upload dialog.

**Note**  
Make sure errors aren't introduced to the uploaded .csv file accidentally. For example, don't press **Enter** and add new rows to the end of the file. Otherwise, the data won't validate and an error message is displayed.

The upload fails with an error message if a row names a demand group that doesn't belong to its forecast group, if a forecast group that has demand groups has a row with no demand group but with values filled in, or if a date isn't in the year-month-day format.

## Download your imported available FTEs and shrinkage
<a name="download-imported-hiring-data"></a>

You can download the available FTEs and shrinkage values that Connect Customer has from your uploads, for example to check them, or to change them and upload them again. The file has the same columns as the upload template.

1. On the **Import Data** tab, choose **Download data**, and then choose **Hiring shrinkage and FTE**.

1. Choose a **Forecast group**. If the forecast group has demand groups, you can also choose **Demand groups**. If you choose none, or all of them, the file has every demand group of the forecast group.

1. Enter a **Start date** and an **End date** in YYYY-MM-DD format. The end date can't be before the start date.

1. Choose **Download**.

   The following image shows the Download data menu on the Import Data tab. The menu lists Hiring shrinkage and FTE, Scheduling shrinkage and headcount, Starting backlog projections (merged system and overrides), Starting backlog projections (overrides), and Starting backlog projections (system).  
![Download data menu with Hiring shrinkage and FTE highlighted.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-download-data-menu.png)

The following image shows the Download hiring shrinkage and FTE dialog, with the Forecast group, Start date, and End date fields.

![Dialog with a forecast group selector, start and end date fields, and a Download button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-download-data-modal.png)


The file has one row for each day and each demand group. If the file is too large, the page shows that the download failed because it is too large. Choose a shorter date range or fewer forecast groups or demand groups, and try again. You can't download data while an upload is in progress.