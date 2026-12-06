

# Manage fine-grained access control for MLflow Apps

*Fine-grained access control (FGAC)* is an optional authorization layer for an *MLflow App* in Amazon SageMaker AI with MLflow. Use workspaces, roles, and permissions to control what an IAM principal can do with MLflow resources in one app. For example, you can give data scientists read and write access to experiments in one workspace, and give reviewers read-only access. FGAC is for platform administrators and ML platform teams. FGAC applies to MLflow Apps, not to MLflow Tracking Servers.

FGAC supplements, rather than replaces, IAM. A principal must first have `sagemaker:CallMlflowAppApi` permission to reach the MLflow App. When FGAC is enabled, the app then uses the principal's IAM identity to authorize the requested MLflow operation. A principal needs both layers of access.

**Note**  
FGAC supports role-based grants at the resource level. Tag-based or attribute-based conditions on grants are not supported. For example, you cannot grant access only to resources with a specific tag.

**Important**  
FGAC is disabled by default. With FGAC disabled, an MLflow App continues to use its existing IAM-only data plane access model. When you enable FGAC, every non-administrator principal starts with `NO_PERMISSIONS` until you register the principal and grant it access. The configured administrator remains able to manage the app.

## Before you enable FGAC
<a name="mlflow-fgac-before-you-begin"></a>
+ Grant users, roles, or workloads IAM permission to call the app with `sagemaker:CallMlflowAppApi`. FGAC does not grant this IAM permission.
+ Choose an IAM role ARN without a path as the `AdminPrincipalArn`. This principal is the MLflow App Platform Admin and has unrestricted access inside the app while FGAC is enabled.
+ Use separate IAM roles when you need per-person permissions or audit attribution. Multiple people who use the same IAM role are one MLflow identity and receive the same FGAC permissions.
+ Restrict `sagemaker:CreateMlflowApp` and `sagemaker:UpdateMlflowApp` to trusted platform administrators. A principal that can create or update an app can set its `AdminPrincipalArn` and therefore designate an app-wide FGAC administrator.

## Enable or disable FGAC
<a name="mlflow-fgac-enable-disable"></a>

Set `AccessControlConfiguration` when you create an MLflow App to enable FGAC from the start. Use `UpdateMlflowApp` to enable or disable FGAC on an existing app, or to change its Platform Admin.

### Enable FGAC when you create an MLflow App with the AWS CLI
<a name="mlflow-fgac-enable-create"></a>

The following example creates an MLflow App with FGAC enabled and designates an IAM role as the Platform Admin. The JSON input file maps directly to the `CreateMlflowApp` request.

```bash
cat <<'EOF' > create-fgac.json
{
  "Name": "my-mlflow-app",
  "ArtifactStoreUri": "s3://amzn-s3-demo-bucket/mlflow-artifacts",
  "RoleArn": "arn:aws:iam::111122223333:role/MlflowAppArtifactAccess",
  "AccessControlConfiguration": {
    "Status": "ENABLED",
    "AdminPrincipalArn": "arn:aws:iam::111122223333:role/MlflowPlatformAdmin"
  }
}
EOF

aws sagemaker create-mlflow-app \
  --cli-input-json file://create-fgac.json \
  --region us-west-2
```

The `RoleArn` is the role that the MLflow App uses to access its artifact store. The `AdminPrincipalArn` is the FGAC Platform Admin. These can be different IAM roles.

### Enable FGAC on an existing MLflow App with the AWS CLI
<a name="mlflow-fgac-enable"></a>

The following example enables FGAC on an existing MLflow App and designates an IAM role as the Platform Admin. The JSON input file maps directly to the `UpdateMlflowApp` request.

```bash
cat <<'EOF' > enable-fgac.json
{
  "Arn": "arn:aws:sagemaker:us-west-2:111122223333:mlflow-app/app-EXAMPLE12345",
  "AccessControlConfiguration": {
    "Status": "ENABLED",
    "AdminPrincipalArn": "arn:aws:iam::111122223333:role/MlflowPlatformAdmin"
  }
}
EOF

aws sagemaker update-mlflow-app \
  --cli-input-json file://enable-fgac.json \
  --region us-west-2
```

### View the FGAC configuration with the AWS CLI
<a name="mlflow-fgac-describe"></a>

To verify the configured state, call `DescribeMlflowApp`.

```bash
aws sagemaker describe-mlflow-app \
  --arn arn:aws:sagemaker:us-west-2:111122223333:mlflow-app/app-EXAMPLE12345 \
  --query 'AccessControlConfiguration' \
  --output json \
  --region us-west-2
```

The output is similar to the following:

```json
{
  "Status": "ENABLED",
  "AdminPrincipalArn": "arn:aws:iam::111122223333:role/MlflowPlatformAdmin"
}
```

**Note**  
The Platform Admin is managed by the SageMaker control plane. You cannot create, delete, or replace this administrator from the MLflow UI or MLflow RBAC APIs. Set `AdminPrincipalArn` with `CreateMlflowApp` when you create the app, or use `UpdateMlflowApp` when you need to rotate the administrator.

### Disable FGAC with the AWS CLI
<a name="mlflow-fgac-disable"></a>

Disabling FGAC stops in-app permission enforcement. IAM access to the app remains required.

```bash
cat <<'EOF' > disable-fgac.json
{
  "Arn": "arn:aws:sagemaker:us-west-2:111122223333:mlflow-app/app-EXAMPLE12345",
  "AccessControlConfiguration": {
    "Status": "DISABLED"
  }
}
EOF

aws sagemaker update-mlflow-app \
  --cli-input-json file://disable-fgac.json \
  --region us-west-2
```

**Warning**  
After FGAC is disabled, any principal that IAM authorizes to call the app can use the data plane according to the app's IAM-only access model. Disable FGAC only when you intend to remove all in-app restrictions.

Disabling FGAC does not delete users, workspaces, roles, or permission grants. Re-enabling FGAC restores their enforcement. Specify an `AdminPrincipalArn` when you re-enable FGAC if you need to designate or rotate the Platform Admin.

## FGAC concepts
<a name="mlflow-fgac-concepts"></a>

FGAC uses the following entities. A user's IAM principal ARN is the MLflow user identity; no separate MLflow password is used to authenticate data plane requests.


| Term | Definition | 
| --- | --- | 
| MLflow user | An IAM role ARN, without a path, that can be authorized inside an MLflow App. | 
| Workspace | An isolation boundary for MLflow resources, roles, and grants. A user can have different roles in different workspaces. | 
| Role | A named collection of permission grants scoped to one workspace. | 
| Permission grant | A resource type, resource pattern, and permission level assigned to a role. | 

### Permission levels and grants
<a name="mlflow-fgac-permission-levels"></a>

A role is a named collection of `(resource_type, resource_pattern, permission)` grants. Each grant assigns a permission level to one resource type. Use `*` as the resource pattern for every resource of a type, or an exact resource identifier for resource types that support per-resource grants. For example, `(experiment, *, EDIT)` grants edit access to all experiments in a workspace, while `(experiment, 42, READ)` grants read access to one experiment.

Grant the least permission that supports the intended workflow. Permissions are cumulative except for `DENY`, which overrides matching positive grants at the same resource tier.


| Permission | Access | 
| --- | --- | 
| READ | View, list, and search resources. | 
| USE | Read a resource and use a workspace. A workspace USE grant gives membership and permits creation of new resources in that workspace. | 
| EDIT | Read, use, and create or update resources. | 
| MANAGE | Read, use, update, delete, and manage access within the applicable scope. | 
| DENY | Explicitly denies the matching resource at its grant tier. It is not a capability level and grants no access. | 

`NO_PERMISSIONS` is the default effective permission when no applicable grant exists. It is not a permission that you grant to a role.

### Workspace isolation
<a name="mlflow-fgac-workspace-isolation"></a>

Workspaces are the primary FGAC isolation boundary. A role and its grants apply only in the workspace where you create the role. For example, a `data-scientist` role in `development` is independent from a role with the same name in `production`.

A workspace `USE` grant makes a user a workspace member. A workspace `MANAGE` grant makes a user a workspace admin. A workspace admin can manage roles, grants, and assignments in the workspace, but does not manage the control-plane Platform Admin.

**Important**  
Do not use a workspace `MANAGE` grant for a principal that you need to restrict with `DENY`. Workspace `MANAGE` short-circuits resource authorization to `MANAGE`, so a workspace admin is not restricted by resource-level `DENY` grants.

### Resource and sub-resource tiers
<a name="mlflow-fgac-resource-tiers"></a>

You can grant access to top-level resources such as experiments, registered models, prompts, scorers, gateway resources, and MCP servers. A resource that is contained in another resource can have permissions at its own tier. Access to a parent resource and its sub-resources are separate authorization decisions.

The following table shows each sub-resource tier and its parent resource.


| Sub-resource tier | Parent resource | 
| --- | --- | 
| run | experiment | 
| trace | experiment | 
| assessment | experiment through a trace | 
| logged\_model | experiment | 
| review\_queue | experiment | 
| registered\_model\_version | registered\_model | 
| prompt\_version | prompt | 
| scorer\_version | scorer | 
| mcp\_server\_version | mcp\_server | 
+ Sub-resource grants are wildcard-only. For example, use `(run, *, EDIT)`; a per-run grant such as `(run, run-id, EDIT)` is rejected.
+ A sub-resource operation also requires `READ` access to its parent. For example, access to a run requires access to the experiment that owns it.
+ If a sub-resource tier has a grant, that grant determines access at that tier. If it has no grant, MLflow falls back to the parent resource's permission.
+ A `DENY` grant applies only at the tier where you grant it. It does not automatically cascade to all child resource types.

### How an MLflow App authorizes a request
<a name="mlflow-fgac-authorization-order"></a>

1. **IAM app access.** SageMaker verifies that the caller can invoke the MLflow App, including the `sagemaker:CallMlflowAppApi` IAM permission.

1. **FGAC state.** If FGAC is disabled, the request uses the existing IAM-only data plane model. If FGAC is enabled, SageMaker resolves the caller's IAM identity for MLflow authorization.

1. **Platform Admin.** The configured `AdminPrincipalArn` bypasses in-app role-based access control (RBAC) checks. All other callers continue through the remaining checks.

1. **Workspace and resource resolution.** MLflow resolves the workspace that owns the target resource and, for a sub-resource, its container.

1. **Role and grant resolution.** MLflow evaluates all matching role grants for the user in that workspace. Positive grants combine to the most permissive matching level, while a matching `DENY` at the same tier wins.

A user with no matching grant receives `NO_PERMISSIONS` and the app returns an authorization error.

## Create users and manage roles
<a name="mlflow-fgac-users-roles"></a>

Register IAM principals as MLflow users before you assign roles or direct permissions. Create shared access policies as roles whenever multiple users need the same permissions.

### Register an IAM role as a user with the Python SDK
<a name="mlflow-fgac-create-user-sdk"></a>

For a managed MLflow App, a user is an IAM role ARN. SageMaker authenticates MLflow data plane requests from the caller's IAM identity, so you do not create, set, distribute, rotate, or store an MLflow password when you register an IAM role.

To manage users, roles, and permissions with Python, use `SageMakerMlflowAuthClient` from the `sagemaker-mlflow` plugin, version 0.7.0 or later. Install the plugin with the `auth` extra:

```bash
pip install 'sagemaker-mlflow[auth]'
```

The `auth` extra installs the full `mlflow` package with its `auth` extra, version 3.16.0 or later. The default `sagemaker-mlflow` install, which includes only `mlflow-skinny`, and the `sagemaker-mlflow[full]` install are not enough for the client. The `auth` extra adds about 600 MB to your environment, mostly from data science libraries such as NumPy, pandas, SciPy, scikit-learn, Matplotlib, and PyArrow.

The following example creates the client and registers an IAM role as a user. The client targets the MLflow App that is set as the active tracking URI. Run it as the Platform Admin.

```python
import mlflow
from sagemaker_mlflow import SageMakerMlflowAuthClient

mlflow.set_tracking_uri("arn:aws:sagemaker:{{us-west-2}}:{{111122223333}}:mlflow-app/{{app-id}}")
auth_client = SageMakerMlflowAuthClient()

auth_client.create_user("arn:aws:iam::{{111122223333}}:role/{{DataScientist}}")
```

`create_user` takes only the IAM role ARN and sends no password. The client rejects IAM user ARNs, role ARNs that include a path, and assumed-role session ARNs before it sends a request. If your IAM role has a path, register the ARN without the path, for example `arn:aws:iam::111122223333:role/DataScientist` instead of `arn:aws:iam::111122223333:role/team/DataScientist`. The `update_user_password` method is not supported and raises an error.

To make a registered user an administrator, call `auth_client.update_user_admin({{role_arn}}, is_admin=True)`. The admin flag is the only user field that you can change.

An assumed-role session is authorized as its IAM role identity, not as a separate MLflow user for every session.

### Register an IAM role as a user in the MLflow UI
<a name="mlflow-fgac-create-user-ui"></a>

1. Open the MLflow UI as the Platform Admin. For information about launching the UI, see [Launch the MLflow UI using a presigned URL](mlflow-launch-ui.md).

1. At the bottom of the navigation pane, choose your user name, and then choose **Manage**.

1. On the **Platform Admin** page, on the **Users** tab, choose **Create User**.

1. For **Role ARN**, enter the IAM role ARN without a path. You don't set a password.

1. (Optional) Under **Role assignment**, choose roles for the user. Under **Direct permissions**, add permissions for the user. Under **Admin status**, turn on **Make this user an admin**.

1. Choose **Create user**. Without a role or a direct permission, the new user has no resource permissions.

The following screenshot shows the **Create User** dialog with an IAM role ARN entered for **Role ARN**.

![The Create User dialog on the Platform Admin page of the MLflow UI. The Role ARN field contains arn:aws:iam::111122223333:role/DataScientist. The Role assignment and Direct permissions sections are collapsed, and the Make this user an admin toggle is off.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/mlflow/mlflow-fgac-create-user.png)


The MLflow UI rejects an IAM user ARN or a role ARN that includes a path. For an IAM user ARN, it shows the error `Username must be an IAM role ARN`, followed by an example role ARN. For a role ARN with a path, it shows the error `Role ARNs must not include a path`, followed by the ARN to use instead. The error appears under **Role ARN**.

### Create a role and assign it with the MLflow Python SDK
<a name="mlflow-fgac-create-role-sdk"></a>

The following example creates a workspace role for data scientists. It grants workspace membership and the ability to edit all experiments in the `development` workspace.

```python
import mlflow
from sagemaker_mlflow import SageMakerMlflowAuthClient

mlflow.set_tracking_uri("arn:aws:sagemaker:{{us-west-2}}:{{111122223333}}:mlflow-app/{{app-id}}")
auth_client = SageMakerMlflowAuthClient()

workspace_name = "development"
user_principal_arn = "arn:aws:iam::111122223333:role/DataScientist"

# Only a Platform Admin can create a workspace.
mlflow.create_workspace(name=workspace_name, description="Development experiments")

# Register the IAM role as an MLflow user.
auth_client.create_user(user_principal_arn)

role = auth_client.create_role(
    name="data-scientist",
    workspace=workspace_name,
)

# Give the role membership in the workspace.
auth_client.add_role_permission(
    role_id=role.id,
    resource_type="workspace",
    resource_pattern="*",
    permission="USE",
)

# Let members create and update experiments in this workspace.
auth_client.add_role_permission(
    role_id=role.id,
    resource_type="experiment",
    resource_pattern="*",
    permission="EDIT",
)

auth_client.assign_role(
    role_arn=user_principal_arn,
    role_id=role.id,
)
```

Use the same pattern to create a read-only stakeholder role by granting `USE` on the workspace and `READ` on the required resource type.

### Create a role in the MLflow UI
<a name="mlflow-fgac-create-role-ui"></a>

1. In the MLflow UI, choose your user name at the bottom of the navigation pane, and then choose **Manage**.

1. On the **Roles** tab, choose **Create Role**.

1. Under **Role details**, enter a name and choose the workspace.

1. Under **Permissions**, in the **Add a permission** section, add each permission. For **Resource Type**, choose a type. For **Scope**, choose **All experiments** or a specific resource. For **Permission**, choose a level. Then choose **Add**.

1. For the preceding example, add two permissions. First, for **Resource Type**, choose **Workspace**, and for **Permission**, choose **USE**. Second, for **Resource Type**, choose **Experiment**, for **Scope**, choose **All experiments**, and for **Permission**, choose **EDIT**.

1. Under **Assign users**, choose the registered users for the role.

1. Choose **Create role**.

The following screenshot shows the **Create Role** dialog for the example role.

![The Create Role dialog on the Platform Admin page of the MLflow UI. The role is named data-scientist in the fgac-docs workspace. The Permissions section lists Workspace all USE and Experiment all EDIT, and the Assign users section lists one IAM role.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/mlflow/mlflow-fgac-create-role.png)


## Common scenarios
<a name="mlflow-fgac-common-scenarios"></a>

The following examples use `auth_client`, the `SageMakerMlflowAuthClient` that you create in [Register an IAM role as a user with the Python SDK](#mlflow-fgac-create-user-sdk). Run the setup as the Platform Admin. Each example uses IAM role ARNs as MLflow user identities. Register those IAM role ARNs with `auth_client.create_user` or the MLflow UI before you assign them to roles.

### Give an IAM role EDIT access to experiment 42
<a name="mlflow-fgac-scenario-experiment-editor"></a>

Create a role with an exact experiment grant, then assign the IAM role that needs to edit that experiment.

```python
workspace_name = "ml-research"
experiment_id = "42"
alice_principal_arn = "arn:aws:iam::111122223333:role/AliceMlflowResearch"

experiment_editor = auth_client.create_role(
    name="exp-42-editor",
    workspace=workspace_name,
)
auth_client.add_role_permission(
    role_id=experiment_editor.id,
    resource_type="experiment",
    resource_pattern=experiment_id,
    permission="EDIT",
)
auth_client.assign_role(
    role_arn=alice_principal_arn,
    role_id=experiment_editor.id,
)
```

The IAM role can read and update experiment 42. The grant does not apply to other experiments.

### Give a team READ access to every experiment in a workspace
<a name="mlflow-fgac-scenario-team-experiment-reader"></a>

A wildcard pattern applies to existing experiments and to experiments created later in the workspace.

```python
workspace_name = "ml-research"
team_principal_arns = (
    "arn:aws:iam::111122223333:role/AliceMlflowResearch",
    "arn:aws:iam::111122223333:role/BobMlflowResearch",
    "arn:aws:iam::111122223333:role/CarolMlflowResearch",
)

experiment_reader = auth_client.create_role(
    name="experiment-reader",
    workspace=workspace_name,
)
auth_client.add_role_permission(
    role_id=experiment_reader.id,
    resource_type="experiment",
    resource_pattern="*",
    permission="READ",
)
for principal_arn in team_principal_arns:
    auth_client.assign_role(
        role_arn=principal_arn,
        role_id=experiment_reader.id,
    )
```

Each assigned IAM role can read every experiment in `ml-research` but cannot modify an experiment through this grant.

### Make an IAM role a workspace admin
<a name="mlflow-fgac-scenario-workspace-admin"></a>

Grant `MANAGE` on the workspace to give an IAM role full authority within that workspace.

```python
workspace_name = "ml-research"
workspace_admin_principal_arn = "arn:aws:iam::111122223333:role/MlflowResearchAdmin"

workspace_admin = auth_client.create_role(
    name="workspace-admin",
    workspace=workspace_name,
)
auth_client.add_role_permission(
    role_id=workspace_admin.id,
    resource_type="workspace",
    resource_pattern="*",
    permission="MANAGE",
)
auth_client.assign_role(
    role_arn=workspace_admin_principal_arn,
    role_id=workspace_admin.id,
)
```

A workspace admin can manage roles, grants, and assignments in `ml-research`. A workspace `MANAGE` grant cannot be restricted by a resource-level `DENY` grant.

### Onboard a team of IAM roles with the same access
<a name="mlflow-fgac-scenario-team-onboarding"></a>

Create one role with the required permissions and assign every team IAM role to it. This example grants workspace membership to the team.

```python
workspace_name = "ml-research"
team_principal_arns = (
    "arn:aws:iam::111122223333:role/AliceMlflowResearch",
    "arn:aws:iam::111122223333:role/BobMlflowResearch",
    "arn:aws:iam::111122223333:role/CarolMlflowResearch",
)

workspace_member = auth_client.create_role(
    name="workspace-member",
    workspace=workspace_name,
)
auth_client.add_role_permission(
    role_id=workspace_member.id,
    resource_type="workspace",
    resource_pattern="*",
    permission="USE",
)
for principal_arn in team_principal_arns:
    auth_client.assign_role(
        role_arn=principal_arn,
        role_id=workspace_member.id,
    )
```

Each assigned IAM role becomes a member of `ml-research`. Add resource grants to the same role when every team member needs the same resource access.

### Let a reviewer read an experiment but not its traces
<a name="mlflow-fgac-scenario-reviewer-no-traces"></a>

Use `DENY` on the trace tier to exclude traces without affecting read access to the experiment.

```python
workspace_name = "ml-research"
reviewer_principal_arn = "arn:aws:iam::111122223333:role/ExperimentReviewer"

experiment_reviewer = auth_client.create_role(
    name="experiment-reviewer",
    workspace=workspace_name,
)
auth_client.add_role_permission(
    role_id=experiment_reviewer.id,
    resource_type="experiment",
    resource_pattern="*",
    permission="READ",
)
auth_client.add_role_permission(
    role_id=experiment_reviewer.id,
    resource_type="trace",
    resource_pattern="*",
    permission="DENY",
)
auth_client.assign_role(
    role_arn=reviewer_principal_arn,
    role_id=experiment_reviewer.id,
)
```

The reviewer can read experiments but cannot read or search traces. The `trace` tier accepts only the wildcard resource pattern.

### Let an annotator edit runs without giving away the experiment
<a name="mlflow-fgac-scenario-run-annotator"></a>

Grant `READ` on the experiment and `EDIT` on its run tier. The parent grant gives the annotator access to the experiment that contains each run, while the run grant controls run operations.

```python
workspace_name = "ml-research"
annotator_principal_arn = "arn:aws:iam::111122223333:role/RunAnnotator"

run_annotator = auth_client.create_role(
    name="run-annotator",
    workspace=workspace_name,
)
auth_client.add_role_permission(
    role_id=run_annotator.id,
    resource_type="experiment",
    resource_pattern="*",
    permission="READ",
)
auth_client.add_role_permission(
    role_id=run_annotator.id,
    resource_type="run",
    resource_pattern="*",
    permission="EDIT",
)
auth_client.assign_role(
    role_arn=annotator_principal_arn,
    role_id=run_annotator.id,
)
```

The annotator can update runs in readable experiments, but cannot modify or delete an experiment through the `run` grant.

## Security and operational considerations
<a name="mlflow-fgac-security-considerations"></a>
+ **Artifacts remain protected by IAM.** FGAC protects MLflow metadata and MLflow API operations. Direct access to model artifacts in your S3 bucket is controlled independently by your IAM and bucket policies.
+ **Use dedicated IAM roles for individual permissions.** A shared role is one MLflow user, so all people who assume it receive the same access.
+ **Offboard principals in both systems.** Before deleting or reusing an IAM principal ARN, delete its MLflow user or remove all of its role assignments and permissions. A recreated IAM role with the same ARN can otherwise inherit retained MLflow grants.
+ **Treat the Platform Admin as a break-glass identity.** This principal bypasses all in-app FGAC checks. Protect the IAM permissions that can create or update an MLflow App and set `AdminPrincipalArn`.

## References
<a name="mlflow-fgac-references"></a>
+ [MLflow Role-Based Access Control documentation](https://mlflow.org/docs/latest/self-hosting/security/role-based-access-control/) on the MLflow website