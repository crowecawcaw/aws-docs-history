

# Import and download interval-level headcount and shrinkage for Scheduling plans in Connect Customer

For Scheduling plans, you can import headcount and shrinkage data at the interval level. Each row covers a 15-minute or 30-minute interval, matching your short-term forecast. To upload this data, choose **Scheduling shrinkage and headcount** from the **Upload data** dropdown on the **Import Data** tab.

## To import headcount and shrinkage data for a Scheduling plan
<a name="how-to-import-scheduling-headcount-shrinkage"></a>

1. Log in to the Connect Customer admin website with an account that has security profile permissions for **Analytics**, **Capacity planning - Edit**.

   For more information, see [Assign permissions](required-optimization-permissions.md).

1. On the Connect Customer navigation menu, select **Analytics and optimization**, **Capacity Planning**.

1. Choose the **Import Data** tab.

1. Choose **Upload data**, and then choose **Scheduling shrinkage and headcount**.

1. In the **Import scheduling interval data** dialog, upload your `.csv` file, and then choose **Upload**.

The upload takes 2 to 5 minutes. If it fails, check that the `FORECAST_GROUP` value in your file matches the name of an existing forecast group.

## CSV field reference for Scheduling plan data
<a name="scheduling-headcount-shrinkage-csv-fields"></a>

Your `.csv` file must have the following columns in this order:
+ `START_INTERVAL_TIMESTAMP`: Required. The start of the interval. Use ISO 8601 format with a UTC offset. For example: `2026-01-01T00:00:00-08:00`.
+ `END_INTERVAL_TIMESTAMP`: Optional. Use the same format as the start. If you omit this field, the row covers one interval. If you include it, the row covers every interval in that range.
+ `FORECAST_GROUP`: Required. Enter the exact name of a forecast group you created. You can add multiple forecast groups in one `.csv` file.
+ `DEMAND_GROUP`: Required if the forecast group has demand groups. Enter the exact name of a demand group that belongs to the forecast group in the same row. Add one row per demand group for each interval. If the forecast group has no demand groups, leave this column empty. For more information about demand groups, see [Multi skill forecasting in Connect Customer](multiskill-forecasting.md).
+ `AVAILABLE_HC`: Required. Enter the number of agents available for that interval. Use zero or a positive number.
+ `IN_OFFICE_SHRINKAGE`: Required. Percentage of agents in the office but not in production mode. For example, they might be in training or meetings. Enter a percentage from 0 to 100, with or without the percent sign. For example: `8%`.
+ `OUT_OFFICE_SHRINKAGE`: Required. Percentage of agents absent from work (for example, no-show or personal time off). Enter a percentage from 0 to 100, with or without the percent sign. The two shrinkage values of a row can't add up to more than 100.

Here is an example of three rows in the file:


| START\_INTERVAL\_TIMESTAMP | END\_INTERVAL\_TIMESTAMP | FORECAST\_GROUP | DEMAND\_GROUP | AVAILABLE\_HC | IN\_OFFICE\_SHRINKAGE | OUT\_OFFICE\_SHRINKAGE | 
| --- | --- | --- | --- | --- | --- | --- | 
| 2026-01-01T00:00:00-08:00 | 2026-01-02T00:00:00-08:00 | FG1 | Cards | 25 | 8% | 12% | 
| 2026-01-01T00:00:00-08:00 |  | FG1 | Loans | 20 | 5% | 7% | 
| 2026-01-01T00:15:00-08:00 |  | FG1 | Loans | 14 | 3% | 5% | 

Each time you upload a file, Connect Customer changes only the intervals that the file lists, and only for the forecast group or demand group on each row. Intervals that the file doesn't list keep the values from your earlier uploads. To remove the values for an interval, upload a row for that interval with the headcount and shrinkage values left empty. An empty row that also has no demand group clears only the values of the forecast group itself, not the values of its demand groups.

If you delete an uploaded file from the list, Connect Customer keeps using the values from that file. To remove them, upload the same rows with the values left empty.

**Include the DEMAND\_GROUP column**  
If your file doesn't have the `DEMAND_GROUP` column, Connect Customer rejects the upload. Download the latest template from the upload dialog.

Check that your file has no errors before you upload it.

## Download your imported headcount and shrinkage
<a name="download-imported-scheduling-data"></a>

You can download the interval-level headcount and shrinkage values that Connect Customer has from your uploads, for example to check them, or to change them and upload them again. The file has the same columns as the upload template.

1. On the **Import Data** tab, choose **Download data**, and then choose **Scheduling shrinkage and headcount**.

1. Choose a **Forecast group**. If the forecast group has demand groups, you can also choose **Demand groups**. If you choose none, or all of them, the file has every demand group of the forecast group.

1. Enter a **Start date** and an **End date** in YYYY-MM-DD format. The end date can't be before the start date.

1. Choose **Download**.

   The following image shows the Download scheduling shrinkage and headcount dialog. It has the Forecast group, Start date, and End date fields, and the Cancel and Download buttons.  
![Fields for forecast group, start date, and end date, with Cancel and Download buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-download-data-modal-scheduling.png)

The file has one row for each interval and each demand group. If the file is too large, the page shows that the download failed because it is too large. Choose a shorter date range or fewer forecast groups or demand groups, and try again. You can't download data while an upload is in progress.