

# CSV reports

You can download csv reports in the **Reports** page. There are three preset reports ready to download.
+ **Monthly carbon emissions**: This report offers monthly carbon data, both MBM and LBM, with details by AWS Region, service, emissions scope, and carbon-free energy savings.
+ **Annual carbon emissions**: This report offers yearly carbon data, both MBM and LBM, with details by AWS Region, service, emissions scope, and carbon-free energy savings.
+ **Annual water allocation**: This report offers yearly water withdrawals data with details by AWS Region and service.

**To download a preset report**

1. Select the circle left of the report name and click **Download**.

1. You will be prompted to select a timeframe for the report. If you intend to make year over year comparisons, please select all months in a given year to ensure it is comparable.

You can also create a custom report by clicking **Download custom report** on the top right of the **Reports** page. You can configure which fields to include in the report, the granularity, and any filters you want to apply.

The columns available to select vary depending on the parameters you have set up for your report. For example, if you choose to aggregate data at the yearly granularity, the column usage\_year will be available, but not usage\_month or usage\_quarter. If you want the most granularity, aggregate by month.

If you want to see the carbon per usage account under a given payer account, you can use the AWS Sustainability API or create a Data Export.

## To open a csv report in a spreadsheet
<a name="csv-report-numbers"></a>

All csv reports, preset and custom, use the same number format in every language and region. Commas separate fields, periods mark decimals (for example, 1234.56), and numbers have no thousands separators.

In some regions, spreadsheet applications use commas for decimals and periods to group thousands. If your spreadsheet uses these settings, values may not display correctly when you open the file directly. For example, 1234.56 may appear as 123456, and values below 1 may be left out of totals. To avoid this, import the file and set the decimal separator to a period (.). To check your import, compare a column total with the value shown in the console.