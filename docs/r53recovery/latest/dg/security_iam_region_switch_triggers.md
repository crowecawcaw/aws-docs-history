

# Plan execution trigger permissions

 If your plan has triggers, Region switch uses the plan's execution role to read the CloudWatch alarms that the triggers use and to start the plan execution. The execution role needs the following permissions: 
+ `cloudwatch:DescribeAlarms` and `cloudwatch:DescribeAlarmHistory` on `arn:aws:cloudwatch:{{region}}:{{account-id}}:alarm:*` for each Region that has trigger alarms.
+ `arc-region-switch:StartPlanExecution` on the plan.

 If you specify a cross-account role for a trigger alarm, Region switch reads that alarm with the cross-account role instead. The cross-account role needs the CloudWatch permissions, and the execution role needs permission to assume the cross-account role. The execution role always needs `arc-region-switch:StartPlanExecution`. For more information, see [Cross-account resource permissions](security_iam_region_switch_cross_account.md). 

 If a permission is missing, the trigger doesn't start an execution, and Region switch doesn't try again for that alarm state change. Plan evaluation shows a warning for missing permissions. 

 The following is a sample policy to attach to the plan's execution role if you configure triggers. 

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "cloudwatch:DescribeAlarms",
        "cloudwatch:DescribeAlarmHistory"
      ],
      "Resource": [
        "arn:aws:cloudwatch:us-east-1:111122223333:alarm:*",
        "arn:aws:cloudwatch:us-west-2:111122223333:alarm:*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "arc-region-switch:StartPlanExecution",
      "Resource": "arn:aws:arc-region-switch::111122223333:plan/example-plan:abcde1"
    }
  ]
}
```

 The alarm resources must use a wildcard, even for metric alarms, because Region switch requests composite alarm information, and CloudWatch requires a wildcard resource to return it. For more information, see [Amazon CloudWatch permissions reference](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/permissions-reference-cw.html#cw-permissions-table) in the *Amazon CloudWatch User Guide*. 