

# Run builds locally with the AWS CodeBuild agent

You can use the AWS CodeBuild agent to run CodeBuild builds on a local machine. The agent is a single multi-architecture image based on Amazon Linux 2023 that supports x86\_64 and ARM (arm64) hosts. Docker pulls the variant that matches your machine.

You can also subscribe to receive notifications when new versions of the agent are published. 

## Prerequisites
<a name="use-codebuild-agent.prerequisites"></a>

Before you begin, you need to do the following:
+ Install Git on your local machine.
+ Install and set up [Docker](https://www.docker.com/) on your local machine.

## Set up the build image
<a name="use-codebuild-agent.setup-image"></a>

You only need to set up the build image the first time you run the agent, or when the image has changed.

**To set up the build image**

1. If you want to use a curated Amazon Linux 2 image, you can pull it from the CodeBuild public Amazon ECR repository at [https://gallery.ecr.aws/codebuild/amazonlinux-x86\_64-standard](https://gallery.ecr.aws/codebuild/amazonlinux-x86_64-standard) with the following command:

   ```
   $ docker pull public.ecr.aws/codebuild/amazonlinux-x86_64-standard:6.0
   ```

   Alternatively, if you want to use another Linux image, perform the following steps:

   1. Clone the CodeBuild image repo:

      ```
      $ git clone https://github.com/aws/aws-codebuild-docker-images.git
      ```

   1. Change to the image directory. For this example, use the `aws/codebuild/standard:8.0` image:

      ```
      $ cd aws-codebuild-docker-images/ubuntu/standard/8.0
      ```

   1. Build the image. This will take several minutes. 

      ```
      $ docker build -t aws/codebuild/standard:8.0 .
      ```

1. Download the CodeBuild agent.

   To download the agent for x86\_64 or ARM, run the following Docker command:

   ```
   $ docker pull public.ecr.aws/codebuild/local-builds:latest
   ```

   The `aarch64` tag still points to the ARM image for existing scripts. Use the `latest` tag for both architectures.

1. <a name="codebuild-agent-sha"></a>The CodeBuild agent is available from [https://gallery.ecr.aws/codebuild/local-builds](https://gallery.ecr.aws/codebuild/local-builds). 

   The multi-architecture `latest` image of the agent has the following Secure Hash Algorithm (SHA-256) signature:

   ```
   sha256:3dcbb345498ef39249e0680a41aa72c410c4f0895aa0ded5623664f8fd4d7111
   ```

   You can use the SHA to identify the version of the agent. To find the SHA, run the following command and look under `RepoDigests`. This value shows the digest of the multi-architecture image index.

   ```
   $ docker inspect public.ecr.aws/codebuild/local-builds:latest
   ```

## Run the CodeBuild agent
<a name="use-codebuild-agent.run-agent"></a>

**To run the CodeBuild agent**

1. Change to the directory that contains your build project source.

1. Download the [codebuild\_build.sh](https://github.com/aws/aws-codebuild-docker-images/blob/master/local_builds/codebuild_build.sh) script:

   ```
   $ curl -O  https://raw.githubusercontent.com/aws/aws-codebuild-docker-images/master/local_builds/codebuild_build.sh
   $ chmod +x codebuild_build.sh
   ```

1. Run the `codebuild_build.sh` script and specify your container image and the output directory. The following command works on both x86\_64 and ARM machines.

   In the following command, replace `{{<container-image>}}` with the name of a container image that matches the architecture of your machine. Replace `{{<output directory>}}` with the path to your output directory:

   ```
   $ ./codebuild_build.sh -i {{<container-image>}} -a {{<output directory>}}
   ```

   On x86\_64, use an image such as `aws/codebuild/standard:8.0` or `public.ecr.aws/codebuild/amazonlinux-x86_64-standard:6.0`. On ARM, use an image such as `public.ecr.aws/codebuild/amazonlinux-aarch64-standard:3.0`.

   The script launches the build image and runs the build on the project in the current directory. To specify the location of the build project, add the `-s {{<build project directory>}}` option to the script command.

## Receive notifications for new CodeBuild agent versions
<a name="receive-codebuild-agent-notifications"></a>

You can subscribe to Amazon SNS notifications so you will be notified when new versions of the AWS CodeBuild agent are released. 

**To subscribe to CodeBuild agent notifications**

1. Open the Amazon SNS console at [https://console.aws.amazon.com/sns/v3/home](https://console.aws.amazon.com/sns/v3/home). 

1. In the navigation bar, if it's not already selected, change the AWS Region to **US East (N. Virginia)**. You must select this AWS Region because the Amazon SNS notifications that you are subscribing to are created in this Region. 

1. In the navigation pane, choose **Subscriptions**. 

1. Choose **Create subscription**. 

1. In **Create subscription**, do the following: 

   1. For **Topic ARN**, use the following Amazon Resource Name (ARN): 

      ```
      arn:aws:sns:us-east-1:850632864840:AWS-CodeBuild-Local-Agent-Updates
      ```

   1. For **Protocol**, choose **Email** or **SMS**. 

   1. For **Endpoint**, choose where (email or SMS) to receive the notifications. Enter an email or address or phone number, including area code. 

   1. Choose **Create subscription**. 

   1. Choose **Email** to receive an email asking you to confirm your subscription. Follow the directions in the email to complete your subscription. 

      If you no longer want to receive these notifications, use the following procedure to unsubscribe. 

**To unsubscribe from CodeBuild agent notifications**

1. Open the Amazon SNS console at [https://console.aws.amazon.com/sns/v3/home](https://console.aws.amazon.com/sns/v3/home). 

1. In the navigation pane, choose **Subscriptions**. 

1. Select the subscription and from **Actions**, choose **Delete subscriptions**. When you are prompted to confirm, choose **Delete**. 