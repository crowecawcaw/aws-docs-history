

# What is AWS Continuum?

AWS Continuum helps enterprises defend against security exposures at machine speed. AWS Continuum continuously prioritizes security exposures, correlating vulnerabilities, threats, and exploit activity. It automatically remediates high-priority exposures based on business risk.

Frontier AI models have given attackers new capabilities, such as generating complex exploits from vulnerability disclosures in minutes rather than hours. Security teams already cannot keep up with the volume of findings across their environments, and that volume is now accelerating. Prioritizing which findings matter requires understanding which systems are business-critical, how identities connect to sensitive data, and what an attacker can realistically reach.

With AWS Continuum, you can address security risks at machine speed across your code and your software supply chain. AWS Continuum for code vulnerabilities focuses on finding, validating, and remediating first-party code vulnerabilities. It integrates with GitHub and Amazon S3 for code and context. AWS Continuum for software supply chain checks a software package before you install it and returns an allow or deny decision. It checks each package against a service-managed baseline of malicious packages and the policies and exceptions that you create.

To get started with AWS Continuum, see [Getting started with code vulnerabilities](cv-getting-started.md).

## Features of AWS Continuum
<a name="what-is-continuum-features"></a>

AWS Continuum provides the following features.

Code vulnerabilities  
AWS Continuum finds, validates, and remediates first-party code vulnerabilities across your repositories and uploaded code. For more information, see [Code vulnerabilities](code-vulnerabilities.md).

Software supply chain (preview)  
Continuum for software supply chain checks a software package before you install it and returns an allow or deny decision, so you can block malicious packages. For more information, see [Software supply chain](software-supply-chain.md).

Penetration testing  
AWS Continuum continuously validates exploitability against your environment. For more information, see [Penetration testing](penetration-testing.md).