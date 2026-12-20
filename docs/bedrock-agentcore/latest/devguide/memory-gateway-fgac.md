

# Fine-grained access control for Memory

With fine-grained access control (FGAC) for Amazon Bedrock AgentCore Memory, you can bind Memory access to an OAuth-authenticated caller’s identity.

When callers reach Memory with AWS IAM credentials, you can already restrict access by action, by Memory resource, and by the request’s actor, session, and namespace scopes, using IAM identity-based and resource-based policies with Memory’s condition keys. For those controls, see [Memory organization in AgentCore Memory](memory-organization.md) and [Resource-based policies for Amazon Bedrock AgentCore](resource-based-policies.md).

Those IAM controls match against the *IAM principal* that calls Memory. They cannot express a rule keyed on an *OAuth/JWT* identity, because an OAuth-authenticated caller is not an IAM principal. This matters for applications where callers authenticate with OAuth rather than AWS credentials — for example, an agent application whose end users sign in through an OpenID Connect provider. In that architecture the HTTP caller is typically the agent or backend, which passes the end user’s (or the agent’s own) JWT with each request; FGAC evaluates policies against the identity in that token. With FGAC, you can write policies that compare a request attribute to the token’s claims, so you can enforce rules such as:
+ A caller can only access events where the request’s `actorId` equals their JWT `sub` claim.
+ A caller can only retrieve memory records under the namespace carried in their own token claim.
+ A caller can only write or delete memory records in bulk when every record in the request falls in a namespace they own.
+ Access is granted only to callers presenting a specific OAuth `client_id`.

FGAC policies can also condition on the same action, Memory-resource, and request-attribute scopes that IAM offers, so a single policy can combine who the caller is with which operations and data they can access.

FGAC for Memory is implemented with [Policy in Amazon Bedrock AgentCore](policy.md). You attach a *policy engine* to the [gateway](memory-gateway-connector.md) that fronts your Memory resource and write policies in Cedar, an open-source policy language documented on the [Cedar Policy website](https://www.cedarpolicy.com/). The gateway evaluates these policies before it forwards a request to Memory. The Cedar policy language, principal types, policy engines, and policy validation are all documented in [Policy in Amazon Bedrock AgentCore](policy.md) — this page describes only what is specific to Memory: the actions and request attributes the Memory connector exposes, and the policy patterns that isolate Memory data by caller.

**Note**  
FGAC for Memory is built on the AgentCore Memory connector. Set up a gateway with a Memory connector target first. For more information, see [Access AgentCore Memory through a gateway](memory-gateway-connector.md).

**Topics**
+ [How fine-grained access control works](#memory-gateway-fgac-how)
+ [Set up fine-grained access control for Memory](#memory-gateway-fgac-setup)
+ [Memory actions and request attributes](#memory-gateway-fgac-reference)
+ [What you can enforce](#memory-gateway-fgac-enforced)
+ [Adopt fine-grained access control on an existing Memory](#memory-gateway-fgac-adopting)
+ [Relationship to other access-control options](#memory-gateway-fgac-relationship)
+ [Policy examples for Memory](memory-gateway-fgac-policy-examples.md)

## How fine-grained access control works
<a name="memory-gateway-fgac-how"></a>

A policy engine holds a set of Cedar policies and evaluates them for each request that flows through an associated gateway. After the gateway authenticates the caller and resolves the request to a Memory operation, the policy engine evaluates the policies against the request’s **principal** (who is calling), **action** (which Memory operation), **resource** (which gateway), and **context** (the request’s attributes, such as path parameters and body fields). Evaluation is deny-by-default and `forbid` overrides `permit`.

Because the Memory connector makes each Memory operation available as a Cedar action with its request fields, your policies can allow or deny specific Memory operations and condition on their request attributes. The generic Cedar model — policy structure, `permit`/`forbid`, the `AgentCore::OAuthUser` and `AgentCore::IamEntity` principal types, tags, and `context.input` — is described in [Policy scope](policy-scope.md) and [Core concepts](policy-core-concepts.md).

## Set up fine-grained access control for Memory
<a name="memory-gateway-fgac-setup"></a>

**Note**  
You can set up fine-grained access control for Memory through the AWS Management Console, the AWS SDK, and the AWS Command Line Interface (AWS CLI).

After you have a gateway with a Memory connector target (see [Access AgentCore Memory through a gateway](memory-gateway-connector.md)):

1. Create a policy engine and add your Cedar policies. For the steps, see [Create a policy engine](policy-create-engine.md) and [Create a policy](policy-create-policies.md). For the policies to write, see [Policy examples for Memory](memory-gateway-fgac-policy-examples.md).

1. Associate the policy engine with the gateway that fronts your Memory resource, by setting the gateway’s `policyEngineConfiguration`. You can set it when you create the gateway with [CreateGateway](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreateGateway.html), or add it later with [UpdateGateway](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_UpdateGateway.html).

The policy engine’s `mode` controls whether policies are enforced (`ENFORCE`) or only evaluated and logged without blocking traffic (`LOG_ONLY`). Test your policies in `LOG_ONLY` before switching to `ENFORCE` to avoid unintended denials. For enforcement modes, policy validation, and testing, see [Validate and test policies](policy-validate-policies.md) and [Use policies](policy-use-policies.md).

## Memory actions and request attributes
<a name="memory-gateway-fgac-reference"></a>

This section is the Memory-specific reference for writing policies: the Cedar action id for each Memory operation, and the request attributes available under `context.input`.

### Memory action ids
<a name="memory-gateway-fgac-action-ids"></a>

Each Memory operation is a Cedar action named `<target-name>___<METHOD>:<uri-template>`, where `<target-name>` is your connector target’s name. The URI keeps its path-parameter placeholders — they are not substituted with concrete values. In the following table, replace `<target-name>` with your connector target’s name.


| Memory operation | Cedar action id | 
| --- | --- | 
| ListEvents |  `<target-name>___POST:/memories/{memoryId}/actor/{actorId}/sessions/{sessionId}`  | 
| CreateEvent |  `<target-name>___POST:/memories/{memoryId}/events`  | 
| GetEvent |  `<target-name>___GET:/memories/{memoryId}/actor/{actorId}/sessions/{sessionId}/events/{eventId}`  | 
| DeleteEvent |  `<target-name>___DELETE:/memories/{memoryId}/actor/{actorId}/sessions/{sessionId}/events/{eventId}`  | 
| ListSessions |  `<target-name>___POST:/memories/{memoryId}/actor/{actorId}/sessions`  | 
| ListActors |  `<target-name>___POST:/memories/{memoryId}/actors`  | 
| RetrieveMemoryRecords |  `<target-name>___POST:/memories/{memoryId}/retrieve`  | 
| ListMemoryRecords |  `<target-name>___POST:/memories/{memoryId}/memoryRecords`  | 
| GetMemoryRecord |  `<target-name>___GET:/memories/{memoryId}/memoryRecord/{memoryRecordId}`  | 
| DeleteMemoryRecord |  `<target-name>___DELETE:/memories/{memoryId}/memoryRecords/{memoryRecordId}`  | 
| ListMemoryExtractionJobs |  `<target-name>___POST:/memories/{memoryId}/extractionJobs`  | 
| StartMemoryExtractionJob |  `<target-name>___POST:/memories/{memoryId}/extractionJobs/start`  | 
| BatchCreateMemoryRecords |  `<target-name>___POST:/memories/{memoryId}/memoryRecords/batchCreate`  | 
| BatchUpdateMemoryRecords |  `<target-name>___POST:/memories/{memoryId}/memoryRecords/batchUpdate`  | 
| BatchDeleteMemoryRecords |  `<target-name>___POST:/memories/{memoryId}/memoryRecords/batchDelete`  | 

Action-id wildcards are not supported; to grant several operations in one policy, list them with `action in […​]`.

The three batch operations carry many records in one request. They take the request-context fields described in [Policies for the batch operations](#memory-gateway-fgac-batch) rather than the per-request fields in the following section.

### Request context fields
<a name="memory-gateway-fgac-context-fields"></a>

The gateway exposes each request’s attributes under `context.input`, combining path parameters and request-body fields. Guard each field with `has` before you read it (for example, `context has input && context.input has actorId`).

 **Path parameters** (from the URI):
+  `context.input.memoryId` 
+  `context.input.actorId` 
+  `context.input.sessionId` 
+  `context.input.eventId` 
+  `context.input.memoryRecordId` 

 **Request-body fields** (operation-dependent, from the request payload):
+  `context.input.namespace` 
+  `context.input.namespacePath` 
+  `context.input.metadata` 
+  `context.input.filter` 
+  `context.input.payload` 
+ and other body fields defined by each operation’s schema

The available fields differ by operation. A field that one operation carries (for example, `actorId` on `ListEvents`) might not be present on another operation that the same policy matches.

**Warning**  
A policy that references a context field is validated against the schema for the actions in its scope, but not against every operation the request might reach at runtime. If a policy references a field that the incoming request does not carry, the policy can be created successfully and reach `ACTIVE`, yet deny the request with a `403` response when the policy engine evaluates it, because the referenced field is missing. This condition is not reported when you create the policy.  
To avoid unexpected denials:  
Scope each policy to the specific actions whose requests carry the fields the policy references, and confirm those fields against each operation in the [Memory action ids](#memory-gateway-fgac-action-ids) table.
Guard every field access with `has` (for example, `context has input && context.input has actorId`) so a `permit` condition evaluates predictably when a field is absent.
Test policies in `LOG_ONLY` mode before enforcing them, so you can observe evaluation outcomes without denying live traffic. For more information, see [Set up fine-grained access control for Memory](#memory-gateway-fgac-setup).

### Policies for the batch operations
<a name="memory-gateway-fgac-batch"></a>

 `BatchCreateMemoryRecords`, `BatchUpdateMemoryRecords`, and `BatchDeleteMemoryRecords` each carry up to 100 memory records in one request, and each record names its own namespaces. Cedar cannot loop over the records in a request body, so a policy cannot test them one record at a time.

Instead, the Memory connector reads the namespace of every record in the request and gives the policy engine the complete set of values as a single field. Your policy tests that set once, in one condition, and the decision applies to the whole request. The request that the gateway forwards to Memory is not modified.

#### Projected request context fields
<a name="memory-gateway-fgac-batch-fields"></a>

The following table lists the fields that the connector projects for the batch operations, the operations that carry each one, and the values it holds.


| Field | Operations | Value | 
| --- | --- | --- | 
|  `context.input.batchNamespaces`  |  `BatchCreateMemoryRecords`, `BatchUpdateMemoryRecords`, `BatchDeleteMemoryRecords`  | Every destination namespace the request carries: the `namespaces` of each record on batch create and batch update, and the `namespace` of each record on batch delete. | 
|  `context.input.batchSourceNamespaces`  |  `BatchUpdateMemoryRecords`  | Every `sourceNamespaces` value the request carries. | 

Both fields are sets of strings. Test them with Cedar’s set operators — `containsAll` to require that every namespace in the request falls inside a set you permit, or `contains` inside a `forbid` to exclude particular namespaces. For policies that do this, see [Policy examples for Memory](memory-gateway-fgac-policy-examples.md).

#### How the projected fields behave
<a name="memory-gateway-fgac-batch-behavior"></a>

Write your batch policies to account for all of the following.

 **Authorization is per request, not per record**   
One decision covers the whole batch. If the request carries any namespace you do not permit, the policy engine denies the entire request and writes, updates, or deletes no record. The policy engine never authorizes part of a batch.

 **A caller cannot set these fields**   
The connector derives `batchNamespaces` and `batchSourceNamespaces` from the records in the request. If a caller puts either field in the request body, the connector overwrites it with the values it derived, so a caller cannot present a namespace set that differs from the records they actually sent.

 **A record with no namespace omits the field**   
If any record in the request is missing the namespace value the field is built from, the connector omits the field entirely rather than projecting a partial set. A `permit` guarded with `context.input has batchNamespaces` therefore does not apply, and the policy engine denies the request by default. Guard every batch policy this way so these requests fail closed.

 **Values are deduplicated**   
Records that share a namespace contribute one value. A request’s set reflects the distinct namespaces it touches, not the number of records.

 **Comparison is exact**   
Cedar compares these strings literally. A namespace literal in your policy must match the namespace string the request carries character for character, including leading and trailing slashes. A policy that permits `/actors/<actor-id>` does not permit a request carrying `/actors/<actor-id>/`.

 **The gateway rejects invalid requests before evaluation**   
In `ENFORCE` mode, the gateway rejects a request body that is not valid JSON, or that carries a non-string or empty namespace value, as an invalid request before it evaluates any policy. This is a request-validation failure rather than a policy denial. In `LOG_ONLY` mode, the gateway blocks no traffic.

 **Memory still validates each record**   
Memory applies its own per-record validation to a request that the policy engine allows. Records that fail it come back in the `failedRecords` list of the response. In particular, Memory requires each `sourceNamespaces` value on `BatchUpdateMemoryRecords` to have exactly one leading and one trailing slash. Keep the namespace values in your policies aligned with the values your application actually sends.

**Important**  
A Memory connector target keeps the connector version that was current when you created it. Targets that you created before December 11, 2026 do not have the batch actions, so fine-grained access control does not govern batch requests through them. Replace such a target with a new one to pick the actions up.  
You cannot select or read back the version. To test an existing target, create a policy that references a batch action id from the [Memory action ids](#memory-gateway-fgac-action-ids) table. If the policy reaches `ACTIVE`, the target has the batch actions. If it fails with `unrecognized action`, it does not.

## What you can enforce
<a name="memory-gateway-fgac-enforced"></a>

FGAC enforcement through the Memory connector is available across all of the gateway’s inbound authentication modes. Using the actions and attributes above, you can enforce:
+  **Principal-type gating** — policies scoped to OAuth-only or IAM-only callers match or deny by caller class.
+  **Per-identity isolation** — a request attribute such as `actorId` can be required to equal the `sub` claim of the authenticated user or agent in the JWT, allowing the owner and denying others.
+  **Namespace isolation** — comparing the request’s `namespace` or `namespacePath` against a literal, or against a namespace path carried in a token claim, restricts which records a caller can retrieve.
+  **Action scoping** — a single action, a set of actions, or any action can be permitted; non-permitted actions are denied.
+  **Path-parameter conditions** — path parameters such as `memoryId`, `actorId`, and `sessionId`.
+  **Request-body conditions** — body fields such as `metadata` and `namespacePath`.
+  **Bulk-write isolation** — on the batch operations, you can require every namespace the request touches to fall inside a permitted set, so one unauthorized record denies the whole request. See [Policies for the batch operations](#memory-gateway-fgac-batch).
+  **Resource pinning** — a matching gateway ARN is allowed; a different ARN is denied.
+  **JWT claim conditions** — token claims such as `sub` and `client_id` gate access (OAuth inbound).
+  **IAM identity conditions** — the caller’s IAM ARN can be matched by pattern (IAM inbound).

For policies that implement these, see [Policy examples for Memory](memory-gateway-fgac-policy-examples.md).

## Adopt fine-grained access control on an existing Memory
<a name="memory-gateway-fgac-adopting"></a>

The primary isolation pattern requires that the `actorId` on a request equal the caller’s JWT `sub` claim (`context.input.actorId == principal.getTag("sub")`). Existing deployments often use an internal user id as the `actorId` that does not match the `sub` value from their identity provider. If your `actorId` values already equal your provider’s `sub`, no changes are needed. Otherwise, choose one of the following approaches:

 **Match on a custom JWT claim**   
If your identity provider can issue a claim that already holds your internal user id (for example, a custom claim that mirrors your `actorId` scheme), compare against that claim instead of `sub` — for example, `context.input.actorId == principal.getTag("custom:app_user_id")`. Guard it with `hasTag` first. This avoids changing any stored data.

 **Isolate by namespace instead of `actorId` **   
If your long-term memory records are organized into per-user namespaces, enforce isolation on the namespace rather than on `actorId`. Have your identity provider issue a claim that holds the caller’s full namespace path, and compare the request’s `namespacePath` against that claim. For the namespace isolation pattern, see [Policy examples for Memory](memory-gateway-fgac-policy-examples.md).

 **Align `actorId` with `sub` **   
If you want to use the default `actorId == sub` pattern, migrate new events and records to use the provider’s `sub` as the `actorId`. Because AgentCore Memory stores events and records under the `actorId` you supply, this typically applies going forward rather than rewriting historical data; plan for a transition period in which both schemes might be present.

**Tip**  
You can validate any of these approaches without affecting live traffic by attaching the policy in `LOG_ONLY` mode first and reviewing the evaluation logs. See [Set up fine-grained access control for Memory](#memory-gateway-fgac-setup).

## Relationship to other access-control options
<a name="memory-gateway-fgac-relationship"></a>

Cedar policies evaluated by the policy engine are the identity-aware, per-request authorization layer for Memory traffic through a gateway. They complement, and can be combined with, the gateway’s other access-control options:
+  **Gateway interceptors** let you implement custom authorization logic in code. For more information, see [Fine-grained access control for Amazon Bedrock AgentCore Gateway](gateway-fine-grained-access-control.md).
+  **Resource-based policies** on the Memory resource control which IAM principals — including a specific gateway — can call Memory at all, using condition keys such as `aws:SourceArn` and `aws:PrincipalArn`. For more information, see [Resource-based policies for Amazon Bedrock AgentCore](resource-based-policies.md) and [How the outbound credential mode affects Memory access control](memory-gateway-connector.md#memory-gateway-connector-credential-modes).