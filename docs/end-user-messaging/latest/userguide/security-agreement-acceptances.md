

# Agreement acceptances

An agreement acceptance records that your AWS account accepted a version of an AWS End User Messaging agreement, such as the terms for a feature. The following points can affect how you protect and audit this data:
+ **What is stored.** Your account ID, the agreement name and the version you accepted, the acceptance status, timestamps, and any tags you add. Don't put confidential or sensitive information in tags.
+ **Account-wide, stored in one Region.** Your account has at most one agreement acceptance for each agreement, whichever Region you call. Agreement acceptance data is stored in the US East (N. Virginia) Region. It is encrypted at rest with AWS KMS keys that AWS End User Messaging owns.
+ **Home Region.** You can list and accept agreements in any Region where AWS End User Messaging is available. To get, update, delete, or tag an agreement acceptance, call the Region where you created it, returned as `homeRegion`. Other Regions return a `ValidationException` that names the home Region.
+ **Deletion.** When you delete an agreement acceptance, AWS End User Messaging keeps a record of the deletion. When your AWS account is closed and terminated, AWS End User Messaging deletes your agreement acceptances.
+ **Revocation.** AWS can revoke an agreement acceptance, which sets its status to `REVOKED`. While a revocation is in force, you can't update or delete the agreement acceptance, or create a new one for the same agreement.
+ **Logging.** Agreement acceptance API calls are recorded in AWS CloudTrail.