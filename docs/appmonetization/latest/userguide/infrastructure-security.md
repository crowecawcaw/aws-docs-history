

# Infrastructure security in AWS App Monetization

As a managed service, AWS App Monetization is protected by the AWS global network security procedures that are described in the [Amazon Web Services: Overview of Security Processes](https://d0.awsstatic.com/whitepapers/Security/AWS_Security_Whitepaper.pdf) whitepaper.

You use AWS published API calls to access AWS App Monetization through the network. Clients must support TLS 1.2 or later; AWS App Monetization endpoints also accept TLS 1.3 and refuse TLS 1.0 and 1.1. Clients must also support cipher suites with perfect forward secrecy (PFS) such as ECDHE (Elliptic Curve Ephemeral Diffie-Hellman). Most modern systems such as Java 8 and later support these modes.

Requests must be signed by using an access key ID and a secret access key that is associated with an IAM principal. Or you can use the [AWS Security Token Service](https://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html) (AWS STS) to generate temporary security credentials to sign requests.

You can call these API operations from any network location.

The hosted pricing page and billing portal are served to your end users over HTTPS. A session link opens these pages for one end user of one app. It can't reach any other end user's data.