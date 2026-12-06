

# What is an Amazon S3 Storage Lens for Tables export manifest?

Amazon S3 Storage Lens for Tables daily metrics exports in general purpose buckets may be split into multiple files due to the large amount of data aggregated. The manifest file `manifest.json` describes where the metrics export files for that day are located. Whenever a new export is delivered, it's accompanied by a new manifest. Each manifest provides metadata and other basic information about the export.

Unlike Amazon S3 Storage Lens for general purpose buckets, which uses a single metrics report, Amazon S3 Storage Lens for Tables delivers two reports per day: a metrics report and a maintenance events report. The manifest describes both. The manifest information includes the following properties:
+  `sourceAccountId` – The account ID of the configuration owner.
+  `configId` – A unique identifier for the dashboard.
+  `destinationBucket` – The destination bucket Amazon Resource Name (ARN) that the metrics export is placed in.
+  `reportVersion` – The version of the export.
+  `reportDate` – The date of the report.
+  `reportFormat` – The format of the report.
+  `metricReportSchema` – The schema of the metrics report.
+  `eventReportSchema` – The schema of the maintenance events report.
+  `metricReportFiles` – The list of metrics report files in the destination bucket.
+  `eventReportFiles` – The list of maintenance events report files in the destination bucket.

Manifest destination path example:

```xml
DestinationPrefix/StorageLensTables/{{111122223333}}/{{example-dashboard-configuration-id}}/V_1/manifests/dt=2025-11-03/manifest.json
```

The following example shows a `manifest.json` file for an Amazon S3 Storage Lens for Tables metrics export:

```json
{
   "sourceAccountId": "{{111122223333}}",
   "configId": "{{example-dashboard-configuration-id}}",
   "destinationBucket": "arn:aws:s3:::{{{{amzn-s3-demo-destination-bucket}}}}",
   "reportVersion": "V_1",
   "reportDate": "2025-11-03",
   "reportFormat": "CSV",
   "metricReportSchema": "version_number,configuration_id,report_date,aws_account_number,aws_region,storage_class,int_access_tier,record_type,record_value,table_bucket_name,table_namespace,table_name,metric_name,metric_value",
   "eventReportSchema": "version_number,configuration_id,report_date,aws_account_number,aws_region,storage_class,table_bucket_name,table_namespace,table_name,event_type,event",
   "metricReportFiles": [
        {
            "key": "DestinationPrefix/StorageLensTables/111122223333/example-dashboard-configuration-id/V_1/reports/dt=2025-11-03/metrics/EXAMPLE1234-56ab-78cd-90ef-EXAMPLE11111.csv",
            "size": 1603959,
            "md5Checksum": "2177e775870def72b8d84febe1ad3574"
        }
   ],
   "eventReportFiles": [
        {
            "key": "DestinationPrefix/StorageLensTables/111122223333/example-dashboard-configuration-id/V_1/reports/dt=2025-11-03/events/EXAMPLE1234-56ab-78cd-90ef-EXAMPLE11112.csv",
            "size": 131332,
            "md5Checksum": "4444e775870def72b8d84febe1ad3222"
        }
   ]
}
```

You can configure your metrics export to be generated as part of your dashboard configuration in the Amazon S3 console or by using the AWS CLI and SDKs.