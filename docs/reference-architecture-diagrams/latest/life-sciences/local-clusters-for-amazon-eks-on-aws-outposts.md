

# Local clusters for Amazon EKS on AWS Outposts

Publication date: **June 2, 2023 ([Diagram history](diagram-history.md))**

This reference architecture diagram helps you deploy a local cluster for [Amazon Elastic Kubernetes Service](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) (Amazon EKS) on [AWS Outposts](https://docs.aws.amazon.com/outposts/latest/userguide/what-is-outposts.html).

## Local clusters for Amazon EKS on AWS Outposts diagram
<a name="eksoc-diagram"></a>

![Reference architecture diagram showing how to deploy a local cluster for Amazon EKS on AWS Outposts.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/life-sciences/images/local-clusters-for-amazon-eks-on-aws-outposts.png)


The following steps describe the architecture:

1. Make sure that you have a reliable network connection between AWS Outposts and its parent Region. Use highly available, low-latency connectivity, such as [AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html).

1. Create the Amazon EKS [local cluster VPC and its required constructs](https://docs.aws.amazon.com/eks/latest/userguide/eks-outposts-vpc-subnet-requirements.html).

1. Create a [local Amazon EKS cluster](https://aws.amazon.com/blogs/containers/fully-private-local-clusters-for-amazon-eks-on-aws-outposts-powered-by-vpc-endpoints/), specifying the Kubernetes control plane subnet on AWS Outposts.

1. Create [self-managed Amazon EKS nodes](https://docs.aws.amazon.com/eks/latest/userguide/eks-outposts-self-managed-nodes.html) on AWS Outposts, following the recommended [prerequisites for local clusters](https://docs.aws.amazon.com/eks/latest/userguide/eks-outposts-local-cluster-create.html).

1. Allow administrative access from the on-premises network to the Amazon EKS cluster endpoint by using the local gateway (LGW). For more information, see [Local gateway basics](https://docs.aws.amazon.com/outposts/latest/userguide/outposts-local-gateways.html).

1. Review the [network disconnect considerations](https://docs.aws.amazon.com/eks/latest/userguide/eks-outposts-network-disconnects.html) for local clusters for Amazon EKS on AWS Outposts.

**Note**  
Local clusters for Amazon EKS are available only on [AWS Outposts racks](https://aws.amazon.com/outposts/rack/).

## Further reading
<a name="eksoc-further-reading"></a>

For more information, see the following resources:
+  [AWS Architecture Icons](https://aws.amazon.com/architecture/icons) 
+  [AWS Architecture Center](https://aws.amazon.com/architecture/) 
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 