

# Parts of a CloudFormation template for AWS PCS

A CloudFormation template has 1 or more sections that each serve a specific purpose. CloudFormation defines standard format, syntax, and language in a template. For more information, see [Working with CloudFormation templates](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-guide.html) in the *AWS CloudFormation User Guide*.

CloudFormation templates are highly customizable and therefore their formats can vary. To understand the necessary parts of a CloudFormation template to create an AWS PCS cluster, we recommend you examine the sample template we provide to create a sample cluster. This topic briefly explains the sections of that sample template.

**Important**  
The code samples in this topic are **not complete**. The presence of ellipsis (`[...]`) indicates that there is additional code that isn't displayed. To download the complete YAML-formatted CloudFormation template, see [CloudFormation templates to create a sample AWS PCS cluster](get-started-cfn-sample-templates.md).

**Contents**
+ [Header](#get-started-cfn-template-parts-header)
+ [Metadata](#get-started-cfn-template-parts-metadata)
+ [Parameters](#get-started-cfn-template-parts-parameters)
+ [Mappings](#get-started-cfn-template-parts-mappings)
+ [Resources](#get-started-cfn-template-parts-resources)
+ [Outputs](#get-started-cfn-template-parts-outputs)

## Header
<a name="get-started-cfn-template-parts-header"></a>

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: AWS PCS "Getting Started" cluster. 
  This template deploys a small HPC cluster with 1 login node and up to 4 compute nodes. Optionally, Slurm accounting can be enabled.
  It includes an EFS file system for shared storage and an FSx for Lustre file system for high-speed temporary storage.  
  The cluster is deployed in a new VPC with both public and private subnets.  
  It can be accessed via the browser using AWS Systems Manager Session Manager or over the internet via SSH.  
  To access the cluster, check the Outputs tab of this stack for relevant links.
```

`AWSTemplateFormatVersion` identifies the template format version that the template conforms to. For more information, see [CloudFormation template format version syntax](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/format-version-structure.html) in the *AWS CloudFormation User Guide*.

`Transform` specifies a macro that CloudFormation uses to process the template. For more information, see [CloudFormation template Transform section](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/transform-section-structure.html) in the *AWS CloudFormation User Guide*. The `AWS::Serverless-2016-10-31` transform enables CloudFormation to process a template written in the AWS Serverless Application Model (AWS SAM) syntax. For more information, see [`AWS::Serverless` transform](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/transform-aws-serverless.html) in the *AWS CloudFormation User Guide*.

## Metadata
<a name="get-started-cfn-template-parts-metadata"></a>

```yaml
### Stack metadata
Metadata:
  AWS::CloudFormation::Interface:
    ParameterGroups:
      - Label:
          default: PCS Cluster configuration
        Parameters:
          - SlurmVersion
          - ManagedAccounting
          - AccountingPolicyEnforcement
      - Label:
          default: PCS ComputeNodeGroups configuration
        Parameters:
          - NodeArchitecture
          - KeyName
          - ClientIpCidr
      - Label:
          default: HPC Recipes configuration
        Parameters:
          - HpcRecipesS3Bucket
          - HpcRecipesBranch
```

The `metadata` section of a CloudFormation template provides information about the template itself. The sample template creates a complete high performance computing (HPC) cluster that uses AWS PCS. The metadata section of the sample template declares parameters that control how CloudFormation launches (provisions) the corresponding stack. There are parameters that control architecture choice (`NodeArchitecture`), Slurm version (`SlurmVersion`), and access controls (`KeyName` and `ClientIpCidr`).

## Parameters
<a name="get-started-cfn-template-parts-parameters"></a>

The `Parameters` section defines the custom parameters for the template. CloudFormation uses these parameter definitions to construct and validate the form that you interact with when you launch a stack from this template.

```yaml
Parameters:

  NodeArchitecture:
    Type: String
    Default: x86
    AllowedValues:
      - x86
      - Graviton
    Description: Processor architecture for the login and compute node instances

  SlurmVersion:
    Type: String
    Default: 26.05
    Description: >
      Version of Slurm to use. The sample AMI includes 25.11 and 26.05, so
      either works with the same AMI.
    AllowedValues:
         - 25.11
         - 26.05

  ManagedAccounting:
    Type: String
    Default: 'disabled'
    AllowedValues:
      - 'enabled'
      - 'disabled'
    Description: Monitor cluster usage, manage access control, and enforce resource limits with Slurm accounting. Requires Slurm 24.11 or newer.

  AccountingPolicyEnforcement:
    Description: Specify which Slurm accounting policies to enforce
    Type: String
    Default: none
    AllowedValues:
      - none
      - 'associations,limits,safe'

  KeyName:
    Description: SSH keypair to connect to the login node (s)
    Type: AWS::EC2::KeyPair::KeyName
    AllowedPattern: ".+"  # Required

  ClientIpCidr:
    Description: IP(s) allowed to access the login node over SSH. We recommend that you restrict it with your own IP/subnet (x.x.x.x/32 for your own ip or x.x.x.x/24 for range. Replace x.x.x.x with your own PUBLIC IP. You can get your public IP using tools such as https://ifconfig.co/)
    Default: 127.0.0.1/32
    Type: String
    AllowedPattern: (\d{1,3})\.(\d{1,3})\.(\d{1,3})\.(\d{1,3})/(\d{1,2})
    ConstraintDescription: Value must be a valid IP or network range of the form x.x.x.x/x. 

  HpcRecipesS3Bucket:
    Type: String
    Default: aws-hpc-recipes
    Description: HPC Recipes for AWS S3 bucket
    AllowedValues:
         - aws-hpc-recipes
         - aws-hpc-recipes-dev
  HpcRecipesBranch:
    Type: String
    Default: main
    Description: HPC Recipes for AWS release branch
    AllowedPattern: '^(?!.*/\.git$)(?!.*/\.)(?!.*\\.\.)[a-zA-Z0-9-_\.]+$'
```

## Mappings
<a name="get-started-cfn-template-parts-mappings"></a>

The `Mappings` section defines key-value pairs that specify values based on certain conditions or dependencies.

```yaml
Mappings:

  Architecture:
    AmiArchParameter:
      Graviton: arm64
      x86: x86_64
    # Default instance types per architecture. Used in every region that
    # offers the family. Regions where the family is not offered are
    # overridden in InstanceRegionOverrides below.
    LoginNodeInstances:
      Graviton: c7g.xlarge
      x86: c7i.xlarge
    ComputeNodeInstances:
      Graviton: c7g.xlarge
      x86: c7i.xlarge

  # Region-specific fallbacks where the default family is not offered.
  # Only list regions/architectures that need an override. Everything else
  # uses the Architecture mapping above via FindInMap DefaultValue.
  #
  # Source: scripts/audit_pcs_instance_availability.py, which cross-checks
  # the EC2 instance families listed on the AWS public documentation page
  # at docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-regions.html.
  InstanceRegionOverrides:
    eu-south-1:
      # c7i not offered in Milan; fall back to Intel gen-6.
      x86: c6i.xlarge
    ap-southeast-4:
      # c7g not offered in Melbourne; fall back to Graviton2.
      Graviton: c6g.xlarge
```

## Resources
<a name="get-started-cfn-template-parts-resources"></a>

The `Resources` section declares the AWS resources to provision and configure as part of the stack.

```yaml
Resources:

  [...]
```

The template provisions the sample cluster infrastructure in layers. It starts with `Networking` for VPC configuration. Storage is provided by dual systems: `EfsStorage` for shared storage and `FSxLStorage` for high-performance storage. The core cluster is established through `PCSCluster`.

```yaml
  Networking:
    Type: AWS::CloudFormation::Stack
    Properties:
      Parameters:
        ProvisionSubnetsC: "False"
      TemplateURL: !Sub 'https://${HpcRecipesS3Bucket}.s3.amazonaws.com/${HpcRecipesBranch}/recipes/net/hpc_large_scale/assets/main.yaml'

  EfsStorage:
    Type: AWS::CloudFormation::Stack
    Properties:
      Parameters:
        SubnetIds: !GetAtt [ Networking, Outputs.DefaultPrivateSubnet ]
        SubnetCount: 1
        VpcId: !GetAtt [ Networking, Outputs.VPC ]
      TemplateURL: !Sub 'https://${HpcRecipesS3Bucket}.s3.amazonaws.com/${HpcRecipesBranch}/recipes/storage/efs_simple/assets/main.yaml'

  FSxLStorage:
    Type: AWS::CloudFormation::Stack
    Properties:
      Parameters:
        PerUnitStorageThroughput: 125
        SubnetId: !GetAtt [ Networking, Outputs.DefaultPrivateSubnet ]
        VpcId: !GetAtt [ Networking, Outputs.VPC ]
      TemplateURL: !Sub 'https://${HpcRecipesS3Bucket}.s3.amazonaws.com/${HpcRecipesBranch}/recipes/storage/fsx_lustre/assets/persistent.yaml'

  [...]
  
  # Cluster
  PCSCluster:
    Type: AWS::PCS::Cluster
    Properties:
      Name: !Sub '${AWS::StackName}'
      Size: SMALL
      Scheduler:
        Type: SLURM
        Version: !Ref SlurmVersion
      Networking:
        SubnetIds:
          - !GetAtt [ Networking, Outputs.DefaultPrivateSubnet ]
        SecurityGroupIds:
          - !GetAtt [ PCSSecurityGroup, Outputs.ClusterSecurityGroupId ]
      SlurmConfiguration: !If
        - IsAccountingEnabled
        - Accounting:
            Mode: STANDARD
            DefaultPurgeTimeInDays: 30
          SlurmCustomSettings: !If 
            - SetAccountingPolicy
            - - ParameterName: AccountingStorageEnforce
                ParameterValue: !Ref AccountingPolicyEnforcement
            - []
        - !Ref AWS::NoValue
```

For compute resources, the template creates two node groups: `PCSNodeGroupLogin` for a single login node and `PCSNodeGroupCompute` for up to four compute nodes. These node groups use `PCSInstanceProfile` for permissions. They set their AMI, security groups, and SSH key pair directly (`LaunchTemplateMode: MANAGED`), so they don't need a custom launch template. 

```yaml
  # Compute Node groups
  PCSInstanceProfile:
    Type: AWS::CloudFormation::Stack
    Properties:
      Parameters:
        # We have to regionalize this in case CX use the template in more than one region. Otherwise,
        # the create action will fail since instance-role-${AWS::StackName} already exists!
        RoleName: !Sub '${AWS::StackName}-${AWS::Region}'
        # Grant CloudWatch Logs permissions (via CloudWatchAgentServerPolicy) so the
        # configure-cloudwatch-logs node lifecycle action can forward node logs.
        EnableCloudwatchAgent: "True"
      TemplateURL: !Sub 'https://${HpcRecipesS3Bucket}.s3.amazonaws.com/${HpcRecipesBranch}/recipes/pcs/getting_started/assets/pcs-iip-minimal.yaml'

  # Compute Node groups - Login Nodes
  PCSNodeGroupLogin:
    Type: AWS::PCS::ComputeNodeGroup
    Properties:
      ClusterId: !GetAtt [PCSCluster, Id]
      Name: login
      ScalingConfiguration:
        MinInstanceCount: 1
        MaxInstanceCount: 1
      IamInstanceProfileArn: !GetAtt [ PCSInstanceProfile, Outputs.InstanceProfileArn ]
      # Instance settings: AWS PCS launches these nodes with the AMI, security groups,
      # and SSH key pair set here, so this node group needs no custom EC2 launch
      # template (LaunchTemplateMode: MANAGED). Nodes use IMDSv2.
      # Login nodes also get the inbound SSH security group.
      LaunchTemplateMode: MANAGED
      SecurityGroupIds:
        - !GetAtt [ Networking, Outputs.SecurityGroup ]
        - !GetAtt [ PCSSecurityGroup, Outputs.ClusterSecurityGroupId ]
        - !GetAtt [ PCSSecurityGroup, Outputs.InboundSshSecurityGroupId ]
        - !GetAtt [ EfsStorage, Outputs.SecurityGroupId ]
        - !GetAtt [ FSxLStorage, Outputs.FSxLustreSecurityGroupId ]
      SshKeyName: !Ref KeyName
      SubnetIds:
        - !GetAtt [ Networking, Outputs.DefaultPublicSubnet ]
      AmiId: !GetAtt [PcsSampleAmi, AmiId]
      InstanceConfigs:
        - InstanceType: !FindInMap
            - InstanceRegionOverrides
            - !Ref AWS::Region
            - !Ref NodeArchitecture
            - DefaultValue: !FindInMap [ Architecture, LoginNodeInstances, !Ref NodeArchitecture ]
      [...]

  # Compute Node groups - Compute Nodes
  PCSNodeGroupCompute:
    Type: AWS::PCS::ComputeNodeGroup
    Properties:
      ClusterId: !GetAtt [PCSCluster, Id]
      Name: compute-1
      ScalingConfiguration:
        MinInstanceCount: 0
        MaxInstanceCount: 4
      IamInstanceProfileArn: !GetAtt [ PCSInstanceProfile, Outputs.InstanceProfileArn ]
      # Instance settings: AWS PCS launches these nodes with the AMI, security groups,
      # and SSH key pair set here, so this node group needs no custom EC2 launch
      # template (LaunchTemplateMode: MANAGED). Nodes use IMDSv2.
      LaunchTemplateMode: MANAGED
      SecurityGroupIds:
        - !GetAtt [ Networking, Outputs.SecurityGroup ]
        - !GetAtt [ PCSSecurityGroup, Outputs.ClusterSecurityGroupId ]
        - !GetAtt [ EfsStorage, Outputs.SecurityGroupId ]
        - !GetAtt [ FSxLStorage, Outputs.FSxLustreSecurityGroupId ]
      SshKeyName: !Ref KeyName
      SubnetIds:
        - !GetAtt [ Networking, Outputs.DefaultPrivateSubnet ]
      AmiId: !GetAtt [PcsSampleAmi, AmiId]
      InstanceConfigs:
        - InstanceType: !FindInMap
            - InstanceRegionOverrides
            - !Ref AWS::Region
            - !Ref NodeArchitecture
            - DefaultValue: !FindInMap [ Architecture, ComputeNodeInstances, !Ref NodeArchitecture ]
      [...]
```

Both node groups include a `NodeLifecycleActions` block that mounts shared storage and forwards node logs to Amazon CloudWatch Logs at the `nodeBootstrapped` stage. This replaces the older approach of mounting file systems through launch-template user data. Amazon EFS is mounted at `/home` for user home directories, and FSx for Lustre is mounted at `/shared` for high-performance scratch storage. A fourth action forwards node lifecycle action logs to Amazon CloudWatch Logs. The mount and directory actions use `EVERY_BOOT` so that they run on every reboot and keep storage available, while `configure-cloudwatch-logs` uses `FIRST_BOOT_ONLY` because the CloudWatch agent configuration persists across reboots and does not need to be reapplied. For more information about node lifecycle actions, see [Node lifecycle actions](cng-node-lifecycle-actions.md). For details on the scripts that AWS maintains, see [AWS-maintained scripts](cng-node-lifecycle-actions-vetted-scripts.md).

```yaml
      # Mount shared storage and forward node logs using AWS-maintained node
      # lifecycle action scripts, run at the nodeBootstrapped stage (before slurmd
      # starts). All actions use OnError: CONTINUE so a node still starts if an
      # optional step cannot complete. Action order matters: set-shared-dir-mode
      # must run after mount-fsx-lustre.
      NodeLifecycleActions:
        ScriptCachingPolicy: CACHE_ONCE
        Stages:
          NodeBootstrapped:
            # Forward node lifecycle action logs to CloudWatch Logs. Runs first so the
            # actions that follow have their output captured from the node's first boot.
            - Name: configure-cloudwatch-logs
              ScriptSource:
                ScriptLocation: !Sub 's3://aws-pcs-repo-${AWS::Region}/aws-pcs-node-lifecycle-scripts/configure-cloudwatch-logs-v1-latest.sh'
              # No arguments: --log-group-name defaults to /aws/pcs/${PCS_CLUSTER_ID}/lifecycle,
              # which the script derives from the PCS_CLUSTER_ID env var PCS sets on every node.
              OnError: CONTINUE
              ExecutionPolicy: FIRST_BOOT_ONLY
            # Mount EFS as the home-directory base at /home and create home dirs on first login.
            - Name: configure-efs-homes
              ScriptSource:
                ScriptLocation: !Sub 's3://aws-pcs-repo-${AWS::Region}/aws-pcs-node-lifecycle-scripts/configure-efs-homes-v1-latest.sh'
              Arguments:
                - '--efs-id'
                - !GetAtt [ EfsStorage, Outputs.EFSFilesystemId ]
                - '--home-base'
                - '/home'
                - '--options'
                - 'tls'
              OnError: CONTINUE
              ExecutionPolicy: EVERY_BOOT
            # Mount FSx for Lustre at /shared for high-performance shared scratch storage.
            - Name: mount-fsx-lustre
              ScriptSource:
                # AWS-maintained script; pinned to the v1 line via the -v1-latest tag so it
                # picks up backward-compatible updates without a template change.
                ScriptLocation: !Sub 's3://aws-pcs-repo-${AWS::Region}/aws-pcs-node-lifecycle-scripts/mount-fsx-lustre-v1-latest.sh'
              Arguments:
                - '--fsx-dns-name'
                - !GetAtt FSxLustreLookup.DNSName
                - '--mount-name'
                - !GetAtt FSxLustreLookup.MountName
                - '--mount-point'
                - '/shared'
              OnError: CONTINUE
              ExecutionPolicy: EVERY_BOOT
            # Set /shared to world-writable sticky mode (1777). Runs after mount-fsx-lustre
            # so it applies to the mounted file system, not an empty directory.
            - Name: set-shared-dir-mode
              ScriptSource:
                # Fetched by S3 URI, so the download stays on the AWS network and needs
                # only s3:GetObject on the object. The HPC Recipes bucket is in us-east-1;
                # nodes in any Region can read from it.
                ScriptLocation: !Sub 's3://${HpcRecipesS3Bucket}/${HpcRecipesBranch}/recipes/pcs-scripts/open_shared_dir/assets/set-shared-dir-mode-v1.0.0.sh'
              Arguments:
                - '--path'
                - '/shared'
                - '--mode'
                - '1777'
              OnError: CONTINUE
              ExecutionPolicy: EVERY_BOOT
```

Job scheduling is handled through `PCSQueueCompute`.

```yaml
  PCSQueueCompute:
    Type: AWS::PCS::Queue
    Properties:
      ClusterId: !GetAtt [PCSCluster, Id]
      Name: demo
      ComputeNodeGroupConfigurations:
        - ComputeNodeGroupId: !GetAtt [PCSNodeGroupCompute, Id]
```

AMI selection happens automatically through the PcsAMILookupFn Lambda function and related resources.

```yaml
        
  PcsAMILookupRole:
    Type: AWS::IAM::Role
    [...]
    
  PcsAMILookupFn:
    Type: AWS::Lambda::Function
    Properties:
      Runtime: python3.12
      Handler: index.handler
      Role: !GetAtt PcsAMILookupRole.Arn
      Code:
        [...]
      Timeout: 30
      MemorySize: 128

  # Example of using the custom resource to look up an AMI
  PcsSampleAmi:
    Type: Custom::AMILookup
    Properties:
      ServiceToken: !GetAtt PcsAMILookupFn.Arn
      Architecture: !FindInMap [ Architecture, AmiArchParameter, !Ref NodeArchitecture ]
```

## Outputs
<a name="get-started-cfn-template-parts-outputs"></a>

The template outputs cluster identification and management URLs through `ClusterId`, `PcsConsoleUrl`, and `Ec2ConsoleUrl`.

```yaml
Outputs:
  ClusterId:
    Description: The Id of the PCS cluster
    Value: !GetAtt [ PCSCluster, Id ]
  PcsConsoleUrl:
    Description: URL to access the cluster in the PCS console
    Value: !Sub
      - https://${ConsoleDomain}/pcs/home?region=${AWS::Region}#/clusters/${ClusterId}
      - { ConsoleDomain: !If [ GovCloud, 'console.amazonaws-us-gov.com', !If [ China, 'console.amazonaws.cn', !Sub '${AWS::Region}.console.aws.amazon.com']],
          ClusterId: !GetAtt [ PCSCluster, Id ] 
        }
    Export:
      Name: !Sub ${AWS::StackName}-PcsConsoleUrl
  Ec2ConsoleUrl:
    Description: URL to access instance(s) in the login node group via Session Manager
    Value: !Sub
      - https://${ConsoleDomain}/ec2/home?region=${AWS::Region}#Instances:instanceState=running;tag:aws:pcs:compute-node-group-id=${NodeGroupLoginId}
      - { ConsoleDomain: !If [ GovCloud, 'console.amazonaws-us-gov.com', !If [ China, 'console.amazonaws.cn', !Sub '${AWS::Region}.console.aws.amazon.com']],
          NodeGroupLoginId: !GetAtt [ PCSNodeGroupLogin, Id ] 
        }
    Export:
      Name: !Sub ${AWS::StackName}-Ec2ConsoleUrl
```