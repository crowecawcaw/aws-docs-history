

# Instance access

## AWS Systems Manager Session Manager
<a name="lw-sap-prerequisites-access-ssm"></a>

All instances deployed by Launch Wizard for SAP include the AWS Systems Manager (SSM) Agent. You can connect to any deployed instance through [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) in the AWS Systems Manager console without opening inbound ports, managing SSH keys, or using a bastion host.

Session Manager provides:
+ Browser-based shell access from the AWS console
+ Audit logging of all session activity to Amazon CloudWatch Logs or Amazon S3
+ No requirement for a public IP address or inbound security group rules

No additional configuration is needed. Session Manager works as soon as the deployment completes.

## EC2 key pair
<a name="lw-sap-prerequisites-access-keypair"></a>

Launch Wizard for SAP requires an EC2 key pair for each deployment. Create or import a key pair before starting your deployment. Launch Wizard for SAP asks for the key pair during the deployment wizard.

To create a key pair:

1. Open the [Amazon EC2 console](https://console.aws.amazon.com/ec2/).

1. In the navigation pane, choose **Key Pairs**.

1. Choose **Create key pair**.

1. Enter a name for the key pair and choose the key pair type (RSA or ED25519).

1. Choose the private key file format (`.pem` for OpenSSH, `.ppk` for PuTTY).

1. Choose **Create key pair**. The private key file downloads automatically.

Store the private key file securely. You cannot download it again after creation.

Alternatively, use the following AWS CLI command to create a key pair. Replace `my-sap-keypair` with your own key pair name.

```console
aws ec2 create-key-pair \
    --key-name my-sap-keypair \
    --key-type rsa \
    --query 'KeyMaterial' \
    --output text > my-sap-keypair.pem

chmod 400 my-sap-keypair.pem
```

For more information, see [Amazon EC2 key pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) in the *Amazon EC2 User Guide*.

**Note**  
Create the key pair in the same AWS Region where you plan to deploy. Key pairs are Region-specific.

## SSH access
<a name="lw-sap-prerequisites-access-ssh"></a>

To connect to a deployed instance using SSH, you need:
+ An EC2 key pair assigned during deployment
+ Network connectivity to the instance (either a bastion host in a public subnet, or an SSM tunnel from your local machine)

Launch Wizard for SAP does not open SSH (port 22) in security groups by default. If you require direct SSH access, add an inbound rule to the instance’s security group after deployment.

### Using SSM as an SSH tunnel
<a name="_using_ssm_as_an_ssh_tunnel"></a>

You can use Session Manager as a tunnel for SSH connections without exposing port 22. This approach does not require a bastion host or public IP address:

```bash
aws ssm start-session \
    --target i-0123456789abcdef0 \
    --document-name AWS-StartPortForwardingSession \
    --parameters '{"portNumber":["22"],"localPortNumber":["2222"]}'
```

Then connect to `localhost:2222` with your SSH client and key pair. For more information, see [Port forwarding through Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html#sessions-start-port-forwarding) in the * AWS Systems Manager User Guide*.