

# Manage files, storage, and the Runtime lifecycle

## AgentCore Runtime image and execution role
<a name="bedrock-managed-agents-openai-files-storage-agentcore-runtime-image-and-execution-role"></a>

An AgentCore Runtime for BMA runs a container (Linux ARM64) that starts `codex exec-server` when BMA activates it. The examples' shared image (`common/Dockerfile`, `control_plane.py`) does this and includes Python, boto3, and the AWS CLI. An exec server in a Runtime is told the endpoint and signing service when its session activates it.

The Runtime's execution role needs `bedrock:RegisterOpenAIEnvironment` and `bedrock:CreateOpenAIEnvironmentConnection` on `arn:aws:bedrock:<region>:<account>:project/default/openai-environment/*`, plus ECR pull and CloudWatch Logs permissions. Any command the model runs can use this role, so give it only what your agents' commands need.

## Storage
<a name="bedrock-managed-agents-openai-files-storage-storage"></a>

The following table lists the storage options and their lifecycles.


| Storage | Lifecycle | Use it for | 
| --- | --- | --- | 
| Runtime session storage (for example `/mnt/workspace`) | The Runtime session | The agent's working directory across turns | 
| Amazon S3 Files mounts | Your bucket | Skills that change without a new image, and notes or outputs that outlast sessions | 
| Your own buckets, databases, repositories | Yours | Results your tools write | 

With S3 Files, the agent reads and writes ordinary files and the same data is in your bucket as objects. Synchronization is asynchronous: a completed write can appear in the S3 API after a delay. Each S3 Files access point can expose only one folder. See the [s3-files example](bedrock-managed-agents-openai-examples.md).

## Runtime lifecycle
<a name="bedrock-managed-agents-openai-files-storage-runtime-lifecycle"></a>

A Runtime's idle timeout and maximum lifetime apply to each session's container. Replacing compute doesn't preserve running processes. Session storage and S3-backed files have different lifecycles; review your Runtime's lifecycle and file system settings before you rely on persistence. Updating a Runtime doesn't change sessions that are already running; create a new session to pick up a new image.