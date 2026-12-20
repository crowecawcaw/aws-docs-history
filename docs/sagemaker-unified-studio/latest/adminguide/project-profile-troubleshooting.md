

# Troubleshooting project profiles

Use the following sections to troubleshoot project profile issues in Amazon SageMaker Unified Studio.

## Recovering an environment configuration reference
<a name="recover-project-profile-environment-reference"></a>

Associate an environment with a current project profile configuration so you can update the project.

### When to use this procedure
<a name="recover-environment-reference-when-to-use"></a>

Use this procedure if `UpdateProject` returns a `ValidationException` with the following message:

```
Environment configuration {{configuration-id}} not present in project profile
```

In this message, `{{configuration-id}}` identifies the environment configuration that `UpdateProject` can't find.

A profile update can replace a configuration that an environment still references. This error occurs when neither the environment's configuration ID nor its stored configuration name identifies a current configuration.

Updating the environment without a destination configuration name can also return an `AccessDeniedException`.

Use `UpdateEnvironment` to associate the environment with a current configuration that is in the same profile and uses the same blueprint.

For this recovery, the destination configuration must use `ON_DEMAND`. If it uses `ON_CREATE`, this procedure temporarily changes it to `ON_DEMAND` before updating the environment and restores `ON_CREATE` afterward. If the destination already uses `ON_DEMAND`, keep its deployment mode.

**Important**  
Recovery redeploys the environment with the latest blueprint version and reconciles its parameters with the destination configuration. Review the destination's settings before continuing.  
If you change a configuration from `ON_CREATE` to `ON_DEMAND`, restore `ON_CREATE` before creating projects that use this profile. For example, new projects don't automatically have a Tooling environment while the Tooling configuration is `ON_DEMAND`.  
Coordinate other configuration changes to this profile, including AWS CloudFormation updates, so restoring the saved configuration list doesn't overwrite newer edits.

### Prerequisites
<a name="recover-environment-reference-prerequisites"></a>

Before you begin, you need the following:
+ A configured AWS CLI profile for the domain's account and AWS Region. For more information about named profiles, see [Configuration and credential file settings in the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html).
+ The `jq` command-line JSON processor. To download it, see [Download jq](https://jqlang.org/download/) on the jqlang website.
+ Permission to call `GetProject`, `GetProjectProfile`, `GetEnvironment`, `UpdateEnvironment`, and `UpdateProject`, including the applicable domain and project permissions.
+ Permission to call `UpdateProjectProfile` if you temporarily change the destination configuration's deployment mode.

### Recover the environment configuration reference
<a name="recover-environment-reference-procedure"></a>

Use the same profile and Region for each command.

1. To save the current details, run the following AWS CLI commands in a new working directory. Replace `{{profile-name}}` with your configured AWS CLI profile and `{{region}}` with the domain's Region. Replace the remaining placeholders with the affected domain, project, and environment IDs:

   ```bash
   DOCS_PROFILE="{{profile-name}}"
   DOCS_REGION="{{region}}"
   DOMAIN_ID="{{domain-id}}"
   PROJECT_ID="{{project-id}}"
   ENVIRONMENT_ID="{{environment-id}}"
   
   aws datazone get-project \
     --domain-identifier "$DOMAIN_ID" --identifier "$PROJECT_ID" \
     --profile "$DOCS_PROFILE" --region "$DOCS_REGION" --output json > project.json
   
   PROJECT_PROFILE_ID=$(jq -r '.projectProfileId' project.json)
   
   aws datazone get-environment \
     --domain-identifier "$DOMAIN_ID" --identifier "$ENVIRONMENT_ID" \
     --profile "$DOCS_PROFILE" --region "$DOCS_REGION" --output json > environment.json
   
   aws datazone get-project-profile \
     --domain-identifier "$DOMAIN_ID" --identifier "$PROJECT_PROFILE_ID" \
     --profile "$DOCS_PROFILE" --region "$DOCS_REGION" --output json > project-profile.json
   ```

   Confirm that the environment belongs to the project and is `ACTIVE`.

1. Choose the destination configuration with the same `environmentBlueprintId` as `environment.json`:

   ```bash
   jq '.environmentConfigurations[] |
     {id, name, environmentBlueprintId, deploymentMode, deploymentOrder}' project-profile.json
   ```

   Set the configuration's exact name. The following example uses `Tooling`:

   ```bash
   CONFIGURATION_NAME="{{Tooling}}"
   ```

1. Save the complete configuration list, retaining all IDs and deployment settings. Remove the response-only `resolvedParameters` field:

   ```bash
   jq '[.environmentConfigurations[] |
     del(.configurationParameters.resolvedParameters)]' project-profile.json > restore-configurations.json
   ```

1. (Conditional) If the destination uses `ON_CREATE`, prepare a list that changes only its deployment mode and removes its deployment order:

   ```bash
   jq --arg name "$CONFIGURATION_NAME" \
     'if ([.[] | select(.name == $name)] | length) != 1
      then error("Expected exactly one destination configuration")
      else map(if .name == $name
        then .deploymentMode = "ON_DEMAND" | del(.deploymentOrder)
        else . end)
      end' restore-configurations.json > temporary-configurations.json
   ```

   Verify that all IDs and other configurations are unchanged, and then apply the list:

   ```bash
   aws datazone update-project-profile \
     --domain-identifier "$DOMAIN_ID" --identifier "$PROJECT_PROFILE_ID" \
     --environment-configurations file://temporary-configurations.json \
     --profile "$DOCS_PROFILE" --region "$DOCS_REGION"
   ```

1. Update the environment with the destination's name. The empty `user-parameters` list adds no parameter overrides:

   ```bash
   aws datazone update-environment \
     --domain-identifier "$DOMAIN_ID" --identifier "$ENVIRONMENT_ID" \
     --environment-configuration-name "$CONFIGURATION_NAME" \
     --blueprint-version latest --user-parameters '[]' \
     --profile "$DOCS_PROFILE" --region "$DOCS_REGION"
   ```

   The environment update is asynchronous. Repeat the following status check until the environment is `ACTIVE` with deployment status `SUCCESSFUL`. Its configuration ID and name must match the destination:

   ```bash
   aws datazone get-environment \
     --domain-identifier "$DOMAIN_ID" --identifier "$ENVIRONMENT_ID" \
     --query '{status:status,configurationId:environmentConfigurationId,configurationName:environmentConfigurationName,deploymentStatus:lastDeployment.deploymentStatus}' \
     --profile "$DOCS_PROFILE" --region "$DOCS_REGION"
   ```

1. (Conditional) If you changed the deployment mode, restore the saved configuration list, even if the environment update failed:

   ```bash
   aws datazone update-project-profile \
     --domain-identifier "$DOMAIN_ID" --identifier "$PROJECT_PROFILE_ID" \
     --environment-configurations file://restore-configurations.json \
     --profile "$DOCS_PROFILE" --region "$DOCS_REGION"
   ```

   Use `GetProjectProfile` to verify the original IDs, modes, and deployment order after restoring the list.

1. After recovery succeeds, retry the original project update and confirm that the project becomes `ACTIVE`.

If recovery fails, contact AWS Support with the domain, project, profile, and environment IDs, Region, error message, and request timestamp.