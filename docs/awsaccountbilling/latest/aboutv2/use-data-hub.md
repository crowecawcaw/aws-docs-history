

# When to use Data Hub for resource-level cost analysis

Connect Data Hub when you want AWS Ops Agent for FinOps to answer questions that need an individual resource, hourly detail, or a field such as a resource identifier, a cost allocation tag, or a usage quantity. Without Data Hub, AWS Ops Agent for FinOps continues to answer questions at the service and account level by using AWS Cost Explorer and other AWS APIs.

Data Hub and AWS Data Exports work with the same cost and usage data. The following table shows when to use each one.


| Use Data Hub to | Use AWS Data Exports to | 
| --- | --- | 
| Have AWS Ops Agent for FinOps query resource-level data for you | Export your cost and usage data to Amazon S3 | 
| Skip setting up an export or building a pipeline | Apply your own transformations | 
|  | Join your cost data with data from outside AWS | 
|  | Load the data into your data warehouse and business intelligence (BI) tools | 

Data Hub doesn't read your existing Data Exports and doesn't change them.

Your existing Data Exports keep running with the same fields, values, and delivery.