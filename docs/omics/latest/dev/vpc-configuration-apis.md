

# Managing VPC configurations

HealthOmics provides APIs to create, manage, and delete VPC configurations. You can reuse configurations across multiple workflow runs.

**Topics**
+ [CreateConfiguration](#vpc-create-configuration)
+ [GetConfiguration](#vpc-get-configuration)
+ [ListConfigurations](#vpc-list-configurations)
+ [DeleteConfiguration](#vpc-delete-configuration)
+ [Configuration immutability](#vpc-config-immutability)

## CreateConfiguration
<a name="vpc-create-configuration"></a>

Creates a new configuration resource with VPC networking settings. For a step-by-step example, see [Step 4: Create a configuration resource](vpc-getting-started.md#vpc-step-create-configuration).

**Request syntax:**

```
aws omics create-configuration \
  --name {{configuration-name}} \
  --description {{description}} \
  --run-configurations '{"vpcConfig":{"securityGroupIds":["{{security-group-id}}"],"subnetIds":["{{subnet-id}}"]}}' \
  --tags Key={{key}},Value={{value}} \
  --region {{region}}
```

**Parameters:**
+ **name** (required) — A unique name for the configuration (maximum 50 characters).
+ **description** (optional) — A description of the configuration.
+ **run-configurations** (optional) — VPC configuration settings:
  + `vpcConfig.securityGroupIds` — A list of 1–5 security group IDs.
  + `vpcConfig.subnetIds` — A list of 1–16 subnet IDs.
+ **tags** (optional) — Resource tags.

**Response:**

```json
{
  "arn": "arn:aws:omics:{{region}}:{{account-id}}:configuration/{{configuration-name}}",
  "uuid": "{{configuration-uuid}}",
  "name": "{{configuration-name}}",
  "runConfigurations": {
    "vpcConfig": {
      "securityGroupIds": ["{{security-group-id}}"],
      "subnetIds": ["{{subnet-id}}"],
      "vpcId": "{{vpc-id}}"
    }
  },
  "status": "CREATING",
  "creationTime": "{{timestamp}}",
  "tags": {}
}
```

**Configuration status values:**
+ **CREATING** — The configuration is being created and network resources are being provisioned (up to 15 minutes).
+ **ACTIVE** — The configuration is ready to use.
+ **DELETING** — The configuration is being deleted.
+ **DELETED** — The configuration has been deleted.

## GetConfiguration
<a name="vpc-get-configuration"></a>

Retrieves details of a specific configuration.

**Request syntax:**

```
aws omics get-configuration \
  --name {{configuration-name}} \
  --region {{region}}
```

**Response:**

```json
{
  "arn": "arn:aws:omics:{{region}}:{{account-id}}:configuration/{{configuration-name}}",
  "uuid": "{{configuration-uuid}}",
  "name": "{{configuration-name}}",
  "runConfigurations": {
    "vpcConfig": {
      "securityGroupIds": ["{{security-group-id}}"],
      "subnetIds": ["{{subnet-id}}"],
      "vpcId": "{{vpc-id}}"
    }
  },
  "status": "ACTIVE",
  "creationTime": "{{timestamp}}",
  "tags": {}
}
```

## ListConfigurations
<a name="vpc-list-configurations"></a>

Lists all configurations in your account.

**Request syntax:**

```
aws omics list-configurations \
  --region {{region}}
```

**Response:**

```json
{
  "items": [
    {
      "arn": "arn:aws:omics:{{region}}:{{account-id}}:configuration/{{configuration-name}}",
      "name": "{{configuration-name}}",
      "description": "{{description}}",
      "status": "ACTIVE",
      "creationTime": "{{timestamp}}"
    }
  ]
}
```

## DeleteConfiguration
<a name="vpc-delete-configuration"></a>

Deletes a configuration. You cannot delete a configuration that is currently in use by active workflow runs.

**Request syntax:**

```
aws omics delete-configuration \
  --name {{configuration-name}} \
  --region {{region}}
```

**Note**  
The configuration status changes to DELETING while network resources are being cleaned up, and then to DELETED once the process is complete.

## Configuration immutability
<a name="vpc-config-immutability"></a>

Configuration resources are immutable—after you create a configuration, you cannot change its settings. To use different networking settings, create a new configuration. You cannot delete a configuration while it is in use by active workflow runs—the `DeleteConfiguration` request is rejected until those runs reach a terminal state.