

# How GenAI Evaluation works

A GenAI Evaluation job runs a model or a set of responses through Evaluators, and then compares the scores with the thresholds in your Evaluation Criteria. This topic describes the parts of a job and the order in which you create them.

## Concepts
<a name="genai-evaluation-how-it-works-concepts"></a>
+ **Evaluation dataset** – The prompts to send to the model, and optionally the reference answers to compare with. For more information, see [Prepare an evaluation dataset](genai-evaluation-dataset.md).
+ **Evaluator** – The scorer for each response. Use a built-in Evaluator, write a judge prompt that an LLM follows, or write your own scoring code in a AWS Lambda (Lambda) function. For more information, see [Create Evaluators](genai-evaluation-evaluators.md).
+ **Evaluation Criteria** – The pass or fail bar for a job. One Evaluation Criteria document describes one benchmark: the dataset, the Evaluators that score each sample, and the pass conditions that decide whether each sample and the whole benchmark pass, such as `accuracy >= 0.85`. For more information, see [Define Evaluation Criteria](genai-evaluation-criteria.md).
+ **Candidate** – The model that you evaluate. It can be a model on Amazon Bedrock, a JumpStart model, a fine-tuned model package, or a SageMaker AI endpoint that you already run.
+ **Judge model** – The model that an LLM judge uses to score responses. The judge runs on Amazon Bedrock.
+ **Job** – One run of the evaluation. You create it with the `CreateJob` API and the job category `GenAIEvaluation`.

## Workflow
<a name="genai-evaluation-how-it-works-workflow"></a>

An evaluation has five steps, from preparing your data to reviewing the results. The following diagram shows the steps in order, and shows where the candidate model that you evaluate joins the process when you create the evaluation job. The numbered list after the diagram describes each step.

![A diagram of the evaluation process. You prepare a dataset, create Evaluators, create Evaluation Criteria, and create an evaluation job with a candidate model, which can be an Amazon Bedrock model, an open-weight model, a fine-tuned model, or a SageMaker AI inference endpoint. You then review the results.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/genai-evaluation/genai-evaluation-process.png)


1. Prepare an evaluation dataset. Upload your data to Amazon Simple Storage Service (Amazon S3), and create a dataset in SageMaker AI to get a dataset ARN. For more information, see [Prepare an evaluation dataset](genai-evaluation-dataset.md).

1. Create the Evaluators that score your responses, or choose built-in Evaluators. For more information, see [Create Evaluators](genai-evaluation-evaluators.md).

1. Create Evaluation Criteria that reference the dataset, the Evaluators, and your thresholds. For more information, see [Define Evaluation Criteria](genai-evaluation-criteria.md).

1. Create an evaluation job that names the candidate, the Evaluation Criteria, and an output location. For more information, see [Run an evaluation job](genai-evaluation-run.md).

1. Review the scores for each sample and the result for each criterion. For more information, see [View evaluation results](genai-evaluation-results.md).

## What you can evaluate
<a name="genai-evaluation-how-it-works-what-you-can-evaluate"></a>


| Candidate | How you name it | Inference provider | 
| --- | --- | --- | 
| A base model on Amazon Bedrock | Bedrock model ID, inference profile ID, or foundation model ARN in ModelId | BEDROCK | 
| A base model that Amazon Bedrock hosts by Mantle model ID | The Mantle model ID in ModelId, for example google.gemma-4-31b. Fine-tuned model packages, endpoints, and ARNs aren't supported. | BEDROCK\_MANTLE | 
| A JumpStart base model | The hub content ARN of the model in ModelId | SAGEMAKER | 
| A fine-tuned model | The base model in ModelId and the model package ARN in InputModelPackageArn | SAGEMAKER | 
| A model that you already host | The endpoint ARN in EndpointArn | SAGEMAKER | 

## Next steps
<a name="genai-evaluation-how-it-works-next"></a>
+ To set up permissions and storage, see [Set up permissions and storage for GenAI Evaluation](genai-evaluation-prerequisites.md).