

# WorkSpaces network optimization

WorkSpaces network optimization routes WorkSpaces Applications streaming traffic over the AWS global network when the connection can benefit from reduced latency. WorkSpaces Applications manages this routing automatically. You enable the feature on a stack.

For users who connect from a location that is far from their Region, this feature can reduce latency and improve streaming stability.

WorkSpaces network optimization works with both TCP and UDP streaming traffic.

**Important**  
When you enable WorkSpaces network optimization, WorkSpaces Applications can route streaming traffic through other AWS Regions that are closer to your users. These can include commercial and opt-in Regions that you haven't affirmatively selected. In those Regions, streaming traffic is terminated and processed in memory, and no session content is stored.

## Prerequisites
<a name="network-optimization-prerequisites"></a>

Before you enable WorkSpaces network optimization, make sure that you meet the following prerequisites:
+ Allow the required domains and IP ranges on your firewall. For the full list, see [WorkSpaces network optimization](allowed-domains.md#allowed-domains-wsno).
+ Use a supported WorkSpaces Applications agent version:
  + Windows: Select LATEST or any version dated February 7, 2025 or later.
  + RHEL and Rocky Linux: Select LATEST or any version dated September 5, 2025 or later.
+ Use a supported WorkSpaces Applications client version:
  + macOS native client: 1.2.0 or later
  + Windows native client: 1.2.1581 or later

## Limitations
<a name="network-optimization-limitations"></a>

WorkSpaces network optimization has the following limitations:
+ You cannot enable WorkSpaces network optimization with Federal Information Processing Standards (FIPS).
+ WorkSpaces network optimization is not available when you stream through interface VPC endpoints (AWS PrivateLink). For more information, see [WorkSpaces Applications Interface VPC Endpoints](interface-vpc-endpoints.md).

## Enable WorkSpaces network optimization
<a name="network-optimization-enable"></a>

You enable WorkSpaces network optimization on a stack, under **Streaming experience settings**. For more information about stack settings, see [Create a Stack in Amazon WorkSpaces Applications](set-up-stacks-fleets-install.md).