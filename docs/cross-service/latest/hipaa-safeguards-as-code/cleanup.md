

# Clean up

When you are finished exploring the solution, destroy the stacks to stop incurring charges:

```bash
PROMPT> cdk destroy --all
```

Because the template marks ePHI-bearing resources with RemovalPolicy.RETAIN, the following resources require manual deletion after you confirm no real data remains:
+ KMS keys (SecurityStack). Replace {{key-id}} with your KMS key ID, then schedule key deletion:

  ```bash
  PROMPT> aws kms schedule-key-deletion --key-id {{key-id}} --pending-window-in-days 7
  ```
+ CloudTrail S3 bucket (SecurityStack). Empty the bucket after Object Lock retention expires, then delete.
+ Amazon RDS for PostgreSQL instance (DataStack). Disable deletion protection. Replace {{db-instance-id}} with your DB instance identifier, then delete the instance:

  ```bash
  PROMPT> aws rds delete-db-instance --db-instance-identifier {{db-instance-id}} --skip-final-snapshot
  ```
+ S3 data bucket (DataStack). Replace {{bucket}} with your S3 bucket name, then empty and delete the bucket:

  ```bash
  PROMPT> aws s3 rm s3://{{bucket}} --recursive && aws s3 rb s3://{{bucket}}
  ```

**Important**  
Never delete retained resources in a production environment without following your organization's data-retention and ePHI disposal policies.