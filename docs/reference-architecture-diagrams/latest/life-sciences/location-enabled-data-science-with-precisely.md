

# Location-enabled data science with Precisely on AWS

Publication date: **September 6, 2023 ([Diagram history](diagram-history.md))**

This reference architecture shows how you can deploy Precisely geo addressing capabilities on [Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/) or [Amazon EMR Studio](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-studio.html) to enhance experiments with location-aware data.

## Location-enabled data science with Precisely on AWS diagram
<a name="prec-diagram"></a>

![Architecture for Precisely geo addressing that adds location data to data science experiments.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/life-sciences/images/location-enabled-data-science-with-precisely.png)


The following steps describe the architecture:

1. A schedule in [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/) invokes [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/) at set intervals, such as monthly or quarterly.

1. Lambda starts the compute resources.

1. An [Amazon Elastic Compute Cloud](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/) (Amazon EC2) compute instance starts.

1. Precisely updates its datasets at established intervals. Automatic Data Downloader monitors changes and automatically downloads data from Precisely Data Experience into [Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) (Amazon S3) in several formats, including flat files (.txt, .csv), spatial data (.shp, .tab), and geocoding reference data (.spd).

1. Use Amazon S3 to get the Geo Addressing SDK from Precisely Fulfillment.

1. The reference data downloads to your Amazon S3 bucket.

1. You can now use the reference data and SDK for geo addressing on Amazon SageMaker AI or Amazon EMR Studio.

## Further reading
<a name="prec-further-reading"></a>

For more information, see the following resources:
+  [AWS Architecture Icons](https://aws.amazon.com/architecture/icons) 
+  [AWS Architecture Center](https://aws.amazon.com/architecture/) 
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 
+  [Geo addressing, geocoding, and data enrichment solutions](https://www.precisely.com/solution/geocoding-and-data-enrichment-solutions/) on the Precisely website