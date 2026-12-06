

# GenAI Evaluation

Amazon SageMaker AI Model Evaluation is a general solution for evaluating large language models (LLMs) and other generative AI models against Evaluation Criteria that you define. You can run and manage evaluations at scale, on public benchmarks or on your own benchmarks. You can evaluate frontier and open-source models from Amazon Bedrock, or your own fine-tuned models from SageMaker AI, and then select the best model for your use case. You can also compare models on a Leaderboard, and keep evaluating them after you deploy. The following section helps you choose between this capability and other evaluation options.

The following topics describe how to run evaluations.

**Topics**
+ [Choose an evaluation option](#genai-evaluation-compare)
+ [How GenAI Evaluation works](genai-evaluation-how-it-works.md)
+ [Set up permissions and storage for GenAI Evaluation](genai-evaluation-prerequisites.md)
+ [Prepare an evaluation dataset](genai-evaluation-dataset.md)
+ [Create Evaluators](genai-evaluation-evaluators.md)
+ [Define Evaluation Criteria](genai-evaluation-criteria.md)
+ [Run an evaluation job](genai-evaluation-run.md)
+ [View evaluation results](genai-evaluation-results.md)
+ [Troubleshoot GenAI Evaluation job errors](genai-evaluation-troubleshooting.md)

## Choose an evaluation option
<a name="genai-evaluation-compare"></a>

SageMaker AI and Amazon Bedrock offer other ways to evaluate a model. The following table lists each option and describes when to use it.


| Option | Use it when | 
| --- | --- | 
| GenAI Evaluation | You want a general solution for evaluating LLMs and other generative AI models. You can compare models from Amazon Bedrock and SageMaker AI against the same Evaluation Criteria, reuse your Evaluators, and keep evaluating after you deploy. | 
| Serverless model customization evaluation | You customize a model with serverless model customization and want to evaluate it in the same workflow. For more information, see [Serverless model customization](customize-model.md). | 
| Amazon Bedrock Evaluations | Your models and knowledge bases are in Amazon Bedrock, or you need human workers to rate responses. For more information, see [Evaluate the performance of Amazon Bedrock resources](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html). | 

**Note**  
GenAI Evaluation doesn't support evaluations of agents.