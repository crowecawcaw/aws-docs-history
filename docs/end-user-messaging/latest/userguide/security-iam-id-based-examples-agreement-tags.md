

# Restrict changes to agreement acceptances by tag

This example allows a role to withdraw (update) or delete only the agreement acceptances whose `team` tag matches the role's own `team` principal tag. An agreement acceptance without a matching tag can't be changed by this role.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ChangeOwnTeamAgreementAcceptances",
            "Effect": "Allow",
            "Action": [
                "end-user-messaging:UpdateAgreementAcceptance",
                "end-user-messaging:DeleteAgreementAcceptance"
            ],
            "Resource": "arn:aws:end-user-messaging::{{111122223333}}:agreement-acceptance/*",
            "Condition": {
                "StringEquals": {
                    "aws:ResourceTag/team": "${aws:PrincipalTag/team}"
                }
            }
        }
    ]
}
```