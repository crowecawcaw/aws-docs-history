

# Downloading repository usage reports in Amazon ECR Public

Repository usage reports show pull activity for your public repositories. Each report covers your whole registry and includes all of your premium repositories, plus any free repositories that are associated with a premium repository.

Amazon ECR Public generates two types of reports:
+ **Summary** – Pull counts for each image in each repository.
+ **Trends** – Pull counts for each image, broken down by who pulled it and from where, such as the puller's country, cloud provider, and client.

Reports are available at weekly (Monday through Sunday) and monthly (calendar month) granularity. Each report becomes available on the first day of the following period, and Amazon ECR Public keeps reports for 12 months.

For product usage, such as billed revenue, agreements, and renewals, use the reports and dashboards in AWS Marketplace. For more information, see [Seller reports and data feeds](marketplace/latest/userguide/reports-and-data-feed.html) in the *AWS Marketplace Seller Guide*.

## Report fields
<a name="public-premium-usage-reports-fields"></a>


**Repository usage report fields**  

| Field | Description | Report | 
| --- | --- | --- | 
| DATE\_GRANULARITY | The report period: WEEKLY or MONTHLY. | Summary and Trends | 
| DATE\_REFERENCE | The first day of the report period, in YYYY-MM-DD format. | Summary and Trends | 
| REPOSITORY\_NAME | The name of the repository. | Summary and Trends | 
| REPOSITORY\_TYPE | The type of repository: FREE or PREMIUM. | Summary and Trends | 
| ASSOCIATED\_REPOSITORY | The name of the associated free or premium repository. | Summary and Trends | 
| IMAGE\_DIGEST | The digest of the image that was pulled. | Summary and Trends | 
| IMAGE\_TAG | The tag of the image that was pulled, if the pull used a tag. | Summary and Trends | 
| PULL\_COUNT | The number of image pulls. | Summary and Trends | 
| VERSION\_CHECK | The number of requests that checked for a newer version of the image without pulling it. | Summary and Trends | 
| COUNTRY\_CODE | The ISO 3166-1 alpha-2 country code of the puller, such as US. | Trends | 
| CLOUD\_PROVIDER | The cloud provider that the pull came from, if any. | Trends | 
| USER\_AGENT | The client and version that made the pull, such as docker/27.1.1. | Trends | 
| DOMAIN | The email domain of the puller. | Trends | 
| COMPANY\_NAME | The company name of the puller. | Trends | 

## Downloading a usage report
<a name="public-premium-usage-reports-download"></a>

To download reports, your account must have at least one premium repository, and you need permission for the `ecr-public:ListPublisherReports` and `ecr-public:GetDownloadUrlForPublisherReport` actions.

**To download a usage report (AWS Management Console)**

1. Open the Amazon ECR console at [https://console.aws.amazon.com/ecr/repositories](https://console.aws.amazon.com/ecr/repositories).

1. In the navigation pane, choose **Usage reports**.

1. Choose **Weekly** or **Monthly**.

1. Choose the CSV file for the report type and period that you want to download.

**To download a usage report (AWS CLI)**

1. List the available reports with the **list-publisher-reports** command. Specify `SUMMARY` or `TRENDS` for the report type, and `WEEKLY` or `MONTHLY` for the granularity.

   ```
   aws ecr-public list-publisher-reports \
        --report-type TRENDS \
        --granularity WEEKLY \
        --region us-east-1
   ```

1. Get a download URL for a report with the **get-download-url-for-publisher-report** command. Use the `reportId` value from the previous step.

   ```
   aws ecr-public get-download-url-for-publisher-report \
        --report-id {{report-id}} \
        --region us-east-1
   ```

1. Download the report from the `downloadUrl` in the response. The URL expires after 1 hour.