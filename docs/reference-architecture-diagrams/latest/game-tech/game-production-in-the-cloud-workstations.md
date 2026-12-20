

# Game production in the cloud: workstations

Publication date: **December 1, 2021 ([Diagram history](diagram-history.md))**

This architecture, which is agnostic of game engine and software, walks through the use of streaming remote workstations with the Amazon DCV protocol. It covers the high-level considerations for the use of cloud development workstations for games.

## Game production in the cloud: workstations diagram
<a name="workstations-diagram"></a>

![Game production in the cloud using streaming remote workstations on AWS.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/game-tech/images/game-production-in-the-cloud-workstations.png)


The following steps describe the architecture.

1. [Amazon DCV](https://docs.aws.amazon.com/dcv/latest/adminguide/) is a streaming protocol that supports 4K, 60 FPS streaming. If you use a browser, you connect using TCP connections, whereas desktop clients can use QUIC over UDP on port 8443 for increased performance.

1. Use [AWS Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/) for a secure connection to network interfaces in the workstations subnets with source network address translation (SNAT).

1. [Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/) provides private DNS for the resources in the VPC, as well as inbound and outbound DNS forwarding.

1. [Directory Service](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/) provides a managed directory service for Microsoft Active Directory so that you can map local game project storage to individual users.

1. Workstations are created using an Amazon Machine Image (AMI) built with [Amazon EC2 Image Builder](https://docs.aws.amazon.com/imagebuilder/latest/userguide/). Images include the Amazon DCV server, developer software, registry changes, and drivers (such as NVIDIA gaming drivers or peripheral drivers). The [AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/buyerguide/) includes common AMIs used for workstations.

1. Fleets of workstations use graphics [Amazon Elastic Compute Cloud](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/) (Amazon EC2) instance types that provide GPUs and are scaled using [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/) groups.

1. You can use a Session Manager Broker to manage Amazon DCV sessions.

1. You host local file storage of projects in [Amazon FSx for Windows File Server](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/). You commit to a separate continuous integration and continuous delivery (CI/CD) pipeline by pushing from local storage to source control.

## Further reading
<a name="workstations-further-reading"></a>

For additional information, see the following resources:
+ [AWS Architecture Icons](https://aws.amazon.com/architecture/icons)
+ [AWS Architecture Center](https://aws.amazon.com/architecture)
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 