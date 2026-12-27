

# Penetration testing

**Note**  
This guide covers Continuum for penetration testing, which you use in the AWS Continuum console. If you run penetration tests in the AWS Security Agent console or web application, see the [AWS Security Agent User Guide](https://docs.aws.amazon.com/securityagent/latest/userguide/what-is.html) instead. For the differences, see [Comparing Continuum for penetration testing and AWS Security Agent](pt-security-agent-comparison.md).

Continuum for penetration testing is a feature of AWS Continuum. With it, you run autonomous penetration tests against your web applications and APIs. You simulate real-world attacks against domains that you own. For each vulnerability, you get a validated finding, reproducible proof, and a recommended fix.

To test an application, you complete the following tasks:

1. Create an environment for the application.

1. Add and verify the domains that you want to test.

1. Create a penetration test that defines the target URLs, the sign-in credentials, and the network settings for the test.

1. Start a run and review its findings.

**Important**  
Only test applications that you are authorized to test. Run penetration tests against a non-production copy of your application.

**Topics**
+ [Penetration testing concepts](pt-concepts.md)
+ [Getting started with penetration testing](pt-getting-started.md)
+ [Verifying target domains](pt-target-domains.md)
+ [Creating a penetration test](pt-creating-test.md)
+ [Providing test credentials for penetration testing](pt-test-credentials.md)
+ [Running a threat model for a penetration test](pt-threat-modeling.md)
+ [Viewing penetration test findings](pt-viewing-findings.md)
+ [Pausing and resuming a penetration test run](pt-pause-resume.md)
+ [Remediating a penetration test finding](pt-remediating-findings.md)
+ [Revalidating penetration test findings](pt-revalidating-findings.md)
+ [Pricing and billing for penetration testing](pt-pricing.md)
+ [Security Considerations for AWS Continuum and AI assisted penetration testing](pt-security-considerations.md)
+ [Troubleshooting penetration tests](pt-troubleshooting.md)
+ [Comparing Continuum for penetration testing and AWS Security Agent](pt-security-agent-comparison.md)