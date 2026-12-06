

# Infrastructure security in AWS Context

As a managed service, AWS Context is protected by AWS global network security. For information about AWS security services and how AWS protects infrastructure, see [Security pillar - AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html). For an infrastructure security approach that uses best practices, see [Infrastructure security](https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/infrastructure-security.html) in the * AWS Security Incident Response Guide*.

You use AWS published API calls to access AWS Context through the network. Clients must support Transport Layer Security (TLS) 1.2 or later. We recommend TLS 1.3. Clients must also support cipher suites with perfect forward secrecy (PFS) such as Ephemeral Diffie-Hellman (DHE) or Elliptic Curve Ephemeral Diffie-Hellman (ECDHE). Most modern systems such as Java 7 and later support these modes.

Additionally, requests must be signed by using an access key ID and a secret access key that is associated with an IAM principal. Or you can use the [AWS Security Token Service](https://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html) (AWS STS) to generate temporary security credentials to sign requests.

## Network isolation
<a name="network-isolation"></a>

 AWS Context is accessed over the network through its AWS published API, secured with TLS as described earlier. Access to the service and to the data it returns is governed by IAM and by the access controls of the sources you connect, so that a request receives only the context the requesting identity is authorized to see.

## Service endpoints
<a name="service-endpoints"></a>

You connect to AWS Context through a Regional service endpoint in the Region where your Agent Context resides. Use the endpoint for the Region you operate in, and sign your requests for that Region.