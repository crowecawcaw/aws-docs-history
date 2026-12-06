

# IAM: Allow an agent or workload to get a JWT-SVID or X.509 certificate

**Preview release**  
Agent and workload identity is in preview release for AWS Identity and Access Management (IAM) and is subject to change.

This example policy lets a role request JSON Web Token SPIFFE Verifiable Identity Documents (JWT-SVIDs) and X.509 SPIFFE Verifiable Identity Documents (X.509-SVIDs) only for the agent and workload identity that its own session carries, here any pod in one EKS cluster. A role can't get a credential for a different identity. The second statement lets AWS Security Token Service (AWS STS) issue certificates from your CA in AWS Private Certificate Authority (AWS Private CA) for the role, whether the CA is in the same account or a different one. It works only through AWS STS, so the role can't call AWS Private CA directly.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GetCredentialsForOwnIdentity",
      "Effect": "Allow",
      "Action": ["sts:GetWebIdentityToken", "sts:GetCertificate"],
      "Resource": "*",
      "Condition": {
        "StringLike": {
          "aws:OriginIdentity/Subject": "spiffe://111122223333.aws.internal/us-east-1/eks/prod-cluster-1/*"
        }
      }
    },
    {
      "Sid": "IssueCertificatesThroughSts",
      "Effect": "Allow",
      "Action": ["acm-pca:IssueCertificate", "acm-pca:GetCertificate"],
      "Resource": "arn:aws:acm-pca:*:111122223333:certificate-authority/0a1b2c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
      "Condition": { "Bool": { "aws:ViaAWSService": "true" } }
    }
  ]
}
```