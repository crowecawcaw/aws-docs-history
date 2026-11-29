

# Switching between data preparation experiences

Legacy data preparation experience refers to the previous data preparation interface in AWS Quick Sight that existed before October 2025. The data preparation experience is the enhanced visual interface that shows step-by-step transformation sequences. Legacy datasets are those created before the data preparation experience, while new datasets are those created after October 2025.

When creating a new dataset, Quick Sight automatically directs you to the data preparation experience. This visual interface offers enhanced capabilities and improved usability for data transformation tasks.

## Opt-out option
<a name="opt-out"></a>

Before saving and publishing a dataset, you have the option to switch back to the legacy data preparation experience, if preferred. This flexibility allows teams to transition at their own pace while becoming familiar with the data preparation experience.

**Important**  
If a dataset is saved and published in the data preparation experience, there will not be an option to go back to the legacy experience. This is by design, as the data preparation experience has significant new features which are not supported in the legacy experience. Hence directly converting datasets from one experience to another is not supported. You will need to create a new dataset to switch to the legacy experience.

## Transition workflow
<a name="transition-workflow"></a>

Once a dataset is saved in either the data preparation experience or the legacy data preparation experience, the transformations cannot be directly converted from one experience to another. However, if a published dataset version exists, you can use version control to go to the previous version which might be in the legacy experience.

Legacy datasets will continue to be accessible for viewing and editing exclusively through the legacy interface. This maintains compatibility with previously established workflows.

Before fully transitioning, take time to familiarize yourself with the data preparation experience. When working with legacy datasets, consider creating a new version using the data preparation experience for future modifications. Use version control to maintain access to legacy versions of datasets if needed. Document any changes in workflow when transitioning from the legacy experience to the data preparation experience to ensure team alignment.