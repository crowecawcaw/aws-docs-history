

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Get started with Amazon EKS

Make sure that you are set up to use Amazon EKS before going through the getting started guides. For more information, see [Set up to use Amazon EKS](setting-up.md).

The following getting started guides create a new Kubernetes cluster in Amazon EKS. If you’re new to Amazon EKS, start with EKS Auto Mode.
+  [Get started with Amazon EKS – EKS Auto Mode](getting-started-automode.md) – This getting started guide helps you to create a cluster with the AWS CLI, the AWS Management Console, or `eksctl`. AWS manages the nodes, storage, and networking components that your applications need, and adds nodes when you deploy applications. To deploy a sample application on an EKS Auto Mode cluster, see [Quickstart: Deploy a web app and store data](quickstart.md).
+  [Get started with Amazon EKS – eksctl](getting-started-eksctl.md) – This getting started guide doesn’t use EKS Auto Mode. It helps you to install all of the required resources to get started with Amazon EKS using `eksctl`, a simple command line utility for creating and managing Kubernetes clusters on Amazon EKS. At the end of the tutorial, you will have a running Amazon EKS cluster that you can deploy applications to.
+  [Get started with Amazon EKS – AWS Management Console and AWS CLI](getting-started-console.md) – This getting started guide doesn’t use EKS Auto Mode. It helps you to create all of the required resources to get started with Amazon EKS using the AWS Management Console and AWS CLI. At the end of the tutorial, you will have a running Amazon EKS cluster that you can deploy applications to. In this guide, you manually create each resource required for an Amazon EKS cluster. The procedures give you visibility into how each resource is created and how they interact with each other.

We also offer the following references:
+ For a collection of hands-on tutorials, see [EKS Cluster Setup](https://community.aws/tags/eks-cluster-setup) on * AWS Community*.
+ For code examples, see [Code examples for Amazon EKS using AWS SDKs](https://docs.aws.amazon.com/code-library/latest/ug/eks_code_examples.html).