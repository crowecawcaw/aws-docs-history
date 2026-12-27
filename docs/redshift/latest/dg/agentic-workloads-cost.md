

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Control cost

One question to an agent can turn into many queries, and agent usage can grow quickly and unpredictably. On Amazon Redshift Serverless, that usage translates into compute charges, and on a provisioned cluster it consumes capacity that other workloads need. Set cost limits before you give agents access, so that a spike stops at a boundary that you chose.

## Set usage limits and alarms on the agent workload
<a name="agentic-workloads-cost-set-usage-limits-and-alarms-on"></a>

Use usage limits on a provisioned cluster, or usage limits on an Amazon Redshift Serverless workgroup, to log, alert on, or stop usage that exceeds a threshold. On a provisioned cluster, usage limits apply to features such as concurrency scaling and Amazon Redshift Spectrum. On Amazon Redshift Serverless, you set the limit for a day, week, or month. For more information, see [Setting a usage limit on a cluster](https://docs.aws.amazon.com/redshift/latest/mgmt/rs-mgmt-set-limit-cluster.html) for provisioned clusters and [Setting usage limits](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-workgroup-max-rpu.html) for Amazon Redshift Serverless in the *Amazon Redshift Management Guide*.

## Cap the maximum capacity of an Amazon Redshift Serverless workgroup used by agents
<a name="agentic-workloads-cost-cap-the-maximum-capacity-of-an"></a>

Set a maximum Redshift Processing Unit (RPU) value on the agent workgroup so that a burst of agent queries can't scale compute without a limit. Amazon Redshift Serverless always enforces the maximum capacity, even when AI-driven scaling would add capacity to meet your price-performance target. When the workgroup reaches this maximum, Amazon Redshift Serverless doesn't add more RPUs. Agent queries might take longer to complete, but compute never grows beyond the maximum. For more information, see [Compute capacity for Amazon Redshift Serverless](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-capacity.html) in the *Amazon Redshift Management Guide*.