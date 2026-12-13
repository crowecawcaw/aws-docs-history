

# Policy condition keys for AWS End User Messaging

**Supports service-specific policy condition keys: Yes**

Administrators can use AWS JSON policies to specify who has access to what. That is, which principal can perform actions on what resources, and under what conditions. The `Condition` element (or `Condition` block) lets you specify conditions in which a statement is in effect.

For agreement acceptances, AWS End User Messaging supports the following condition keys:
+ `aws:RequestTag/${TagKey}` and `aws:TagKeys` on `CreateAgreementAcceptance` and `TagResource`, to control which tags a request can add.
+ `aws:ResourceTag/${TagKey}` on `GetAgreementAcceptance`, `UpdateAgreementAcceptance`, `DeleteAgreementAcceptance`, and the tagging actions, to control access based on the tags already on an agreement acceptance.