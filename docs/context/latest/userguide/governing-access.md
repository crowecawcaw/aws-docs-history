

# Governing access

This chapter describes how AWS Context governs access to an Agent Context. Governance here means *access* – who can contribute to an Agent Context and who can read from it – and the identity and audit controls that enforce and record that access.

Two separate controls apply to an Agent Context, and they do different jobs:
+  * AWS Identity and Access Management (IAM) permissions* govern *access* – which people and which agents can reach an Agent Context and what they can do with it. As an administrator, you manage these permissions, and they sit outside the curation loop.
+ A *curation policy* vets *changes* to an Agent Context. It is a change-vetting gate that a curator manages, not an access control. A curation policy decides *what* reaches the graph, not *who* can query it. For how curation policies work, see [Curating context](building-and-curating-context.md).

Keeping these controls separate means that granting someone access to an Agent Context does not let them change it, and reviewing a change does not grant anyone access.

**Topics**
+ [Source ACLs](source-acls.md)
+ [Roles and permissions inside AWS Context](roles-and-permissions.md)
+ [Configure identity](configure-identity.md)
+ [End-user identity propagation](identity-propagation.md)
+ [Secure federated access to AWS Context](sso-federation.md)
+ [Fine-grained access for structured and unstructured sources](fine-grained-source-access.md)
+ [Tagging AWS Context resources](tagging.md)
+ [Data protection and compliance](data-protection-and-compliance.md)
+ [Data protection in AWS Context](data-protection.md)
+ [Compliance validation for AWS Context](compliance-validation.md)
+ [Resilience in AWS Context](disaster-recovery-resiliency.md)