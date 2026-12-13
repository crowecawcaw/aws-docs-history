

# Neptune Public Endpoints

## Overview
<a name="neptune-public-endpoints-overview"></a>

Amazon Neptune clusters are typically deployed within your VPC and can only be accessed from within that VPC. This requires configuring applications and development environments within the VPC or using proxy services to connect to the VPC, which increases setup time and costs.

Public endpoints simplify this experience by allowing direct connections to Neptune over the internet, making it easier to get started with graph databases without specialized networking knowledge.

## When to use public endpoints
<a name="neptune-public-endpoints-when-to-use"></a>

Consider using public endpoints in the following scenarios:
+ You want to quickly test Neptune in a development or test environment without complex network configuration
+ You don't have specialized AWS networking knowledge
+ Your application's security posture doesn't require a private VPC
+ You need to connect to Neptune from your local development environment

## Security considerations
<a name="neptune-public-endpoints-security"></a>

When using public endpoints, keep these security considerations in mind:
+ IAM authentication is required for clusters with public endpoints enabled.
+ Access to the database is controlled by the security group it uses.
+ You can restrict which IP addresses can connect to your cluster.
+ You can use IAM policies to control who can create or modify clusters with public access. See: [Restricting public access creation](#neptune-public-endpoints-restrict-access)

## Enabling public endpoints
<a name="neptune-public-endpoints-enabling"></a>

By default, new Neptune databases are created with public endpoints disabled. You must explicitly enable public access when creating or modifying a cluster.

Public endpoints are supported from Neptune engine release version 1.4.6.x. You need to upgrade existing clusters to at least this version to use this feature.

Public endpoint setting is available on the Neptune instance and not the Neptune cluster. Hence, a Neptune cluster can exist with some instances with public endpoints and some with not. However, we don't recommend having such a setting. For more information on this refer to: [How public endpoints work](#neptune-public-endpoints-how-they-work)

## Prerequisites
<a name="neptune-public-endpoints-prerequisites"></a>

### IAM authentication setting on the Neptune cluster
<a name="neptune-public-endpoints-iam-auth"></a>

Before enabling public endpoints on a Neptune instance, ensure your cluster supports IAM authentication. If not, enable it using the following command:

```
aws neptune modify-db-cluster \
  --region us-west-2 \
  --db-cluster-identifier neptune-public-endpoint \
  --enable-iam-database-authentication \
  --apply-immediately
```

### Network settings
<a name="neptune-public-endpoints-network-settings"></a>

1. Ensure your VPC has subnets that enable public routing (has an entry for an internet gateway in the route table of the subnets). If you don't provide a `db-subnet-group-name` parameter while creating the cluster, the default subnet group is picked for the cluster creation.

1. Make sure the security group attached to the cluster allows inbound traffic for the allowed IP ranges and the allowed ports. For example, if you want to allow TCP traffic from all IPs to connect to the Neptune instance running on port 8182, the inbound rule should have:

   1. Type: All TCP

   1. Protocol: TCP

   1. Port range: 8182

   1. CIDR block: 0.0.0.0/0

**Note**  
Although you can set the CIDR block range to 0.0.0.0/0, we recommend reducing this to a specific IP range of your client application for a better security posture.

## Creating a new instance with public endpoints
<a name="neptune-public-endpoints-creating-instance"></a>

You can create a new Neptune instance with public endpoints using the AWS Management Console, AWS CLI, or AWS SDK.

Using the AWS CLI:

```
aws neptune create-db-instance \
  --region us-west-2 \
  --engine neptune \
  --db-instance-identifier neptune-public-endpoint-instance \
  --db-instance-class db.t3.medium \
  --db-cluster-identifier neptune-public-endpoint \
  --publicly-accessible
```

## Modifying an existing instance for public access
<a name="neptune-public-endpoints-modifying-instance"></a>

To modify an existing Neptune instance to enable public access:

```
aws neptune modify-db-instance \
  --region us-west-2 \
  --db-instance-identifier neptune-public-endpoint-instance \
  --publicly-accessible
```

**Note**  
Public access is enabled at the instance level, not the cluster level. To ensure your cluster is always accessible via public endpoints, all instances in the cluster must have public access enabled.

## Using the public endpoints
<a name="neptune-public-endpoints-using"></a>

To check whether your database is reachable, run the AWS CLI `get-engine-status` command. Replace the endpoint, port, and Region with your cluster's own values.

```
aws neptunedata get-engine-status \
  --endpoint-url https://{{my-cluster-name.cluster-abcdefgh1234.us-east-1.neptune.amazonaws.com}}:{{8182}} \
  --region {{us-east-1}}
```

Public endpoints require IAM authentication, so each request must include a Signature Version 4 signature. The AWS CLI signs each request for you with your AWS credentials. These credentials must have permission for the Neptune data-access actions. For more information about signing requests and data-access permissions, see [Connecting from the command line](iam-auth-connect-command-line.md) and [Data access actions](iam-dp-actions.md).

If the `--region` value doesn't match your cluster's Region, the request fails with the error `Credential should be scoped to a valid region`.

If the database is reachable, the command returns a JSON status response like the following example:

```
{
    "status": "healthy",
    "startTime": "Sun Aug 10 06:54:15 UTC 2025",
    "dbEngineVersion": "1.4.6.0.R1",
    "role": "writer",
    "dfeQueryEngine": "viaQueryHint",
    "gremlin": {
        "version": "tinkerpop-3.7.1"
    },
    "sparql": {
        "version": "sparql-1.1"
    },
    "opencypher": {
        "version": "Neptune-9.0.20190305-1.0"
    },
    "labMode": {
        "ObjectIndex": "disabled",
        "ReadWriteConflictDetection": "enabled"
    },
    "features": {
        "SlowQueryLogs": "disabled",
        "InlineServerGeneratedEdgeId": "disabled",
        "ResultCache": {
            "status": "disabled"
        },
        "IAMAuthentication": "enabled",
        "Streams": "disabled",
        "AuditLog": "disabled"
    },
    "settings": {
        "StrictTimeoutValidation": "true",
        "clusterQueryTimeoutInMs": "120000",
        "SlowQueryLogsThreshold": "5000"
    }
}
```

## Examples of how to query the database
<a name="neptune-public-endpoints-examples"></a>

A public endpoint uses the same client code as any other Neptune endpoint. For examples and configuration guidance, see the following topics:
+ AWS CLI, SDK, and awscurl examples: [Using command-line tools](get-started-cli-tools.md)
+ Signed curl requests: [Using `curl`](iam-auth-connect-command-line.md#iam-auth-connect-curl-sigv4)
+ Gremlin SDK examples: [AWS SDK](access-graph-gremlin-sdk.md)
+ openCypher SDK examples: [AWS SDK](access-graph-opencypher-sdk.md)
+ Timeout and retry settings: [AWS CLI and SDKs](best-practices-cli-sdk.md)

## How public endpoints work
<a name="neptune-public-endpoints-how-they-work"></a>

When a Neptune instance is publicly accessible:
+ Its DNS endpoint resolves to the private IP address from within the DB cluster's VPC.
+ It resolves to the public IP address from outside of the cluster's VPC.
+ Access is controlled by the security group assigned to the cluster.
+ Only instances that are publicly accessible can be accessed via the internet.

### Reader endpoint behavior
<a name="neptune-public-endpoints-reader-behavior"></a>
+ If all reader instances are publicly accessible, the reader endpoint will always resolve over the public internet.
+ If only some reader instances are publicly accessible, the reader endpoint will resolve publicly only if it selects a publicly accessible instance to serve the read query.

### Cluster endpoint behavior
<a name="neptune-public-endpoints-cluster-behavior"></a>
+ The DB cluster endpoint always resolves to the instance endpoint of the writer.
+ If public endpoint is enabled on the writer instance, the cluster endpoint will be publicly accessible, otherwise it won't be.

### Behavior after cluster failover
<a name="neptune-public-endpoints-failover-behavior"></a>
+ A Neptune cluster can have instances on different public accessible setting.
+ If a cluster has a public writer and a non-public reader, post a cluster failover, the new writer (previous reader) becomes non-public and the new reader (previous writer) becomes public.

## Network configuration requirements
<a name="neptune-public-endpoints-network-requirements"></a>

For public endpoints to work properly:

1. The Neptune instances must be in public subnets within your VPC.

1. The route tables associated with these subnets must have a route to an internet gateway for 0.0.0.0/0.

1. The security group must allow access from the public IP addresses or CIDR ranges you want to grant access to.

## Restricting public access creation
<a name="neptune-public-endpoints-restrict-access"></a>

You can use IAM policies to restrict who can create or modify Neptune clusters with public access. The following example policy denies the creation of Neptune instances with public access:

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "rds:CreateDBInstance",
        "rds:ModifyDBInstance",
        "rds:RestoreDBInstanceFromDBSnapshot",
        "rds:RestoreDBInstanceToPointInTime"
      ],
      "Resource": "*",
      "Condition": {
        "Bool": {
          "rds:PubliclyAccessible": true
        }
      }
    }
  ]
}
```

------

More about the `rds:PubliclyAccessible` IAM condition key: [ Amazon RDS Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_rds.html#list_rds-rds_PubliclyAccessible)

## CloudFormation support
<a name="neptune-public-endpoints-cloudformation"></a>

You can use CloudFormation to launch Neptune clusters with public endpoints enabled by specifying the `PubliclyAccessible` parameter in your CloudFormation template.

## Compatibility with Neptune features
<a name="neptune-public-endpoints-compatibility"></a>

A cluster with public endpoints enabled supports all Neptune features that a VPC-only cluster supports, including:
+ Neptune workbench
+ Full text search integration
+ Neptune Streams
+ Custom endpoints
+ Neptune Serverless
+ Graph Explorer

## Pricing
<a name="neptune-public-endpoints-pricing"></a>

Public endpoints are available at no additional cost beyond standard Neptune pricing. However, connecting from your local environment to Neptune over a public IP might incur increased data transfer costs.