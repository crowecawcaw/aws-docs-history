

# Per-user audit and personalized results

Because each query carries the user’s identity, two outcomes follow:
+  *Results are personalized by permission.* The same question returns only the parts of an Agent Context that the asking user can read. Different users can receive different answers to the same question.
+  *Access is attributable to the user.* AWS CloudTrail records the user’s identity on TIP sessions, so you can attribute each access to the user rather than to a shared application role.

CloudTrail records the Subject and runtime claims of TIP sessions, including any email address that you map. Limit who can read your CloudTrail logs. For more information about what AWS Context records, see [CloudTrail logs](monitoring-cloudtrail.md).