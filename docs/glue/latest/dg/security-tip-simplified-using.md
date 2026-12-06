

# Using the simplified experience for TIP with AWS Glue

This section describes how the simplified experience for TIP works with AWS Glue interactive sessions, ETL jobs, and background sessions.

## Interactive sessions
<a name="security-tip-simplified-interactive-sessions"></a>

The simplified experience for TIP is available for AWS Glue interactive sessions with AWS Glue 5.0 and later. Whether interactive sessions use the simplified experience or the legacy experience for TIP depends on the account or organization setting, not on a per-session setting.

After you turn on the simplified experience for TIP, you create interactive sessions as usual. Identity propagation is automatic and transparent to you.

## ETL jobs
<a name="security-tip-simplified-jobs"></a>

The simplified experience for TIP is available for AWS Glue Spark ETL jobs with AWS Glue 5.0 and later. AWS Glue jobs are supported only with the simplified experience for TIP. AWS Glue jobs never supported the legacy experience for TIP. Other job types, for example streaming, Python shell, and Ray jobs, run with the execution role and do not propagate user identity.

A AWS Glue Spark ETL job runs on behalf of the user who triggers it. The user's identity comes from the `StartJobRun` request, and AWS Glue propagates it to downstream services.

If an upstream application, such as SageMaker Unified Studio, supplies the identity context, AWS Glue propagates that identity context for the job. If no identity context is present, the job uses the current IAM role-based behavior.

To keep a long-running job attributable to the user after they sign out, AWS Glue refreshes the identity context automatically. AWS Glue requests a user background session and refreshes the identity context while that background session is valid. For more information, see [Background sessions](#security-tip-simplified-background-sessions).

## Background sessions
<a name="security-tip-simplified-background-sessions"></a>

User background sessions enable long-running analytics and machine learning workloads to continue even after a user signs out of their notebook interface. AWS Glue requests a background session at the start of a job or interactive session. The run can then continue after the user signs out, up to the maximum background session duration configured in IAM Identity Center. For the maximum background session duration, see [User background sessions](https://docs.aws.amazon.com/singlesignon/latest/userguide/user-background-sessions.html) in the IAM Identity Center User Guide.

If you use AWS Glue through an upstream application, such as SageMaker Unified Studio, the upstream application and AWS Glue do not share a session. The upstream application maintains its own [user interactive session](https://docs.aws.amazon.com/singlesignon/latest/userguide/user-interactive-sessions.html), and AWS Glue requests its own background session for the job or interactive session.

If background sessions are disabled in the IAM Identity Center settings, new sessions and jobs use the user's current IAM Identity Center session. If the user signs out or that session ends, the session or job fails at the next credential refresh, within about 1 hour.

This behavior differs from the legacy experience for trusted identity propagation, in which you enable background sessions explicitly with the `userBackgroundSessionsEnabled` configuration setting. For the legacy experience for TIP, see [User background sessions for AWS Glue ETL](user-background-sessions.md).