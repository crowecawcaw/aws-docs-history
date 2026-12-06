

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Capacity and billing

Amazon Redshift Serverless with express configuration runs on a fixed base of 64 Redshift Processing Units (RPUs) that the service sets and manages. You don't configure base capacity. You can optionally set a maximum capacity from 64 to 1024 RPUs, in multiples of 8, with the `UpdateExpressConfiguration` API operation. If you don't set a maximum capacity, capacity scales up to 512 RPUs.

Pricing is the same as Amazon Redshift Serverless. You pay for compute in RPU-hours, billed for each second, with a 60-second minimum. Your existing Amazon Redshift Serverless reservations apply. You pay only while your queries run and nothing while the endpoint is idle. For the current rates, see [Amazon Redshift pricing](https://aws.amazon.com/redshift/pricing/).

**Important**  
You're billed while your queries run. Setting a higher maximum capacity can increase your charges.

For more information about Amazon Redshift Serverless billing, see [Billing for Amazon Redshift Serverless](serverless-billing.md).