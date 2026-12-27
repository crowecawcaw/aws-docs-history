

End of support notice: On June 30, 2027, AWS will end support for AMS Advanced. After June 30, 2027, you will no longer be able to access the AMS Advanced console or AMS Advanced resources. For more information, see [AMS Advanced end of support](https://docs.aws.amazon.com/managedservices/latest/userguide/SunsetPlan.html). 

# CloudWatch \| Delete Log Group

Delete Amazon CloudWatch log groups. You must confirm that the 90-day retention period has been met. AMS protected namespaces are excluded from deletion automatically.

**Full classification:** Management \| Log management \| CloudWatch \| Delete log group

## Change Type Details
<a name="ct-3qi98mjax7yt2-MLCd-table"></a>



|  |  | 
| --- |--- |
| Change type ID | ct-3qi98mjax7yt2 | 
| Current version | 1.0 | 
| Expected execution duration | 60 minutes | 
| AWS approval | Required | 
| Customer approval | Not required if submitter | 
| Execution mode | Manual | 

## Additional Information
<a name="management-log-management-cloudwatch-delete-log-group-info"></a>

### Delete CloudWatch Logs log groups (Manual)
<a name="ex-cw-log-group-delete-col"></a>

Use this change type to delete up to 50 log groups in one request. You must confirm that the 90-day retention period has been met. AMS protected namespaces are excluded from deletion automatically.

#### Deleting CloudWatch Logs log groups with the console
<a name="cw-log-group-delete-con"></a>

![Delete CloudWatch Log Group change type details showing ID, manual execution mode, version, classification path, and description.](https://docs.aws.amazon.com/managedservices/latest/ctref/images/guiCwDeleteLGCT.png)


How it works:

1. Navigate to the **Create RFC** page: In the left navigation pane of the AMS console click **RFCs** to open the RFCs list page, and then click **Create RFC**.

1. Choose a popular change type (CT) in the default **Browse change types** view, or select a CT in the **Choose by category** view.
   + **Browse by change type**: You can click on a popular CT in the **Quick create** area to immediately open the **Run RFC** page. Note that you cannot choose an older CT version with quick create.

     To sort CTs, use the **All change types** area in either the **Card** or **Table** view. In either view, select a CT and then click **Create RFC** to open the **Run RFC** page. If applicable, a **Create with older version** option appears next to the **Create RFC** button.
   + **Choose by category**: Select a category, subcategory, item, and operation and the CT details box opens with an option to **Create with older version** if applicable. Click **Create RFC** to open the **Run RFC** page.

1. On the **Run RFC** page, open the CT name area to see the CT details box. A **Subject** is required (this is filled in for you if you choose your CT in the **Browse change types** view). Open the **Additional configuration** area to add information about the RFC.

   In the **Execution configuration** area, use available drop-down lists or enter values for the required parameters. To configure optional execution parameters, open the **Additional configuration** area.

1. When finished, click **Run**. If there are no errors, the **RFC successfully created** page displays with the submitted RFC details, and the initial **Run output**. 

1. Open the **Run parameters** area to see the configurations you submitted. Refresh the page to update the RFC execution status. Optionally, cancel the RFC or create a copy of it with the options at the top of the page.

#### Deleting CloudWatch Logs log groups with the CLI
<a name="cw-log-group-delete-cli"></a>

How it works:

1. Use either the Inline Create (you issue a `create-rfc` command with all RFC and execution parameters included), or Template Create (you create two JSON files, one for the RFC parameters and one for the execution parameters) and issue the `create-rfc` command with the two files as input. Both methods are described here.

1. Submit the RFC: `aws amscm submit-rfc --rfc-id {{ID}}` command with the returned RFC ID.

   Monitor the RFC: `aws amscm get-rfc --rfc-id {{ID}}` command.

To check the change type version, use this command:

```
aws amscm list-change-type-version-summaries --filter Attribute=ChangeTypeId,Value={{CT_ID}}
```
**Note**  
You can use any `CreateRfc` parameters with any RFC whether or not they are part of the schema for the change type. For example, to get notifications when the RFC status changes, add this line, `--notification "{\"Email\": {\"EmailRecipients\" : [\"email@example.com\"]}}"` to the RFC parameters part of the request (not the execution parameters). For a list of all CreateRfc parameters, see the [AMS Change Management API Reference](https://docs.aws.amazon.com/managedservices/latest/ApiReference-cm/API_CreateRfc.html).

*INLINE CREATE*:

Issue the create RFC command with execution parameters provided inline (escape quotes when providing execution parameters inline), and then submit the returned RFC ID. For example, you can replace the contents with something like this:

```
aws amscm create-rfc --change-type-id "ct-3qi98mjax7yt2" --change-type-version "1.0" --title "{{Delete CloudWatch Log Group}}" --execution-parameters "{\"LogGroupNames\": [\"{{lambda/my-test-function}}\",\"{{apigateway/my-test-api}}\"], \"Region\": \"{{us-east-1}}\", \"RetentionPeriodMet\": \"true\", \"Priority\": \"{{Medium}}\"}"
```

*TEMPLATE CREATE*:

1. Output the execution parameters JSON schema for this change type to a file; this example names it DeleteCwLogGroupParams.json:

   ```
   aws amscm get-change-type-version --change-type-id "ct-3qi98mjax7yt2" --query "ChangeTypeVersion.ExecutionInputSchema" --output text > DeleteCwLogGroupParams.json
   ```

1. Modify and save the DeleteCwLogGroupParams file. For example, you can replace the contents with something like this:

   ```
   {
     "LogGroupNames": [
       "lambda/my-test-function",
       "apigateway/my-test-api"
     ],
     "Region": "us-east-1",
     "RetentionPeriodMet": "true",
     "Priority": "Medium"
   }
   ```

1. Output the RFC template JSON file to a file; this example names it DeleteCwLogGroupRfc.json:

   ```
   aws amscm create-rfc --generate-cli-skeleton > DeleteCwLogGroupRfc.json
   ```

1. Modify and save the DeleteCwLogGroupRfc.json file. For example, you can replace the contents with something like this:

   ```
   {
   "ChangeTypeVersion":    "1.0",
   "ChangeTypeId":         "ct-3qi98mjax7yt2",
   "Title":                "{{CW-Log-Group-Delete-RFC}}"
   }
   ```

1. Create the RFC, specifying the DeleteCwLogGroupRfc file and the DeleteCwLogGroupParams file:

   ```
   aws amscm create-rfc --cli-input-json file://DeleteCwLogGroupRfc.json  --execution-parameters file://DeleteCwLogGroupParams.json
   ```

   You receive the ID of the new RFC in the response and can use it to submit and monitor the RFC. Until you submit it, the RFC remains in the editing state and does not start.

#### Tips
<a name="ex-cw-log-group-delete-tip"></a>

To learn more about log groups, see [Working with log groups and log streams](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html) in the *CloudWatch Logs User Guide*.

## Execution Input Parameters
<a name="management-log-management-cloudwatch-delete-log-group-input"></a>

For detailed information about the execution input parameters, see [Schema for Change Type ct-3qi98mjax7yt2](schemas.md#ct-3qi98mjax7yt2-schema-section).

## Example: Required Parameters
<a name="management-log-management-cloudwatch-delete-log-group-ex-min"></a>

```json
{
  "LogGroupNames": [
    "ec2/test-instance-logs"
  ],
  "RetentionPeriodMet": "true",
  "Region": "us-east-1"
}
```

## Example: All Parameters
<a name="management-log-management-cloudwatch-delete-log-group-ex-max"></a>

```json
{
  "LogGroupNames": [
    "lambda/my-test-function",
    "apigateway/my-test-api"
  ],
  "Region": "us-east-1",
  "ResourceDeletionDate": "2024-08-01T00:00:00Z",
  "RetentionPeriodMet": "true",
  "Priority": "Medium"
}
```