

# Infrastructure security in AWS Assurance

As a managed service, AWS Assurance is protected by the AWS global network security procedures that are described in the [Amazon Web Services: Overview of Security Processes](https://d0.awsstatic.com/whitepapers/Security/AWS_Security_Whitepaper.pdf) whitepaper.

You use AWS published API calls to access AWS Assurance through the network. Clients must support Transport Layer Security (TLS) 1.0 or later. We recommend TLS 1.2 or later. Clients must also support cipher suites with perfect forward secrecy (PFS) such as Ephemeral Diffie-Hellman (DHE) or Elliptic Curve Ephemeral Diffie-Hellman (ECDHE). Most modern systems such as Java 7 and later support these modes.

Additionally, requests must be signed using an access key ID and a secret access key that is associated with an IAM principal. Or you can use the [AWS Security Token Service](https://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html) (AWS STS) to generate temporary security credentials to sign requests.

AWS Assurance supports VPC interface endpoints powered by AWS PrivateLink. You can use interface VPC endpoints to keep all network traffic between your VPC and AWS Assurance within the AWS network, without traversing the public internet. For more information, see [AWS Assurance and interface VPC endpoints (AWS PrivateLink)](vpc-interface-endpoints.md).