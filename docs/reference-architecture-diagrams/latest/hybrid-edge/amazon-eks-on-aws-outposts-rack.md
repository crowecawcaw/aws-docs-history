

# Amazon EKS on AWS Outposts rack

Publication date: **October 31, 2022 ([Diagram history](diagram-history.md))**

With this architecture, you can deploy [Amazon Elastic Kubernetes Service](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) (Amazon EKS) on an [AWS Outposts](https://docs.aws.amazon.com/outposts/latest/userguide/what-is-outposts.html) rack. The cluster control plane runs in the parent AWS Region and connects to self-managed nodes on the Outpost through the service link. A local gateway connects the nodes to your on-premises network.

## Amazon EKS on AWS Outposts rack diagram
<a name="eks-diagram"></a>

![Amazon EKS control plane in the Region links to self-managed nodes on AWS Outposts. A local gateway links them on premises.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/hybrid-edge/images/amazon-eks-on-aws-outposts-rack.png)


The following steps describe the architecture:

1. Make sure that the service link, the network connection between your Outpost and its parent Region, is reliable. Use highly available, low-latency connectivity, such as [AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html).

1. Create a private Amazon EKS cluster control plane in the Region. Choose the subnets in the Region where Amazon EKS places its managed elastic network interfaces (ENIs).

1. For private subnets without a path to the internet, create VPC endpoints for [Amazon Elastic Compute Cloud](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) (Amazon EC2), [Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) (Amazon S3), and [Amazon Elastic Container Registry](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) (Amazon ECR). Depending on which other AWS services you plan to use, you might need additional endpoints.

1. Create self-managed Amazon EKS nodes on your Outpost. For information about prerequisites, see [Create Amazon Linux nodes on AWS Outposts](https://docs.aws.amazon.com/eks/latest/userguide/eks-outposts-self-managed-nodes.html).

1. Expose Amazon EKS nodes to your local network through a local gateway (LGW). For more information, see [Local gateways](https://docs.aws.amazon.com/outposts/latest/userguide/outposts-local-gateways.html).

1. Use [AWS Identity and Access Management](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) (IAM) to manage user and role access to your cluster.

1. AWS Outposts supports [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) metrics. For a list of supported metrics, see [CloudWatch metrics for AWS Outposts](https://docs.aws.amazon.com/outposts/latest/userguide/outposts-cloudwatch-metrics.html).

## Further reading
<a name="eks-further-reading"></a>

For additional information, see the following resources:
+  [AWS Architecture Icons](https://aws.amazon.com/architecture/icons) 
+  [AWS Architecture Center](https://aws.amazon.com/architecture/) 
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 
+  [AWS Outposts](https://aws.amazon.com/outposts/) 