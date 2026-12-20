

# Update project profiles

 Complete the following procedure to update a project profile for your domain.

1. Navigate to the Amazon SageMaker management console at [https://console.aws.amazon.com/datazone](https://console.aws.amazon.com/datazone) and use the region selector in the top navigation bar to choose the appropriate AWS Region.

1. Choose an existing domain where you want to update a project profile.

1. Choose the **Project profiles** tab and then choose the project profile that you want to update. You can choose the All capabilities project profile, the Generative AI application development project profile, the SQL analytics project profile, or your custom project profile.

1. In the project profile details page, choose **Edit**.

1. You can make changes to the project profile description, default Tooling blueprint deployment settings, including systems manager configuration parameters, the Tooling blueprint parameters, and notes for project owners. Here you can also choose between default storage and Git storage.

   Once you're done making updates, choose **Save**.

## Preserving environment configuration IDs
<a name="preserve-environment-configuration-ids"></a>

Omitting an ID creates a new configuration instead of updating the existing configuration. The service doesn't automatically associate existing environments with it. To update a configuration with the AWS CLI or an SDK, include its existing `id`. Use `GetProjectProfile` to retrieve these IDs before making changes.

If you manage the project profile with AWS CloudFormation, don't add configuration IDs to your template. The `EnvironmentConfigurationId` property is read-only. Keep the configuration names stable when updating existing configurations, and coordinate stack updates with any changes made directly through the API.

To change one configuration and keep the others unchanged, get the current profile, build the complete configuration list, and then send the update. This example uses the `jq` command-line JSON processor. To download it, see [Download jq](https://jqlang.org/download/) on the jqlang website.

Replace `{{profile-name}}` with your configured AWS CLI profile and `{{region}}` with the domain's AWS Region. Replace the remaining placeholders with your domain ID, project profile ID, configuration name, and new description:

```bash
aws datazone get-project-profile \
  --domain-identifier "{{domain-id}}" --identifier "{{project-profile-id}}" \
  --profile "{{profile-name}}" --region "{{region}}" \
  --output json > project-profile.json

jq --arg name "{{configuration-name}}" --arg description "{{new-description}}" \
  '[.environmentConfigurations[] |
    del(.configurationParameters.resolvedParameters) |
    if .name == $name then .description = $description else . end]' \
  project-profile.json > environment-configurations.json

aws datazone update-project-profile \
  --domain-identifier "{{domain-id}}" --identifier "{{project-profile-id}}" \
  --environment-configurations file://environment-configurations.json \
  --profile "{{profile-name}}" --region "{{region}}"
```

The request keeps the existing `id` for every configuration and removes `resolvedParameters` from the saved response before sending the update.

For instructions on recovering an environment configuration reference after a project update fails, see [Recovering an environment configuration reference](project-profile-troubleshooting.md#recover-project-profile-environment-reference).