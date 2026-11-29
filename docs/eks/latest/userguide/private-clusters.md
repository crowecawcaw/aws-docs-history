

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Deploy private clusters with limited internet access

This topic describes how to deploy an Amazon EKS cluster that is deployed on the AWS Cloud, but doesn’t have outbound internet access. If you have a local cluster on AWS Outposts, see [Create Amazon Linux nodes on AWS Outposts](eks-outposts-self-managed-nodes.md), instead of this topic.

**Note**  
This topic covers data plane egress (nodes and workloads without outbound internet access). To control how egress traffic from the cluster *control plane* reaches your VPC, see [Configuring control plane egress routing](control-plane-egress.md).

If you’re not familiar with Amazon EKS networking, see [De-mystifying cluster networking for Amazon EKS worker nodes](https://aws.amazon.com/blogs/containers/de-mystifying-cluster-networking-for-amazon-eks-worker-nodes). If your cluster doesn’t have outbound internet access, then it must meet the following requirements:

## Cluster architecture requirements
<a name="private-clusters-architecture"></a>
+ Your cluster must pull images from a container registry that’s in your VPC. Alternatively, you can create an interface VPC endpoint for Amazon Elastic Container Registry in your VPC and copy container images to the ECR repository for your nodes to pull from. For more information, see [Copy a container image from one repository to another repository](copy-image-to-repository.md).
+ Your cluster must have endpoint private access enabled. This is required for nodes to register with the cluster endpoint. Endpoint public access is optional. For more information, see [Cluster API server endpoint](cluster-endpoint.md).

## Node requirements
<a name="private-clusters-node"></a>
+ Self-managed Linux and Windows nodes must include the following bootstrap arguments before they’re launched. These arguments bypass Amazon EKS introspection and don’t require access to the Amazon EKS API from within the VPC.

  1. Determine the value of your cluster’s endpoint with the following command. Replace {{my-cluster}} with the name of your cluster.

     ```bash
     aws eks describe-cluster --name my-cluster --query cluster.endpoint --output text
     ```

     An example output is as follows.

     ```bash
     https://EXAMPLE108C897D9B2F1B21D5EXAMPLE.sk1.region-code.eks.amazonaws.com
     ```

  1. Determine the value of your cluster’s certificate authority with the following command. Replace {{my-cluster}} with the name of your cluster.

     ```bash
     aws eks describe-cluster --name my-cluster --query cluster.certificateAuthority --output text
     ```

     The returned output is a long string.

  1. Replace the values of `apiServerEndpoint` and `certificateAuthority` in the NodeConfig object with the values returned in the output from the previous commands. For more information about specifying bootstrap arguments when launching self-managed Amazon Linux 2023 nodes, see [Create self-managed Amazon Linux nodes](launch-workers.md) and [Create self-managed Microsoft Windows nodes](launch-windows-workers.md).
     + For Linux nodes:

       ```bash
       ---
       MIME-Version: 1.0
       Content-Type: multipart/mixed; boundary="BOUNDARY"
       
       --BOUNDARY
       Content-Type: application/node.eks.aws
       
       ---
       apiVersion: node.eks.aws/v1alpha1
       kind: NodeConfig
       spec:
         cluster:
           name: my-cluster
           apiServerEndpoint: https://EXAMPLE108C897D9B2F1B21D5EXAMPLE.sk1.region-code.eks.amazonaws.com
           certificateAuthority: Y2VydGlmaWNhdGVBdXRob3JpdHk=
           ...
       ```

       For additional arguments, see the [bootstrap script](https://github.com/awslabs/amazon-eks-ami/blob/main/templates/al2/runtime/bootstrap.sh) on GitHub.
     + For Windows nodes:
**Note**  
If you’re using custom service CIDR, then you need to specify it using the `-ServiceCIDR` parameter. Otherwise, the DNS resolution for Pods in the cluster will fail.

       ```bash
       -APIServerEndpoint cluster-endpoint -Base64ClusterCA certificate-authority
       ```

       For additional arguments, see [Bootstrap script configuration parameters](eks-optimized-windows-ami.md#bootstrap-script-configuration-parameters).
+ Your cluster’s `aws-auth` `ConfigMap` must be created from within your VPC. For more information about creating and adding entries to the `aws-auth` `ConfigMap`, enter `eksctl create iamidentitymapping --help` in your terminal. If the `ConfigMap` doesn’t exist on your server, `eksctl` will create it when you use the command to add an identity mapping.

## Pod requirements
<a name="private-clusters-pod"></a>
+  **Pod Identity** - Pods configured with EKS Pod Identity acquire credentials from the EKS Auth API. If there is no outbound internet access, you must create and use a VPC endpoint for the EKS Auth API: `com.amazonaws.region-code.eks-auth`. For more information about the EKS and EKS Auth VPC endpoints, see [Access Amazon EKS using AWS PrivateLink](vpc-interface-endpoints.md).
+  **IRSA** - Pods configured with [IAM roles for service accounts](iam-roles-for-service-accounts.md) acquire credentials from an AWS Security Token Service (AWS STS) API call. If there is no outbound internet access, you must create and use an AWS STS VPC endpoint in your VPC. Most AWS `v1` SDKs use the global AWS STS endpoint by default (`sts.amazonaws.com`), which doesn’t use the AWS STS VPC endpoint. To use the AWS STS VPC endpoint, you might need to configure your SDK to use the regional AWS STS endpoint (`sts.{{region-code}}.amazonaws.com`). For more information, see [Configure the AWS Security Token Service endpoint for a service account](configure-sts-endpoint.md).

  To set up IRSA, you also need to reach the cluster’s OIDC discovery/JWKS endpoint from inside the VPC. For example, you reach it when you create the cluster’s IAM OIDC identity provider or run your own token validators. If there is no outbound internet access, create and use a VPC endpoint for the cluster OIDC endpoint: `com.amazonaws.{{region-code}}.oidc-eks`. This is separate from the AWS STS VPC endpoint. STS fetches the cluster’s JWKS from within AWS, so the OIDC endpoint privatizes your VPC-originated OIDC traffic, while the STS endpoint privatizes the `AssumeRoleWithWebIdentity` call. For more information, see [Access the cluster OIDC endpoint using AWS PrivateLink](vpc-interface-endpoints.md#oidc-vpc-interface-endpoints).
+ Your cluster’s VPC subnets must have a VPC interface endpoint for any AWS services that your Pods need access to. For more information, see [Access an AWS service using an interface VPC endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html). Some commonly-used services and endpoints are listed in the following table. For a complete list of endpoints, see [AWS services that integrate with AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/aws-services-privatelink-support.html) in the [AWS PrivateLink Guide](https://docs.aws.amazon.com/vpc/latest/privatelink/).

  We recommend that you [enable private DNS names](https://docs.aws.amazon.com/vpc/latest/privatelink/interface-endpoints.html#enable-private-dns-names) for your VPC endpoints, that way workloads can continue using public AWS service endpoints without issues.


<table>
<thead>
  <tr><th>Service</th><th>Endpoint</th></tr>
</thead>
<tbody>
  <tr><td>Amazon EC2</td><td>com.amazonaws.{{region-code}}.ec2</td></tr>
  <tr><td>Amazon Elastic Container Registry (for pulling container images)</td><td>com.amazonaws.{{region-code}}.ecr.api, com.amazonaws.{{region-code}}.ecr.dkr, and com.amazonaws.{{region-code}}.s3</td></tr>
  <tr><td>Amazon Application Load Balancers and Network Load Balancers</td><td>com.amazonaws.{{region-code}}.elasticloadbalancing</td></tr>
  <tr><td>(Optional) AWS X-Ray (required for tracing sent to AWS X-Ray)</td><td>com.amazonaws.{{region-code}}.xray</td></tr>
  <tr><td>(Optional) Amazon SSM (required for the SSM Agent for node management tasks. Alternative to SSH)</td><td>com.amazonaws.{{region-code}}.ssm</td></tr>
  <tr><td>Amazon CloudWatch Logs (required for node and pod logs sent to Amazon CloudWatch Logs)</td><td>com.amazonaws.{{region-code}}.logs</td></tr>
  <tr><td> AWS Security Token Service (required when using IAM roles for service accounts)</td><td>com.amazonaws.{{region-code}}.sts</td></tr>
  <tr><td>Amazon EKS cluster OIDC endpoint (required to set up IAM roles for service accounts from inside the VPC)</td><td>com.amazonaws.{{region-code}}.oidc-eks</td></tr>
  <tr><td>Amazon EKS Auth (required when using Pod Identity associations)</td><td>com.amazonaws.{{region-code}}.eks-auth</td></tr>
  <tr><td>Amazon EKS</td><td>com.amazonaws.{{region-code}}.eks</td></tr>
  <tr><td>Amazon Route 53</td><td>com.amazonaws.route53</td></tr>
  <tr><td>(Optional) AWS Certificate Manager (required for the AWS Load Balancer Controller to discover ACM certificates from Ingress hostnames)</td><td>com.amazonaws.{{region-code}}.acm</td></tr>
</tbody>
</table>

**Note**  
Create the `com.amazonaws.{{region-code}}.s3` endpoint in the Amazon ECR row of the preceding table as a gateway endpoint, not an interface endpoint.
+ Any self-managed nodes must be deployed to subnets that have the VPC interface endpoints that you require. If you create a managed node group, the VPC interface endpoint security group must allow the CIDR for the subnets, or you must add the created node security group to the VPC interface endpoint security group.
+  **EFS storage** - If your Pods use Amazon EFS volumes, then before deploying the [Store an elastic file system with Amazon EFS](efs-csi.md), the driver’s [kustomization.yaml](https://github.com/kubernetes-sigs/aws-efs-csi-driver/blob/master/deploy/kubernetes/overlays/stable/kustomization.yaml) file must be changed to set the container images to use the same AWS Region as the Amazon EKS cluster.
+ If you use the EKS Optimized AMI, you should enable the `ec2` endpoint in the table above. Alternatively, you can manually set the Node DNS name. The optimized AMI uses EC2 APIs to set the node DNS name automatically.
+ You can use the [AWS Load Balancer Controller](aws-load-balancer-controller.md) to deploy AWS Application Load Balancers (ALB) and Network Load Balancers to your private cluster. When deploying it, you should use [command line flags](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/configurations/#controller-command-line-flags) to set `enable-shield`, `enable-waf`, and `enable-wafv2` to false. To use [certificate discovery](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/cert_discovery/#discover-via-ingress-rule-host) with hostnames from Ingress objects in a private cluster, create an interface VPC endpoint for AWS Certificate Manager (ACM) so that the controller can reach ACM.

  The controller supports network load balancers with IP targets, which are required for use with Fargate. For more information, see [Route application and HTTP traffic with Application Load Balancers](alb-ingress.md) and [Create a network load balancer](network-load-balancing.md#network-load-balancer).
+  [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/cloudprovider/aws/README.md) is supported. When deploying Cluster Autoscaler Pods, make sure that the command line includes `--aws-use-static-instance-list=true`. For more information, see [Use Static Instance List](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/cloudprovider/aws/README.md#use-static-instance-list) on GitHub. The worker node VPC must also include the AWS STS VPC endpoint and autoscaling VPC endpoint.
+ Some container software products use API calls that access the AWS Marketplace Metering Service to monitor usage. Private clusters do not allow these calls, so you can’t use these container types in private clusters.
+ Amazon EKS add-ons from independent software vendors (ISVs) pull their container images from an Amazon ECR repository that AWS Marketplace manages in the US East (N. Virginia) Region (`us-east-1`), whatever Region your cluster is in. The Amazon ECR and Amazon S3 VPC endpoints for your cluster’s Region don’t serve image pulls from another Region. As a result, in a private cluster outside `us-east-1`, these add-ons can’t pull their images. To use these add-ons, also create interface VPC endpoints with private DNS names enabled for the `us-east-1` services `com.amazonaws.us-east-1.ecr.api`, `com.amazonaws.us-east-1.ecr.dkr`, and `com.amazonaws.us-east-1.s3`. Amazon ECR stores image layers in Amazon S3, so the image pull also needs the Amazon S3 endpoint. For more information about the permissions and other requirements for endpoints in another Region, see [Cross-Region enabled AWS services](https://docs.aws.amazon.com/vpc/latest/privatelink/aws-services-cross-region-privatelink-support.html) in the AWS PrivateLink Guide. Alternatively, copy the vendor’s images to an Amazon ECR repository in your cluster’s Region, and install the vendor’s software from that repository instead of as an Amazon EKS add-on.