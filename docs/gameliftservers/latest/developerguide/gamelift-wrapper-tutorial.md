

# Tutorial: Quick onboarding with the Amazon GameLift Servers wrapper

Welcome to the onboarding tutorial for Amazon GameLift Servers. In this tutorial, you rapidly deploy your game server to be hosted on a fleet of cloud-based compute resources. Use this tutorial to skip the work of integrating the server SDK for Amazon GameLift Servers into your game code, and instead deploy your game with the minimal functionality to communicate with the Amazon GameLift Servers service and run game sessions. You will set up a basic hosting solution and use it to experience the full range of features such as automatic scaling and matchmaking. It's also a great way to host a prototype of your game as part of a live demo or for testing.

Key benefits of this onboarding method:
+ Deploy your game server for hosting quickly.
+ Zero game code changes and no modifications required.
+ Use this method with any game executable, regardless of game engine.
+ Explore all Amazon GameLift Servers management tools, including monitoring for game session activity and hosting health.

**Note**  
The wrapper is intended for evaluation and basic production use. Advanced features such as detailed player session management require a full server SDK integration.

**Important**  
The AWS resources that you create in this tutorial might incur charges to your AWS account. When you finish the tutorial, delete the resources to avoid ongoing charges. For instructions, see [Clean up resources](#gamelift-wrapper-tutorial-cleanup).

## Prerequisites
<a name="gamelift-wrapper-tutorial-prerequisites"></a>

Before you begin, ensure you have:
+ An AWS account with appropriate permissions
+ AWS CLI installed
+ Go 1.26\+
+ A multiplayer game server executable
+ Make (Linux/Mac)
+ Git installed with an active account
+ Docker installed on your local machine (only to deploy to a managed container fleet)

## Overview
<a name="gamelift-wrapper-tutorial-overview"></a>

In this tutorial, you deploy your game server to either a managed EC2 fleet or a managed container fleet. Steps 2 and 4 each have a subsection for each fleet type. Follow the subsection for the fleet type that you choose. Steps 1 and 3 note where the fleet types differ. The other steps are the same for both fleet types. For more information about each fleet type, see [Amazon GameLift Servers managed EC2 fleets](fleets-intro-managed.md) and [Amazon GameLift Servers managed container fleets](fleets-intro-containers.md).

This tutorial includes the following steps:

1. Get and build the wrapper

1. Prepare your game directory

1. Configure the wrapper

1. Deploy your game server to a managed EC2 fleet or a managed container fleet

1. Create and connect to a game session

1. Monitor and manage your game servers

1. Scale your game servers

## Step 1: Get and build the game server wrapper
<a name="gamelift-wrapper-tutorial-step1"></a>

You can get the game server wrapper source from the game server wrapper repository on the GitHub website. To get the source with Git over SSH, run the following commands:

```bash
git clone git@github.com:amazon-gamelift/amazon-gamelift-servers-game-server-wrapper.git
cd amazon-gamelift-servers-game-server-wrapper
```

By default, the build targets the operating system and architecture of your local machine. Build the wrapper for the operating system of your fleet instances. A managed container fleet supports Linux only.

### Windows
<a name="gamelift-wrapper-tutorial-step1-windows"></a>

For a managed EC2 fleet that runs Windows, run the following command:

```powershell
powershell -file .\build.ps1
```

For a managed EC2 fleet that runs Linux, or for a managed container fleet, run the following command:

```powershell
powershell -file .\build.ps1 -GoOS linux -GoArch amd64
```

### Mac and Linux
<a name="gamelift-wrapper-tutorial-step1-mac-linux"></a>

For a managed EC2 fleet that runs Linux, or for a managed container fleet, run the following command:

```bash
GOOS=linux GOARCH=amd64 make build
```

To build for a managed EC2 fleet that runs Windows, run the build on Windows.

For an arm64 instance type, such as `c6g.large`, replace `amd64` with `arm64` in the Linux build commands.

On a successful build, an `out` directory is added to the root directory of the wrapper. The build artifacts are in a subfolder for the target operating system and architecture, for example `out/linux/amd64`. This subfolder contains a folder for each hosting option. A managed EC2 fleet uses the `gamelift-servers-managed-ec2` folder. A managed container fleet uses the `gamelift-servers-managed-containers` folder.

## Step 2: Prepare your game directory
<a name="gamelift-wrapper-tutorial-step2"></a>

Prepare a game directory on your local machine. This directory must contain all the files that you need to run your game server with Amazon GameLift Servers: the game server wrapper, its `config.yaml` file, and your game server build. Copy your game server executable and all the files that it requires into the folder for your fleet type. You can have nested directories as needed.

### Managed EC2 fleet
<a name="gamelift-wrapper-tutorial-step2-ec2"></a>

Use the `gamelift-servers-managed-ec2` folder in the build output, for example `out/linux/amd64/gamelift-servers-managed-ec2` for a Linux fleet or `out/windows/amd64/gamelift-servers-managed-ec2` for a Windows fleet. The following example shows the directory structure:

```
gamelift-servers-managed-ec2
│-- config.yaml
│-- amazon-gamelift-servers-game-server-wrapper
│-- MyGame
│   │-- my-server-executable
│   │-- my-game-settings
│   │ ......
```

### Managed container fleet
<a name="gamelift-wrapper-tutorial-step2-containers"></a>

Use the `gamelift-servers-managed-containers` folder in the build output, for example `out/linux/amd64/gamelift-servers-managed-containers`. Your game server must be a Linux build. The folder also contains a `Dockerfile` that packages the folder into a container image. The following example shows the directory structure:

```
gamelift-servers-managed-containers
│-- config.yaml
│-- Dockerfile
│-- amazon-gamelift-servers-game-server-wrapper
│-- MyGame
│   │-- my-server-executable
│   │-- my-game-settings
│   │ ......
```

## Step 3: Configure the wrapper for your fleet
<a name="gamelift-wrapper-tutorial-step3"></a>

Edit the config.yaml file to configure the wrapper for logging, port setup, and server initialization.

1. **Configure the logging settings**. The game server wrapper generates log messages for each game server process. By default, the log level is set to debug for maximum verbosity. This is really useful during setup and troubleshooting and determines how detailed the log messages are - in this case, the most verbose. Options include debug, info, warn, and error (least verbose).

1. **Specify the path to the game server log directory**. For a managed EC2 fleet, the default path for game server logs is `./game-server-logs`. This directory contains all the logs generated by your game server. When a game session ends, the logs are uploaded to Amazon GameLift Servers, and you can download them as game session logs. For more information, see [Troubleshoot game server wrapper issues](#gamelift-wrapper-tutorial-troubleshoot). The configuration for a managed container fleet doesn't include this setting.

1. **Define network port configuration**. Set the game port to a value that you prefer. For this tutorial, specify one port only. You create a fleet that runs only one concurrent game server process per instance. If you decide to run multiple processes at a time, you'll need to configure enough ports for each concurrent process. The default value is 37016 as shown in the config file. For a managed EC2 fleet using Linux builds, use ports 22 and 1026–60000. For a managed EC2 fleet using Windows builds, use ports 1026–60000. For a managed container fleet, the game port is the port inside the container, and it must be in the container port range of the container group definition (37016–37020 in this tutorial).

1. **Set up the path to the game server executable**. For `./MyGame/my-server-executable` customize the path to your game server executable with the actual name and location for it. This is the entry point for launching your game server.

1. **Configure the game server arguments**. At a minimum, specify a --port argument and use the same game port value you defined before. The "pos" value 0 indicates this is the first argument. Add other arguments as needed. These arguments are passed to your game server when it's launched, allowing you to configure its runtime behavior.

   1. Argument: `"--port"`

   1. Value: `"{{.GamePort}}"` for a managed EC2 fleet, or `"{{.ContainerPort}}"` for a managed container fleet

   1. Position: `0` (First argument in the list)

The following YAML example shows a sample configuration for a managed EC2 fleet:

```yaml
log-config:
  wrapper-log-level: debug
  game-server-logs-dir: ./game-server-logs
ports:
  gamePort: 37016
game-server-details:
  executable-file-path: ./MyGame/my-server-executable
  game-server-args:
    - arg: "--port"
      val: "{{.GamePort}}"
      pos: 0
```

For a managed container fleet, remove `game-server-logs-dir` and use `"{{.ContainerPort}}"` as the port value.

## Step 4: Deploy your game server
<a name="gamelift-wrapper-tutorial-step4"></a>

Deploy your game directory to a fleet. Follow the subsection for your fleet type.

### Managed EC2 fleet
<a name="gamelift-wrapper-tutorial-step4-ec2"></a>

Amazon GameLift Servers manages the lifecycle of a fleet's instances. It launches new instances with your build installed, replaces instances as needed, and manages the game server processes that run on each instance. A managed EC2 fleet can have instances in multiple locations to support players wherever they are.

#### Upload the game server build
<a name="gamelift-wrapper-tutorial-step4-ec2-upload"></a>

You've now completed all the required elements of your game server build (game server wrapper, config.yaml, and your game server files), and you're ready to upload your game build to Amazon GameLift Servers for hosting. The quickest way to upload your game build is by using the AWS CLI command `upload-build` as shown in the following example.

Uploading a game build with Windows:

```powershell
aws gamelift upload-build `
    --name gamelift-test-2025-03-11-1 `
    --build-version gamelift-test-2025-03-11-1 `
    --build-root out/windows/amd64/gamelift-servers-managed-ec2 `
    --operating-system WINDOWS_2022 `
    --server-sdk-version 5.6.2 `
    --region us-west-2
```

For a Linux fleet, set `--build-root` to `out/linux/amd64/gamelift-servers-managed-ec2` and `--operating-system` to `AMAZON_LINUX_2023`. On Mac or Linux, end each line with `\` instead of ```. Record the build ID from the response. You use it to create the fleet.

#### Create the managed EC2 fleet
<a name="gamelift-wrapper-tutorial-step4-ec2-fleet"></a>

The following steps describe a minimal fleet configuration, so you can be up and running as soon as possible.

1. Open the [Amazon GameLift Servers console](https://console.aws.amazon.com/gamelift/).

1. In the navigation bar, check which Region your build is in. Your fleet must be in the same Region, or you can't choose your build.

1. In the navigation pane, under **Managed EC2**, choose **Builds**.

1. On the **Builds** page, choose the build that you uploaded to open its details page.

1. In the **Fleets** section, choose **Create fleet**.

1. Enter a name and description, and then choose **Next**.

1. On the **Define instance details** page, the build's Region is selected by default. Choose any additional locations that you want to add.

1. For **Fleet type**, choose **On-Demand**.

1. Under **Instance types**, choose an instance type that matches the architecture of your build, such as **c5.large** for an x86\_64 build, and then choose **Next**.

1. Under **Runtime configuration**, set the launch path to the wrapper executable instead of your game server. For a Windows fleet, the launch path is `C:\game\amazon-gamelift-servers-game-server-wrapper.exe`. For a Linux fleet, the launch path is `/local/game/amazon-gamelift-servers-game-server-wrapper`. Set the number of concurrent processes to `1`.

   (Optional) Set the launch parameters, for example `--port 37016`. Launch parameters override the values in `config.yaml`, so the port in the launch parameters replaces the `gamePort` value.

1. Under **EC2 port settings**, choose **Add port setting** for each protocol that your game uses, for example TCP and UDP. For **Port range**, enter a range that includes your game port, for example `37016`. For a Linux fleet, valid ports are 22 and 1026–60000. For a Windows fleet, valid ports are 1026–60000. For **IP address range**, enter the IP addresses that can connect, in Classless Inter-Domain Routing (CIDR) notation. For example, `0.0.0.0/0` allows connections from any IP address.

1. On the **Review and create** page, check your configuration, and then choose **Submit**. The fleet can take several minutes to activate. You can track its progress on the **Events** tab of the fleet's details page. When the fleet status is **Active**, Amazon GameLift Servers has launched the wrapper, and the fleet is ready for a game session request.

### Managed container fleet
<a name="gamelift-wrapper-tutorial-step4-containers"></a>

Package the wrapper and your game server into a container image, push the image to Amazon Elastic Container Registry (Amazon ECR), and create a container fleet from a container group definition. For more information about managed containers, see [How containers work in Amazon GameLift Servers](containers-howitworks.md).

1. Build the container image. The `--platform` value, the build output folder (for example `out/linux/amd64`), and the fleet instance type that you choose later must all use the same architecture. Run the following Docker command from the root directory of the game server wrapper (the parent of the `out` directory):

   ```bash
   docker build --platform=linux/amd64 -t gamelift-sdk-wrapper-sample:latest out/linux/amd64/gamelift-servers-managed-containers --progress=plain
   ```
**Note**  
Amazon GameLift Servers requires a single-architecture image. For architecture and multi-platform build guidance, see [Build a container image for Amazon GameLift Servers](containers-prepare-images.md).

1. Push the image to Amazon ECR. Run the following AWS CLI commands to create an Amazon ECR private repository and push the image to it. In the following example, replace `AWS_ACCOUNT_ID` with your own AWS account ID:

   ```bash
   export AWS_ACCOUNT_ID=111122223333
   aws ecr create-repository --repository-name gamelift-sdk-wrapper-sample --region us-west-2
   aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.us-west-2.amazonaws.com
   docker tag gamelift-sdk-wrapper-sample:latest ${AWS_ACCOUNT_ID}.dkr.ecr.us-west-2.amazonaws.com/gamelift-sdk-wrapper-sample:latest
   docker push ${AWS_ACCOUNT_ID}.dkr.ecr.us-west-2.amazonaws.com/gamelift-sdk-wrapper-sample:latest
   ```

   The later commands in this procedure use the `AWS_ACCOUNT_ID` variable, so run them in the same shell session.

1. Create a container group definition. Set `ServerSdkVersion` to the server SDK version that the wrapper uses. To find it, check the server SDK download URL in the wrapper's `Makefile` or `build.ps1` file. Run the following AWS CLI command to create a container group definition that references your image:

   ```bash
   aws gamelift create-container-group-definition \
       --region us-west-2 \
       --name gamelift-sdk-wrapper-sample \
       --operating-system AMAZON_LINUX_2023 \
       --total-memory-limit-mebibytes 1024 \
       --total-vcpu-limit 1 \
       --game-server-container-definition "{\"ContainerName\": \"GameServer\", \"ImageUri\": \"${AWS_ACCOUNT_ID}.dkr.ecr.us-west-2.amazonaws.com/gamelift-sdk-wrapper-sample:latest\", \"PortConfiguration\": {\"ContainerPortRanges\": [{\"FromPort\": 37016, \"ToPort\": 37020, \"Protocol\": \"TCP\"}, {\"FromPort\": 37016, \"ToPort\": 37020, \"Protocol\": \"UDP\"}]}, \"ServerSdkVersion\": \"5.6.2\"}"
   ```

   The definition can take a few minutes to become ready. Wait for its status to become `READY` before you continue. For more information, see [Create a container group definition for an Amazon GameLift Servers](containers-create-groups.md).

1. Create an AWS Identity and Access Management (IAM) service role. Container fleets require an IAM service role so that Amazon GameLift Servers can manage your resources. Run the following AWS CLI commands to create the role and attach the `GameLiftContainerFleetPolicy` managed policy:

   ```bash
   aws iam create-role --role-name GameLiftContainerFleet --assume-role-policy-document '{
       "Version": "2012-10-17",
       "Statement": [
           {
               "Effect": "Allow",
               "Principal": {"Service": "gamelift.amazonaws.com"},
               "Action": "sts:AssumeRole"
           }
       ]
   }'
   aws iam attach-role-policy --role-name GameLiftContainerFleet --policy-arn arn:aws:iam::aws:policy/GameLiftContainerFleetPolicy
   ```

   For more information, see [Create an IAM role for Amazon GameLift Servers managed containers](setting-up-role.md#setting-up-role-containers).

1. Create the container fleet. The `--instance-type` must use the same architecture as the image that you built. Use an x86\_64 type such as `c5.large` for a `linux/amd64` image, or an arm64 type such as `c6g.large` for a `linux/arm64` image. Run the following AWS CLI command to create the container fleet:

   ```bash
   aws gamelift create-container-fleet \
       --region us-west-2 \
       --description "Test container fleet" \
       --instance-type c5.large \
       --fleet-role-arn "arn:aws:iam::${AWS_ACCOUNT_ID}:role/GameLiftContainerFleet" \
       --game-server-container-group-definition-name gamelift-sdk-wrapper-sample
   ```

   The fleet can take several minutes to activate. Wait for its status to become `ACTIVE` before you continue. For more information, see [Create an Amazon GameLift Servers managed container fleet](containers-build-fleet.md).

## Step 5: Create and connect to a game session
<a name="gamelift-wrapper-tutorial-step6"></a>

When your fleet status is **Active**, game servers are ready to host a game session. To start a game session, send a game session request to Amazon GameLift Servers. In this step, you use the AWS CLI to send the request.

**Note**  
Creating a game session with the AWS CLI is useful for testing and for learning the process. For your game, add AWS SDK calls to your game backend service as part of your game's matchmaking or game session placement system.

Run the following AWS CLI command to create a game session. Replace `<FLEET_ID>` with the ID of your fleet. You can find it on the fleet's details page in the Amazon GameLift Servers console.

```bash
aws gamelift create-game-session \
--fleet-id <FLEET_ID> \
--game-properties '[{"Key": "exampleProperty", "Value": "exampleValue"}]' \
--maximum-player-session-count 3 \
--region us-west-2
```

When Amazon GameLift Servers receives the request, it tells the wrapper to launch your game server executable and start the game session. The wrapper passes the arguments in `config.yaml` to your game server. For a managed EC2 fleet, the launch parameters in the fleet's runtime configuration also apply.

You can pass game session values, such as the IP address and game session ID, to your game server as arguments. You can also pass customized game properties to your server executable. For the full list of values, see [Game Server Arguments](https://github.com/amazon-gamelift/amazon-gamelift-servers-game-server-wrapper#game-server-arguments) in the game server wrapper README on the GitHub website. The following YAML example shows the format in `config.yaml`:

```yaml
game-server-details:
  executable-file-path: ./MyGame/my-server-executable
  game-server-args:
    - arg: "--port"
      val: "{{.GamePort}}"
      pos: 0
    - arg: "--ipAddress"
      val: "{{.IpAddress}}"
      pos: 1
    - arg: "--gameSessionId"
      val: "{{.GameSessionId}}"
      pos: 2
```

For a managed container fleet, use `{{.ContainerPort}}` instead of `{{.GamePort}}` for the port value.

## Step 6: Manage and monitor your fleet
<a name="gamelift-wrapper-tutorial-step7"></a>

After your fleet is set up and a game session has started, you can manage and monitor the fleet from the Amazon GameLift Servers console. On the fleet's details page, you can edit fleet details, and you can change fleet capacity on the **Scaling** tab, as described in the next step.

On the fleet's details page, choose the **Metrics** tab to view graphs of activity and hardware metrics. For details about the graphs, choose the **Info** link next to your fleet's ID. You can also add alarms to these metrics in Amazon CloudWatch.

To open the Amazon CloudWatch dashboard from the console:

1. Open the Amazon CloudWatch console.

1. In the **Overview** dropdown list, choose **Service dashboards**.

1. Choose **GameLift** to see graphs of key metrics for your fleets and game sessions.

## Step 7: Scale your game servers
<a name="gamelift-wrapper-tutorial-step8"></a>

In this step, you set up auto scaling. Auto scaling changes your fleet capacity in response to game server activity. As players arrive and start game sessions, auto scaling adds instances. As player demand decreases, auto scaling removes unused instances. Auto scaling helps you minimize your hosting costs while still giving players a fast experience. We recommend that you set up auto scaling for your fleets before you launch your game.

### To manually set up fleet capacity
<a name="gamelift-wrapper-tutorial-step8-manual"></a>

1. On your fleet's details page, choose the **Scaling** tab.

1. Select a location and choose **Edit**.

1. Change the **Desired instances** value.

1. (Optional) To scale beyond the current limits, change the **Min** and **Max** values.

1. Choose **Confirm**.

**Note**  
Use the maximum instances setting to prevent excessive scaling and costs.

### To use target-based auto scaling
<a name="gamelift-wrapper-tutorial-step8-target-based"></a>

Target-based auto scaling (target tracking) links fleet scaling to the percentage of available game sessions. As players surge to play your game and available game sessions decrease, it responds by automatically adding more instances to the fleet.

1. Under **Target-based auto scaling policy**, choose **Add policy** and set the fleet's capacity to change automatically when it reaches the threshold of the percentage of available game sessions that you set. A larger buffer can better handle surges, getting new players into games fast, but it may also lead to higher hosting costs.

1. Choose **Confirm** to accept the changes.

Rule-based auto scaling gives you more granular control, such as the ability to link scaling to other fleet metrics and set custom thresholds and scaling responses. It offers powerful options, but it also requires using the AWS CLI and significant testing to understand how custom rules behave in action. This tutorial focuses on first setting up the target-based approach.

## Troubleshoot game server wrapper issues
<a name="gamelift-wrapper-tutorial-troubleshoot"></a>

When a game server or game session doesn't run as expected, check the logs first. The logs often show one of the following issues:
+ Game server process can't launch. This might be an error in the wrapper configuration. Verify that `config.yaml` has the right executable path and arguments. For a managed EC2 fleet, also verify the launch path in the fleet's runtime configuration.
+ Game server build isn't runnable. This is likely an error in the game code, or a build for the wrong operating system or architecture.
+ Players can't connect to game sessions. This is likely a port configuration error.
+ Lag or slow connections. Review scaling policies and thresholds.
+ No connection. Verify the port settings for your fleet.

### To view the event logs for your Amazon GameLift Servers fleet
<a name="gamelift-wrapper-tutorial-troubleshoot-fleet-logs"></a>

1. Open the [Amazon GameLift Servers console](https://console.aws.amazon.com/gamelift/).

1. On the fleet's details page, choose the **Events** tab and download the log. You can also monitor activity and hardware metrics on the **Metrics** tab.

### To view game session logs
<a name="gamelift-wrapper-tutorial-troubleshoot-session-logs"></a>

For a managed EC2 fleet, Amazon GameLift Servers uploads game session logs after the game session ends. To download them:

1. In the console, open your fleet and choose the **Game sessions** tab.

1. Choose a game session ID to open its overview page.

1. Choose **Download logs** to download a log file.

To get game session logs for a managed EC2 fleet with the AWS CLI, use the `get-game-session-log-url` command. Amazon GameLift Servers stores the logs for 14 days.

For a managed container fleet, game session logs aren't available from the console or the `get-game-session-log-url` command. The fleet sends the wrapper and game server output to Amazon CloudWatch Logs, in a log group for the fleet. For a managed EC2 fleet, you can also configure Amazon CloudWatch logs for real-time log access or longer retention. To view logs in Amazon CloudWatch:

1. Open the Amazon CloudWatch console.

1. Open **Log groups** and search for specific sessions. The easiest method is to choose **Search all** and filter by `gameSessionId` or `clientId`.

## Clean up resources
<a name="gamelift-wrapper-tutorial-cleanup"></a>

When you finish the tutorial, delete the resources that you created so that they no longer incur charges.

For a managed EC2 fleet:
+ Delete the fleet with the `delete-fleet` AWS CLI command or in the Amazon GameLift Servers console.
+ Delete the build with the `delete-build` command.

For a managed container fleet:
+ Delete the fleet with the `delete-container-fleet` command.
+ After the fleet is deleted, delete the container group definition with the `delete-container-group-definition` command.
+ Delete the Amazon ECR repository and its images with the `ecr delete-repository --force` command.
+ Detach the policy from the IAM role with the `detach-role-policy` command, and then delete the role with the `delete-role` command.

## Next steps
<a name="gamelift-wrapper-tutorial-next-steps"></a>
+ [Create a multi-location fleet to add hosting in additional locations](gamelift-regions.md#gamelift-regions-hosting)
+ [Add a game session queue to make the best possible placements for game sessions across multiple locations](queues-intro.md)
+ [Experiment with FlexMatch matchmaking by creating a matchmaker and rule set for your game](https://docs.aws.amazon.com/gameliftservers/latest/flexmatchguide/match-intro.html)
+ [Start working on functionality for your game client and backend service components, so players can make join requests and directly connect to game sessions](gamelift-sdk-client-api.md)
+ [When ready, move to a fully-integrated solution](gamelift-roadmap-managed.md)