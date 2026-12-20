

# Upgrade the template

Upgrading moves a deployed stack to the latest template version in place. The stack keeps its name, its parameter values, and its gateway ID. Before the stack changes, the upgrade shows which of the stack's resources it adds, modifies, or replaces, with the views and modules nested stacks as one row each, and stops if it would replace any resource other than a version of an AI agent or AI prompt, a Lambda permission, or a custom resource. An update replaces the versions of the AI agents and AI prompts it changes. To install a new stack, see [Step 3: Deploy the CloudFormation stack](real-time-data-integration-resources.md).

Within version 1.x, the upgrade script brings the stack's own resources to the new version when you run it and answer its prompts. The script writes the latest deployer policies to the stack's deployer role, if it has one. It asks you to run the update outside contact hours, checks the gateway's audience afterwards, and runs the two AI console steps. The upgrade keeps every version of the stack's AI agents, AI prompts, and flow modules that it replaces. So your own flows and AI agents that name one still find it. To give them the new version's changes, and to update copies that you made under your own names, follow [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies) after the upgrade. For what each version changes, see [Release notes](#real-time-data-integration-release-notes).

An update that changes one of the stack's views, flows, or flow modules writes it from the template, which discards changes made to it in the Connect Customer admin website, in the UI builder, or with the Connect assistant. Any 1.x update can change any of them, so don't keep changes there: customize through your own flow modules and the stack's parameters, or a copy under your own name. See [Extend the guide with flow modules](real-time-data-integration-modules.md).

You can upgrade with the upgrade script or in the CloudFormation console. The script works for every stack. The console works only for a stack that deploys with your own permissions, because a stack that deploys with the deployer policy needs the latest policy on its role first, and the script writes it.

**To find the stack's version and the latest version**

1. In the CloudFormation console, in the Region of the stack, choose **Stacks**, choose the stack, and choose the **Outputs** tab. The `TemplateVersion` output is the version the stack runs. If the outputs include `InboundFlowArn`, the stack runs the template with the account and case guide; otherwise it runs the gateway-only template.

1. The download links in [Template downloads](real-time-data-integration-deployment.md#real-time-data-integration-downloads) always hold the latest version, and the upgrade script prints both versions.

**To prepare your flows and parameters for the upgrade**

1. Read the release note of each version newer than the stack's `TemplateVersion`; see [Release notes](#real-time-data-integration-release-notes).

1. In your flows and flow modules, change each **Invoke flow module** block that names a version of one of the stack's flow modules. Choose the module's alias `v1` instead. The alias keeps the module's inputs, branches, and result fields. Each update moves it to the module's new version, so these blocks get each 1.x upgrade's changes to the module with no change of yours. A block that names a version keeps running that version after the upgrade. On 1.8.0 and later, some versions open the guide's error screen on the account view's new buttons. They are the versions of the Account view and Find the customer step modules that 1.4.0, 1.5.0, or 1.6.0 published. Change every block that names one before you upgrade.

   1. Publish each of those flows and flow modules.

   1. For each of those flow modules, create a version.

   1. Point the module's alias at that version; see [Flow modules for reusable functions in Connect Customer](contact-flow-modules.md). Flows that call the module by that alias then run the new version. With the AWS CLI, run this command at the prompt in your instance's Region, with your instance's ID, the module's ID, its alias ID, and the version's number. To list alias IDs, see [Customize the guide](real-time-data-integration-adapt.md).

      ```
      aws connect update-contact-flow-module-alias --instance-id {{instance-id}} \
          --contact-flow-module-id {{module-id}} --alias-id {{alias-id}} \
          --contact-flow-module-version {{version}}
      ```

1. If a release note names a step whose module you copied, then outside contact hours, just before the upgrade, clear that step's parameter with a stack update; see [Change a stack parameter](real-time-data-integration-maintain.md#real-time-data-integration-change-parameter). With the field empty, the stack runs its own module for that step.

1. Check the parameters that the newer version adds. Each version's release note names any parameters it adds. The upgrade keeps every current parameter value and gives each new parameter its default. To change a new parameter, upgrade first, and then change it with a stack update; see [Change a stack parameter](real-time-data-integration-maintain.md#real-time-data-integration-change-parameter).

**To plan the upgrade**

1. If the stack's `NestedTemplateBaseUrl` parameter is your own bucket, copy the latest version's views and modules templates there before you upgrade. The latest version is the newest one in [Release notes](#real-time-data-integration-release-notes).

   1. Download `connect-sf-real-time-data-integration-views.template.json`, `connect-sf-real-time-data-integration-modules.template.json`, and `SHA256SUMS` from `https://ac-sf-headless360-cfn-template.s3.us-west-2.amazonaws.com/releases/{{template-version}}/`, and check the two templates against `SHA256SUMS`.

   1. Upload both templates to `{{this-URL}}/{{template-version}}/`, where {{this-URL}} is the stack's `NestedTemplateBaseUrl`.

   1. If the stack has a deployer role, give it `s3:GetObject` on the two new files.

   If the files aren't there, the upgrade stops and the stack is unchanged.

1. Plan the upgrade outside contact hours.

   An update changes the gateway when it changes the stack's tags, the `ConnectInstanceUrl` parameter, or the gateway in the template. The upgrade script passes no tags, so it keeps the stack's tags. An update that changes the gateway fails every call to it until the stack sets the gateway's allowed audience again, later in the same update. Agents on contacts that arrive in that time see **We couldn't look up this contact's record**.

1. If you upgrade in the console, plan to run the AI console steps as soon as the stack shows `UPDATE_COMPLETE`. The script runs those steps at its end.

   When the change set shows `AiAgentAssistAgentVersion` with **Replacement** `Conditional`, the update can publish a new version of the agent assist AI agent. It can also move the AI self-service flow to that version. Agent assist's tools then fail on that flow's contacts until the AI console steps associate the new version with its security profile. For more information, see [Finish the AI setup after each create or update](real-time-data-integration-ai-console.md).

## Upgrade with the script
<a name="real-time-data-integration-update-script"></a>

The script needs these rights, besides reading the stack:
+ For a stack that deploys with your own permissions: rights to update every resource in the stack, `s3:ListBucket`, `s3:PutObject`, and `s3:GetObject` on the staging bucket (and `s3:CreateBucket` if the script creates it), and `bedrock-agentcore:GetGateway`. For the template with the account and case guide, also `connect:ListIntegrationAssociations` on the instance.
+ For a stack that deploys with the deployer policy: the policy's `Stack`, `ValidateTemplate`, and `StagedTemplate` statements, `iam:PassRole` on the deployer role to `cloudformation.amazonaws.com`, `iam:ListRolePolicies`, `iam:GetRolePolicy`, and `iam:PutRolePolicy` on the deployer role, `s3:ListBucket` on the staging bucket (and `s3:CreateBucket` if the script creates it), and `bedrock-agentcore:GetGateway`. For the template with the account and case guide, also `connect:ListIntegrationAssociations` on the instance, `iam:ListAttachedRolePolicies` and `iam:AttachRolePolicy` on the deployer role, and `iam:CreatePolicy`, `iam:ListPolicyVersions`, `iam:CreatePolicyVersion`, and `iam:DeletePolicyVersion` on the policy `cfn-deployer-{{stack-name}}-ai`.

1. Open CloudShell in the Region of the stack, or set that Region on your computer; see [Where to run the AWS commands](real-time-data-integration-setup.md#real-time-data-integration-where-to-run).

1. Expand the following block, copy it, paste it at the prompt, and press Enter. It asks for these values, and Enter accepts the default shown in brackets:
   + The Region of the stack
   + The stack name
   + If the stack deploys with a deployer role, the role's inline policy that holds the deployer policy (the default when the role has one inline policy)
   + The staging bucket, an Amazon S3 bucket you own in the stack's Region (the deployer policy's `STAGING_BUCKET` when the stack has a deployer role), and whether to create it if it doesn't exist
   + Whether to run the update now

### The script that upgrades the stack
<a name="real-time-data-integration-code-upgrade-script"></a>

The script does these steps in order:

1. It downloads the template that matches the stack and its deployer policy, and checks both against `SHA256SUMS`. It checks the new version's views and modules templates, as the stack reads them with the default `NestedTemplateBaseUrl`, against the release folder's `SHA256SUMS`.

1. It prints the stack's version and the latest version, and stops if the stack already runs that version.

1. It stages the template in the bucket, creates a change set that keeps every current parameter value, and prints the change set's resource changes. A row that adds or removes a resource, such as a flow module version, shows `None` under `Replacement`.

1. It deletes the change set and stops if any resource shows `True` under `Replacement`. It also stops for `Conditional`, except on a Lambda permission, a custom resource, or a version of an AI agent or AI prompt. An update that changes an AI agent or AI prompt publishes a new version of it, so those rows can show `Conditional`. An update to 1.8.0 or later keeps the old version, so flows and AI agents that name it keep working. Until you confirm, neither the stack nor the deployer role changes.

1. After you confirm, it writes the latest deployer policy to the role, if the stack has one. For the template with the account and case guide, it also writes the AI self-service policy `cfn-deployer-{{stack-name}}-ai`.

1. It runs the change set, waits for the update, and checks the gateway's allowed audience, as the `VerifyAudience` output does.

1. For the template with the account and case guide, it runs the two AI console steps. It runs the console steps script with **set**, from your home folder, where it saves the default it replaces. The assistant can have no **Self service** default, or one that names an AI agent or version that no longer exists. The script then sets the stack's knowledge agent as the default for every self-service flow on the assistant. If the default is the stack's knowledge agent or account agent, the script sets that AI agent's newest version. Otherwise it keeps the default you chose.

```
(
  set -o pipefail
  W=$(mktemp -d); trap 'rm -rf "$W"' EXIT; cd "$W" || exit 1
  BASE=https://ac-sf-headless360-cfn-template.s3.us-west-2.amazonaws.com
  R=${AWS_REGION:-us-east-1}
  printf 'Region of the stack [%s]: ' "$R"; read -r REGION; REGION=${REGION:-$R}
  printf 'Stack name [connect-sf-real-time]: '; read -r STACK; STACK=${STACK:-connect-sf-real-time}
  q() { aws cloudformation describe-stacks --region "$REGION" --stack-name "$STACK" --query "$1" --output text; }
  STATUS=$(q 'Stacks[0].StackStatus') || exit 1
  case "$STATUS" in CREATE_COMPLETE|UPDATE_COMPLETE|UPDATE_ROLLBACK_COMPLETE) ;;
    *) echo "The stack is $STATUS; nothing changed. Upgrade it only when it is CREATE_COMPLETE, UPDATE_COMPLETE or UPDATE_ROLLBACK_COMPLETE."; exit 1 ;; esac
  CUR=$(q "Stacks[0].Outputs[?OutputKey=='TemplateVersion'].OutputValue | [0]")
  GATEWAY=$(q "Stacks[0].Outputs[?OutputKey=='GatewayId'].OutputValue | [0]")
  if [ "$(q "Stacks[0].Outputs[?OutputKey=='InboundFlowArn'].OutputValue | [0]")" = None ]; then
    NAME=connect-sf-real-time-data-integration-gateway; else NAME=connect-sf-real-time-data-integration; fi
  curl -fsSO "$BASE/$NAME.template.json" && curl -fsSO "$BASE/$NAME.deployer-policy.json" && curl -fsSO "$BASE/SHA256SUMS" \
    || { echo "Download failed; nothing changed."; exit 1; }
  FILES="$NAME.template.json $NAME.deployer-policy.json"; AI=
  if [ "$NAME" = connect-sf-real-time-data-integration ]; then
    AI=connect-sf-real-time-data-integration-ai-sample.deployer-policy.json; FILES="$FILES $AI"
    curl -fsSO "$BASE/$AI" || { echo "Download failed; nothing changed."; exit 1; }
  fi
  # sha256sum where it exists (Linux, CloudShell), else shasum (macOS)
  sum_ok() { if command -v sha256sum >/dev/null 2>&1; then sha256sum -c --status; else shasum -a 256 -c --status; fi; }
  for F in $FILES; do
    grep -q " $F\$" SHA256SUMS || { echo "SHA256SUMS has no line for $F; nothing changed."; exit 1; }
    grep " $F\$" SHA256SUMS | sum_ok || { echo "The download doesn't match its checksum; nothing changed."; exit 1; }
  done
  NEW=$(grep -o 'Template version [0-9][0-9.]*[0-9]' "$NAME.template.json" | head -n 1); NEW=${NEW#Template version }
  echo "The stack runs template version $CUR. The latest version is $NEW."
  [ "$CUR" != "$NEW" ] || { echo "The stack already runs the latest version; nothing changed."; exit 0; }
  if [ -n "$AI" ]; then
    # The nested views and modules templates of the new version, checked against the release folder's SHA256SUMS
    NESTED=$(grep -o 'connect-sf-real-time-data-integration-[a-z]*[.]template[.]json' "$NAME.template.json" | sort -u)
    ( mkdir -p rel && cd rel && curl -fsSO "$BASE/releases/$NEW/SHA256SUMS" \
      && for F in $NESTED; do
        curl -fsSO "$BASE/releases/$NEW/$F" && grep " $F\$" SHA256SUMS | sum_ok || exit 1; done ) \
      || { echo "The release $NEW views or modules template doesn't match its checksum; nothing changed."; exit 1; }
  fi
  ACCOUNT=$(aws sts get-caller-identity --region "$REGION" --query Account --output text) || exit 1
  ROLE=$(q 'Stacks[0].RoleARN'); ROLE_ARG=(); POLICY=; DEF_BUCKET=connect-sf-upgrade-$ACCOUNT-$REGION
  if [ "$ROLE" != None ]; then
    ROLE_ARG=(--role-arn "$ROLE"); RN=${ROLE##*/}
    NAMES=$(aws iam list-role-policies --role-name "$RN" --query 'PolicyNames' --output text) || exit 1
    NAMES=$(echo $NAMES)
    [ -n "$NAMES" ] || { echo "The role $RN has no inline policy; attach the deployer policy to it inline. Nothing changed."; exit 1; }
    echo "The stack deploys with the role $RN. Its inline policies: $NAMES"
    if [ "$(echo "$NAMES" | wc -w)" -eq 1 ]; then P0=$NAMES; else P0=; fi
    printf 'Name of the inline policy that holds the deployer policy [%s]: ' "$P0"; read -r POLICY; POLICY=${POLICY:-$P0}
    case " $NAMES " in *" $POLICY "*) ;; *) echo "Enter one of: $NAMES. Nothing changed."; exit 1 ;; esac
    B0=$(aws iam get-role-policy --role-name "$RN" --policy-name "$POLICY" \
      --query "PolicyDocument.Statement[?Sid=='StagedTemplate'].Resource | [0]" --output text) || exit 1
    B0=${B0%%[[:space:]]*}; B0=${B0#arn:aws:s3:::}; B0=${B0%/\*}; [ "$B0" = None ] || [ -z "$B0" ] || DEF_BUCKET=$B0
  fi
  printf 'Staging bucket, an S3 bucket you own in %s [%s]: ' "$REGION" "$DEF_BUCKET"; read -r BUCKET; BUCKET=${BUCKET:-$DEF_BUCKET}
  if ! aws s3api head-bucket --bucket "$BUCKET" --expected-bucket-owner "$ACCOUNT" --region "$REGION" >/dev/null 2>&1; then
    printf 'The bucket %s does not exist or is not yours. Create it in %s? [y]: ' "$BUCKET" "$REGION"; read -r MK
    [ "${MK:-y}" = y ] || { echo "Nothing changed."; exit 1; }
    aws s3 mb "s3://$BUCKET" --region "$REGION" || exit 1
    aws s3api head-bucket --bucket "$BUCKET" --expected-bucket-owner "$ACCOUNT" --region "$REGION" >/dev/null 2>&1 \
      || { echo "The bucket $BUCKET is not in account $ACCOUNT. Nothing changed."; exit 1; }
  fi
  aws s3api put-object --bucket "$BUCKET" --key "$NAME.template.json" --body "$NAME.template.json" \
    --expected-bucket-owner "$ACCOUNT" --region "$REGION" >/dev/null || exit 1
  URL="https://$BUCKET.s3.$REGION.amazonaws.com/$NAME.template.json"
  KEEP=" $(python3 -I -c 'import json, sys; print(" ".join(json.load(open(sys.argv[1]))["Parameters"]))' "$NAME.template.json") " || exit 1
  PARAMS=()
  INSTANCE_ID=$(q "Stacks[0].Parameters[?ParameterKey=='InstanceArn'].ParameterValue | [0]" | sed 's|.*/||')
  for K in $(q 'Stacks[0].Parameters[].ParameterKey'); do
    case "$KEEP" in *" $K "*) ;; *) continue ;; esac
    PARAMS+=("ParameterKey=$K,UsePreviousValue=true")
  done
  CS=update-to-${NEW//./-}-$(date +%H%M%S)
  csq() { aws cloudformation describe-change-set --region "$REGION" --stack-name "$STACK" --change-set-name "$CS" --query "$1" --output "${2:-text}"; }
  csdel() { aws cloudformation delete-change-set --region "$REGION" --stack-name "$STACK" --change-set-name "$CS"; }
  aws cloudformation create-change-set --region "$REGION" --stack-name "$STACK" --change-set-name "$CS" \
    --template-url "$URL" --capabilities CAPABILITY_IAM "${ROLE_ARG[@]}" --parameters "${PARAMS[@]}" >/dev/null || exit 1
  if ! aws cloudformation wait change-set-create-complete --region "$REGION" --stack-name "$STACK" --change-set-name "$CS"; then
    echo "The change set failed: $(csq StatusReason). The stack is unchanged."; csdel; exit 1
  fi
  csq 'Changes[].ResourceChange.{Action:Action,Resource:LogicalResourceId,Type:ResourceType,Replacement:Replacement}' table
  REPLACED=$(csq "Changes[?ResourceChange.Replacement=='True' || (ResourceChange.Replacement=='Conditional' && ResourceChange.ResourceType!='AWS::Lambda::Permission' && ResourceChange.ResourceType!='AWS::CloudFormation::CustomResource' && ResourceChange.ResourceType!='AWS::Wisdom::AIAgentVersion' && ResourceChange.ResourceType!='AWS::Wisdom::AIPromptVersion')].ResourceChange.LogicalResourceId")
  if [ -n "$REPLACED" ]; then
    echo "The update would or might replace: $REPLACED. It was not run; the stack is unchanged."; csdel; exit 1
  fi
  [ -z "$POLICY" ] || echo "Before the update runs, the script writes the latest deployer policy to $POLICY on $RN."
  printf 'Run the update now, outside contact hours? [n]: '; read -r GO
  if [ "${GO:-n}" != y ]; then
    echo "Not run; the stack is unchanged. The change set $CS stays on the stack's Change sets tab until you delete it or the next change set on the stack runs."; exit 0
  fi
  if [ -n "$POLICY" ]; then
    sed -e "s/REGION/$REGION/g; s/ACCOUNT_ID/$ACCOUNT/g; s/STACK_NAME/$STACK/g" \
      -e "s/INSTANCE_ID/$(q "Stacks[0].Parameters[?ParameterKey=='InstanceArn'].ParameterValue | [0]" | sed 's|.*/||')/g" \
      -e "s/STAGING_BUCKET/$BUCKET/g; s/DEPLOYER_ROLE/$RN/g" "$NAME.deployer-policy.json" > policy.json
    aws iam put-role-policy --role-name "$RN" --policy-name "$POLICY" --policy-document file://policy.json || exit 1
    echo "Updated the policy $POLICY on $RN."
    if [ -n "$AI" ]; then
      sed -e "s/REGION/$REGION/g; s/ACCOUNT_ID/$ACCOUNT/g; s/STACK_NAME/$STACK/g; s/INSTANCE_ID/$INSTANCE_ID/g" "$AI" > ai-policy.json
      AI_ARN=$(aws iam list-attached-role-policies --role-name "$RN" \
        --query "AttachedPolicies[?PolicyName=='cfn-deployer-$STACK-ai'].PolicyArn | [0]" --output text) || exit 1
      if [ "$AI_ARN" = None ]; then
        AI_ARN=$(aws iam create-policy --policy-name "cfn-deployer-$STACK-ai" --policy-document file://ai-policy.json \
          --query Policy.Arn --output text) || exit 1
        aws iam attach-role-policy --role-name "$RN" --policy-arn "$AI_ARN" || exit 1
        echo "Created and attached the AI self-service policy cfn-deployer-$STACK-ai."
      else
        OLD=$(aws iam list-policy-versions --policy-arn "$AI_ARN" \
          --query "Versions[?IsDefaultVersion==\`false\`].VersionId" --output text) || exit 1
        [ "$(echo $OLD | wc -w)" -lt 4 ] || aws iam delete-policy-version --policy-arn "$AI_ARN" --version-id "$(echo $OLD | tr ' ' '\n' | sort -V | head -n 1)" || exit 1
        aws iam create-policy-version --policy-arn "$AI_ARN" --policy-document file://ai-policy.json --set-as-default >/dev/null || exit 1
        echo "Updated the AI self-service policy cfn-deployer-$STACK-ai."
      fi
    fi
    echo "Waiting 15 seconds for IAM."; sleep 15
  fi
  aws cloudformation execute-change-set --region "$REGION" --stack-name "$STACK" --change-set-name "$CS" || exit 1
  echo "Updating."
  if ! aws cloudformation wait stack-update-complete --region "$REGION" --stack-name "$STACK"; then
    echo "The update failed and the stack is $(q 'Stacks[0].StackStatus'). Failed resources:"
    aws cloudformation describe-stack-events --region "$REGION" --stack-name "$STACK" --max-items 60 \
      --query "StackEvents[?ends_with(ResourceStatus,'FAILED')].[LogicalResourceId,ResourceStatusReason]" --output text
    exit 1
  fi
  echo "The stack runs template version $(q "Stacks[0].Outputs[?OutputKey=='TemplateVersion'].OutputValue | [0]")."
  AUD=$(aws bedrock-agentcore-control get-gateway --region "$REGION" --gateway-identifier "$GATEWAY" \
    --query authorizerConfiguration.customJWTAuthorizer.allowedAudience --output text) \
    || { echo "Couldn't read the gateway; run the VerifyAudience output's command."; exit 1; }
  if [ "$AUD" = "$GATEWAY" ]; then echo "Gateway audience: $AUD (correct)."
  else echo "Gateway audience: $AUD. It must be $GATEWAY; tool calls fail until it is."; exit 1; fi
  if [ -n "$AI" ]; then
    echo "Running the two AI console steps (set), with the Self service default the script offers."
    cat > "$W/ai-agent-defaults.sh" <<'AI_DEFAULTS_EOF'
set -euo pipefail

ask() {
  local reply
  read -r -p "$1 [$2]: " reply
  printf '%s' "${reply:-$2}"
}

# CloudShell sets AWS_REGION to the console's Region; elsewhere the CLI's configured Region is the default
region=$(ask "Region of the stack" "${AWS_REGION:-$(aws configure get region 2>/dev/null || echo us-east-1)}")
stack=$(ask "Stack name" "connect-sf-real-time")
action=$(ask "set (after a create or update) or remove (before a delete)" "set")
[[ "$action" == set || "$action" == remove ]] || { echo "Type set or remove." >&2; exit 2; }

cfn() { aws cloudformation describe-stacks --region "$region" --stack-name "$stack" --query "Stacks[0].$1" --output text; }
output() { cfn "Outputs[?OutputKey=='$1'].OutputValue | [0]"; }

status=$(output ConnectAssistantStatus 2> /dev/null) || { echo "Can't read stack $stack in $region." >&2; exit 2; }
[[ "$status" == Created\ * || "$status" == Reused\ * ]] || { echo "Stack $stack has no ConnectAssistantStatus output." >&2; exit 2; }
assistant_id=${status##*/}
instance_arn=$(cfn "Parameters[?ParameterKey=='InstanceArn'].ParameterValue | [0]")
instance_id=${instance_arn##*/}
saved="$stack-ai-agent-defaults-before.txt"
use_case=Connect.SelfService

# The latest published version of the AI agent whose output prefix is $1 (Knowledge, Account or AgentAssist).
latest() {
  local agent_arn
  agent_arn=$(output "$1AgentArn")
  aws qconnect list-ai-agent-versions --region "$region" --assistant-id "$assistant_id" --ai-agent-id "${agent_arn##*/}" \
    --query "max(aiAgentVersionSummaries[].versionNumber)" --output text
}

# Associates (set) or disassociates (remove) the AI agent whose output prefix is $1, and its latest version, with the
# security profile its output names. Does nothing if the stack has no such AI agent.
profiles() {
  local agent_arn name profile profile_id version verb arn
  agent_arn=$(output "$1AgentArn")
  [[ "$agent_arn" != None ]] || return 0
  name=$(output "$1AgentName")
  profile=$(output "$1AgentSecurityProfile")
  profile_id=$(aws connect list-security-profiles --region "$region" --instance-id "$instance_id" \
    --query "SecurityProfileSummaryList[?Name=='$profile'].Id | [0]" --output text)
  version=$(latest "$1")
  if [[ "$profile_id" == None ]]; then
    # Nothing to associate or remove; on remove, carry on with the other AI agents and the default.
    echo "No security profile $profile in the instance." >&2
    [[ "$action" == remove ]] && return 0
    exit 1
  fi
  if [[ "$version" == None && "$action" == set ]]; then echo "No published version of $name." >&2; exit 1; fi
  verb=associate-security-profiles
  [[ "$action" == set ]] || verb=disassociate-security-profiles
  local arns=("$agent_arn") v
  if [[ "$version" != None ]]; then
    if [[ "$action" == set ]]; then
      arns+=("$agent_arn:$version")
    else
      # On remove, every version from 1 to the latest, so no older version keeps the profile.
      for ((v = 1; v <= version; v++)); do arns+=("$agent_arn:$v"); done
    fi
  fi
  for arn in "${arns[@]}"; do
    if [[ "$action" == set ]]; then
      aws connect "$verb" --region "$region" --instance-id "$instance_id" --security-profiles "Id=$profile_id" \
        --entity-type AI_AGENT --entity-arn "$arn"
    else
      # Removing an association that isn't there is not an error here.
      aws connect "$verb" --region "$region" --instance-id "$instance_id" --security-profiles "Id=$profile_id" \
        --entity-type AI_AGENT --entity-arn "$arn" 2> /dev/null || true
    fi
  done
  if [[ "$action" == set ]]; then echo "Associated $profile with $name and its version $version."; else echo "Removed $profile from $name."; fi
}

if [[ "$action" == set ]]; then
  current=$(aws qconnect get-assistant --region "$region" --assistant-id "$assistant_id" \
    --query "assistant.orchestratorConfigurationList[?orchestratorUseCase=='$use_case'].aiAgentId | [0]" --output text)
  # Show the default AI agent by name when the assistant still has it
  current_label=$current
  if [[ "${current%%:*}" != None ]]; then
    current_name=$(aws qconnect get-ai-agent --region "$region" --assistant-id "$assistant_id" --ai-agent-id "${current%%:*}" \
      --query aiAgent.name --output text 2> /dev/null || true)
    [[ -z "$current_name" || "$current_name" == None ]] || current_label="$current_name ($current)"
  fi
  echo "The assistant's Self service default is now ${current_label/None/not set}. It applies to every self-service flow on the assistant."
  # Offer a change only when the default is not set or is already one of this stack's AI agents;
  # otherwise the default is an AI agent your own flows may use, so Enter keeps it.
  knowledge_id=$(output KnowledgeAgentArn); knowledge_id=${knowledge_id##*/}
  account_id=$(output AccountAgentArn); account_id=${account_id##*/}
  current_id=${current%%:*}
  current_version=
  [[ "$current" != *:* ]] || current_version=${current##*:}
  case "$current_id" in
    None) offer=knowledge ;;
    "$knowledge_id" | "$account_id")
      # One of this stack's AI agents: the default must name its latest version, which this update published.
      # Offer the same AI agent's latest version, so Enter keeps the admin's choice of agent.
      if [[ "$current_id" == "$knowledge_id" ]]; then mine=Knowledge offer=knowledge; else mine=Account offer=account; fi
      newest=$(latest "$mine")
      if [[ "$current_version" == "\$LATEST" ]]; then
        echo "That is $(output "${mine}AgentName") at its latest version (\$LATEST). This script associates its published"
        echo "version ${newest/None/none} with the security profile, so it offers that version."
      elif [[ -z "$current_version" || "$newest" == None || "$current_version" != "$newest" ]]; then
        echo "That is $(output "${mine}AgentName") version ${current_version:-none}, but its latest version is ${newest/None/none}:"
        echo "self-service contacts don't get this update's AI agent until the default names the latest version."
      fi ;;
    *) offer=keep
       # Another AI agent: check that it and its version still exist; if not, offer the knowledge agent. A default that
       # names its latest version, $LATEST, needs only the AI agent: $LATEST has no version number to look up.
       if ! aws qconnect get-ai-agent --region "$region" --assistant-id "$assistant_id" --ai-agent-id "$current_id" \
           > /dev/null 2>&1; then
         echo "That AI agent no longer exists on the assistant."
         offer=knowledge
       elif [[ -n "$current_version" && "$current_version" != "\$LATEST" \
           && $(aws qconnect list-ai-agent-versions --region "$region" --assistant-id "$assistant_id" \
           --ai-agent-id "$current_id" --query "length(aiAgentVersionSummaries[?versionNumber==\`$current_version\`])" \
           --output text 2> /dev/null || echo 0) == 0 ]]; then
         echo "That AI agent has no version $current_version on the assistant."
         offer=knowledge
       else
         [[ "$current_version" != "\$LATEST" ]] || echo "The default uses that AI agent's latest version (\$LATEST)."
         echo "That AI agent is not one of this stack's. Setting knowledge or account moves every self-service flow"
         echo "on this assistant, your own included, to that AI agent. Type keep to leave it as it is."
       fi ;;
  esac
  if [[ $(output AccountAgentArn) != None ]]; then
    echo "The account agent reads the account in each contact's accountId. Make it the default only if every self-service"
    echo "flow on this assistant sets accountId from verified data, or to -, before its Connect assistant block."
    choice=$(ask "Self service default: knowledge, account, or keep (change nothing)" "$offer")
  else
    [[ "$offer" != account ]] || offer=keep
    choice=$(ask "Self service default: knowledge, or keep (change nothing)" "$offer")
  fi
  case $choice in
    knowledge) prefix=Knowledge ;;
    account) prefix=Account ;;
    keep) prefix= ;;
    *) echo "Type knowledge, account or keep." >&2; exit 2 ;;
  esac
  if [[ -n "$prefix" ]]; then
    agent_arn=$(output "${prefix}AgentArn")
    version=$(latest "$prefix")
    [[ "$version" != None ]] || { echo "No published version of $(output "${prefix}AgentName")." >&2; exit 1; }
    # Never save one of this stack's own AI agents as the default to put back: remove runs before the stack's delete,
    # which deletes them. A set run again, from another folder, would otherwise save the stack's agent there.
    if [[ "$current_id" != None && ( "$current_id" == "$knowledge_id" || "$current_id" == "$account_id" ) ]]; then
      if grep -q "^$use_case=" "$saved" 2>/dev/null; then
        replaced="It replaced this stack's own AI agent; remove puts back the default saved earlier in $saved."
      else
        replaced="It replaced this stack's own AI agent, so remove has nothing to put back."
      fi
    else
      grep -q "^$use_case=" "$saved" 2>/dev/null || echo "$use_case=$current" >> "$saved"
      replaced="The one it replaced is saved in $saved."
    fi
    aws qconnect update-assistant-ai-agent --region "$region" --assistant-id "$assistant_id" --ai-agent-type ORCHESTRATION \
      --orchestrator-use-case "$use_case" --configuration "aiAgentId=${agent_arn##*/}:$version" > /dev/null
    echo "Set $(output "${prefix}AgentName") (version $version) as the Self service default. $replaced"
  fi
  for prefix in Knowledge Account AgentAssist; do profiles "$prefix"; done
else
  for prefix in Knowledge Account AgentAssist; do profiles "$prefix"; done
  previous=$(grep "^$use_case=" "$saved" 2>/dev/null | head -n 1 | cut -d= -f2- || true)
  if [[ -n "$previous" && $(ask "Put back the Self service default saved in $saved ($previous)? yes or no" "yes") == yes ]]; then
    if [[ "$previous" == None ]]; then
      aws qconnect remove-assistant-ai-agent --region "$region" --assistant-id "$assistant_id" \
        --ai-agent-type ORCHESTRATION --orchestrator-use-case "$use_case"
    else
      aws qconnect update-assistant-ai-agent --region "$region" --assistant-id "$assistant_id" --ai-agent-type ORCHESTRATION \
        --orchestrator-use-case "$use_case" --configuration "aiAgentId=$previous" > /dev/null
    fi
    # Forget it, so a later set on a stack of the same name saves the default as it is then.
    rm -f "$saved"
    echo "Put back the Self service default."
  elif [[ -z "$previous" ]]; then
    echo "No saved Self service default: if the assistant's Self service default is one of this stack's AI agents, set another one in the console."
  fi
fi
AI_DEFAULTS_EOF
    (cd ~ && printf '%s\n%s\nset\n\n' "$REGION" "$STACK" | bash "$W/ai-agent-defaults.sh") \
      || { echo "The AI console steps failed; run the console steps script with set."; exit 1; }
  fi
)
```

After you answer **y**, the script prints these lines in order:

1. For a stack with a deployer role: `Updated the policy` with the policy and role names; for the template with the account and case guide, `Created and attached the AI self-service policy` or `Updated the AI self-service policy` with the policy's name; and `Waiting 15 seconds for IAM.`

1. `Updating.` when the update starts.

1. `The stack runs template version` and the new version, when the update is done.

1. `Gateway audience:`, the gateway's ID, and `(correct)`.

1. For the template with the account and case guide, the AI console steps' lines:

   1. `Running the two AI console steps (set), with the Self service default the script offers.`

   1. A line that starts `The assistant's Self service default is now`.

   1. When that default names an older version of one of the stack's AI agents, an AI agent that isn't the stack's, or an AI agent or version that no longer exists, a note that says so.

   1. When the stack has the account agent, a note on when to make it the default.

   1. When the script sets a default, `Set`, the AI agent's name and version, and `as the Self service default.`

   1. An `Associated` line for each AI agent.

To choose another **Self service** default, such as the account agent, run the console steps script yourself; see [Finish the AI setup after each create or update](real-time-data-integration-ai-console.md). If the script prints anything else, see [Upgrading the template](real-time-data-integration-troubleshoot.md#real-time-data-integration-troubleshoot-upgrade).

If you made copies, or your flows or AI agents name a version of the stack's AI agents, AI prompts, or flow modules, follow [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).

## Upgrade in the CloudFormation console
<a name="real-time-data-integration-update-console"></a>

Use the console only if the stack deploys with your own permissions: if the stack's **Stack info** tab shows an **IAM role**, use the upgrade script.

**To create the upgrade's change set**

1. In the CloudFormation console, in the Region of the stack, choose **Stacks** and select the option button next to the stack.

1. Choose **Stack actions**, then **Create a change set**.

1. Leave **Standard change set** selected. Choose **Replace existing template** and **Amazon S3 URL**, and paste the download URL of the template the stack runs from [Template downloads](real-time-data-integration-deployment.md#real-time-data-integration-downloads). Choose **Next**.

1. Keep the change set name the console fills in. Under **Parameters**, each field shows the stack's current value, and each parameter the new version adds shows its default. Keep each new parameter's default. Choose **Next**.

1. On **Configure change set options**, leave every option as it is, with **Express mode** not enabled and **Roll back all resources** selected. Select **I acknowledge that AWS CloudFormation might create IAM resources** and choose **Next**.

1. Choose **Create change set**. The console shows **You have successfully created a standard change set**, and **Change set status** shows `CREATE_COMPLETE`. If it shows `FAILED`, the **Change set status reason** names the cause; choose **Delete change set** and correct it.

**To review and execute the change set**

1. In **Resource changes**, read the **Replacement** column. A row can show `True`, or show `Conditional` on a type that isn't in the list that follows. If any row does, choose **Delete change set** and don't upgrade. A replaced gateway gets a new ID, which changes every tool name your flows call. A replaced flow or view gets a new ARN. No update within 1.x replaces these, so contact AWS Support. `False` and `-` (a resource the version adds or removes) are expected. `Conditional` is expected on these four types:
   + `AWS::Lambda::Permission`
   + `AWS::CloudFormation::CustomResource`
   + `AWS::Wisdom::AIAgentVersion`
   + `AWS::Wisdom::AIPromptVersion`

   For the AI agents and AI prompts, the update publishes a new version of each one it changes and keeps the old version. The stack's own flows move to the new version, and the AI console steps after the upgrade move the rest.

1. Outside contact hours, choose **Execute change set**. In the dialog, leave **Roll back all stack resources** and **Use deletion policy** selected, and choose **Execute change set**.

1. Wait for the stack's status to change from `UPDATE_IN_PROGRESS`. `UPDATE_COMPLETE` means the upgrade worked. `UPDATE_ROLLBACK_IN_PROGRESS` or `UPDATE_ROLLBACK_COMPLETE` means it failed: see [If the upgrade fails](#real-time-data-integration-update-fails).

**To check the stack after the upgrade**

1. On the **Outputs** tab, check that `TemplateVersion` shows the new version. Copy the `VerifyAudience` output's command, paste it at the prompt, and press Enter. It prints the `GatewayId` output's value. If it prints anything else, see the `VerifyAudience` entry in [Deploying and updating the stack](real-time-data-integration-troubleshoot.md#real-time-data-integration-troubleshoot-deploy).

1. For the template with the account and case guide, run the two AI console steps with the console steps script and **set**; see [Finish the AI setup after each create or update](real-time-data-integration-ai-console.md).

1. If you made copies, or your flows or AI agents name a version of the stack's AI agents, AI prompts, or flow modules, follow [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).

## Update your copies, flows, and AI agents after an upgrade
<a name="real-time-data-integration-update-copies"></a>

Copies you made under your own names don't change when the stack upgrades, so they don't get the new version's changes to the views, flows, and modules. A step module of your own that a step's parameter names keeps running after the upgrade, because the upgrade keeps the stack's parameter values.

An upgrade can publish new versions of the stack's AI agents, AI prompts, and flow modules. It keeps the versions they replace. So anything of yours that names a replaced version, rather than an alias, keeps running that version, without the upgrade's changes to it. The earlier version of the agent assist AI agent keeps the module versions that its tools name. The kept versions include the flow module versions that 1.0.0 to 1.6.0 published. A new stack also creates those versions, each from the module's current content. Each upgrade that changes a flow module, and each change to `SalesforceMyDomainUrl`, adds flow module versions. Connect Customer limits the number of versions of each flow module. For more information, see [Connect Customer service quotas](amazon-connect-service-limits.md).

A version of the Account view or Find the customer step module that 1.4.0, 1.5.0, or 1.6.0 published shows the upgraded account view. However, it doesn't handle the view's new **Select**, **See all contacts**, and found-Contact **Edit** buttons, which open the guide's error screen. Move each flow that names one of those versions to the module's alias `v1` before the upgrade. If a flow still names one after the upgrade, move it right away.

Upgrades to versions before 1.8.0 deleted the replaced versions. So move a flow or AI agent that still names one of those to the current version. A flow that calls a stack module by its alias `v1` needs nothing, because the update moves the alias to the new version. Deleting the stack deletes every version.

To move the flows and AI agents that name a replaced version to the new versions, complete these two procedures in order.

**To choose the agent assist AI agent's new version in your flows**

1. In each flow of yours whose **Connect assistant** block names a version of the stack's agent assist AI agent, choose that AI agent's newest version in the block. These include copies of the AI self-service flow, and flows of yours, such as copies of the inbound flow, that you added a **Connect assistant** block to. The `AgentAssistAgentName` output names that AI agent.

1. Publish each of those flows.

**To update your own AI agents, the flows that name them, and the Self service default**

1. In each of your own AI agents that uses a stack flow module, or one of your own modules that you updated, as a tool, or that uses a stack AI prompt, choose the newest versions of those modules and AI prompts. A tool names a module's version, not an alias.

1. Publish each of those AI agents. Publishing creates a new version of the AI agent; see [Create AI agents in Connect Customer](create-ai-agents.md).

1. Associate each AI agent's new version with the security profile that you associated with its earlier version, which allows its tools. An association with the AI agent alone, without its published version, doesn't allow its tools. To find the security profile's ID and the AI agent's ARN, run these commands at the prompt in your instance's Region, with your instance's ID, the security profile's name, and the assistant ID from the end of the `ConnectAssistantStatus` output:

   ```
   aws connect list-security-profiles --instance-id {{instance-id}} \
       --query "SecurityProfileSummaryList[?Name=='{{profile-name}}'].Id" --output text
   aws qconnect list-ai-agents --assistant-id {{assistant-id}} \
       --query "aiAgentSummaries[].[name,aiAgentArn]" --output text
   ```

   Then run this command, with the AI agent's ARN and its new version number:

   ```
   aws connect associate-security-profiles --instance-id {{instance-id}} \
       --security-profiles "Id={{security-profile-id}}" \
       --entity-type AI_AGENT --entity-arn "{{ai-agent-arn}}:{{version}}"
   ```

1. In each flow whose **Connect assistant** block names one of those AI agents, choose the AI agent's new version in the block.

1. Publish each of those flows.

1. If one of the AI agents you updated is the assistant's **Self service** default, set the default to its new version. The console steps script sets only the stack's own AI agents, so run this command at the prompt in your instance's Region. Use the ID at the end of the stack's `ConnectAssistantStatus` output as the assistant's ID, and your AI agent's ID and new version number:

   ```
   aws qconnect update-assistant-ai-agent --assistant-id {{assistant-id}} --ai-agent-type ORCHESTRATION \
       --orchestrator-use-case Connect.SelfService --configuration "aiAgentId={{ai-agent-id}}:{{version}}"
   ```

Update your copies of the stack's flows and flow modules in place, so they keep their ARNs and nothing that names them needs a change. Views are different: the view copy script creates a new view each time. For each stack view you copied, copy the upgraded view again with the view copy script, and repeat your changes on the new copy. See [Customize the guide](real-time-data-integration-adapt.md).

**To update a copy of a stack flow or flow module in place**

1. In the Connect Customer admin website, open your copy of a stack flow or flow module.

1. Copy every block of the stack's upgraded flow or module into your copy, replacing its blocks. For instructions, see [Copy and paste flows in Connect Customer](copy-paste-contact-flows.md). This includes the guide flow's start block and the block that clears the search, which hold private values that can change in any version.

1. Repeat your changes on your copy.

1. For a copy of a step module, if the release note changes the step's input, output fields, or branches, change your module's settings to match.

1. In each **Show view** block that shows a view you copied, choose your new copy of the view.

1. Publish your copy.

If the copy is a step module, also move its alias:

**To move a step module copy's alias to its new version**

1. Create a version of your copy of the step module.

1. Point the step module copy's alias at that version, as the procedure to prepare your flows and parameters in [Upgrade the template](real-time-data-integration-update.md) describes. The step's parameter names the alias ARN, so it needs no stack update, unless you cleared it before the upgrade.

Repeat the in-place procedure for each of your other copies of stack flows and flow modules, and the alias procedure for each step module copy.

If you cleared a step's parameter before the upgrade, or made new copies instead of updating your copies in place, point the stack and your flows at the new copies. The stack update changes the guide flow that your agents' contacts run, so make it outside contact hours.

**To point the stack and your flows at new copies**

1. Set each step's parameter to your step module copy's alias ARN with a stack update; see [Change a stack parameter](real-time-data-integration-maintain.md#real-time-data-integration-change-parameter).

   The steps and their parameters are in [Replace a step of the guide with your own module](real-time-data-integration-adapt.md#real-time-data-integration-steps).

1. If you made a new copy of the guide flow, in each of your inbound flows set the **Default flow for Agent UI** to the new copy.

1. If you made a new copy of another flow, such as your inbound flow or the AI self-service flow, choose the new copy in each phone number, quick connect, and **Transfer to flow** block that names the old copy.

1. Publish each flow you changed.

## If the upgrade fails
<a name="real-time-data-integration-update-fails"></a>

A failed upgrade rolls back to the previous version and shows `UPDATE_ROLLBACK_COMPLETE`. Run the `VerifyAudience` command: a rollback can leave the audience at its placeholder.

1. On the stack's **Outputs** tab, check that `TemplateVersion` shows the previous version. Copy the `VerifyAudience` output's command, paste it at the prompt, and press Enter. It must print the `GatewayId` output's value.

1. On the **Events** tab, find the cause: the first event with a status that ends in `_FAILED` whose reason isn't `Resource update cancelled` or `Resource creation cancelled`.

1. If the reason says that the deployer role `is not authorized to perform` an action, the role's policy is older than the template. Upgrade with the upgrade script; it writes the latest policy before the update runs.

1. For any other reason, look it up as *If the stack fails* in [Step 3: Deploy the CloudFormation stack](real-time-data-integration-resources.md) describes, correct the cause, and upgrade again. A stack in `UPDATE_ROLLBACK_COMPLETE` can be upgraded again.

1. If the stack shows `UPDATE_ROLLBACK_FAILED` and the failed event is the deployment's token refresh, the rollback asked Salesforce for a token with the previous values and was refused, or the External Client App's **Run As** user changed while `SalesforceIntegrationUsername` was set. To finish the rollback without that request, paste the following block at the prompt. It asks for the Region and the stack name. The token secret keeps its value, and the scheduled token refresh keeps running.

   ```
   (
     R=${AWS_REGION:-us-east-1}
     printf 'Region of the stack [%s]: ' "$R"; read -r REGION; REGION=${REGION:-$R}
     printf 'Stack name [connect-sf-real-time]: '; read -r STACK; STACK=${STACK:-connect-sf-real-time}
     aws cloudformation continue-update-rollback --region "$REGION" --stack-name "$STACK" \
       --resources-to-skip SalesforceInitialTokenRefreshAB1639C6 || exit 1
     echo "Rollback continued. Waiting for it to finish."
     aws cloudformation wait stack-rollback-complete --region "$REGION" --stack-name "$STACK" \
       && echo "The stack is UPDATE_ROLLBACK_COMPLETE."
   )
   ```

   It ends with `The stack is UPDATE_ROLLBACK_COMPLETE.` If the command prints an error, the stack isn't in `UPDATE_ROLLBACK_FAILED` or the resource name doesn't match; check the stack's status and its first failed event. Then fix the **Run As** user or the parameter, and upgrade again.

   For a stack in `UPDATE_ROLLBACK_FAILED` for another cause, fix the cause that the failed event names, then choose **Stack actions**, **Continue update rollback**. If a resource still can't roll back, the same page lets you skip it; see [Continue rolling back an update](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-continueupdaterollback.html).

## Release notes
<a name="real-time-data-integration-release-notes"></a>

These notes list each version's changes. A stack's `TemplateVersion` output shows the version it runs.

**1.9.0, screen pop by the customer's phone number**

Version 1.9.0 makes the following changes:
+ When no other attribute finds the account, the guide opens it from the phone number your inbound flow sets in `customerPhone`, as it does from an email address. On a call where your flow saves the caller's number there, the guide searches Connect Customer's caller ID, such as `+12065550143`, which finds Salesforce numbers stored with the country code. For more information, see [How the guide finds the record](real-time-data-integration-start.md#real-time-data-integration-find-record).
+ When two or more Salesforce Contacts on the account have the number, the **Contact:** row says **Another contact on this account has this phone number.**
+ The gateway of both templates accepts one more query, the accounts of up to five Salesforce Contact IDs, which Read the account by phone and Find the record send. Any caller of that gateway can send it. For what the gateway accepts, see [Example: add your own Salesforce operations](real-time-data-integration-salesforce.md).

If you customized the stack, review these items:
+ If your inbound flow saves the caller's number in `customerPhone`, as the stack's inbound flow does, the guide searches that number when a call arrives and no other attribute finds the account. A match opens the account; with no match, the agent sees **Unknown caller** after the one search. To keep the 1.8.0 behavior, stop setting `customerPhone` in your own inbound flow; the not-found screen then doesn't offer **Search for the caller's number**. For more information, see [Add the guide to your inbound flow](real-time-data-integration-start.md#real-time-data-integration-inbound-flow).
+ If you copied the Arrival or Account view step module, copy the upgraded module again and repeat your changes; their private values change. For more information, see [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).
+ If your own flows call the built-in Find the record module through its `v1` alias, a contact whose `customerPhone` finds an account can now end on One, with the reason `phone`, or on Several. For more information, see [Extend the guide with flow modules](real-time-data-integration-modules.md).

**1.8.0, the Salesforce Contact on the account view, a faster account view and Save, and upgrades that keep replaced versions**

Version 1.7.0 wasn't released, so these notes cover every change since 1.6.0. Version 1.8.0 makes the following changes:
+ The account view shows the Salesforce Contact the guide found, and the agent can choose another of the account's contacts. For more information, see [The account view](real-time-data-integration-agent-experience.md#real-time-data-integration-agent-account).
+ A case the agent creates has that Salesforce Contact as its contact.
+ The account view appears sooner when a contact arrives with a Salesforce account ID, or with an email address that only one account has. For more information, see [How the guide finds the record](real-time-data-integration-start.md#real-time-data-integration-find-record).
+ **Save** on the case view is faster. For more information, see [Update and create cases](real-time-data-integration-agent-experience.md#real-time-data-integration-agent-cases).
+ Upgrades keep the versions of the stack's AI agents, AI prompts, and flow modules that they replace. So your flows and AI agents that name a version still find it during and after an upgrade. For more information, see [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).
+ The gateway of the template with the account and case guide accepts a new `composite` request, which Read the account by email sends. Any caller of that gateway can send it. For what the `composite` tool accepts, see [Example: add your own Salesforce operations](real-time-data-integration-salesforce.md).

If you customized the stack, review these items:
+ A flow of yours can name a version of the Account view or Find the customer step module that 1.4.0, 1.5.0, or 1.6.0 published. Move such a flow to the module's alias `v1` before you upgrade. For more information, see [Upgrade the template](real-time-data-integration-update.md).
+ If you copied one of the four step modules, copy the upgraded module again and repeat your changes. Do this right after the upgrade for a copy of the Account view or Find the customer step module from 1.6.0 or earlier. Those copies open the guide's error screen on the account view's new buttons. For more information, see [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).
+ If you copied the Arrival step module, copy it again after you change `FindRecordModuleArn`, `MatchNamesModuleArn`, or `AccountViewModuleArn`. For more information, see [Replace a step of the guide with your own module](real-time-data-integration-adapt.md#real-time-data-integration-steps).
+ Your flows and AI agents that name a version of a stack AI agent or flow module keep that version. To give them this version's changes, move them to the newest versions or to the module's alias `v1`. For more information, see [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).
+ If you copied the guide flow, update your copy from the upgraded flow. For more information, see [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).
+ If you copied the account, All cases, Edit contact, or case view, copy the upgraded view again and repeat your changes. For more information, see [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).
+ If you copied the account view, Edit customer, or Edit contact, also copy its batched copy and make the same change there. Edit customer and Edit contact have new batched copies, which the guide shows after an arrival with only an email address. For more information, see [Customize the guide](real-time-data-integration-adapt.md).
+ If you built your own Find the record module, check the `contactId` it returns. It must be a Salesforce Contact ID of 15 or 18 letters and digits, or `-` for none. Another length, a space, or a character outside ASCII makes the account view's read fail. For more information, see [Extend the guide with flow modules](real-time-data-integration-modules.md).
+ Read the account, Update a record, Create a case, and Create a case with details change their results. The account's contacts are now up to six. A new last step in their results holds the found Salesforce Contact, and the earlier steps keep their positions. If a flow or view of yours lists every contact, expect a sixth. For more information, see [Extend the guide with flow modules](real-time-data-integration-modules.md).
+ If your own flows call the built-in Find the record module, check their None branch. An email with a character the guide doesn't send to Salesforce now ends there, not on Error. For more information, see [Extend the guide with flow modules](real-time-data-integration-modules.md).

**1.6.0, guide views in dark mode**

Version 1.6.0 makes the following changes:
+ The guide's views follow the agent's **Theme mode** setting, which sets light or dark mode, in the same way as the agent workspace's own panels. Agents choose the setting from the drop-down menu on the agent workspace's header bar.
+ In dark mode, the cards in the views, their borders, and their text use the workspace's dark colors. In earlier versions, the cards stayed white.
+ The status icons on the case rows and in the case view use new colors that keep enough contrast in both modes.
+ Each case's status appears as a word next to its icon, and the word names the status. The word no longer uses the icon's color, so it stays readable in both modes.
+ The change affects the views and two of the guide's steps, Account view and Find the customer. The stack creates these steps as flow modules, which pass the status icons to the views.

If you customized the stack, review these items:
+ If you copied the Account view step module or the Find the customer step module from an earlier version, your copy passes the earlier status icons. Those icons have less contrast in dark mode. For instructions on updating your copies to get the new icons, see [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).

**1.5.0, typed values kept after a refused case and a Self service default at another AI agent's latest version kept**

Version 1.5.0 makes these changes:
+ The **Create case** form on the screen that says the guide couldn't create a case now opens with what the agent typed. The agent can correct the form instead of typing the case again. This changes the Account view step and the Find the customer step. In both steps, **Case not created** comes after the account view's **Create case** card. It keeps the subject, the description, the details the customer gave, and the comment. In the Find the customer step, **Customer created**, after **New customer**, keeps the first case's subject and description. **Priority** still opens at its default.
+ The console steps script offers **keep** when the **Self service** default names the latest version, `$LATEST`, of an AI agent outside the stack. It offers **keep** only when the assistant still has that AI agent. The upgrade script answers the prompt with Enter, so it keeps that default.

If you customized the stack:
+ If you copied the Account view or Find the customer step module from 1.4.0, your copy passes no typed values to **Case not created**. Its form still opens empty. To get the change, update your copy in place from the upgraded step module. Then move its alias. For instructions on updating a copy, see [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).
+ If your **Self service** default named an AI agent outside the stack at `$LATEST`, the upgrade script before 1.5.0 replaced it with the knowledge agent. If it did, set your default again. For instructions on setting the default, see [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).

**1.4.0, guide steps you can replace and the guide's state off the contact record**

Version 1.4.0 makes these changes:
+ The guide flow runs the guide as four steps (Arrival, Account view, Case view, and Find the customer), each a flow module the stack creates. No view changes.
+ Agents see the same screens, with two differences:
  + When the case view, or the account view right after **New customer**, reaches its 10-minute time limit after the agent has left the guide with no action for an hour, the account view that follows reads the account's details from Salesforce again.
  + After the guide checks the record the agent picked, **Possible matches** runs the search again before it shows.

  See [Replace a step of the guide with your own module](real-time-data-integration-adapt.md#real-time-data-integration-steps).
+ Five optional parameters (`ArrivalModuleArn`, `MatchNamesModuleArn`, `AccountViewModuleArn`, `CaseViewModuleArn`, and `FindCustomerModuleArn`), each empty by default, name a module of your own to run for one step, or to read the names on **Which record is this?**. They are in the stack's **Guide steps** parameter group in the CloudFormation console. The upgrade gives each one its empty default, so the stack keeps running its own modules.
+ Seven new flow modules, each with a version, an alias, and an output with the alias ARN (eleven new outputs with the four step modules), which the steps call in place of the guide flow's own Salesforce calls and record ID checks: Identify a record, Create a contact, List case statuses, Update a case, Find a case by number, Read a created case, and Name the matches. Your own flows can call them; no AI agent uses them as tools. See [Extend the guide with flow modules](real-time-data-integration-modules.md).
+ The guide keeps its own state off the contact record. In 1.4.0 the stack's flows write only these contact attributes:
  + On the customer's contact:
    + The guide writes `accountId` and `caseId`
    + The wrap-up writes `wrapUpReason`, `wrapUpStatus`, and `wrapUpNotes`
    + The inbound flow writes `customerContactId`, `customerChannel`, and `customerPhone`
    + The AI self-service flow writes `aiEscalationReason`, `aiEscalationSummary`, `customerContactId`, and `foundCase`
  + On the guide's own contact: `accountId`, `caseId`, `arrivalCaseId`, and `newCaseId`
  + On the wrap-up's own contact: `wrapUpReason`, `wrapUpNotes`, `wrapUpShows`, and `wrapUpStatus`
+ The other 127 values the guide saved as contact attributes before 1.4.0 were all on the guide's own contact; the customer's contact gets the same attributes as before. They are now flow attributes and persisted flow attributes, which don't appear in the contact record, in contact search, or to the agent. Among them is `matchedContactId`, which earlier versions of this guide named in the **Create case** description. If a report or flow of yours reads any of them from a guide's contact, it now reads nothing, with no error.
+ Read the account, Update a record, Create a case, and Create a case with details read `foundCase`, `matchedContactId`, and `caseOrigin` from the contact's persisted flow attributes first, and from its contact attributes when the persisted value is empty, missing, or can't be read. Your flows that set them as contact attributes keep working.
+ The guide flow opens laid out in the flow designer.
+ Three tools of the agent assist AI agent change (Read the account, Update a record, and Create a case), so the upgrade publishes a new version of the AI agent and deletes the old one.

If you customized the stack:
+ If `FindRecordModuleArn` names a Find the record module of your own, that module now runs inside the Arrival step module, at the second level of flow modules. Connect Customer nests flow modules up to five levels ([Flow modules for reusable functions in Connect Customer](contact-flow-modules.md)), so your module can call modules three levels deeper.
+ If your own flows, copies of the stack's flows, or your own AI agents name the agent assist AI agent's version, choose its newest version again after the upgrade; see [Update your copies, flows, and AI agents after an upgrade](#real-time-data-integration-update-copies).
+ If your flows name a version of Read the account, Update a record, Create a case, or Create a case with details, choose the alias `v1` in their **Invoke flow module** blocks before you upgrade; see [Upgrade the template](real-time-data-integration-update.md).
+ If your own AI agents use Read the account, Update a record, or Create a case as tools, choose the modules' new versions in your AI agents after the upgrade; see [Upgrade the template](real-time-data-integration-update.md).
+ If you copied the guide flow before 1.4.0, your copy keeps working: it uses the stack's views and modules, which read the contact attributes it sets. To keep your changes current through later updates, move them into copies of the step modules; see [Replace a step of the guide with your own module](real-time-data-integration-adapt.md#real-time-data-integration-steps). If you copy the guide flow, copy the whole flow again after each upgrade: its start block, which sets the guide's starting values, and the block that clears the search before the guide ends hold private values that can change in any version.

**1.3.1, AI self-service policy fix**

Version 1.3.1 makes this change:
+ The AI self-service deployer policy grants `wisdom:CreateAssistant` and `wisdom:CreateAssistantAssociation` on all resources. Without them, a stack that creates its own assistant (`ExistingAssistantArn` empty) or sets `ConnectAssistantKnowledgeBaseArn` failed with `not authorized to perform: wisdom:CreateAssistant`. The upgrade script writes the new policy.

**1.3.0, search and flow designer**

Version 1.3.0 makes these changes:
+ Search works for a word Salesforce would spell-correct, which showed **The search did not work** before, and finds the words the agent typed. Your own flows that call `searchRecords` should send `spellCorrection` as `false`.
+ The stack's flows and flow modules open laid out in the flow designer, except the account and case guide flow. To get the layout in a copy you made earlier, copy the flow again.
+ If your own flows, or a copy of the AI self-service flow, have a **Connect assistant** block that names the stack's agent assist AI agent, choose its newest version again after you upgrade. If your own AI agents use Find the customer or Create a customer as tools, choose the modules' new versions.

**1.2.0, Edit customer and Edit contact**

Version 1.2.0 makes these changes:
+ Agents edit the account's name, phone, and billing city, and a contact's name, email, and phone, from the account view. The guide saves only if the record hasn't changed since the guide read it. See [Edit the account and its contacts](real-time-data-integration-agent-experience.md#real-time-data-integration-agent-edit).
+ **Customer information** has **Refresh**, which reads the account from Salesforce again.
+ Each form marks its required boxes \* and isn't sent until they're filled. If your own flows use the Create a case, Create a case with details, Create a customer, or Update a record module, the module refuses an empty required input. See [Extend the guide with flow modules](real-time-data-integration-modules.md).
+ Agent assist can update the account or one of its contacts after the agent confirms. To allow it, add `{{stack-name}}-account-360-update-record` to the agents' security profile.
+ Your own flows can use the new Update a record module to update an account or contact. See [Extend the guide with flow modules](real-time-data-integration-modules.md).
+ Your own flows and AI agents can update one account or contact through the gateway, as the integration user, within the access your Salesforce administrator gives that user. See [Updates of an account or a contact](real-time-data-integration-salesforce.md#real-time-data-integration-salesforce-updates).
+ If your own flows read the account the way the 1.0.0 to 1.1.0 guide does, they keep working after you upgrade, through 1.x.
+ If you copied the stack's views, guide flow, or AI self-service flow under your own names, copy them again after you upgrade. The copies don't get Edit customer, Edit contact, or the required boxes, and a copied AI self-service flow names an AI agent version the upgrade deletes. See [Customize the guide](real-time-data-integration-adapt.md).

**1.1.0, See all cases**

Version 1.1.0 makes these changes:
+ Agents see how many cases the account has, and **See all cases** lists them ten at a time, open cases first.
+ Agent assist can list older cases. To allow it, add `{{stack-name}}-account-360-list-cases` to the agents' security profile.
+ Your own flows can list an account's cases ten at a time, with its open and closed case counts. See [Extend the guide with flow modules](real-time-data-integration-modules.md).

**1.0.0, first release**

Version 1.0.0 includes the following:
+ A sample account and case guide, which shows agents the customer's account, recent cases, and contacts, and lets them update and create cases and add customers and contacts; see [What agents see in the sample account and case guide](real-time-data-integration-agent-experience.md).
+ A sample AI self-service flow, which gets no contacts until you route them to it; see [Use the Connect assistant with real-time data integration](real-time-data-integration-ai-agents.md).
+ Agent assist, which reads and writes Salesforce for the agent and asks before each write; see [Give agents agent assist in the agent workspace](real-time-data-integration-ai-assist.md).
+ The guide opens the customer's record from the contact's attributes, or through a module of your own; see [How the guide finds the record](real-time-data-integration-start.md#real-time-data-integration-find-record).
+ Eight flow modules your own flows can reuse, six of them also as tools for AI agents; see [Extend the guide with flow modules](real-time-data-integration-modules.md).
+ A gateway-only template, for building your own guides without the sample guide; see [CloudFormation template reference](real-time-data-integration-deployment.md).