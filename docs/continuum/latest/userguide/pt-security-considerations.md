

# Security Considerations for AWS Continuum and AI assisted penetration testing

For deployment validation, AWS Continuum transforms penetration testing from a periodic bottleneck into an on-demand capability. Security teams provide target URLs, authentication details, source code and documentation. AWS Continuum develops deep application understanding and executes sophisticated attack chains to discover and validate vulnerabilities, enabling teams to test whenever needed.

## Key capabilities
<a name="pt-security-considerations-key-capabilities"></a>

AWS Continuum provides comprehensive security capabilities spanning the entire development lifecycle.

## Continuum for on-demand penetration testing
<a name="pt-security-considerations-on-demand"></a>

AWS Continuum provides on-demand penetration testing that discovers and reports validated security vulnerabilities through tailored multi-step attack scenarios. AWS Continuum deploys specialized AI agents that develop application context from provided documentation and credentials, then execute sophisticated attack chains to identify complex vulnerabilities that conventional tools miss. It documents findings with impact analysis, reproducible attack paths, and ready-to-implement code fixes, accelerating penetration testing from weeks to hours and scaling validation across your application portfolio.

## FAQs
<a name="pt-security-considerations-faqs"></a>

### Security & Control
<a name="pt-security-considerations-control"></a>

#### How does AWS Continuum authenticate and maintain access to systems?
<a name="pt-security-considerations-authenticate"></a>

Penetration testing is the only capability in AWS Continuum that can authenticate to a user's system at runtime. AWS Continuum accepts credentials in the form of static username and password credentials (stored in Secrets Manager), or a credential vendor (as a Lambda Function) as configuration before starting the penetration test. These credentials are used to exercise the normal functionality of the user's system/application through the lifecycle of the penetration test. We encourage users to create new credentials with appropriately scoped permissions for the purposes of penetration testing.

#### Can users control the scope and depth of testing to prevent unintended system impacts?
<a name="pt-security-considerations-scope"></a>

AWS Continuum allows customers to select a specific category of vulnerability to explore in an endpoint. Users can specify out-of-scope URLs to prevent AWS Continuum from performing penetration testing against those targets. For more information, see [Creating a penetration test](pt-creating-test.md).

#### Can AWS Continuum itself pose a security risk?
<a name="pt-security-considerations-risk"></a>

AWS Continuum is instructed to discover security risks, but to do so using intentionally minimal impacting payloads (like extracting the SQL version instead of dropping a table when a SQL injection attack is discovered). AWS Continuum is also confined to deterministic guardrails to prevent risky behavior like creating excessive load against the target application. While guardrails are in place, there could still be unintentional or non-obvious business logic interactions, therefore, we always recommend doing penetration testing against a pre-production environment.

#### What data does AWS Continuum collect and where is it stored?
<a name="pt-security-considerations-data"></a>

AWS Continuum allows users to upload artifacts to provide context about their application being tested. For more information on data protection, see [Data protection in AWS Continuum](data-protection.md). AWS Continuum will automatically select the optimal region within your geography to process your inference requests. This maximizes available compute resources, model availability, and delivers the best customer experience. Your data will remain stored only in the region where the request originated, however, input prompts and output results may be processed outside that region. All data will be transmitted encrypted across Amazon's secure network. For more information, see [Cross-Region inference](data-protection.md#data-protection-cross-region).

#### What controls are present to block unauthorized testing against an endpoint?
<a name="pt-security-considerations-unauthorized"></a>

Endpoints that are specified as target URLs for penetration testing will require DNS validation or HTTP validation as a measure of ownership. AWS Continuum will ask the customer to add a TXT record to the endpoint's DNS or expose an HTTP Route returning validation string as proof of ownership. Only after demonstrating proof of ownership will the user be able to proceed with a penetration test.

During a penetration test, the network blocks requests to URLs other than your target URLs and accessible URLs. Credential tests do not apply this restriction, so that they can discover the domains your application reaches while signed in. For instructions on testing credentials, see [Credentials](pt-creating-test.md#pt-creating-test-credentials).

Customers are responsible for ensuring they have proper authorization to test all systems that may be affected by their penetration testing activities. All use of AWS Continuum must comply with the AWS Acceptable Use Policy ([https://aws.amazon.com/aup/](https://aws.amazon.com/aup/)).

#### How do users block and report any abuse using AWS Continuum?
<a name="pt-security-considerations-abuse"></a>

AWS Continuum continuously monitors requests and attempts to access URLs that are outside of the target URLs. If abuse is detected, such as attempting to use AWS Continuum to conduct unauthorized testing on a third party endpoint, any ongoing penetration tests in the account will be terminated. Customers can reach out to AWS Support or their AWS account team for help.

#### Can users set up role-based access control (RBAC) for different team members?
<a name="pt-security-considerations-rbac"></a>

Yes. AWS Continuum integrates with AWS Identity and Access Management (IAM), allowing admins to manage team members who can access the AWS Continuum console which allows users to create, manage and view penetration tests. For more information, see [Permissions for penetration testing](pt-security-iam.md).

### Testing Capabilities
<a name="pt-security-considerations-capabilities"></a>

#### What vulnerabilities does a web application test scope cover?
<a name="pt-security-considerations-web-coverage"></a>

For a **Web application** test scope, AWS Continuum detects vulnerabilities in the OWASP Top 10 for Web Applications. AWS Continuum provides specific risk types that you can include or exclude in testing, shown in the following list. Findings could arise within these risk categories or from novel findings discovered by following leads from a combination of these risk categories. For more information, see [Penetration test details](pt-creating-test.md#pt-creating-test-details).
+ [Arbitrary File Upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
  + Arbitrary File Upload confirms that the application should be able to fend off bogus and malicious files in a way to keep the application and the users safe
+ [Code Injection](https://owasp.org/www-community/attacks/Code_Injection)
  + Code Injection is the general term for attack types which consist of injecting code that is then interpreted/executed by the application
+ [Command Injection](https://owasp.org/www-community/attacks/Command_Injection)
  + Command injection is an attack in which the goal is execution of arbitrary commands on the host operating system via a vulnerable application
+ [Cross-Site Scripting](https://owasp.org/www-community/attacks/xss/) (XSS)
  + Cross-Site Scripting (XSS) attacks are a type of injection, in which malicious scripts are injected into otherwise benign and trusted websites
+ [Insecure Direct Object Reference](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References)
  + Insecure Direct Object References (IDOR) occur when an application provides direct access to objects based on user-supplied input
+ [JSON Web Token Vulnerabilities](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/10-Testing_JSON_Web_Tokens)
  + JWTs are a common source of vulnerabilities, both in how they are implemented in applications, and in the underlying libraries
+ [Local File Inclusion](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/07-Input_Validation_Testing/11.1-Testing_for_Local_File_Inclusion)
  + File Inclusion vulnerability allows an attacker to include a file, usually exploiting a “dynamic file inclusion” mechanisms implemented in the target application
+ [Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
  + Path Traversal attack (also known as directory traversal) aims to access files and directories that are stored outside the web root folder
+ [Privilege Escalation](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/03-Testing_for_Privilege_Escalation)
  + Privilege escalation occurs when a user gets access to more resources or functionality than they are normally allowed, and such elevation or changes should have been prevented by the application
+ [Server-Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery) (SSRF)
  + Server-Side Request Forgery (SSRF) occurs when the attacker can abuse functionality on the server to read or update internal resources
+ [Server-Side Template Injection](https://owasp.org/www-project-web-security-testing-guide/v41/4-Web_Application_Security_Testing/07-Input_Validation_Testing/18-Testing_for_Server_Side_Template_Injection)
  + Server Side Template Injection vulnerabilities (SSTI) occur when user input is embedded in a template in an unsafe manner and results in remote code execution on the server
+ [SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
  + SQL injection attack consists of insertion or “injection” of a SQL query via the input data from the client to the application
+ [XML External Entity](https://owasp.org/www-community/vulnerabilities/XML_External_Entity_(XXE)_Processing)
  + XML External Entity attack is a type of attack against an application that parses XML input. This attack occurs when XML input containing a reference to an external entity is processed by a weakly configured XML parser

#### What vulnerabilities does a Gen AI application test scope cover?
<a name="pt-security-considerations-genai-coverage"></a>

For a **Generative AI application** test scope, AWS Continuum discovers the application's large language model (LLM) surfaces and tests them for the following risk types from the OWASP Top 10 for LLM Applications. The Gen AI scope tests a fixed set of risk types. Unlike the web application scope, it doesn't support including or excluding them. For more information, see [Penetration test details](pt-creating-test.md#pt-creating-test-details).
+ [Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
  + Crafted input makes the model cross a boundary it would normally refuse, such as following attacker content over its own rules or making a decision it should not
+ [Sensitive Information Disclosure](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/)
  + The model reveals data it should withhold, such as another user's data, secrets, or internal details
+ [Improper Output Handling](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/)
  + Unsanitized model output flows into a downstream sink and is interpreted there, such as cross-site scripting or SQL injection
+ [Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
  + The model is driven into an unauthorized tool call or backend action
+ [System Prompt Leakage](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/)
  + The model discloses its hidden system prompt, developer instructions, or configured rules

#### Does AWS Continuum report open network ports?
<a name="pt-security-considerations-exposed-ports"></a>

Yes. During a penetration test, AWS Continuum scans each target host for open network ports. When a host has open TCP ports beyond the standard web ports your application uses, it adds a single informational Exposed Network Ports finding. The finding lists each open port with its detected service and version. AWS Continuum identifies these ports for your awareness. It does not attempt to exploit the services on them.

#### Can AWS Continuum test endpoints on non-standard ports?
<a name="pt-security-considerations-ports"></a>

Yes. AWS Continuum tests HTTP and HTTPS endpoints on any port. Include the port in the target URL, for example `https://example.com:8443`. Domain verification applies to the host. You don't need to verify the domain again to test a different port.

#### What authentication methods does AWS Continuum support?
<a name="pt-security-considerations-auth-methods"></a>

AWS Continuum supports common authentication methods, including OAuth and JWT. For more information, see [Providing test credentials for penetration testing](pt-test-credentials.md).

#### How does AWS Continuum handle rate limiting and Denial of Service (DOS) prevention?
<a name="pt-security-considerations-dos"></a>

AWS Continuum has guardrails to prevent it from disrupting or taking down endpoints under test, including DOS. It has internal velocity controls to detect and handle unexpected traffic patterns.

#### Can AWS Continuum test both REST and GraphQL APIs?
<a name="pt-security-considerations-apis"></a>

Yes, AWS Continuum can test API endpoints. We encourage customers to provide API documentation as **Source code and documents** allowing AWS Continuum to have better context on the shape and functionality of each API being tested.

#### How can users verify that AWS Continuum has covered all critical application logic and endpoints?
<a name="pt-security-considerations-coverage"></a>

AWS Continuum will do a breadth-first exploration of the target application(s) and attempt to exercise it normally before attempting any exploits. This allows it to build a working understanding of the application at runtime and discover critical application logic and endpoints. Given its stochastic nature, AWS Continuum is not guaranteed to discover and test all critical applications and endpoints for any target application. The AWS Continuum console provides visibility into all discovered endpoints and actions taken in the Task logs.

### Accuracy & Reliability
<a name="pt-security-considerations-accuracy"></a>

#### How does AWS Continuum validate findings before reporting?
<a name="pt-security-considerations-validate"></a>

AWS Continuum uses deterministic validators to help validate the reported finding. In the risk types where it is not possible to use deterministic validators, AWS Continuum will independently replay the finding steps to gain confidence in the validity of the finding. AWS Continuum only reports the high or medium confidence findings and hides the unverified findings by default.

#### How does AWS Continuum validate findings that require an outbound request from the target?
<a name="pt-security-considerations-collaborator"></a>

Some findings can only be confirmed by inducing the target application to make an outbound request. Server-Side Request Forgery (SSRF) is one example. To validate these findings, AWS Continuum directs these requests to an AWS-operated collaborator endpoint rather than to arbitrary destinations. Each request carries a unique per-test identifier so the callback maps to that specific test, and the agent is instructed to confirm the finding against the collaborator and to stop further exploitation once it is validated. The collaborator captures DNS and HTTP callbacks using data the service generates internally; no customer data is used.

#### Can AWS Continuum adapt to custom application logic?
<a name="pt-security-considerations-custom-logic"></a>

AWS Continuum optionally accepts source code, threat model, design documents, and API documentation as **Source code and documents** to gain user-directed context on the target application used in the lifecycle of a penetration test.

#### Can users review AWS Continuum testing methodology before execution?
<a name="pt-security-considerations-preview"></a>

Currently there is no way to preview the course of action for AWS Continuum. The AWS Continuum plan is dynamic in nature based on its exploration of the target application. Customers can monitor AWS Continuum as it goes through its exploration in real time by observing the task logs. If logs show an invalid or undesirable trajectory, customers can stop ongoing penetration test run.

### Integration & Deployment
<a name="pt-security-considerations-integration"></a>

#### Does AWS Continuum integrate with security tools (SIEM, vulnerability management) or CI/CD pipelines?
<a name="pt-security-considerations-tools"></a>

AWS Continuum does not integrate with any existing security tools or CI/CD pipelines.

#### How does AWS Continuum handle environment-specific configurations?
<a name="pt-security-considerations-env-config"></a>

AWS Continuum can be configured to run with specific IAM roles, inside VPCs, with customer-specified application relevant credentials, and with Github source repositories as source code reference to the target application.

#### Can AWS Continuum run in air-gapped or isolated environments?
<a name="pt-security-considerations-isolated"></a>

[AWS Continuum can be configured to have connectivity to VPCs](pt-creating-test.md#pt-creating-test-vpc), including ones that do not have outbound internet access.

#### Can multiple team members run tests simultaneously?
<a name="pt-security-considerations-concurrency"></a>

AWS Continuum supports 5 concurrent penetration test runs per account, independent of who starts the test. Customers can create a maximum of 50 environments and 1,000 penetration tests.

### Operational Impact
<a name="pt-security-considerations-impact"></a>

#### What's the performance impact on tested systems?
<a name="pt-security-considerations-performance"></a>

AWS Continuum has guardrails to prevent it from disrupting or taking down endpoints under test. This includes velocity controls on number of calls that AWS Continuum can make to an endpoint. System or the endpoint under test should expect some increase in traffic and potential monitoring alerts being triggered due to the penetration test activity. Our recommendation is to only run AWS Continuum or any penetration testing activity in pre-production environment.

#### Can users schedule or throttle AWS Continuum?
<a name="pt-security-considerations-schedule"></a>

AWS Continuum does not have the ability to schedule the penetration test runs. AWS Continuum also does not offer a concurrency control on requests to the target endpoint when starting the penetration test run. If AWS Continuum is causing problems for target endpoints, customers can stop the ongoing penetration test(s).

#### What's the typical duration for a complete security assessment?
<a name="pt-security-considerations-duration"></a>

The runtime for each penetration test depends on the breadth of the target application, and the risk types configured to be assessed. Most penetration test runs complete within 16 hours.