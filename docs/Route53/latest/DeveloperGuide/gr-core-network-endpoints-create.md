

# Creating a core network endpoint

To create a core network endpoint, connect a global resolver to a Cloud WAN core network that you own. After you create the endpoint, the core network's segments can be used as access sources for DNS resolution.

**Note**  
A core network endpoint requires a minimum of two AWS Regions, which must be among the Regions where the global resolver operates (see [Opt-in Region considerations for Route 53 Global Resolver](gr-opt-in-regions.md)).

**Note**  
A core network endpoint supports a maximum of five private IP addresses.

Choose a tab for your preferred method:

------
#### [ Console ]

**To create a core network endpoint**

1. Open the Route 53 Global Resolver console at [https://console.aws.amazon.com/route53globalresolver/](https://console.aws.amazon.com/route53globalresolver/).

1. In the navigation pane, choose **Global resolvers**.

1. Select the global resolver that you want to connect to a core network.

1. Choose the **Core network endpoints** tab, and then choose **Create core network endpoint**.

1. For **Core network**, select the Cloud WAN core network to connect to.

1. Choose **Create core network endpoint**.

After the endpoint is created, you can reference the core network's segments as access sources. For more information about access sources, see [Managing access controls with access sources and tokens in Route 53 Global Resolver](gr-managing-access-controls.md).

------
#### [ CLI ]

You can create and manage core network endpoints with the AWS CLI and the Route 53 Global Resolver API. For more information about the operations you can perform, see [Managing core network endpoints](gr-core-network-endpoints-managing.md). For the command syntax and parameters, see the [Route 53 Global Resolver section of the AWS Command Line Interface Reference](https://docs.aws.amazon.com/cli/latest/reference/route53globalresolver/).

------