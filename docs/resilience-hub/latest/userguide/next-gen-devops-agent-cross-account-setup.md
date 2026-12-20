

# Set up cross-account access to an Agent Space

The examples in this procedure use the following accounts. In each example, replace the account IDs with your own account IDs.


| Account | Contains | 
| --- | --- | 
| 123456789012 | The the next generation of Resilience Hub service and its invoker role (AWSResilienceHubAssessmentRole). | 
| 111122223333 | The Agent Space. | 
| 444455556666 | An application account with resources that belong to the service. | 

The examples also use the following placeholders. Replace them with your own values.
+ {{agent-space-access-role}} – The name of the role that you create in the Agent Space account.
+ {{agent-space-id}} – The ID of your Agent Space.
+ {{service-arn}} – The ARN of your the next generation of Resilience Hub service.

**To set up cross-account access to an Agent Space**

1. **Create a role in the Agent Space account.** In the Agent Space account (`111122223333`), create a role named {{agent-space-access-role}}. If this account already has a cross-account role that Resilience Hub uses for resource discovery, you can add the permissions to that role instead.

   Use the following JSON trust policy. It is the same trust policy that you use for cross-account roles in [Multi-account setup (without AWS Organizations)](next-gen-multi-account-setup.md). With this trust policy, Resilience Hub and your invoker role can assume the role.

   ```json
   {
     "Version": "2012-10-17"		 	 	 ,
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": {
           "Service": "resiliencehub.amazonaws.com"
         },
         "Action": "sts:AssumeRole"
       },
       {
         "Effect": "Allow",
         "Principal": {
           "AWS": "arn:aws:iam::123456789012:role/AWSResilienceHubAssessmentRole"
         },
         "Action": "sts:AssumeRole",
         "Condition": {
           "StringEquals": {
             "sts:ExternalId": "my-service-111122223333"
           }
         }
       }
     ]
   }
   ```

   Attach the following permissions to the role:
   + The DevOps Agent permissions policy from [Add DevOps Agent permissions to the invoker role](next-gen-devops-agent-invoker-role.md). Scope its `Resource` to your Agent Space ARN, for example `arn:aws:aidevops:us-east-1:111122223333:agentspace/{{agent-space-id}}`.
   + The `AWSResilienceHubV2AssessmentExecutionPolicy` managed policy. Resource discovery runs in every account in the service's cross-account roles, including the Agent Space account. Without this policy, discovery reports access denied errors for this account, even if the account contains no resources for the service.

   Your invoker role doesn't need DevOps Agent permissions for this setup. Resilience Hub calls DevOps Agent with the role in the Agent Space account.

1. **Allow the invoker role to assume the role.** In the service account (`123456789012`), add the following JSON inline policy to your invoker role.

   ```json
   {
     "Version": "2012-10-17"		 	 	 ,
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "sts:AssumeRole",
         "Resource": "arn:aws:iam::111122223333:role/{{agent-space-access-role}}"
       }
     ]
   }
   ```

1. **Add the role to the service's permission model.** Resilience Hub assumes a role in another account only if the role is in the service's cross-account roles. Add the role from step 1 to `crossAccountRoles`, and keep the cross-account roles that the service already uses for resource discovery.
**Important**  
The `--permission-model` parameter replaces the service's entire permission model. List every cross-account role that the service already uses for resource discovery, in addition to the new role. If you omit a role, Resilience Hub removes it, and resource discovery stops for that account. To see the current roles, run `aws resiliencehubv2 get-service --service-arn {{service-arn}} --query 'service.permissionModel'`.

   The following AWS CLI command updates the permission model and connects the Agent Space in the same call. In this example, the service already uses the `ResilienceHubResourceRole` role for resource discovery in the application account (`444455556666`), so the command lists that role together with the new role in the Agent Space account.

   ```
   aws resiliencehubv2 update-service \
     --service-arn {{service-arn}} \
     --permission-model '{
       "invokerRoleName": "AWSResilienceHubAssessmentRole",
       "crossAccountRoles": [
         {
           "crossAccountRoleArn": "arn:aws:iam::444455556666:role/ResilienceHubResourceRole",
           "externalId": "my-service-444455556666"
         },
         {
           "crossAccountRoleArn": "arn:aws:iam::111122223333:role/{{agent-space-access-role}}",
           "externalId": "my-service-111122223333"
         }
       ]
     }' \
     --dev-ops-agent-configuration '{"agentSpaceArn": "arn:aws:aidevops:us-east-1:111122223333:agentspace/{{agent-space-id}}"}'
   ```

   The role in the Agent Space account counts toward the maximum of 10 cross-account roles for each service. If you don't add the Agent Space account to `crossAccountRoles`, you receive a validation error that states that no cross-account role is configured for the service.

1. **Add your application accounts to the Agent Space.** DevOps Agent needs access to each application account to investigate the resources of your service. In the Agent Space account, add each application account as a secondary account. For each application account, create a role that the DevOps Agent service principal (`aidevops.amazonaws.com`) can assume. Then associate the account with the Agent Space.

   For the full procedure, see [Connecting multiple AWS accounts](https://docs.aws.amazon.com/devopsagent/latest/userguide/configuring-integrations-and-knowledge-connecting-multiple-aws-accounts.html) in the *AWS DevOps Agent User Guide*. It describes the trust policy, the `AIDevOpsAgentAccessPolicy` managed policy, the inline policy, and the `iam:PassRole` permission that you need in the Agent Space account.

   Keep these roles separate from your Resilience Hub roles. Don't add `aidevops.amazonaws.com` to the trust policy of your invoker role or your Resilience Hub cross-account roles.
**Important**  
Resilience Hub doesn't verify that your application accounts are associated with the Agent Space. If an application account isn't associated, the service still connects, but DevOps Agent can't read the resources in that account, and its investigations are incomplete. Confirm that each application account has a `valid` status in the Agent Space's secondary accounts.

1. **Verify the setup.** To verify the setup, do the following:

   1. Check the connection status with the following AWS CLI command. The status changes from `CONNECTING` to `CONNECTED` within a few seconds.

      ```
      aws resiliencehubv2 get-service \
        --service-arn {{service-arn}} \
        --query 'service.devOpsAgentConfiguration.status'
      ```

   1. Run a failure mode assessment. When it completes, each failure mode finding includes an `investigationDeepLink` that opens a session in the Agent Space. In that session, confirm that DevOps Agent reads resources in your application accounts.

**Troubleshooting**


| Symptom | Cause and resolution | 
| --- | --- | 
| Validation error: no cross-account role is configured | The Agent Space account has no entry in crossAccountRoles. Complete step 3. | 
| Validation error: Agent Space not found | The Agent Space ARN is incorrect. Check the account ID, Region, and Agent Space ID in the ARN. | 
| Access denied, or status FAILED | One of the following causes:<br />+  The role in the Agent Space account is missing the DevOps Agent permissions, or its trust policy doesn't allow your invoker role. Review steps 1 and 2. <br />+  The `externalId` in the permission model doesn't match the `sts:ExternalId` condition in the role's trust policy. Review steps 1 and 3.  | 
| Discovery reports access denied errors for the Agent Space account | The role in the Agent Space account is missing AWSResilienceHubV2AssessmentExecutionPolicy. Attach it as described in step 1. | 
| Investigations don't include resources from an application account | The application account isn't associated with the Agent Space, or its DevOps Agent role is misconfigured. Complete step 4. | 