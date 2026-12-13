

# Model customization

Amazon SageMaker AI model customization lets you adapt foundation models to your specific use case by training them on your data. You choose a *customization technique* (how the model learns), a *training type* (how much of the model to update), and an *infrastructure option* (where to run the job).

## Overview
<a name="customizing-models-overview"></a>

**Customization techniques** define *how* your model learns from data:
+ **SFT** (Supervised Fine-Tuning) — Train on labeled prompt-response pairs. See [SFT](customizing-models-sft.md).
+ **DPO** (Direct Preference Optimization) — Train on preferred vs rejected response pairs. See [DPO](customizing-models-dpo.md).
+ **RFT** (Reinforcement Fine-Tuning) — Optimize via reward signals (RLVR or RLAIF). See [RFT](customizing-models-rft.md).
+ **MTRL** (Multi-Turn Reinforcement Learning) — Train agents for multi-step agentic tasks. See [Multi-turn reinforcement learning](model-customize-mtrl.md).
+ **Continuous Customization** — Chain techniques sequentially. See [Continuous customization](customizing-models-continuous.md).
+ **Distillation** — Transfer knowledge from a teacher model to a student model. See [Distillation](customizing-models-distillation.md).

**Training types** determine *how much* of the model to update:
+ **LoRA** (Low-Rank Adaptation) — Trains a small set of adapter weights. Lower cost, faster training. See [LoRA](customizing-models-lora.md).
+ **FFT** (Full Fine-Tuning) — Updates all model weights. Higher compute, deeper customization. See [FFT](customizing-models-fft.md).

**Infrastructure options** control *where* your training job runs:
+ **Serverless** — Fully managed, no instance selection. Best for quick experimentation and production jobs without ops overhead. Serverless model customization also supports training session APIs, which give you full control over your training loop without managing GPU infrastructure. See [Serverless model customization](customize-model.md) and [Training session APIs](customizing-models-training-sessions.md).
+ **SageMaker AI Training Jobs** — Ephemeral jobs where you select instance type. Uses **Recipes** for pre-configured training. See [SageMaker AI Training Jobs](customizing-models-training-jobs.md).
+ **HyperPod** — Persistent clusters with advanced fault recovery. Uses **Recipes** for distributed training on Amazon EKS or Slurm. See [HyperPod](customizing-models-hyperpod.md).

## Choosing your approach
<a name="customizing-models-choosing"></a>

Before customizing, consider whether a simpler approach meets your needs:

Prompt Engineering  
Your model gives acceptable answers but needs better tone, format, or style. No training required — fast iteration. See [Prompt engineering for foundation models](https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models-customize-prompt-engineering.html).

RAG (Retrieval Augmented Generation)  
Your model lacks knowledge about your specific domain. Augment with external knowledge sources without retraining. See [Retrieval Augmented Generation](https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models-customize-rag.html).

Fine-tuning  
Your model needs to consistently learn new behaviors, styles, or domain expertise. Train on your data to change model weights. Continue reading this guide.

## Prerequisites
<a name="customizing-models-prerequisites"></a>

Before you start a customization workflow, review the prerequisites for the infrastructure and technique you plan to use:
+ For serverless model customization prerequisites and required IAM permissions, see [Prerequisites](model-customize-open-weight-prereq.md).
+ For multi-turn reinforcement learning (MTRL), see [Prerequisites](model-customize-mtrl-prereqs.md).
+ For HyperPod cluster setup, see [Prerequisites for using SageMaker AI HyperPod](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-prerequisites.html).

### Network and encryption considerations
<a name="customizing-models-network-encryption"></a>

Serverless customization jobs, SageMaker AI Training Jobs, and HyperPod support customer-managed networking and encryption settings, but each infrastructure option is configured differently.
+ For serverless customization and SageMaker AI Training Jobs, provide subnets and security groups that can reach your training data, image sources, and logging destinations. If your subnets do not have internet egress, make sure you have routes or VPC endpoints for services such as Amazon S3, Amazon ECR, and CloudWatch Logs.
+ For multi-turn RL jobs, see [Configure a VPC for multi-turn RL jobs](model-customize-mtrl-vpc.md).
+ For HyperPod in your own VPC, see [IAM role for SageMaker HyperPod](sagemaker-hyperpod-prerequisites-iam.md#sagemaker-hyperpod-prerequisites-iam-role-for-hyperpod) for the additional permissions required to create and manage network interfaces.

If you use customer-managed KMS key encryption for model customization inputs, outputs, or artifacts, make sure the relevant execution role can use that key and that the key policy trusts the role you pass to the job. If your input data in Amazon S3 is encrypted with a customer-managed key, the execution role also needs permission to decrypt that data. For the key parameters, key policy, and permissions for training jobs, see [Use AWS KMS keys with SageMaker AI training jobs](encryption-at-rest-training.md). Serverless fine-tuning jobs support only the output key (`OutputDataConfig.KmsKeyId`, or `kms_key_id` in the SageMaker AI Python SDK) and reject `VolumeKmsKeyId`. Serverless evaluation jobs accept `VolumeKmsKeyId` only for LLM-as-a-judge evaluations. These evaluations must run on CPU instances. For multi-turn RL encryption guidance, see [Encryption at rest for multi-turn reinforcement learning](model-customize-mtrl-encryption-at-rest.md). If you do not specify a customer-managed key, SageMaker AI uses its default encryption settings.

For serverless and training job flows, the execution role also needs permission to discover available VPCs, roles, and KMS keys when you configure these advanced settings. The recommended managed policy already covers this; if you manage permissions manually, include the advanced-settings permissions described under [Setting up permissions manually](model-customize-open-weight-prereq.md#model-customize-open-weight-iam-manual).

## Supported models for fine-tuning
<a name="customizing-models-supported"></a>

The following models are available for customization across serverless, SageMaker AI Training Jobs, and HyperPod infrastructure.


| Provider | Model | Model ID | Serverless | Training Jobs | HyperPod | 
| --- | --- | --- | --- | --- | --- | 
| Alibaba | Qwen3.8 27B | huggingface-vlm-qwen3-8-27b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3.6 27B | huggingface-vlm-qwen3-6-27b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3.6 A3B 35B | huggingface-vlm-qwen3-6-35b-a3b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3.5 27B | huggingface-vlm-qwen3-5-27b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3.5 9B | huggingface-vlm-qwen3-5-9b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3.5 4B | huggingface-vlm-qwen3-5-4b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3 32B | huggingface-reasoning-qwen3-32b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3 14B | huggingface-reasoning-qwen3-14b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3 8B | huggingface-reasoning-qwen3-8b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3 4B | huggingface-reasoning-qwen3-4b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3 1.7B | huggingface-reasoning-qwen3-1-7b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen3 0.6B | huggingface-reasoning-qwen3-06b | ✓ | ✓ | ✓ | 
| Alibaba | Qwen2.5 Instruct 72B | huggingface-llm-qwen2-5-72b-instruct | ✓ | ✓ | ✓ | 
| Alibaba | Qwen2.5 Instruct 32B | huggingface-llm-qwen2-5-32b-instruct | ✓ | ✓ | ✓ | 
| Alibaba | Qwen2.5 Instruct 14B | huggingface-llm-qwen2-5-14b-instruct | ✓ | ✓ | ✓ | 
| Alibaba | Qwen2.5 Instruct 7B | huggingface-llm-qwen2-5-7b-instruct | ✓ | ✓ | ✓ | 
| DeepSeek | R1 Distill Qwen 32B | deepseek-llm-r1-distill-qwen-32b | ✓ | ✓ | ✓ | 
| DeepSeek | R1 Distill Qwen 14B | deepseek-llm-r1-distill-qwen-14b | ✓ | ✓ | ✓ | 
| DeepSeek | R1 Distill Qwen 7B | deepseek-llm-r1-distill-qwen-7b | ✓ | ✓ | ✓ | 
| DeepSeek | R1 Distill Qwen 1.5B | deepseek-llm-r1-distill-qwen-1-5b | ✓ | ✓ | ✓ | 
| DeepSeek | R1 Distill Llama 70B | deepseek-llm-r1-distill-llama-70b | ✓ | ✓ | ✓ | 
| DeepSeek | R1 Distill Llama 8B | deepseek-llm-r1-distill-llama-8b | ✓ | ✓ | ✓ | 
| Google | Gemma 4 31B | huggingface-vlm-gemma-4-31b-it | ✓ | ✓ | ✓ | 
| Google | Gemma 4 26B A4B | huggingface-vlm-gemma-4-26b-a4b-it | ✓ | ✓ | ✓ | 
| Google | Gemma 4 E4B | huggingface-vlm-gemma-4-e4b-it | ✓ | ✓ | ✓ | 
| Meta | Muse Glimmer 30B | huggingface-vlm-muse-glimmer-30b | ✓ | ✓ | ✓ | 
| Meta | Llama 3.3 Instruct 70B | meta-textgeneration-llama-3-3-70b-instruct | ✓ | ✓ | ✓ | 
| Meta | Llama 3.2 Instruct 3B | meta-textgeneration-llama-3-2-3b-instruct | ✓ | ✓ | ✓ | 
| Meta | Llama 3.2 Instruct 1B | meta-textgeneration-llama-3-2-1b-instruct | ✓ | ✓ | ✓ | 
| Meta | Llama 3.1 Instruct 8B | meta-textgeneration-llama-3-1-8b-instruct | ✓ | ✓ | ✓ | 
| Mistral AI | Ministral 3 Instruct 2512 BF16 14B | huggingface-vlm-ministral-3-14b-instruct-2512-bf16 | ✓ | ✓ | ✓ | 
| Mistral AI | Ministral 3 Instruct 2512 BF16 8B | huggingface-vlm-ministral-3-8b-instruct-2512-bf16 | ✓ | ✓ | ✓ | 
| Mistral AI | Ministral 3 Instruct 2512 BF16 3B | huggingface-vlm-ministral-3-3b-instruct-2512-bf16 | ✓ | ✓ | ✓ | 
| NVIDIA | Nemotron 3 Super 120B (A12B) | huggingface-llm-nvidia-nemotron-3-super-120b-a12b-bf16 | ✓ | ✓ | ✓ | 
| NVIDIA | Nemotron 3 Nano 30B (A3B) | huggingface-reasoning-nvidia-nemotron-3-nano-30b-a3b-bf16 | ✓ | ✓ | ✓ | 
| NVIDIA | Nemotron 3 Nano 4B | huggingface-reasoning-nvidia-nemotron-3-nano-4b-bf16 | ✓ | ✓ | ✓ | 
| NVIDIA | Nemotron 3.5 Lightning 30B (A3B) | huggingface-reasoning-nemotron-3-5-lightning-30b-a3b-bf16 | ✓ | ✓ | ✓ | 
| OpenAI | GPT OSS 120B | openai-reasoning-gpt-oss-120b | ✓ | ✓ | ✓ | 
| OpenAI | GPT OSS 20B | openai-reasoning-gpt-oss-20b | ✓ | ✓ | ✓ | 

For Amazon Nova models, see the Nova walkthrough under [Serverless model customization](customize-model.md).