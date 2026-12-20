

# Creating a custom test template fails with an action error

**Symptom:** Creating a custom test template or a new version returns a `ValidationException` about an action ID or an action parameter.

The following table lists possible causes and solutions.


| Cause | Solution | 
| --- | --- | 
| The action ID isn't an AWS FIS action in this Region. | Check the action ID in the AWS FIS actions reference. | 
| Custom test templates don't support the action. | Remove the action. For the supported actions, see [Fault actions and parameters](next-gen-custom-test-templates-actions.md). | 
| The template is Single AZ, and the action can't be scoped to one Availability Zone. | Remove the action, or create a Single Region or Multi-Region template. | 
| A parameter isn't one that the action accepts. | Use the parameter names from the AWS FIS actions reference. | 
| An SSM action sets documentArn, or sets documentVersion for an AWS FIS document. | Set the document in documentIdentifier. Remove documentVersion for AWS FIS documents. | 