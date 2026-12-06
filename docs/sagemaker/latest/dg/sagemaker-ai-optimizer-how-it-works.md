

# How SageMaker AI optimizer works

SageMaker AI optimizer organizes your work for each use case into a project. The same evaluation criteria guide every stage, so each round of improvement builds on the last.

## The workflow
<a name="sagemaker-ai-optimizer-how-it-works-workflow"></a>

1. **Create a project** – You describe your use case, and the agent creates a project. The project stores your criteria, datasets, experiments, and results, and it's backed by a Git repository.

1. **Define evaluation criteria** – Criteria are versioned quality, latency, and cost metrics. Each metric has an evaluator and a threshold that a model must meet.

1. **Build an evaluation dataset** – Upload a dataset, connect production traces from Amazon CloudWatch, or have the agent generate a first dataset.

1. **Rank candidates on the leaderboard** – Amazon Bedrock models, JumpStart models, and your fine-tuned models are scored and ranked against your thresholds.

1. **Improve the model** – The agent diagnoses each group of failures as a knowledge gap or a behavior issue. It then proposes fixes in order of cost: prompt optimization, then RAG, then fine-tuning. Every fix produces a candidate on the same leaderboard.

1. **Deploy** – Fine-tuned models deploy to a SageMaker AI endpoint. You can shadow test a candidate before you promote it. An Amazon Bedrock model that meets your criteria stays on Amazon Bedrock.

1. **Monitor** – Production monitoring scores a sample of live traffic to your SageMaker AI endpoint against your criteria. The agent doesn't enable monitoring for models on Amazon Bedrock. You can save failing requests as a dataset, and the agent can transform it into a training or evaluation format before you start the next round. For more information, see [Generative AI model monitoring](genai-model-monitoring.md).

## Key concepts
<a name="sagemaker-ai-optimizer-how-it-works-concepts"></a>

Project  
The container for one use case. It's backed by a Git repository that holds the code and specs for everything the agent does.

Evaluation criteria  
A versioned set of metrics, evaluators, and thresholds. The same criteria rank candidates and monitor the model in production.

Evaluator  
A deterministic check, such as exact match, schema validation, or a custom function, or an LLM judge for criteria that need judgment, such as tone.

Candidate  
A model and its configuration, such as a prompt or a fine-tuned version, scored on the leaderboard.

Monitoring job  
A scheduled job that scores a share of production traffic against your criteria and stores the results in Amazon CloudWatch in your account.

Agent skill  
A packaged capability that a coding agent loads to call SageMaker AI through the SageMaker Python SDK.

## How it relates to other SageMaker AI features
<a name="sagemaker-ai-optimizer-how-it-works-relation"></a>

SageMaker AI optimizer builds on existing SageMaker AI features and doesn't replace them. It runs on the same domain and resources as Studio, so a training job created in one also appears in the other. You can add existing resources to a project without migrating them, and switch between SageMaker AI optimizer and the rest of Studio at any time.