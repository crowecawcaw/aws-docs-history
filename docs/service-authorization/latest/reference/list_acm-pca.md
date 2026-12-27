

# Actions, resources, and condition keys for AWS Private Certificate Authority

AWS Private Certificate Authority (service prefix: `acm-pca`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/privateca/latest/userguide/PcaWelcome.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/privateca/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/privateca/latest/userguide/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/acm-pca/acm-pca.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS Private Certificate Authority](#list_acm-pca-operations)
+ [Actions defined by AWS Private Certificate Authority](#list_acm-pca-actions-as-permissions)
+ [Resource types defined by AWS Private Certificate Authority](#list_acm-pca-resources-for-iam-policies)
+ [Condition keys for AWS Private Certificate Authority](#list_acm-pca-policy-keys)

## API operations defined by AWS Private Certificate Authority
<a name="list_acm-pca-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_acm-pca-actions-as-permissions).




- **   BatchCreateCertificateAuthorityReplica  **
  - **IAM action:**  [acm-pca:CreateCertificateAuthorityReplica](#list_acm-pca-action-CreateCertificateAuthorityReplica) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateCertificateAuthority  **
  - **IAM action:**  [acm-pca:CreateCertificateAuthority](#list_acm-pca-action-CreateCertificateAuthority)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [acm-pca:TagCertificateAuthority](#list_acm-pca-action-TagCertificateAuthority)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateCertificateAuthorityAssociation  **
  - **IAM action:**  [acm-pca:CreateCertificateAuthorityAssociation](#list_acm-pca-action-CreateCertificateAuthorityAssociation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateCertificateAuthorityAuditReport  **
  - **IAM action:**  [acm-pca:CreateCertificateAuthorityAuditReport](#list_acm-pca-action-CreateCertificateAuthorityAuditReport) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateCertificateAuthorityReplica  **
  - **IAM action:**  [acm-pca:CreateCertificateAuthorityReplica](#list_acm-pca-action-CreateCertificateAuthorityReplica) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreatePermission  **
  - **IAM action:**  [acm-pca:CreatePermission](#list_acm-pca-action-CreatePermission) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   DeleteCertificateAuthority  **
  - **IAM action:**  [acm-pca:DeleteCertificateAuthority](#list_acm-pca-action-DeleteCertificateAuthority) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteCertificateAuthorityAssociation  **
  - **IAM action:**  [acm-pca:DeleteCertificateAuthorityAssociation](#list_acm-pca-action-DeleteCertificateAuthorityAssociation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeletePermission  **
  - **IAM action:**  [acm-pca:DeletePermission](#list_acm-pca-action-DeletePermission) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   DeletePolicy  **
  - **IAM action:**  [acm-pca:DeletePolicy](#list_acm-pca-action-DeletePolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   DescribeCertificateAuthority  **
  - **IAM action:**  [acm-pca:DescribeCertificateAuthority](#list_acm-pca-action-DescribeCertificateAuthority) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   DescribeCertificateAuthorityAuditReport  **
  - **IAM action:**  [acm-pca:DescribeCertificateAuthorityAuditReport](#list_acm-pca-action-DescribeCertificateAuthorityAuditReport) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCertificate  **
  - **IAM action:**  [acm-pca:GetCertificate](#list_acm-pca-action-GetCertificate) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCertificateAuthorityCertificate  **
  - **IAM action:**  [acm-pca:GetCertificateAuthorityCertificate](#list_acm-pca-action-GetCertificateAuthorityCertificate) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCertificateAuthorityCsr  **
  - **IAM action:**  [acm-pca:GetCertificateAuthorityCsr](#list_acm-pca-action-GetCertificateAuthorityCsr) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetPolicy  **
  - **IAM action:**  [acm-pca:GetPolicy](#list_acm-pca-action-GetPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ImportCertificateAuthorityCertificate  **
  - **IAM action:**  [acm-pca:ImportCertificateAuthorityCertificate](#list_acm-pca-action-ImportCertificateAuthorityCertificate) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   IssueCertificate  **
  - **IAM action:**  [acm-pca:GetCertificate](#list_acm-pca-action-GetCertificate)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [acm-pca:IssueCertificate](#list_acm-pca-action-IssueCertificate)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write

- **   ListCertificateAuthorities  **
  - **IAM action:**  [acm-pca:ListCertificateAuthorities](#list_acm-pca-action-ListCertificateAuthorities) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCertificateAuthorityAssociations  **
  - **IAM action:**  [acm-pca:ListCertificateAuthorityAssociations](#list_acm-pca-action-ListCertificateAuthorityAssociations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCertificateAuthorityReplicas  **
  - **IAM action:**  [acm-pca:ListCertificateAuthorityReplicas](#list_acm-pca-action-ListCertificateAuthorityReplicas) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPermissions  **
  - **IAM action:**  [acm-pca:ListPermissions](#list_acm-pca-action-ListPermissions) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListTags  **
  - **IAM action:**  [acm-pca:ListTags](#list_acm-pca-action-ListTags) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   PutPolicy  **
  - **IAM action:**  [acm-pca:PutPolicy](#list_acm-pca-action-PutPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   RestoreCertificateAuthority  **
  - **IAM action:**  [acm-pca:RestoreCertificateAuthority](#list_acm-pca-action-RestoreCertificateAuthority) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   RevokeCertificate  **
  - **IAM action:**  [acm-pca:RevokeCertificate](#list_acm-pca-action-RevokeCertificate) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagCertificateAuthority  **
  - **IAM action:**  [acm-pca:TagCertificateAuthority](#list_acm-pca-action-TagCertificateAuthority) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagCertificateAuthority  **
  - **IAM action:**  [acm-pca:UntagCertificateAuthority](#list_acm-pca-action-UntagCertificateAuthority) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateCertificateAuthority  **
  - **IAM action:**  [acm-pca:UpdateCertificateAuthority](#list_acm-pca-action-UpdateCertificateAuthority) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by AWS Private Certificate Authority
<a name="list_acm-pca-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [CreateCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthority.html)  **
  - **Description:** Grants permission to create an AWS Private CA and its associated private key and configuration
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_acm-pca-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_acm-pca-aws_TagKeys)
  - **Access level:** Write

- **   [CreateCertificateAuthorityAssociation](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthorityAssociation.html)  **
  - **Description:** Grants permission to associate a service-affiliated AWS Private CA with a resource of the affiliated service
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateCertificateAuthorityAuditReport](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthorityAuditReport.html)  **
  - **Description:** Grants permission to create an audit report for an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateCertificateAuthorityReplica](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthorityReplica.html)  **
  - **Description:** Grants permission to create a replica of a multi-Region AWS Private CA in another Region, including each replica that BatchCreateCertificateAuthorityReplica creates
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [acm-pca:ReplicaRegion](#list_acm-pca-acm-pca_ReplicaRegion)<br />[aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreatePermission](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreatePermission.html)  **
  - **Description:** Grants permission to create a permission for an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [DeleteCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DeleteCertificateAuthority.html)  **
  - **Description:** Grants permission to delete an AWS Private CA and its associated private key and configuration
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteCertificateAuthorityAssociation](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DeleteCertificateAuthorityAssociation.html)  **
  - **Description:** Grants permission to delete an association between a service-affiliated AWS Private CA and a resource of the affiliated service
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeletePermission](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DeletePermission.html)  **
  - **Description:** Grants permission to delete a permission for an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [DeletePolicy](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DeletePolicy.html)  **
  - **Description:** Grants permission to delete the policy for an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [DescribeCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DescribeCertificateAuthority.html)  **
  - **Description:** Grants permission to return a list of the configuration and status fields contained in the specified AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [DescribeCertificateAuthorityAuditReport](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DescribeCertificateAuthorityAuditReport.html)  **
  - **Description:** Grants permission to return the status and information about an AWS Private CA audit report
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetCertificate.html)  **
  - **Description:** Grants permission to retrieve an AWS Private CA certificate and certificate chain for the certificate authority specified by an ARN
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetCertificateAuthorityCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetCertificateAuthorityCertificate.html)  **
  - **Description:** Grants permission to retrieve an AWS Private CA certificate and certificate chain for the certificate authority specified by an ARN
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetCertificateAuthorityCsr](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetCertificateAuthorityCsr.html)  **
  - **Description:** Grants permission to retrieve an AWS Private CA certificate signing request (CSR) for the certificate-authority specified by an ARN
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetPolicy](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetPolicy.html)  **
  - **Description:** Grants permission to retrieve the policy on an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ImportCertificateAuthorityCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ImportCertificateAuthorityCertificate.html)  **
  - **Description:** Grants permission to import an SSL/TLS certificate into AWS Private CA for use as the CA certificate of an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [IssueCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html)  **
  - **Description:** Grants permission to issue an AWS Private CA certificate
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [acm-pca:TemplateArn](#list_acm-pca-acm-pca_TemplateArn)<br />[acm-pca:x509Ext/BasicConstraints/CA](#list_acm-pca-acm-pca_x509Ext_BasicConstraints_CA)<br />[acm-pca:x509Ext/BasicConstraints/critical](#list_acm-pca-acm-pca_x509Ext_BasicConstraints_critical)<br />[acm-pca:x509Ext/BasicConstraints/pathLen](#list_acm-pca-acm-pca_x509Ext_BasicConstraints_pathLen)<br />[acm-pca:x509Ext/BasicConstraints/present](#list_acm-pca-acm-pca_x509Ext_BasicConstraints_present)<br />[acm-pca:x509Ext/ExtendedKeyUsage](#list_acm-pca-acm-pca_x509Ext_ExtendedKeyUsage)<br />[acm-pca:x509Ext/ExtendedKeyUsage/count](#list_acm-pca-acm-pca_x509Ext_ExtendedKeyUsage_count)<br />[acm-pca:x509Ext/ExtendedKeyUsage/critical](#list_acm-pca-acm-pca_x509Ext_ExtendedKeyUsage_critical)<br />[acm-pca:x509Ext/ExtendedKeyUsage/present](#list_acm-pca-acm-pca_x509Ext_ExtendedKeyUsage_present)<br />[acm-pca:x509Ext/KeyUsage](#list_acm-pca-acm-pca_x509Ext_KeyUsage)<br />[acm-pca:x509Ext/KeyUsage/critical](#list_acm-pca-acm-pca_x509Ext_KeyUsage_critical)<br />[acm-pca:x509Ext/KeyUsage/present](#list_acm-pca-acm-pca_x509Ext_KeyUsage_present)<br />[acm-pca:x509Key/algorithm](#list_acm-pca-acm-pca_x509Key_algorithm)<br />[acm-pca:x509Key/curve](#list_acm-pca-acm-pca_x509Key_curve)<br />[acm-pca:x509Key/namedCurve](#list_acm-pca-acm-pca_x509Key_namedCurve)<br />[acm-pca:x509Key/size](#list_acm-pca-acm-pca_x509Key_size)<br />[acm-pca:x509SAN/count](#list_acm-pca-acm-pca_x509SAN_count)<br />[acm-pca:x509SAN/critical](#list_acm-pca-acm-pca_x509SAN_critical)<br />[acm-pca:x509SAN/DNS](#list_acm-pca-acm-pca_x509SAN_DNS)<br />[acm-pca:x509SAN/IP](#list_acm-pca-acm-pca_x509SAN_IP)<br />[acm-pca:x509SAN/Name/CN](#list_acm-pca-acm-pca_x509SAN_Name_CN)<br />[acm-pca:x509SAN/OtherName/${OID}](#list_acm-pca-acm-pca_x509SAN_OtherName___OID_)<br />[acm-pca:x509SAN/present](#list_acm-pca-acm-pca_x509SAN_present)<br />[acm-pca:x509SAN/RFC822](#list_acm-pca-acm-pca_x509SAN_RFC822)<br />[acm-pca:x509SAN/URI](#list_acm-pca-acm-pca_x509SAN_URI)<br />[acm-pca:x509Signature/algorithm](#list_acm-pca-acm-pca_x509Signature_algorithm)<br />[acm-pca:x509Subject/C](#list_acm-pca-acm-pca_x509Subject_C)<br />[acm-pca:x509Subject/CN](#list_acm-pca-acm-pca_x509Subject_CN)<br />[acm-pca:x509Subject/empty](#list_acm-pca-acm-pca_x509Subject_empty)<br />[acm-pca:x509Subject/O](#list_acm-pca-acm-pca_x509Subject_O)<br />[acm-pca:x509Subject/OU](#list_acm-pca-acm-pca_x509Subject_OU)<br />[acm-pca:x509Validity/durationDays](#list_acm-pca-acm-pca_x509Validity_durationDays)<br />[acm-pca:x509Validity/durationHours](#list_acm-pca-acm-pca_x509Validity_durationHours)<br />[acm-pca:x509Validity/notAfter](#list_acm-pca-acm-pca_x509Validity_notAfter)<br />[acm-pca:x509Validity/notBefore](#list_acm-pca-acm-pca_x509Validity_notBefore)<br />[aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [ListCertificateAuthorities](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListCertificateAuthorities.html)  **
  - **Description:** Grants permission to retrieve a list of the AWS Private CA certificate authority ARNs, and a summary of the status of each CA in the calling account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListCertificateAuthorityAssociations](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListCertificateAuthorityAssociations.html)  **
  - **Description:** Grants permission to list the associations of a service-affiliated AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListCertificateAuthorityReplicas](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListCertificateAuthorityReplicas.html)  **
  - **Description:** Grants permission to list the replicas of a multi-Region AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPermissions](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListPermissions.html)  **
  - **Description:** Grants permission to list the permissions that have been applied to the AWS Private CA certificate authority
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListTags](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListTags.html)  **
  - **Description:** Grants permission to list the tags that have been applied to the AWS Private CA certificate authority
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [PutPolicy](https://docs.aws.amazon.com/privateca/latest/APIReference/API_PutPolicy.html)  **
  - **Description:** Grants permission to put a policy on an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [RestoreCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_RestoreCertificateAuthority.html)  **
  - **Description:** Grants permission to restore an AWS Private CA from the deleted state to the state it was in when deleted
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [RevokeCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_RevokeCertificate.html)  **
  - **Description:** Grants permission to revoke a certificate issued by an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [TagCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_TagCertificateAuthority.html)  **
  - **Description:** Grants permission to add one or more tags to an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_acm-pca-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_acm-pca-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UntagCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_UntagCertificateAuthority.html)  **
  - **Description:** Grants permission to remove one or more tags from an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_acm-pca-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_acm-pca-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_UpdateCertificateAuthority.html)  **
  - **Description:** Grants permission to update the configuration of an AWS Private CA
  - **Resource types (\*required):** [certificate-authority\*](#list_acm-pca-resource-certificate-authority)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Resource types defined by AWS Private Certificate Authority
<a name="list_acm-pca-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [certificate-authority](https://docs.aws.amazon.com/privateca/latest/userguide/api-permissions.html)  | arn:${Partition}:acm-pca:${Region}:${Account}:certificate-authority/${CertificateAuthorityId} | [aws:ResourceTag/${TagKey}](#list_acm-pca-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS Private Certificate Authority
<a name="list_acm-pca-policy-keys"></a>

AWS Private Certificate Authority defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [acm-pca:ReplicaRegion](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthorityReplica.html)  | Filters access by the AWS Region in which a replica of a multi-Region CA is created | String | 
|   [acm-pca:TemplateArn](https://docs.aws.amazon.com/privateca/latest/userguide/UsingTemplates.html#template-varieties)  | Filters access by the arn of the certificate template used in Issue Certificate request | ARN | 
|   [acm-pca:x509Ext/BasicConstraints/CA](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-BasicConstraints-CA)  | Filters access by the CA flag in the Basic Constraints extension of the To-Be-Signed certificate | Bool | 
|   [acm-pca:x509Ext/BasicConstraints/critical](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-BasicConstraints-critical)  | Filters access by whether the Basic Constraints extension is marked critical in the To-Be-Signed certificate | Bool | 
|   [acm-pca:x509Ext/BasicConstraints/pathLen](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-BasicConstraints-pathLen)  | Filters access by the path length constraint in the Basic Constraints extension of the To-Be-Signed certificate | Numeric | 
|   [acm-pca:x509Ext/BasicConstraints/present](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-BasicConstraints-present)  | Filters access by whether the Basic Constraints extension is present in the To-Be-Signed certificate | Bool | 
|   [acm-pca:x509Ext/ExtendedKeyUsage](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-ExtendedKeyUsage)  | Filters access by the Extended Key Usage purposes, as OIDs and RFC 5280 names, in the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509Ext/ExtendedKeyUsage/count](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-ExtendedKeyUsage-count)  | Filters access by the number of Extended Key Usage purposes in the To-Be-Signed certificate | Numeric | 
|   [acm-pca:x509Ext/ExtendedKeyUsage/critical](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-ExtendedKeyUsage-critical)  | Filters access by whether the Extended Key Usage extension is marked critical in the To-Be-Signed certificate | Bool | 
|   [acm-pca:x509Ext/ExtendedKeyUsage/present](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-ExtendedKeyUsage-present)  | Filters access by whether the Extended Key Usage extension is present in the To-Be-Signed certificate | Bool | 
|   [acm-pca:x509Ext/KeyUsage](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-KeyUsage)  | Filters access by the Key Usage values in the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509Ext/KeyUsage/critical](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-KeyUsage-critical)  | Filters access by whether the Key Usage extension is marked critical in the To-Be-Signed certificate | Bool | 
|   [acm-pca:x509Ext/KeyUsage/present](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Ext-KeyUsage-present)  | Filters access by whether the Key Usage extension is present in the To-Be-Signed certificate | Bool | 
|   [acm-pca:x509Key/algorithm](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Key-algorithm)  | Filters access by the public key algorithm in the To-Be-Signed certificate | String | 
|   [acm-pca:x509Key/curve](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Key-curve)  | Filters access by the elliptic curve name for EC and SM2 keys in the To-Be-Signed certificate, whether the curve is designated by OID or by explicit parameters that match a named curve | String | 
|   [acm-pca:x509Key/namedCurve](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Key-namedCurve)  | Filters access by whether the EC or SM2 public key in the To-Be-Signed certificate designates its curve by a named curve OID rather than by explicit parameters | Bool | 
|   [acm-pca:x509Key/size](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Key-size)  | Filters access by the public key size in bits in the To-Be-Signed certificate | Numeric | 
|   [acm-pca:x509SAN/DNS](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509SAN-DNS)  | Filters access by the DNS names in the Subject Alternative Name extension of the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509SAN/IP](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509SAN-IP)  | Filters access by the IP addresses in the Subject Alternative Name extension of the To-Be-Signed certificate | ArrayOfIPAddress | 
|   [acm-pca:x509SAN/Name/CN](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509SAN-Name-CN)  | Filters access by the Directory Name Common Name in the Subject Alternative Name extension of the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509SAN/OtherName/${OID}](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509SAN-OtherName)  | Filters access by the OtherName values keyed by type-id OID in the Subject Alternative Name extension of the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509SAN/RFC822](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509SAN-RFC822)  | Filters access by the email addresses in the Subject Alternative Name extension of the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509SAN/URI](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509SAN-URI)  | Filters access by the URIs in the Subject Alternative Name extension of the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509SAN/count](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509SAN-count)  | Filters access by the number of Subject Alternative Name entries in the To-Be-Signed certificate | Numeric | 
|   [acm-pca:x509SAN/critical](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509SAN-critical)  | Filters access by whether the Subject Alternative Name extension is marked critical in the To-Be-Signed certificate | Bool | 
|   [acm-pca:x509SAN/present](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509SAN-present)  | Filters access by whether the Subject Alternative Name extension is present in the To-Be-Signed certificate | Bool | 
|   [acm-pca:x509Signature/algorithm](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Signature-algorithm)  | Filters access by the signature algorithm in the To-Be-Signed certificate | String | 
|   [acm-pca:x509Subject/C](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Subject-C)  | Filters access by the Subject Country in the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509Subject/CN](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Subject-CN)  | Filters access by the Subject Common Name in the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509Subject/O](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Subject-O)  | Filters access by the Subject Organization in the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509Subject/OU](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Subject-OU)  | Filters access by the Subject Organizational Unit in the To-Be-Signed certificate | ArrayOfString | 
|   [acm-pca:x509Subject/empty](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Subject-empty)  | Filters access by whether the Subject has no populated relative distinguished name in the To-Be-Signed certificate | Bool | 
|   [acm-pca:x509Validity/durationDays](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Validity-durationDays)  | Filters access by the validity period duration in days of the To-Be-Signed certificate | Numeric | 
|   [acm-pca:x509Validity/durationHours](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Validity-durationHours)  | Filters access by the validity period duration in hours of the To-Be-Signed certificate | Numeric | 
|   [acm-pca:x509Validity/notAfter](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Validity-notAfter)  | Filters access by the validity end date in the To-Be-Signed certificate | Date | 
|   [acm-pca:x509Validity/notBefore](https://docs.aws.amazon.com/privateca/latest/userguide/certguard-condition-keys.html#certguard-x509Validity-notBefore)  | Filters access by the validity start date in the To-Be-Signed certificate | Date | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by the tags that are passed in the request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by the tags associated with the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the tag keys that are passed in the request | ArrayOfString | 