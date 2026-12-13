

# Software supply chain

**Note**  
AWS Continuum for software supply chain is in preview release and is subject to change.

Use Continuum for software supply chain, a capability of AWS Continuum, to check a software package before you install it. You get an allow or deny decision, so you can block a malicious package before you install it. Continuum for software supply chain evaluates each package against the service-managed malicious-package baseline and the policies and policy exceptions in your account. It records every decision with the evidence behind it.

Continuum for software supply chain denies a package in two cases:
+ A rule in enforce mode matches the package, and no active policy exception suppresses that rule.
+ The malicious-package baseline matches the package, and no exception suppresses the baseline.

In all other cases, it allows the package. It stores each decision with the evidence behind it, so you can see why it allowed or denied a package.

**Topics**
+ [Where protection applies](#software-supply-chain-connect)
+ [Regions and endpoints](#software-supply-chain-regions-endpoints)
+ [Pricing](#software-supply-chain-pricing)
+ [AWS Continuum for software supply chain concepts](sc-concepts.md)
+ [Getting started with Continuum for software supply chain](sc-getting-started.md)
+ [Protecting package installs with the Continuum for software supply chain CLI](sc-cli.md)
+ [Managing supply chain policies](sc-policies.md)
+ [Managing policy exceptions](sc-policy-exceptions.md)
+ [Reviewing package decisions and evidence](sc-decisions.md)
+ [Tagging software supply chain resources](sc-tagging.md)
+ [Troubleshooting AWS Continuum for software supply chain](sc-troubleshooting.md)

## Where protection applies
<a name="software-supply-chain-connect"></a>

Protection applies only to the package installs that you connect to Continuum for software supply chain. The Continuum for software supply chain CLI checks the commands that you run through it. It is not a sandbox, and it does not check installs that run another way. Protection does not apply to a package install that Continuum for software supply chain does not see.

You connect Continuum for software supply chain through the AWS Continuum console, the AWS SDKs and the AWS Command Line Interface (AWS CLI), and the Continuum for software supply chain CLI. There is no separate step to turn on Continuum for software supply chain. The AWS CLI commands start with `aws continuum`, such as `aws continuum create-package-decision`, and the AWS SDKs have a matching operation for each command, such as `CreatePackageDecision`. For an example, see [Request and response](sc-decisions.md#sc-decisions-request-response). For the console steps, see [Getting started with Continuum for software supply chain](sc-getting-started.md).

Continuum for software supply chain checks packages in a set of supported ecosystems. For the list, see [Supported ecosystems](sc-concepts.md#sc-concepts-package-identity-ecosystems).

## Regions and endpoints
<a name="software-supply-chain-regions-endpoints"></a>

You call the Continuum for software supply chain API with requests signed with Signature Version 4 (SigV4), using your AWS credentials. The signing name is `continuum`.

Continuum for software supply chain is available in the following AWS Regions during the preview: US East (N. Virginia) (`us-east-1`), US West (Oregon) (`us-west-2`), and Europe (Frankfurt) (`eu-central-1`).

The API has the following endpoints in each preview Region. Both endpoints are dual-stack and support IPv4 and IPv6.

`continuum.{{region}}.api.aws`  
Configuration operations, such as managing policies and policy exceptions.

`data-continuum.{{region}}.api.aws`  
Decision operations, such as evaluating a package and reading its decision.

Replace {{region}} with the Region code, such as `us-east-1`.

US East (N. Virginia) (`us-east-1`) and US West (Oregon) (`us-west-2`) also have FIPS endpoints:

`continuum-fips.{{region}}.api.aws`  
Configuration operations.

`data-continuum-fips.{{region}}.api.aws`  
Decision operations.

Europe (Frankfurt) (`eu-central-1`) has no FIPS endpoint.

## Pricing
<a name="software-supply-chain-pricing"></a>

For pricing information, see [AWS Continuum pricing](https://aws.amazon.com/continuum/pricing/).