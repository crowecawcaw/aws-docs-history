

# Allow a role to review and accept agreements

This example allows a role to read the available agreements and to accept one, but not to withdraw or delete an acceptance. Replace {{111122223333}} with your account ID. The first statement uses `"Resource": "*"` because its three actions don't act on a specific resource. The agreement acceptance ARN has no Region.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReadAgreements",
            "Effect": "Allow",
            "Action": [
                "end-user-messaging:GetAgreement",
                "end-user-messaging:ListAgreements",
                "end-user-messaging:ListAgreementAcceptances"
            ],
            "Resource": "*"
        },
        {
            "Sid": "AcceptAgreements",
            "Effect": "Allow",
            "Action": [
                "end-user-messaging:CreateAgreementAcceptance",
                "end-user-messaging:GetAgreementAcceptance"
            ],
            "Resource": "arn:aws:end-user-messaging::{{111122223333}}:agreement-acceptance/*"
        }
    ]
}
```