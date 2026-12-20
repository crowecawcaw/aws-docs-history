

# Run builds on Lambda MicroVM compute

Lambda MicroVM compute runs each build in its own isolated virtual machine. Builds start fast, can run Docker, and can run for up to 8 hours. Each MicroVM runs at a base size and scales up to 4 times its base vCPU and memory while the build needs them. For pricing information, see [AWS CodeBuild pricing](https://aws.amazon.com/codebuild/pricing/) on the AWS website.

Some features are not supported on Lambda MicroVM compute. If a limitation affects you, use EC2 compute. For more information, see [Limitations of Lambda MicroVM compute](#lambda-microvm.limitations).

**Topics**
+ [Compute types](#lambda-microvm.compute-types)
+ [Which runtimes are included in the curated images?](#lambda-microvm.runtimes)
+ [Which Regions support Lambda MicroVM compute?](#lambda-microvm.regions)
+ [Create a project that uses Lambda MicroVM compute](#lambda-microvm.create)
+ [Run Docker and install packages](#lambda-microvm.docker)
+ [Limitations of Lambda MicroVM compute](#lambda-microvm.limitations)

## Compute types
<a name="lambda-microvm.compute-types"></a>

Set the environment type to `ARM_LAMBDA_MICROVM` and choose one of the `BUILD_MICROVM_*` compute types. The compute type names the base memory. Disk space scales with the compute type. If your build runs out of disk space, choose a larger compute type. For the size of each compute type, see [About on-demand environment types](build-env-ref-compute-types.md#environment.types).

## Which runtimes are included in the curated images?
<a name="lambda-microvm.runtimes"></a>

Lambda MicroVM builds use CodeBuild-managed images from the repository `aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard`. Specify the runtime as the image tag, for example `aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:python3.14`. For the list of tags, see [Lambda MicroVM compute images](lambda-microvm-compute-images.md). Custom images and images from private registries are not supported.

## Which Regions support Lambda MicroVM compute?
<a name="lambda-microvm.regions"></a>

Lambda MicroVM compute is supported in the following AWS Regions: US East (N. Virginia), US East (Ohio), US West (N. California), US West (Oregon), Asia Pacific (Hong Kong), Asia Pacific (Malaysia), Asia Pacific (Mumbai), Asia Pacific (Osaka), Asia Pacific (Seoul), Asia Pacific (Singapore), Asia Pacific (Sydney), Asia Pacific (Thailand), Asia Pacific (Tokyo), Canada (Central), Europe (Frankfurt), Europe (Ireland), Europe (London), Europe (Paris), Europe (Spain), Europe (Stockholm), and South America (São Paulo).

## Create a project that uses Lambda MicroVM compute
<a name="lambda-microvm.create"></a>

To use the AWS CLI, run `create-project` with a Lambda MicroVM environment:

```bash
aws codebuild create-project \
    --name {{my-microvm-project}} \
    --source type=GITHUB,location={{https://github.com/my-org/my-repo}} \
    --artifacts type=NO_ARTIFACTS \
    --service-role {{arn:aws:iam::111122223333:role/my-codebuild-role}} \
    --timeout-in-minutes 60 \
    --environment type=ARM_LAMBDA_MICROVM,computeType=BUILD_MICROVM_BASE_2GB,image=aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:python3.14
```

Your existing buildspec files work unchanged. To change the compute type for one build, use `computeTypeOverride` in `StartBuild`.

## Run Docker and install packages
<a name="lambda-microvm.docker"></a>

Builds run as root, so you can install packages with `yum` or `dnf`. To build or run Docker images, enable privileged mode on the project (`privilegedMode` is `true`). Docker then runs inside the build's own MicroVM.

## Limitations of Lambda MicroVM compute
<a name="lambda-microvm.limitations"></a>

Lambda MicroVM compute does not support the following. CodeBuild rejects a project or build that uses them:
+ Only the ARM architecture is supported (`ARM_LAMBDA_MICROVM`). Lambda MicroVM builds on x86\_64 are not available.
+ Build timeouts over 480 minutes (8 hours).
+ Custom images, private registry credentials, `SERVICE_ROLE` image pull credentials, and custom entrypoints.
+ VPC connectivity and Amazon EFS file systems.
+ Reserved capacity fleets and attribute-based compute (`computeConfiguration`).
+ Batch builds, including webhooks with the `BUILD_BATCH` build type.
+ Local caching. Use `S3` or `NO_CACHE`.
+ Docker image server.
+ The `hostKernel` setting.
+ Debugging with Session Manager (`debugSessionEnabled`).