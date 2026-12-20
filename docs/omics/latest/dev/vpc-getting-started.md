

# Setting up VPC networking

This section guides you through setting up VPC networking for HealthOmics Workflows for the first time.

## Prerequisites
<a name="vpc-networking-prerequisites"></a>

Before configuring VPC networking for HealthOmics Workflows, ensure that you have the following:
+ An existing VPC with appropriate subnets and security groups. The VPC must be in the same Region as your workflows.
+ At least one subnet in an Availability Zone where HealthOmics operates in your Region.
+ Appropriate IAM permissions to create and manage HealthOmics configurations.
+ Understanding of VPC networking concepts (subnets, security groups, route tables).
+ Sufficient ENI capacity in your AWS account. HealthOmics scales and manages ENIs in your VPC using the service-linked role. The number of ENIs required depends on your workload. Monitor your ENI usage in the Amazon EC2 console to ensure you have sufficient capacity.

**Important**  
Your VPC configuration must include at least one subnet in an Availability Zone where HealthOmics operates in your Region to support workflow task placement. When using VPC networking mode, you are responsible for determining whether it is safe and compliant to transfer or use data across AWS Regions.

## VPC requirements
<a name="vpc-requirements"></a>

Your VPC must meet the following requirements:

### Subnet requirements
<a name="vpc-subnet-requirements"></a>
+ **Minimum:** At least one subnet in an Availability Zone where HealthOmics operates
+ **Maximum:** 16 subnets per configuration
+ **Restriction:** Maximum of one subnet per Availability Zone
+ **Recommendation:** Use private subnets with NAT Gateway routes for runs requiring internet access. While you can specify a single subnet, we recommend using multiple subnets across different Availability Zones for better availability.

### Security group requirements
<a name="vpc-security-group-requirements"></a>
+ **Minimum:** 1 security group
+ **Maximum:** 5 security groups per configuration
+ **Requirement:** All security groups must belong to the same VPC as the subnets

Security groups control inbound and outbound traffic for your runs.

**Note**  
All subnets and security groups must belong to the same VPC.

### Network interface requirements
<a name="vpc-eni-requirements"></a>

HealthOmics provisions elastic network interfaces (ENIs) in your VPC to connect runs to your network. Ensure your AWS account has sufficient ENI capacity (default limit: 5,000 ENIs per Region).

ENIs created by HealthOmics are tagged with the following tags:

```json
"TagSet": [
  {
    "Key": "Service",
    "Value": "HealthOmics"
  },
  {
    "Key": "eniType",
    "Value": "CUSTOMER"
  }
]
```

**Important**  
Do not modify or delete ENIs created by HealthOmics. Modifying these network interfaces can cause service delays or disruptions to your workflow runs.

## VPC networking quotas
<a name="vpc-quotas"></a>

The following table lists the quotas for VPC networking configurations:


| Resource | Default limit | Adjustable | 
| --- | --- | --- | 
| Maximum configurations per account | 10 | Yes | 
| Maximum security groups per configuration | 5 | No | 
| Maximum subnets per configuration | 16 | No | 
| Maximum subnets per Availability Zone | 1 | No | 
| CreateConfiguration API TPS | 1 | Yes | 
| Elastic network interfaces per Region (customer VPC) | 5,000 | Yes | 

To request a quota increase, open the [Service Quotas console](https://console.aws.amazon.com/servicequotas/home), choose **AWS services**, search for **AWS HealthOmics**, select the quota you want to increase, and choose **Request quota increase**. Quota increase requests are typically processed within 1-2 business days.

## Step 1: Create or configure your VPC
<a name="vpc-step-create-vpc"></a>

Create a VPC with private subnets, security groups, and NAT gateways (if internet access is needed). For detailed step-by-step instructions, see [Internet access for VPC-connected workflows](workflows-vpc-internet.md).

## Step 2: Configure security groups
<a name="vpc-step-security-groups"></a>

Create a security group that allows outbound traffic to the destinations your runs need to access. Configure security groups to allow only the minimum required outbound traffic following the principle of least privilege.

For example configurations and detailed guidance, see the security group section in [Internet access for VPC-connected workflows](workflows-vpc-internet.md).

## Step 3: Verify route tables
<a name="vpc-step-route-tables"></a>

Ensure your private subnets have routes to a NAT Gateway for internet access. For example route table configurations, see the route table section in [Internet access for VPC-connected workflows](workflows-vpc-internet.md).

**Note**  
Connecting a run to a public subnet does not give it internet access or a public IP address. Always use private subnets with NAT Gateway routes for runs requiring internet connectivity.

## Step 4: Create a configuration resource
<a name="vpc-step-create-configuration"></a>

Create a HealthOmics Configuration resource that defines your VPC networking settings:

```
aws omics create-configuration \
  --name {{my-vpc-config}} \
  --description "VPC configuration for genomics workflows" \
  --run-configurations '{
    "vpcConfig": {
      "securityGroupIds": ["{{sg-0123456789abcdef0}}"],
      "subnetIds": [
        "{{subnet-0a1b2c3d4e5f6g7h8}}",
        "{{subnet-1a2b3c4d5e6f7g8h9}}"
      ]
    }
  }' \
  --region {{us-west-2}}
```

The configuration will transition from `CREATING` to `ACTIVE` status once network resources are provisioned. This takes up to 15 minutes.

## Step 5: Start a workflow run with VPC networking
<a name="vpc-step-start-run"></a>

Once your configuration is `ACTIVE`, start a workflow run with VPC networking enabled:

```
aws omics start-run \
  --workflow-id {{1234567}} \
  --role-arn arn:aws:iam::{{123456789012}}:role/{{OmicsWorkflowRole}} \
  --output-uri s3://{{my-bucket}}/outputs/ \
  --networking-mode VPC \
  --configuration-name {{my-vpc-config}} \
  --region {{us-west-2}}
```

## Step 6: Verify connectivity
<a name="vpc-step-verify"></a>

Before running production workflows, validate that your VPC configuration allows connectivity to required external services. You can also check the workflow logs in CloudWatch Logs for connection success or failure messages.

### Create a test workflow
<a name="vpc-test-workflow"></a>

Create a simple workflow that tests connectivity to your external service. For example, create a workflow that attempts a TCP connection to a target service endpoint.

### Run the test
<a name="vpc-run-test"></a>

```
aws omics start-run \
  --workflow-id {{test-workflow-id}} \
  --role-arn {{role-arn}} \
  --output-uri s3://{{bucket-name}}/test-outputs/ \
  --networking-mode VPC \
  --configuration-name {{configuration-name}} \
  --parameters file://test-parameters.json
```

### Verify results
<a name="vpc-verify-results"></a>

Check the workflow output to confirm successful connectivity:

```json
{
  "connectivity_test.result": "Testing connection to external service...\nSUCCESS: Connection successful!\nTest completed"
}
```

If the test fails, verify the following:
+ Security group rules allow outbound traffic to the required ports and destinations.
+ Route tables direct traffic to a NAT gateway for internet access.
+ The external service is accessible from your network.
+ Sufficient ENIs are available in your account.
+ The NAT gateway is in a public subnet with a route to an internet gateway.

**Note**  
Network throughput begins at 10 Gbps per ENI and scales up to 100 Gbps over a 60-minute period with sustained traffic. For workflows with immediate high-throughput requirements, please contact AWS Support.