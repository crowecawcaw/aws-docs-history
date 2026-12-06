

# Considerations and limitations

Keep the following considerations and limitations in mind when you use `AnalyzeAccess`:
+ *Resource links* — Lake Formation analyzes a resource link as the link itself, not as its target. Analyze the target table separately.
+ *Cross-account principals* — To analyze a principal from another account, the caller must be in the account that owns the resource. Access that comes from a grant to an AWS account, organization, or organizational unit for further delegation isn't supported. The request fails with `InvalidInputException`.