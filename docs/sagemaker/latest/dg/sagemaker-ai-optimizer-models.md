

# Models in SageMaker AI optimizer

Use the **Models** page to find a model for your use case, and then evaluate or deploy the model in a Project. To open the page, choose **Models** in the navigation pane. In a Project, you can also browse the same models in the Project's **Catalog**.

## Model sources
<a name="sagemaker-ai-optimizer-models-sources"></a>

The **Models** page lists models from two sources in your AWS Region:

Amazon Bedrock  
Amazon Bedrock hosts these models for you, so you use a model without deploying it. The page lists the Amazon Bedrock models that your Region offers on demand or through a US, EU, or APAC cross-Region inference profile. For more information about Amazon Bedrock models, see [Models at a glance](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards.html).

Amazon SageMaker JumpStart  
The page lists all the models that JumpStart offers in your Region. You can deploy supported JumpStart models to a SageMaker AI endpoint in your account. Hosting and customization options vary by model. For more information about JumpStart models, see [Available foundation models](jumpstart-foundation-models-latest.md).

Some models are available from both sources. For each model, the page shows its current name, its provider, and the sources that offer it. To narrow the list, search for a model, or filter the list by source or provider.

## Model details
<a name="sagemaker-ai-optimizer-models-details"></a>

Search or filter the list, and then choose a model card to see its details. The details describe what the model can do and the supported ways to run it. For each way to run it, you can see billing information and a link to pricing. From the details, you can also evaluate the model or, for a supported JumpStart model, deploy it.

## Evaluation and deployment
<a name="sagemaker-ai-optimizer-models-actions"></a>

From the **Models** page, you can take the following actions for a model:

**Evaluate**  
Ask the agent to evaluate a model against the evaluation criteria of a Project. Start from the model in the list or from its details. For more information about evaluation criteria, see [Goal and evaluation criteria in SageMaker AI optimizer](sagemaker-ai-optimizer-goal.md).

**Deploy**  
Ask the agent to deploy a supported JumpStart model to a SageMaker AI endpoint. Start from the model's details. Amazon Bedrock is a fully managed service, so you use its models through an API without deploying them.

For either action, you choose an existing Project or create a Project. The Project's conversation with the agent then opens with your request. In a Project's **Catalog**, the same actions send your request to that Project's conversation.